# Service-specific guidance: Amazon S3 Tables


This document outlines service-specific guidance for implementing a data perimeter for Amazon S3 Tables.

Amazon S3 Tables provide S3 storage optimized for analytics workloads, with features designed to continuously improve query performance and reduce storage costs for tables. Data is stored in a purpose-built bucket type called a table bucket, which stores tables as subresources in the Apache Iceberg format so they can be queried with standard SQL using Iceberg-compatible engines such as Amazon Athena, Amazon Redshift, and Apache Spark.

The following table specifies whether additional considerations apply to a specific data perimeter control objective, followed by the list of considerations and recommended controls, if any.

| Perimeter type     | Security objective                                             | Applied on | Policy type         | Additional considerations |
|--------------------|----------------------------------------------------------------|------------|---------------------|---------------------------|
| Identity perimeter | Only trusted identities can access my resources                | Resource   | RCP                 | Y |
| Identity perimeter | Only trusted identities are allowed from my network            | Network    | VPC endpoint policy | N |
| Resource perimeter | My identities can access only trusted resources                | Identity   | SCP                 | N |
| Resource perimeter | Only trusted resources can be accessed from my network         | Network    | VPC endpoint policy | N |
| Network perimeter  | My identities can access resources only from expected networks | Identity   | SCP                 | N |
| Network perimeter  | My resources can be accessed only from expected networks       | Resource   | RCP                 | Y |

*Y - Additional considerations apply. N - No additional considerations apply.

## PutTableBucketPolicy
### No RCP support

**Perimeter type applicability**: identity and network perimeter applied on resource.

**Description**: [PutTableBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTableBucketPolicy.html) allows you to apply a resource-based policy to grant access to a table bucket. The service currently does not support RCPs.

**Additional controls**:

If you want to restrict access to trusted identities, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutTableBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTableBucketPolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablebucketpolicy.html#cfn-s3tables-tablebucketpolicy-resourcepolicy) property for the [AWS::S3Tables::TableBucketPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablebucketpolicy.html) resource that grants permissions to untrusted identities.
* Detective control example: Consider using CloudTrail management events to monitor the [PutTableBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTableBucketPolicy.html) API calls in your environment (specifically, the [resourcePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTableBucketPolicy.html#AmazonS3-s3Buckets_PutTableBucketPolicy-request-resourcePolicy) request parameter). If necessary, remediate with the responsive controls of your choice.

If you want to restrict access to expected networks, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutTableBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTableBucketPolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablebucketpolicy.html#cfn-s3tables-tablebucketpolicy-resourcepolicy) property for the [AWS::S3Tables::TableBucketPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablebucketpolicy.html) resource that grants permissions to unexpected networks.
* Detective control example: Consider using CloudTrail management events to monitor the [PutTableBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTableBucketPolicy.html) API calls in your environment (specifically, the [resourcePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTableBucketPolicy.html#AmazonS3-s3Buckets_PutTableBucketPolicy-request-resourcePolicy) request parameter). If necessary, remediate with the responsive controls of your choice.

## PutTablePolicy
### No RCP support

**Perimeter type applicability**: identity and network perimeter applied on resource.

**Description**: [PutTablePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTablePolicy.html) allows you to apply a resource-based policy to grant access to a table. The service currently does not support RCPs.

**Additional controls**:

If you want to restrict access to trusted identities, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutTablePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTablePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablepolicy.html#cfn-s3tables-tablepolicy-resourcepolicy) property for the [AWS::S3Tables::TablePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablepolicy.html) resource that grants permissions to untrusted identities.
* Detective control example: Consider using CloudTrail management events to monitor the [PutTablePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTablePolicy.html) API calls in your environment (specifically, the [resourcePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTablePolicy.html#AmazonS3-s3Buckets_PutTablePolicy-request-resourcePolicy) request parameter). If necessary, remediate with the responsive controls of your choice.

If you want to restrict access to expected networks, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutTablePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTablePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablepolicy.html#cfn-s3tables-tablepolicy-resourcepolicy) property for the [AWS::S3Tables::TablePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3tables-tablepolicy.html) resource that grants permissions to unexpected networks.
* Detective control example: Consider using CloudTrail management events to monitor the [PutTablePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTablePolicy.html) API calls in your environment (specifically, the [resourcePolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_s3Buckets_PutTablePolicy.html#AmazonS3-s3Buckets_PutTablePolicy-request-resourcePolicy) request parameter). If necessary, remediate with the responsive controls of your choice.

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* CompleteTableMigration
* CreateNamespace
* CreateTable
* CreateTableBucket
* DeleteNamespace
* DeleteTable
* DeleteTableBucket
* DeleteTableBucketEncryption
* DeleteTableBucketMetricsConfiguration
* DeleteTableBucketPolicy
* DeleteTableBucketReplication
* DeleteTablePolicy
* DeleteTableReplication
* DisassociateTableReplication
* GetNamespace
* GetTable
* GetTableBucket
* GetTableBucketEncryption
* GetTableBucketLogging
* GetTableBucketMaintenanceConfiguration
* GetTableBucketMetricsConfiguration
* GetTableBucketPolicy
* GetTableBucketReplication
* GetTableBucketStorageClass
* GetTableEncryption
* GetTableMaintenanceConfiguration
* GetTableMaintenanceJobStatus
* GetTableMetadataLocation
* GetTableMigration
* GetTablePolicy
* GetTableReplication
* GetTableReplicationStatus
* GetTableStorageClass
* ListNamespaces
* ListTableBuckets
* ListTableMigrations
* ListTables
* ListTagsForResource
* PutTableBucketEncryption
* PutTableBucketLogging
* PutTableBucketMaintenanceConfiguration
* PutTableBucketMetricsConfiguration
* PutTableBucketPolicy
* PutTableBucketReplication
* PutTableBucketStorageClass
* PutTableMaintenanceConfiguration
* PutTablePolicy
* PutTableReplication
* RenameTable
* StartTableMigration
* SyncTableMigration
* TagResource
* UntagResource
* UpdateTableMetadataLocation
* UpdateTableMigration
