# AWS ASG Rolling Deploy: what happens when a failed step is retried

One Harness pipeline plus a tiny AWS setup (1 t3.micro, sometimes 2 during an instance refresh). It checks whether five problems happen on the current Harness code when an **ASG Rolling Deploy step fails halfway, is retried, and the stage then rolls back**. No new feature is needed. Nothing here has been run yet, so every "expected" result below is a prediction from reading the code.

Each statement is marked **[observed]** (read in the harness-core code, `develop` branch, commit 0dcd13aa, 2026-12-31), **[inferred]** (follows from the code, not traced end to end), or **[unknown]**.

## The five checks

All five start the same way: attempt 1 of the Rolling Deploy step fails after it already changed the ASG, you click Retry (Manual Intervention), and later the stage rolls back.

| Check | Question | You run it with |
|---|---|---|
| **1. Stale template** | After the retry and rollback, does the ASG still point to the launch template version created by the failed attempt, instead of the version from before the deploy? | Run "1+4+5" |
| **2. Double rollback (multi-deploy flag ON)** | With the multi-deploy flag ON, is the same ASG rolled back twice (once per snapshot of the two attempts), and which snapshot wins? | Run "2" |
| **3. First deployment survives rollback** | For an ASG that did not exist before, does rollback still delete it after a retry (it should)? Or does it keep it, because the retry's snapshot saw the half-created ASG? | Run "3" |
| **4. Scaling policies lost** | After the retry and rollback, is the ASG's scaling policy missing? | Run "1+4+5" |
| **5. Template versions pile up** | Does each attempt create its own launch template version (2 new versions for one run with one retry)? | Run "1+4+5" |

Checks 1, 4 and 5 are read from the same run, so there are 3 runs in total.

Files:
- `aws/connector-iam-policy.json`: permissions for the connector's IAM user.
- `aws/deny-put-scaling-policy.json`, `aws/deny-start-instance-refresh.json`: the two "make attempt 1 fail" switches.
- `filestore/*.json`: the three ASG manifests to upload to the Harness File Store.
- `harness/*.yaml`: connector, environment, infrastructure, service, pipeline. Each has a REPLACE block at the top.

## How it works (read this once)

Rolling Deploy is one step that runs two delegate tasks in a row **[observed]**:
1. **Prepare rollback data**: reads the ASG as it is now and saves the snapshot as step output `asgRollingPrepareRollbackDataOutcome` (`AsgStepCommonHelper.java:653`).
2. **Deploy**, in this order (`AsgRollingDeployCommandTaskHandler.java:195-266`): create a new launch template version → `UpdateAutoScalingGroup` to it → (re)attach scaling policies → scheduled actions → `StartInstanceRefresh` and wait.

**Trigger.** An IAM Deny on one call late in that order makes attempt 1 fail *after* the ASG was already changed. Only the call fails; earlier changes stay. The step goes to Manual Intervention. You remove the Deny and click **Retry**. A retry is a new node execution with a new runtime id (`RetryHelper.java:96`) **[observed]**, so step 1 runs again and saves a second snapshot. The first one is not overwritten, because the unique index is on the level runtime id **[observed]** (`ExecutionSweepingOutputInstance` index `unique_levelRuntimeIdUniqueIdx2`, `consumeInternal` inserts).

Why this trigger: it is repeatable (no timing), needs no app, and does not leave an instance refresh running, so attempt 2 doesn't hit the "instance refresh in progress" check **[observed]** (`AsgPrepareRollbackDataCommandTaskHandler.checkIfInstanceRefreshIsOngoingAndHandle`). IAM changes take a few seconds to apply (AWS docs: eventually consistent). Wait 60 s after you attach or remove a Deny.

Two Deny variants:
| Variant | Deny | Where attempt 1 stops | Used for checks |
|---|---|---|---|
| **Deny-refresh** | `autoscaling:StartInstanceRefresh` | after the template version and ASG update, before the refresh | 1, 2, 5 (works with either state of the skip-unchanged flag) |
| **Deny-policy** | `autoscaling:PutScalingPolicy` | after the template version and ASG update, and (skip-unchanged flag off) after all policies were deleted | 4, 3, and also 1 and 5 in the same run |

