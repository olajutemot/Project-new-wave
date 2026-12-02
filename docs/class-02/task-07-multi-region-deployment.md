# Class 02 — Task 07: Multi-Region Deployment with AWS CodePipeline and CloudFormation

## 1. Overview

### Objective

The objective of this exercise was to extend an existing AWS CodePipeline configuration to support infrastructure deployment across multiple AWS regions.

The original pipeline was configured to deploy infrastructure in `us-east-1`. The task involved extending the configuration to deploy the same application infrastructure in `eu-west-1`.

The exercise provided practical experience with:

- Multi-region CI/CD architecture.
- Regional Amazon S3 artifact stores.
- AWS CodePipeline configuration.
- Cross-region artifact replication.
- AWS IAM permissions and service roles.
- AWS CloudFormation deployment actions.
- Infrastructure deployment and recovery.
- Troubleshooting AWS service integration failures.

### Regions

| Region | Purpose |
|---|---|
| `us-east-1` | Primary pipeline region and original deployment |
| `eu-west-1` | Secondary deployment region |

### Existing resources

| Resource | Name |
|---|---|
| CodePipeline | `project-new-wave` |
| GitHub repository | `olajutemot/Project-new-wave` |
| Branch | `main` |
| Primary artifact bucket | `codepipeline-us-east-1-...` |
| EU artifact bucket | `myapp-artifacts-eu-west-1-...` |
| Primary CloudFormation stack | `myapp-infra-development` |
| EU CloudFormation stack | `myapp-infra-eu-west-1` |

> Account-specific identifiers and complete resource ARNs are intentionally omitted from this documentation.

---

## 2. Understanding the Multi-Region Architecture

A multi-region deployment allows an application or its supporting infrastructure to be deployed in more than one AWS geographical region.

In this exercise, CodePipeline remained in `us-east-1`, while CloudFormation was configured to deploy infrastructure in both `us-east-1` and `eu-west-1`.

### Architecture workflow

1. A developer pushes application changes to GitHub.
2. AWS CodePipeline retrieves the source code.
3. CodeBuild builds and validates the application.
4. Pipeline artifacts are stored in the primary S3 artifact bucket.
5. CodePipeline replicates the required artifacts to the EU artifact bucket.
6. The `DeployInfra` stage executes two CloudFormation deployment actions:
   - Deployment to `us-east-1`.
   - Deployment to `eu-west-1`.
7. The US change set is reviewed through a manual approval action.
8. The US change set is executed.
9. Subsequent pipeline stages continue with the application deployment workflow.

### Simplified architecture diagram

```text
                  GitHub
                    |
                    v
              AWS CodePipeline
                 us-east-1
                    |
                    v
                CodeBuild
                    |
                    v
           Primary S3 Artifact Store
                us-east-1
                    |
          Cross-Region Replication
                    |
                    v
            EU S3 Artifact Store
                eu-west-1
                    |
          +---------+----------+
          |                    |
          v                    v
   CloudFormation         CloudFormation
      us-east-1              eu-west-1
          |                    |
          v                    v
   US Infrastructure     EU Infrastructure
```

**Important:** CodePipeline's cross-region artifact configuration allows deployment actions in other regions to access the required artifacts. It does not automatically replicate every application resource or make the deployed application highly available.

---

## 3. Step 1 — Create the EU Artifact Bucket

The first requirement was to create a separate S3 bucket in `eu-west-1`.

The bucket was named:

```text
myapp-artifacts-eu-west-1-<ACCOUNT_ID>
```

The bucket was created in the EU region and versioning was enabled.

### Verify bucket existence

```bash
aws s3api head-bucket \
  --bucket myapp-artifacts-eu-west-1-<ACCOUNT_ID> \
  --region eu-west-1
```

### Enable versioning

```bash
aws s3api put-bucket-versioning \
  --bucket myapp-artifacts-eu-west-1-<ACCOUNT_ID> \
  --versioning-configuration Status=Enabled \
  --region eu-west-1
```

### Verify versioning

```bash
aws s3api get-bucket-versioning \
  --bucket myapp-artifacts-eu-west-1-<ACCOUNT_ID> \
  --region eu-west-1
```

Expected result:

```json
{
  "Status": "Enabled"
}
```

### Why is versioning important?

Amazon S3 versioning maintains multiple versions of an object.

In an artifact storage environment, this can help preserve previous artifact versions and support recovery from accidental overwrites or deletions.

---

