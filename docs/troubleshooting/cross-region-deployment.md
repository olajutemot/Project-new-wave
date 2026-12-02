# Troubleshooting cross-Region deployments

These incidents occurred during [Class 02, Task 07](../class-02/task-07-multi-region-deployment.md). The error excerpts are representative.

## CodePipeline cannot copy artifacts to the EU bucket

```text
AccessDenied: Access Denied
```

CodePipeline uses its service role to read the source artifact and copy it to the S3 artifact store in the action's Region. The role could use the original bucket, but its managed policy lacked the required access to the new EU bucket.

1. Inspect the failed action's error details and confirm the Region and artifact-store mapping.
2. Inspect the managed policy attached to the CodePipeline service role. The exercise extended it to include the EU artifact bucket and its objects. Bucket-level operations apply to the bucket resource, while object reads and writes apply to the object resource scope.
3. Check the regional action in the next run. A successful artifact copy lets the action proceed to CloudFormation, where stack events can reveal any separate provisioning failure.

```bash
aws codepipeline get-pipeline \
  --name project-new-wave --region us-east-1 \
  --query 'pipeline.artifactStores'

aws codepipeline list-action-executions \
  --pipeline-name project-new-wave --region us-east-1 \
  --filter 'pipelineExecutionId=<PIPELINE_EXECUTION_ID>' \
  --query 'actionExecutionDetails[?actionName==`DeployInfra-EU-West-1`].{Status:status,Error:output.executionResult.errorDetails}'
```

The action filter ties the error to one run. Keep raw error details local because they can contain resource identifiers.

## CloudFormation cannot roll back the new EU stack

```text
ROLLBACK_FAILED
AccessDenied: not authorized to perform s3:DeleteBucket
```

CloudFormation uses its execution role when creating and cleaning up resources. Stack events identify the failed resource and the reason. The execution role already allowed `s3:DeleteBucket`, but the policy's `Resource` list covered only the original development buckets. The fix extended the `CloudFormationS3WebsiteRolePolicy` inline policy to the EU website, assets, and logs buckets and kept the original development scope.

```bash
aws cloudformation describe-stack-events \
  --stack-name myapp-infra-eu-west-1 --region eu-west-1 \
  --query 'StackEvents[?contains(ResourceStatus, `FAILED`)].{Resource:LogicalResourceId,Status:ResourceStatus,Reason:ResourceStatusReason}'

aws iam get-role-policy \
  --role-name '<CLOUDFORMATION_EXECUTION_ROLE_NAME>' \
  --policy-name CloudFormationS3WebsiteRolePolicy
```

Review the initial create failure separately from any later cleanup failure. The policy change resolved the reported delete permission issue.

## ContinueUpdateRollback returns a validation error

```text
ValidationError: stack in ROLLBACK_FAILED cannot continue update rollback
```

`ContinueUpdateRollback` applies to `UPDATE_ROLLBACK_FAILED`, which follows a failed update. This stack failed during its initial create and entered `ROLLBACK_FAILED`. After fixing IAM, the exercise checked that the failed website and logs buckets were empty, deleted the failed stack, waited for deletion, confirmed the stack was absent, and reran the pipeline. [AWS CLI rollback reference](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/continue-update-rollback.html)

Before deleting a failed stack, review its remaining resources and confirm the correct Region, stack, and bucket contents. The following read-only commands check the stack and the two buckets involved in the exercise. For buckets with versioning, review versions and delete markers as well as current objects.

```bash
aws cloudformation describe-stacks \
  --stack-name myapp-infra-eu-west-1 --region eu-west-1 \
  --query 'Stacks[0].StackStatus'

for bucket in 'myapp-website-eu-west-1-<ACCOUNT_ID>' 'myapp-logs-eu-west-1-<ACCOUNT_ID>'; do
  aws s3api list-objects-v2 --bucket "$bucket" --region eu-west-1
  aws s3api list-object-versions --bucket "$bucket" --region eu-west-1
done
```

The recovery sequence below includes two state-changing operations. `delete-stack` requests deletion, and `start-pipeline-execution` triggers a new deployment. Run the final command only after the waiter succeeds and the follow-up `describe-stacks` confirms the stack no longer exists. An access error leaves the stack state unknown.

```bash
aws cloudformation delete-stack \
  --stack-name myapp-infra-eu-west-1 --region eu-west-1

aws cloudformation wait stack-delete-complete \
  --stack-name myapp-infra-eu-west-1 --region eu-west-1

aws cloudformation describe-stacks \
  --stack-name myapp-infra-eu-west-1 --region eu-west-1

aws codepipeline start-pipeline-execution \
  --name project-new-wave --region us-east-1
```

The pipeline rerun succeeded in the exercise. Use the [task verification commands](../class-02/task-07-multi-region-deployment.md#verification) to correlate the pipeline run, EU action, and stack statuses.
