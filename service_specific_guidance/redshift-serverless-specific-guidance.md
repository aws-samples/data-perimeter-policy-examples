# Service-specific guidance: Amazon Redshift Serverless


This document outlines service-specific guidance for implementing a data perimeter for Amazon Redshift Serverless.

Amazon Redshift Serverless automatically provisions data warehouse capacity and intelligently scales the underlying resources. Amazon Redshift Serverless adjusts capacity in seconds to deliver consistently high performance and simplified operations for even the most demanding and volatile workloads.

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

## PutResourcePolicy
### No RCP support

**Perimeter type applicability**: identity and network perimeter applied on resource.

**Description**: [PutResourcePolicy](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_PutResourcePolicy.html) allows you to apply a resource-based policy to grant access to a snapshot. The service currently does not support RCPs.

**Additional controls**:

If you want to restrict access to trusted identities, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutResourcePolicy](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_PutResourcePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Detective control example: Consider using CloudTrail management events to monitor the [PutResourcePolicy](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_PutResourcePolicy.html) API calls in your environment (specifically, the [policy](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_PutResourcePolicy.html#redshiftserverless-PutResourcePolicy-request-policy) request parameter). If necessary, remediate with the responsive controls of your choice.

If you want to restrict access to expected networks, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutResourcePolicy](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_PutResourcePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Detective control example: Consider using CloudTrail management events to monitor the [PutResourcePolicy](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_PutResourcePolicy.html) API calls in your environment (specifically, the [policy](https://docs.aws.amazon.com/redshift-serverless/latest/APIReference/API_PutResourcePolicy.html#redshiftserverless-PutResourcePolicy-request-policy) request parameter). If necessary, remediate with the responsive controls of your choice.

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* ConvertRecoveryPointToSnapshot
* CreateCustomDomainAssociation
* CreateEndpointAccess
* CreateNamespace
* CreateScheduledAction
* CreateSnapshot
* CreateSnapshotCopyConfiguration
* CreateUsageLimit
* CreateWorkgroup
* DeleteCustomDomainAssociation
* DeleteEndpointAccess
* DeleteNamespace
* DeleteResourcePolicy
* DeleteScheduledAction
* DeleteSnapshot
* DeleteSnapshotCopyConfiguration
* DeleteUsageLimit
* DeleteWorkgroup
* GetCredentials
* GetCustomDomainAssociation
* GetEndpointAccess
* GetNamespace
* GetRecoveryPoint
* GetReservationOffering
* GetResourcePolicy
* GetScheduledAction
* GetSnapshot
* GetTableRestoreStatus
* GetTrack
* GetUsageLimit
* GetWorkgroup
* ListCustomDomainAssociations
* ListEndpointAccess
* ListManagedWorkgroups
* ListNamespaces
* ListRecoveryPoints
* ListReservationOfferings
* ListReservations
* ListScheduledActions
* ListSnapshotCopyConfigurations
* ListSnapshots
* ListTableRestoreStatus
* ListTagsForResource
* ListTracks
* ListUsageLimits
* ListWorkgroups
* PutResourcePolicy
* RestoreTableFromRecoveryPoint
* RestoreTableFromSnapshot
* TagResource
* UntagResource
* UpdateCustomDomainAssociation
* UpdateEndpointAccess
* UpdateNamespace
* UpdateScheduledAction
* UpdateSnapshot
* UpdateSnapshotCopyConfiguration
* UpdateUsageLimit
* UpdateWorkgroup