## 4. Step 2 — Export the Existing Pipeline Configuration

Before modifying the pipeline, its existing configuration was exported.

```bash
aws codepipeline get-pipeline \
  --name project-new-wave \
  --region us-east-1 \
  --query pipeline > pipeline.json
```

This created a local JSON file containing the pipeline configuration.

### Why export the pipeline?

Exporting the configuration provides:

- A record of the existing pipeline.
- A configuration file that can be modified programmatically.
- An opportunity to inspect stages, actions, and execution order.
- A way to preserve the original configuration before making changes.

A backup was also created:

```bash
aws codepipeline get-pipeline \
  --name project-new-wave \
  --region us-east-1 \
  --query pipeline > pipeline_backup.json
```

---

## 5. Step 3 — Modify the Pipeline for Multiple Regions

The original pipeline configuration used a single artifact store:

```json
{
  "artifactStore": {
    "type": "S3",
    "location": "PRIMARY_ARTIFACT_BUCKET"
  }
}
```

For a multi-region pipeline, the configuration needed to use `artifactStores`, with a separate artifact store for each region.

Conceptually:

```json
{
  "artifactStores": {
    "us-east-1": {
      "type": "S3",
      "location": "PRIMARY_ARTIFACT_BUCKET"
    },
    "eu-west-1": {
      "type": "S3",
      "location": "EU_ARTIFACT_BUCKET"
    }
  }
}
```

### Add the EU CloudFormation action

The existing `DeployInfra` stage contained:

1. `DeployS3Website`
2. `ReviewChangeSet`
3. `ExecuteChangeSet`

The additional action was named:

```text
DeployInfra-EU-West-1
```

Its configuration included:

| Configuration | Value |
|---|---|
| Action category | Deploy |
| Provider | CloudFormation |
| Region | `eu-west-1` |
| Action mode | `CREATE_UPDATE` |
| Stack name | `myapp-infra-eu-west-1` |
| Template path | `SourceArtifact::infrastructure.yml` |
| Capabilities | `CAPABILITY_IAM` |
| CloudFormation role | `CloudFormationS3WebsiteRole` |
| Environment parameter | `eu-west-1` |
| RunOrder | 1 |

### Important: RunOrder configuration

One important discovery during this exercise was that the original pipeline had an existing manual approval and change-set execution sequence.

The actions needed to retain their original execution order.

| Action | RunOrder |
|---|---:|
| DeployS3Website | 1 |
| DeployInfra-EU-West-1 | 1 |
| ReviewChangeSet | 2 |
| ExecuteChangeSet | 3 |

Actions with the same RunOrder execute in parallel. Actions with a higher RunOrder wait for the previous order to complete.

The generic assignment script initially needed adaptation because blindly setting every action to RunOrder 1 would have disrupted the existing approval and execution sequence.

### Why use ParameterOverrides?

The CloudFormation template used an `Environment` parameter to construct resource names.

The EU action passed:

```json
{
  "Environment": "eu-west-1"
}
```

This ensured that resources created in the EU region used EU-specific names instead of reusing the existing development resource names.

For example:

```text
myapp-website-eu-west-1-<ACCOUNT_ID>
myapp-assets-eu-west-1-<ACCOUNT_ID>
myapp-logs-eu-west-1-<ACCOUNT_ID>
```

This helps prevent resource naming conflicts.

### Validate the modified JSON

```bash
python3 -m json.tool pipeline_updated.json > /dev/null \
  && echo "JSON validation passed"
```

Expected result:

```text
JSON validation passed
```

### Update the pipeline

```bash
aws codepipeline update-pipeline \
  --pipeline file://pipeline_updated.json \
  --region us-east-1
```

---

## 6. Troubleshooting Experience 1 — Cross-Region Artifact Replication Failure

### Error encountered

The first pipeline execution failed during artifact replication.

The error indicated that CodePipeline could not replicate `SourceArtifact` from the primary artifact bucket in `us-east-1` to the destination artifact bucket in `eu-west-1`.

The error specifically advised checking whether the buckets existed and whether the CodePipeline IAM role had permission to access them.

### Understanding the error

CodePipeline needed to copy an artifact from one regional S3 bucket to another.

Although the destination bucket existed, the CodePipeline service role did not have the necessary permissions to access it.

The problem was therefore an IAM authorization issue.

### Diagnostic process

#### A. Verify that the EU bucket existed

```bash
aws s3api head-bucket \
  --bucket myapp-artifacts-eu-west-1-<ACCOUNT_ID> \
  --region eu-west-1
```

