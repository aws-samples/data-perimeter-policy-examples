# Service-specific guidance: Amazon Neptune


This document outlines service-specific guidance for implementing a data perimeter for Amazon Neptune.

Amazon Neptune is a fast, reliable, fully managed graph database service that makes it easy to build and run applications that work with highly connected datasets. Its purpose-built graph database engine supports the Apache TinkerPop Gremlin and openCypher property-graph query languages and the W3C's SPARQL RDF query language, powering use cases such as recommendation engines, fraud detection, knowledge graphs, drug discovery, and network security.

The following table specifies whether additional considerations apply to a specific data perimeter control objective, followed by the list of considerations and recommended controls, if any.

| Perimeter type     | Security objective                                             | Applied on | Policy type         | Additional considerations |
|--------------------|----------------------------------------------------------------|------------|---------------------|---------------------------|
| Identity perimeter | Only trusted identities can access my resources                | Resource   | RCP                 | Y |
| Identity perimeter | Only trusted identities are allowed from my network            | Network    | VPC endpoint policy | N |
| Resource perimeter | My identities can access only trusted resources                | Identity   | SCP                 | Y |
| Resource perimeter | Only trusted resources can be accessed from my network         | Network    | VPC endpoint policy | N |
| Network perimeter  | My identities can access resources only from expected networks | Identity   | SCP                 | N |
| Network perimeter  | My resources can be accessed only from expected networks       | Resource   | RCP                 | N |

*Y - Additional considerations apply. N - No additional considerations apply.

## CreateEventSubscription
### Configuration of an external resource

**Perimeter type applicability**: resource perimeter applied on identity.