Then the `Force rollback` shell step fails on purpose and `Rolling Rollback` runs.

## Feature flags

These are Harness account flags. Customers can't see them in the UI. Ask Harness support or whoever administers the account for their state **before** you start, and note them in your results.

| Flag | Needed state | Why (code) | If wrong |
|---|---|---|---|
| `CDS_ASG_ROLLOUT_ROLLBACK_INSTANCE_REFRESH` | **OFF** for checks 1, 2 | With it ON, `AsgSdkManager.updateASG` (line ~507) does **not** set the new template on the ASG (version > 1, instances running). The new version only goes into the refresh's DesiredConfiguration. So after attempt 1 the ASG still points to the old version, snapshot 2 equals snapshot 1, and the stale template does not show **[observed]**. | Checks 1 and 2 look "fixed" when they are only hidden. Checks 3 and 4 are not affected. You can also see it in AWS: after attempt 1, the template has a new version but the ASG still names the old one. |
| `CDS_ASG_MULTI_DEPLOY_ROLLBACK_SUPPORT` | **OFF** for checks 1, 3, 4; **ON** for check 2 | ON switches rollback to "list every snapshot in this stage run" (`AsgRollingRollbackStep.java:180`) **[observed]** | With ON, checks 1 and 4 run the check-2 path instead. For check 3 the first entry (an empty snapshot) deletes the ASG and the second then works on an ASG being deleted (**[unknown]** result). |
| `CDS_ASG_SKIP_UNCHANGED_PROPERTIES` | **OFF** for check 4 | ON: unchanged policies are not deleted and `PutScalingPolicy` is not called (`AsgScalingPolicyManifestHandler.upsert`) **[observed]**. Then Deny-policy doesn't fail attempt 1 at all, so there is no retry. | Check 4 can't be shown (expected: it doesn't exist with the flag ON). Use Deny-refresh for checks 1 and 5. How to tell from the log: with ON, the deploy log prints `--- Scaling Policies Comparison ---`. |
| `CDS_ASG_MIXED_INSTANCES_POLICY`, `CDS_ASG_WARM_POOL`, `CDS_ASG_SUPPORT_STANDBY_SCALEIN_INSTANCES`, `CDS_ASG_SKIP_INSTANCE_HEALTH_CHECK_BEFORE_INSTANCE_REFRESH` | any | The manifests here use no mixed instances policy, warm pool or standby. | none expected **[inferred]** |

## Setup

Set these once in your shell: `export AWS_REGION=us-east-1` (or your region). Every `aws` command below uses it.

### AWS (about 10 minutes)
- **A1. Subnets.** Use the default VPC: `aws ec2 describe-subnets --filters Name=default-for-az,Values=true --query 'Subnets[0:2].SubnetId' --output text`. Put both ids into `filestore/asg-configuration.json` (`REPLACE_SUBNET_ID_1,REPLACE_SUBNET_ID_2`). No security group is set, so instances get the VPC default one. No load balancer.
- **A2. IAM user for the connector.**
  ```
  aws iam create-user --user-name harness-risk-connector
  aws iam put-user-policy --user-name harness-risk-connector --policy-name harness-risk-allow --policy-document file://aws/connector-iam-policy.json
  aws iam create-access-key --user-name harness-risk-connector   # keep AccessKeyId and SecretAccessKey
  ```
- **A3. AMI in your own account.** The Harness AMI artifact search always adds `is-public=false` (`AMIRegistryServiceImpl.getFilters`) **[observed]**, so copy a public Amazon Linux AMI:
  ```
  SRC=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query Parameter.Value --output text)
  AMI=$(aws ec2 copy-image --source-image-id $SRC --source-region $AWS_REGION --name harness-risk-ami --query ImageId --output text)
  aws ec2 wait image-available --image-ids $AMI
  ```
  No launch template to create: Harness creates one named after the ASG on the first deploy (`AsgLaunchTemplateManifestHandler.upsert`) **[observed]**.

### Harness (about 15 minutes)
- **H0. Delegate.** Any running delegate that can reach AWS. Give it a tag and use that tag as `<DELEGATE_TAG>`. Whether a Harness-hosted delegate also works for ASG steps: **[unknown]**.
- **H1. Secret.** Project Settings → Secrets → New Text Secret, identifier `harness_risk_aws_secret_key`, value = the SecretAccessKey.
- **H2. File Store.** Project Settings → File Store → folder `harness-risk` → upload the three `filestore/*.json` files with the same names.
- **H3.** Create from YAML, in this order: `harness/connector-aws.yaml` (then Test connection), `environment.yaml`, `infrastructure.yaml`, `service.yaml`, `pipeline.yaml`. Fill each REPLACE block first.

## Commands to read the result

`N` is the ASG name (`harness-risk-asg` or `harness-risk-asg-new`).
```
# R1 template version the ASG points to, and its instances
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names N \
  --query 'AutoScalingGroups[0].{lt:LaunchTemplate,instances:Instances[].{id:InstanceId,v:LaunchTemplate.Version,state:LifecycleState}}'
# R2 all versions of the template
aws ec2 describe-launch-template-versions --launch-template-name N --query 'LaunchTemplateVersions[].VersionNumber'
# R3 scaling policies
aws autoscaling describe-policies --auto-scaling-group-name N --query 'ScalingPolicies[].PolicyName'
# R4 instance refreshes (check 2)
aws autoscaling describe-instance-refreshes --auto-scaling-group-name N --query 'InstanceRefreshes[].{s:Status,start:StartTime}'
# Deny on/off
aws iam put-user-policy --user-name harness-risk-connector --policy-name harness-risk-deny --policy-document file://aws/deny-put-scaling-policy.json   # or deny-start-instance-refresh.json
aws iam delete-user-policy --user-name harness-risk-connector --policy-name harness-risk-deny
```
In Harness, open the `Rolling Deploy` step: each attempt shows a "Prepare Rollback Data" log. The `Rolling Rollback` log names the ASG it restores.

## Runs

The version numbers assume a fresh template (baseline creates v1). If yours differ, keep the differences: "before" = version before the test run.

### Run 0: baseline (once, ~4 min)
`asgName=harness-risk-asg`, `failAfterDeploy=false`, no Deny. Expect: success. R1 v1, 1 instance. R2 `[1]`. R3 `harness-risk-cpu`.

### Run C: control, no retry (~8 min)
`failAfterDeploy=true`, no Deny. Deploy creates v2, rollback restores the only snapshot. Expect R1 = v1 again, R2 `[1,2]`, R3 has the policy. If this fails, the setup is broken; don't go on. Results below shift by one version after this run.

### Run "1+4+5": checks 1, 4 and 5 together (flags: rollout-refresh OFF, multi-deploy OFF; skip-unchanged OFF for check 4) (~12 min)
1. Attach Deny-policy (or Deny-refresh if skip-unchanged is ON). Wait 60 s.
2. Run with `asgName=harness-risk-asg`, `failAfterDeploy=true`.
3. Attempt 1 fails and waits in Manual Intervention. Read R1, R2, R3 now: R2 has one new version (call it `X`). R1 points to `X` (if it still points to the old version, rollout-refresh is ON). With Deny-policy, R3 is empty.
4. Remove the Deny, wait 60 s, click **Retry**. Attempt 2 makes version `X+1`, attaches the policy, refreshes and succeeds. `Force rollback` fails, `Rolling Rollback` runs.
5. Read R1, R2, R3.

| Check | Problem exists if | Does not exist if |
|---|---|---|
| 1. Stale template | R1 points to `X` (the version from the failed attempt) | R1 points to the version from before the run |
| 4. Scaling policies lost (Deny-policy, skip-unchanged OFF) | R3 is empty after the rollback | R3 lists `harness-risk-cpu` |
| 5. Template versions pile up | R2 grew by 2 in one run (one per attempt; rollback creates none, since the rollback chain has no launch-template handler **[observed]**) | R2 grew by 1 |

### Run "2": double rollback (multi-deploy flag ON, rollout-refresh OFF) (~15 min)
Same steps as above with Deny-refresh. What to look at:
- **Problem exists (proof)**: the `Rolling Rollback` log has two units/blocks `Starting rollback process for ASG: [harness-risk-asg]`, so the same ASG gets two rollbacks. The code builds that list from every snapshot in the stage run and doesn't check names (`AsgRollingRollbackStep.java:181-205`) **[observed]**.
- **What really happens**, **[inferred]** from `AsgMultiDeploymentRollingRollbackHelper`: the two snapshots are not applied one after the other. Entry 1 starts an instance refresh to its template. Entry 2 sees that refresh in progress and calls AWS `RollbackInstanceRefresh`. Its snapshot then *replaces* entry 1's in a map keyed by ASG name. When the refresh finishes, the ASG is updated with **the last entry's** snapshot. R4 should show one refresh rolled back.
- The final R1 tells you the order: `X` means the retry's snapshot came last (the failed version wins); the old version means the first snapshot came last. The list query has no sort (`PmsSweepingOutputServiceImpl.findOutputsWithGivenNameAndStageExecution`) **[observed]**. Repeat 3 times to see whether the order changes **[unknown]**.
- **Problem does not exist**: only one rollback block for the ASG.

### Run "3": first deployment survives rollback (multi-deploy OFF) (~12 min)
1. Make sure nothing named `harness-risk-asg-new` exists: R1 must return null. If a template is left from an earlier try, delete it: `aws ec2 delete-launch-template --launch-template-name harness-risk-asg-new`.
2. Attach Deny-policy, wait 60 s. Run with `asgName=harness-risk-asg-new`, `failAfterDeploy=true`.
3. Attempt 1 creates the template and the ASG, waits for the instance, then fails on `PutScalingPolicy`. This happens with either state of skip-unchanged: with ON the policy is NEW, so it is still put **[observed]**. Check that R1 now shows the ASG.
4. Remove the Deny, wait 60 s, **Retry**. Attempt 2's snapshot finds the ASG. Then rollback.

| Problem exists if | Does not exist if |
|---|---|
| R1 still returns the ASG after rollback, and the rollback log says "Rolling back to previous version of asg" | R1 returns null: the ASG was deleted, as a first deployment rollback should do (`executeRollingRollbackWithInstanceRefresh` else-branch) |

Control (optional): repeat with no Deny after a clean-up. Rollback must delete the ASG.

## Clean-up (do it the same day)
```
for N in harness-risk-asg harness-risk-asg-new; do
  aws autoscaling delete-auto-scaling-group --auto-scaling-group-name $N --force-delete
  aws ec2 delete-launch-template --launch-template-name $N
done
SNAP=$(aws ec2 describe-images --image-ids $AMI --query 'Images[0].BlockDeviceMappings[0].Ebs.SnapshotId' --output text)
aws ec2 deregister-image --image-id $AMI && aws ec2 delete-snapshot --snapshot-id $SNAP
aws iam delete-user-policy --user-name harness-risk-connector --policy-name harness-risk-deny 2>/dev/null
aws iam delete-user-policy --user-name harness-risk-connector --policy-name harness-risk-allow
for K in $(aws iam list-access-keys --user-name harness-risk-connector --query 'AccessKeyMetadata[].AccessKeyId' --output text); do aws iam delete-access-key --user-name harness-risk-connector --access-key-id $K; done
aws iam delete-user --user-name harness-risk-connector
```
The ASG delete takes a few minutes. Check with R1 that it is gone. In Harness, delete the pipeline, service, infrastructure, environment, connector, secret and File Store folder. Cost while it runs: 1 to 2 t3.micro plus an 8 GB snapshot, well under 1 USD per day **[inferred]** from public pricing.

## Not verified
- The JSON manifest format (PascalCase keys) is parsed case-insensitively (`AsgContentParser`, `ACCEPT_CASE_INSENSITIVE_PROPERTIES`) **[observed]**. That these exact files give a valid ASG on first run: **[unknown]**, not run.
- That the AccessDenied failure reaches Manual Intervention: AllErrors covers every type **[inferred]**.
- That IAM Deny applies within 60 s: AWS docs say eventually consistent, no fixed time.