The command succeeded, confirming that the bucket existed.

#### B. Verify bucket versioning

```bash
aws s3api get-bucket-versioning \
  --bucket myapp-artifacts-eu-west-1-<ACCOUNT_ID> \
  --region eu-west-1
```

Versioning was enabled.

#### C. Inspect the CodePipeline service role

The role was:

```text
AWSCodePipelineServiceRole-us-east-1-project-new-wave
```

Attached policies were inspected using:

```bash
aws iam list-attached-role-policies \
  --role-name AWSCodePipelineServiceRole-us-east-1-project-new-wave \
  --output table
```

The custom managed policy was then inspected.

```bash
aws iam get-policy \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/service-role/AWSCodePipelineServiceRole-us-east-1-project-new-wave
```

After obtaining the default policy version ID:

```bash
aws iam get-policy-version \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/service-role/AWSCodePipelineServiceRole-us-east-1-project-new-wave \
  --version-id <VERSION_ID>
```

The original policy referenced only the primary US artifact bucket.

It did not include the EU artifact bucket.

### Root cause

The CodePipeline service role had permissions for the original S3 artifact bucket but lacked permissions for the new EU artifact bucket.

### Solution

The IAM managed policy was updated to include both artifact buckets.

The policy included the required bucket-level permissions:

```json
[
  "s3:GetBucketVersioning",
  "s3:GetBucketAcl",
  "s3:GetBucketLocation",
  "s3:ListBucket"
]
```

And object-level permissions:

```json
[
  "s3:PutObject",
  "s3:PutObjectAcl",
  "s3:GetObject",
  "s3:GetObjectVersion"
]
```

The policy's resource list was extended to include the primary and EU artifact bucket ARNs.

The new policy version was created and set as the default:

```bash
aws iam create-policy-version \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/service-role/AWSCodePipelineServiceRole-us-east-1-project-new-wave \
  --policy-document file://eu-artifact-policy.json \
  --set-as-default
```

### Result

The artifact replication problem was resolved, allowing the pipeline to proceed to the CloudFormation deployment stage.

### Key lesson

When debugging cross-region artifact replication, verify both the S3 bucket configuration and the IAM permissions of the CodePipeline service role.

A bucket can exist and be correctly configured but still be inaccessible to the AWS service that needs it.

---

## 7. Troubleshooting Experience 2 — CloudFormation ROLLBACK_FAILED

### Error encountered

After resolving artifact replication, the pipeline progressed to the CloudFormation deployment stage.

However, the EU stack creation failed.

The error was:

```text
Failed to create stack.

Current status: ROLLBACK_FAILED.

The following resource(s) failed to delete:
[LogsBucket, WebsiteBucket]
```

### Understanding the error

CloudFormation attempted to create infrastructure from `infrastructure.yml`.

During deployment, a resource creation operation failed.

CloudFormation then attempted to reverse the incomplete deployment by deleting resources it had already created.

However, it could not delete the website and logs buckets.

The stack therefore entered `ROLLBACK_FAILED`.

### Diagnostic process

#### A. Inspect CloudFormation stack events

```bash
aws cloudformation describe-stack-events \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1 \
  --query "StackEvents[?ResourceStatus=='DELETE_FAILED' || ResourceStatus=='CREATE_FAILED'].[Timestamp,LogicalResourceId,ResourceType,ResourceStatus,ResourceStatusReason]" \
  --output table
```

This revealed the exact authorization failure:

```text
not authorized to perform: s3:DeleteBucket
```

The error identified the principal as:

```text
CloudFormationS3WebsiteRole
```

#### B. Inspect CloudFormation resources

```bash
aws cloudformation describe-stack-resources \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1 \
  --query "StackResources[?LogicalResourceId=='LogsBucket' || LogicalResourceId=='WebsiteBucket'].[LogicalResourceId,PhysicalResourceId,ResourceStatus]" \
  --output table
```

The physical bucket names were:

```text
myapp-logs-eu-west-1-<ACCOUNT_ID>
myapp-website-eu-west-1-<ACCOUNT_ID>
```

#### C. Check whether the buckets contained objects

```bash
aws s3 ls s3://myapp-website-eu-west-1-<ACCOUNT_ID> \
  --recursive --region eu-west-1
```

```bash
aws s3 ls s3://myapp-logs-eu-west-1-<ACCOUNT_ID> \
  --recursive --region eu-west-1
```

Both commands returned no objects.