**Description**: [CreateEventSubscription](https://docs.aws.amazon.com/neptune/latest/apiref/API_CreateEventSubscription.html) allows you to specify an Amazon SNS topic that does not belong to your organization as the value for the `SnsTopicArn` request parameter. Because the subsequent call against the Amazon SNS topic is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in an SCP.

**Additional controls**:

If you want to restrict access to trusted resources, consider implementing these additional controls:
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [SnsTopicArn](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-neptune-eventsubscription.html#cfn-neptune-eventsubscription-snstopicarn) property that does not belong to your organization for the [AWS::Neptune::EventSubscription](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-neptune-eventsubscription.html) resource.
* Detective control example: Consider using CloudTrail management events to monitor the [CreateEventSubscription](https://docs.aws.amazon.com/neptune/latest/apiref/API_CreateEventSubscription.html) API calls in your environment (specifically, the [SnsTopicArn](https://docs.aws.amazon.com/neptune/latest/apiref/API_CreateEventSubscription.html#API_CreateEventSubscription_RequestParameters) request parameter). If necessary, remediate with the responsive controls of your choice.

## ModifyDBClusterSnapshotAttribute
### Service sharing mechanism

**Perimeter type applicability**: identity perimeter applied on resource; resource perimeter applied on identity.

**Description**: [ModifyDBClusterSnapshotAttribute](https://docs.aws.amazon.com/neptune/latest/apiref/API_ModifyDBClusterSnapshotAttribute.html) allows you to share a DB cluster snapshot with another account.

**Additional controls**:

If you want to restrict access so that only trusted identities can view information about your resources, consider implementing these additional controls:
* Preventative control example: Consider restricting [ModifyDBClusterSnapshotAttribute](https://docs.aws.amazon.com/neptune/latest/apiref/API_ModifyDBClusterSnapshotAttribute.html) permissions to select principals using an SCP. See [data_perimeter_governance_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json) for an example policy and ["Sid":"PreventExternalResourceShare"](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare) for a list of resources that can be granted cross-account access.
* Detective control example: Consider using CloudTrail management events to monitor the [ModifyDBClusterSnapshotAttribute](https://docs.aws.amazon.com/neptune/latest/apiref/API_ModifyDBClusterSnapshotAttribute.html) API calls in your environment (specifically, the [ValuesToAdd](https://docs.aws.amazon.com/neptune/latest/apiref/API_ModifyDBClusterSnapshotAttribute.html#API_ModifyDBClusterSnapshotAttribute_RequestParameters) request parameter). If necessary, remediate with the responsive controls of your choice.

If you want to restrict access so that your identities cannot view resources that were shared with your accounts by untrusted entities, consider implementing this additional control:
* Detective control example: Consider using [DescribeDBClusterSnapshots](https://docs.aws.amazon.com/neptune/latest/apiref/API_DescribeDBClusterSnapshots.html) with the `SnapshotType` request parameter set to `shared` to monitor the DB cluster snapshots shared with your accounts (specifically, the [DBClusterSnapshots](https://docs.aws.amazon.com/neptune/latest/apiref/API_DBClusterSnapshot.html) response parameter). If necessary, remediate with the responsive controls of your choice.

## ModifyEventSubscription
### Configuration of an external resource

**Perimeter type applicability**: resource perimeter applied on identity.

**Description**: [ModifyEventSubscription](https://docs.aws.amazon.com/neptune/latest/apiref/API_ModifyEventSubscription.html) allows you to specify an Amazon SNS topic that does not belong to your organization as the value for the `SnsTopicArn` request parameter. Because the subsequent call against the Amazon SNS topic is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in an SCP.

**Additional controls**:

If you want to restrict access to trusted resources, consider implementing these additional controls:
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [SnsTopicArn](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-neptune-eventsubscription.html#cfn-neptune-eventsubscription-snstopicarn) property that does not belong to your organization for the [AWS::Neptune::EventSubscription](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-neptune-eventsubscription.html) resource.
* Detective control example: Consider using CloudTrail management events to monitor the [ModifyEventSubscription](https://docs.aws.amazon.com/neptune/latest/apiref/API_ModifyEventSubscription.html) API calls in your environment (specifically, the [SnsTopicArn](https://docs.aws.amazon.com/neptune/latest/apiref/API_ModifyEventSubscription.html#API_ModifyEventSubscription_RequestParameters) request parameter). If necessary, remediate with the responsive controls of your choice.

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* AddRoleToDBCluster
* AddSourceIdentifierToSubscription
* AddTagsToResource
* CopyDBClusterParameterGroup
* CopyDBClusterSnapshot
* CopyDBParameterGroup
* CreateDBCluster
* CreateDBClusterEndpoint
* CreateDBClusterParameterGroup
* CreateDBClusterSnapshot
* CreateDBInstance
* CreateDBParameterGroup
* CreateDBSubnetGroup
* CreateEventSubscription
* CreateGlobalCluster
* DeleteDBCluster
* DeleteDBClusterEndpoint
* DeleteDBClusterParameterGroup
* DeleteDBClusterSnapshot
* DeleteDBInstance
* DeleteDBParameterGroup
* DeleteDBSubnetGroup
* DeleteEventSubscription
* DeleteGlobalCluster
* DescribeDBClusterEndpoints
* DescribeDBClusterParameterGroups
* DescribeDBClusterParameters
* DescribeDBClusterSnapshotAttributes
* DescribeDBClusterSnapshots
* DescribeDBClusters
* DescribeDBEngineVersions
* DescribeDBInstances
* DescribeDBParameterGroups
* DescribeDBParameters
* DescribeDBSubnetGroups
* DescribeEngineDefaultClusterParameters
* DescribeEngineDefaultParameters
* DescribeEventCategories
* DescribeEventSubscriptions
* DescribeEvents
* DescribeGlobalClusters
* DescribeOrderableDBInstanceOptions
* DescribePendingMaintenanceActions
* DescribeServerlessV2PlatformVersions
* DescribeValidDBInstanceModifications
* ListTagsForResource
* ModifyDBCluster
* ModifyDBClusterEndpoint
* ModifyDBClusterParameterGroup
* ModifyDBClusterSnapshotAttribute
* ModifyDBInstance
* ModifyDBParameterGroup
* ModifyDBSubnetGroup
* ModifyEventSubscription
* ModifyGlobalCluster
* RebootDBInstance
* RemoveFromGlobalCluster
* RemoveRoleFromDBCluster
* RemoveSourceIdentifierFromSubscription
* RemoveTagsFromResource
* ResetDBClusterParameterGroup
* ResetDBParameterGroup
* RestoreDBClusterFromSnapshot
* RestoreDBClusterToPointInTime
* StartDBCluster
* StopDBCluster