This ruled out non-empty buckets as the cause of the deletion failure.

### Root cause

The CloudFormation execution role had an inline IAM policy that permitted bucket deletion only for the existing development buckets.

The policy already included:

```json
"s3:DeleteBucket"
```

However, its `Resource` list did not include the new EU buckets.

This demonstrated an important IAM principle:

**An IAM policy must authorize both the requested action and the specific resource on which the action is performed.**

### Inspecting the inline policy

```bash
aws iam get-role-policy \
  --role-name CloudFormationS3WebsiteRole \
  --policy-name CloudFormationS3WebsiteRolePolicy \
  --output json
```

The original resource list included:

```text
myapp-website-development-<ACCOUNT_ID>
myapp-assets-development-<ACCOUNT_ID>
myapp-logs-development-<ACCOUNT_ID>
```

It did not include the corresponding EU buckets.

### Solution

The existing inline policy was updated to include the EU bucket ARNs while preserving the original development bucket permissions.

The additional resource ARNs were:

```text
arn:aws:s3:::myapp-website-eu-west-1-<ACCOUNT_ID>
arn:aws:s3:::myapp-assets-eu-west-1-<ACCOUNT_ID>
arn:aws:s3:::myapp-logs-eu-west-1-<ACCOUNT_ID>
```

The updated policy was applied using:

```bash
aws iam put-role-policy \
  --role-name CloudFormationS3WebsiteRole \
  --policy-name CloudFormationS3WebsiteRolePolicy \
  --policy-document file://cloudformation-role-policy.json
```

### Verify the updated policy

```bash
aws iam get-role-policy \
  --role-name CloudFormationS3WebsiteRole \
  --policy-name CloudFormationS3WebsiteRolePolicy \
  --query "PolicyDocument.Statement[1].Resource" \
  --output table
```

The output confirmed that the original development bucket ARNs and the three EU bucket ARNs were now included.

### Result

The CloudFormation execution role now had permission to delete the relevant EU buckets during rollback and manage the corresponding infrastructure resources.

---

## 8. Troubleshooting Experience 3 — ContinueUpdateRollback Validation Error

### Error encountered

After updating the CloudFormation role, the following command was attempted:

```bash
aws cloudformation continue-update-rollback \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1
```

AWS returned:

```text
RollbackUpdatedStack cannot be called from current stack status
```

### Understanding the error

The command was intended to resume a failed rollback.

However, `ContinueUpdateRollback` is designed for a stack that failed during an update and entered an update rollback failure state.

Our stack had failed during its initial creation and was in:

```text
ROLLBACK_FAILED
```

The operation was therefore not appropriate for this stack lifecycle situation.

### Solution

First, the stack status was verified:

```bash
aws cloudformation describe-stacks \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1 \
  --query "Stacks[0].[StackStatus,StackStatusReason]" \
  --output table
```

After confirming that:

- The failed stack was in `ROLLBACK_FAILED`.
- The affected website and logs buckets were empty.
- The missing IAM permissions had been corrected.

The failed stack was deleted.

```bash
aws cloudformation delete-stack \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1
```

The deletion process was monitored using:

```bash
aws cloudformation wait stack-delete-complete \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1
```

Finally, the stack was checked again:

```bash
aws cloudformation describe-stacks \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1
```

AWS returned:

```text
Stack with id myapp-infra-eu-west-1 does not exist
```

This confirmed that the failed stack had been successfully deleted.

### Result

The failed stack was removed, allowing a fresh pipeline execution to create the EU infrastructure.

---

## 9. Final Deployment and Verification

After correcting the IAM permissions and removing the failed stack, a new pipeline execution was started.

```bash
aws codepipeline start-pipeline-execution \
  --name project-new-wave \
  --region us-east-1
```

The pipeline execution was inspected using:

```bash
aws codepipeline get-pipeline-state \
  --name project-new-wave \
  --region us-east-1
```

The deployment was successful.

### Verify the EU CloudFormation stack

```bash
aws cloudformation describe-stacks \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1 \
  --query "Stacks[0].[StackName,StackStatus]" \
  --output table
```

The expected successful stack status is:

```text
CREATE_COMPLETE
```

### Inspect deployed resources

```bash
aws cloudformation describe-stack-resources \
  --stack-name myapp-infra-eu-west-1 \
  --region eu-west-1 \
  --output table
```

### Verify pipeline execution

```bash
aws codepipeline get-pipeline-state \
  --name project-new-wave \
  --region us-east-1
```

Check the status of the `DeployInfra` stage and its individual actions.

> Record the actual execution ID, final stack status, and screenshots from your successful run here.

---

## 10. Important Lessons Learned

### Lesson 1: Different AWS services use different IAM roles

CodePipeline and CloudFormation performed different operations using different IAM roles.

Updating the CodePipeline role did not automatically give the CloudFormation execution role the same permissions.

Always identify the principal named in an `AccessDenied` error.

### Lesson 2: IAM permissions are resource-specific

An IAM policy can contain an action such as:

```text
s3:DeleteBucket
```

and still deny the request if the target bucket ARN is not included in the policy's resource list.

Always inspect both `Action` and `Resource`.

### Lesson 3: CloudFormation rollback is an important part of infrastructure management

CloudFormation attempts to undo incomplete deployments.

If rollback operations fail because of missing permissions or other resource constraints, the stack may become stuck in a failed state.

The correct recovery operation depends on the stack's current status.

### Lesson 4: Read the full error message

The most useful part of our CloudFormation error was:

```text
not authorized to perform: s3:DeleteBucket
```

That information helped identify the exact missing authorization rather than wasting time changing unrelated parts of the infrastructure template.

### Lesson 5: Verify before cleaning up

Before deleting resources, inspect their physical resource IDs, contents, dependencies, and current status.

The EU artifact bucket was separate from the failed CloudFormation buckets and was intentionally preserved.

### Lesson 6: Preserve existing pipeline execution order

Adding new deployment actions to an existing pipeline requires understanding the existing RunOrder configuration.

Changing all actions to the same RunOrder would have disrupted the original manual approval and change-set execution sequence.

---

## 11. Troubleshooting Command Reference

| Purpose | AWS CLI command |
|---|---|
| Export pipeline configuration | `aws codepipeline get-pipeline` |
| Update pipeline | `aws codepipeline update-pipeline` |
| Start pipeline | `aws codepipeline start-pipeline-execution` |
| Inspect pipeline stages | `aws codepipeline get-pipeline-state` |
| Inspect stack events | `aws cloudformation describe-stack-events` |
| Inspect stack resources | `aws cloudformation describe-stack-resources` |
| Inspect stack status | `aws cloudformation describe-stacks` |
| Inspect attached role policies | `aws iam list-attached-role-policies` |
| Inspect inline role policies | `aws iam list-role-policies` |
| Read an inline policy | `aws iam get-role-policy` |
| Update an inline policy | `aws iam put-role-policy` |
| Create managed policy version | `aws iam create-policy-version` |
| Inspect S3 bucket contents | `aws s3 ls` |
| Delete a failed stack | `aws cloudformation delete-stack` |
| Wait for stack deletion | `aws cloudformation wait stack-delete-complete` |

---

## 12. Skills Demonstrated

Through this task, I gained practical experience in:

- Configuring multi-region AWS CodePipeline deployments.
- Managing regional S3 artifact stores.
- Understanding cross-region artifact replication.
- Inspecting and modifying IAM managed policies.
- Inspecting and modifying IAM inline policies.
- Understanding IAM resource-level authorization.
- Configuring CloudFormation deployment actions.
- Managing CloudFormation stack lifecycle operations.
- Troubleshooting failed infrastructure deployments.
- Using AWS CLI to inspect AWS resources and diagnose failures.
- Recovering from a failed CloudFormation stack creation.

## 13. Conclusion

This exercise demonstrated that implementing a successful CI/CD pipeline involves more than configuring build and deployment stages.

The pipeline must also have the correct permissions to access regional artifacts, provision infrastructure, and clean up resources when deployments fail.

The most important experience gained from this exercise was learning how to investigate AWS failures systematically:

1. Identify the failed service or resource.
2. Inspect the relevant logs and events.
3. Identify the IAM principal involved.
4. Inspect the permissions and resource scope.
5. Apply the appropriate correction.
6. Verify the correction.
7. Recover the failed deployment.
8. Run the pipeline again and confirm success.

This exercise strengthened my practical understanding of AWS IAM, CodePipeline, CloudFormation, S3, and infrastructure troubleshooting.

---

**Project:** Project New Wave  
**Exercise:** Class 02 — Task 07  
**Focus:** Multi-region deployment and AWS troubleshooting  
**Primary Region:** `us-east-1`  
**Secondary Region:** `eu-west-1`  
**Status:** Successfully deployed after troubleshooting and IAM permission corrections.