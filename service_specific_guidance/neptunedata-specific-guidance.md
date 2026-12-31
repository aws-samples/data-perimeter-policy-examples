# Service-specific guidance: Amazon NeptuneData


This document outlines service-specific guidance for implementing a data perimeter for Amazon NeptuneData.

Amazon Neptune is a fast, reliable, fully managed graph database service that makes it easy to build and run applications that work with highly connected datasets. The Neptune data API (neptunedata) provides SDK support for more than 40 of Neptune's data operations, including data loading, query execution, data inquiry, and machine learning, and supports the Gremlin and openCypher query languages.

The following table specifies whether additional considerations apply to a specific data perimeter control objective, followed by the list of considerations and recommended controls, if any.

| Perimeter type     | Security objective                                             | Applied on | Policy type         | Additional considerations |
|--------------------|----------------------------------------------------------------|------------|---------------------|---------------------------|
| Identity perimeter | Only trusted identities can access my resources                | Resource   | RCP                 | N |
| Identity perimeter | Only trusted identities are allowed from my network            | Network    | VPC endpoint policy | Y |
| Resource perimeter | My identities can access only trusted resources                | Identity   | SCP                 | N |
| Resource perimeter | Only trusted resources can be accessed from my network         | Network    | VPC endpoint policy | Y |
| Network perimeter  | My identities can access resources only from expected networks | Identity   | SCP                 | Y |
| Network perimeter  | My resources can be accessed only from expected networks       | Resource   | RCP                 | Y |

*Y - Additional considerations apply. N - No additional considerations apply.

## StartMLModelTrainingJob
### Code execution within a VPC

**Perimeter type applicability**: identity and resource perimeter on network, network perimeter.

**Description**: [StartMLModelTrainingJob](https://docs.aws.amazon.com/neptune/latest/data-api/API_StartMLModelTrainingJob.html) allows you to associate a model training job with an Amazon VPC to run your code.

**Additional controls**:

If you want to achieve data perimeter control objectives, consider implementing this additional control:
* Preventative control example: Consider implementing `sagemaker:VpcSubnets` in an SCP to help restrict creation of resources to a customer managed VPC only. Neptune ML passes the [StartMLModelTrainingJob](https://docs.aws.amazon.com/neptune/latest/data-api/API_StartMLModelTrainingJob.html) `subnets` and `securityGroupIds` request parameters to SageMaker AI as the VPC configuration of the job when it calls [CreateProcessingJob](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateProcessingJob.html) with an IAM role in your account, so the `sagemaker:VpcSubnets` condition key applies to that call. See [restrict_nonvpc_deployment_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_nonvpc_deployment_scp.json) for an example policy.

### Service role calls from expected networks

**Perimeter type applicability**: network perimeter on identity.

**Description**: [StartMLModelTrainingJob](https://docs.aws.amazon.com/neptune/latest/data-api/API_StartMLModelTrainingJob.html) allows you to specify a service role as the value for the `sagemakerIamRoleArn` request parameter for SageMaker execution. The role's credentials are provided to the compute environment, which uses them to call AWS APIs on your behalf.

**Additional controls**:

If you want to restrict access to expected networks, consider implementing this control:
* Preventative control example: Consider using the default network perimeter SCP, [network_perimeter_sourcevpc_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/network_perimeter_sourcevpc_scp.json) or [network_perimeter_vpceorgid_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/network_perimeter_vpceorgid_scp.json). These policies demonstrate how to use the `dp:include:network` tag set to `true` to restrict calls made by the IAM role for SageMaker AI execution. If the service role assumes another role as part of its operations, consider restricting access to expected networks for the assumed role by following the [network perimeter guidance](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/README.md#sidenforcenetworkperimetervpceorgid).

## StartMLModelTransformJob
### Code execution within a VPC

**Perimeter type applicability**: identity and resource perimeter on network, network perimeter.

**Description**: [StartMLModelTransformJob](https://docs.aws.amazon.com/neptune/latest/data-api/API_StartMLModelTransformJob.html) allows you to associate a model transform job with an Amazon VPC to run your code.

**Additional controls**:

If you want to achieve data perimeter control objectives, consider implementing this additional control:
* Preventative control example: Consider implementing `sagemaker:VpcSubnets` in an SCP to help restrict creation of resources to a customer managed VPC only. Neptune ML passes the [StartMLModelTransformJob](https://docs.aws.amazon.com/neptune/latest/data-api/API_StartMLModelTransformJob.html) `subnets` and `securityGroupIds` request parameters to SageMaker AI as the VPC configuration of the job when it calls [CreateProcessingJob](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateProcessingJob.html) with an IAM role in your account, so the `sagemaker:VpcSubnets` condition key applies to that call. See [restrict_nonvpc_deployment_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_nonvpc_deployment_scp.json) for an example policy.

### Service role calls from expected networks

**Perimeter type applicability**: network perimeter on identity.

**Description**: [StartMLModelTransformJob](https://docs.aws.amazon.com/neptune/latest/data-api/API_StartMLModelTransformJob.html) allows you to specify a service role as the value for the `sagemakerIamRoleArn` request parameter for SageMaker execution. The role's credentials are provided to the compute environment, which uses them to call AWS APIs on your behalf.

**Additional controls**:

If you want to restrict access to expected networks, consider implementing this control:
* Preventative control example: Consider using the default network perimeter SCP, [network_perimeter_sourcevpc_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/network_perimeter_sourcevpc_scp.json) or [network_perimeter_vpceorgid_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/network_perimeter_vpceorgid_scp.json). These policies demonstrate how to use the `dp:include:network` tag set to `true` to restrict calls made by the IAM role for SageMaker AI execution. If the service role assumes another role as part of its operations, consider restricting access to expected networks for the assumed role by following the [network perimeter guidance](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/README.md#sidenforcenetworkperimetervpceorgid).

## neptune-db:*
### IAM authentication in VPCs

**Perimeter type applicability**: network perimeter.

**Description**: [neptune-db:*](https://docs.aws.amazon.com/service-authorization/latest/reference/list_neptunedata.html#list_neptunedata-actions-as-permissions) is used to access Neptune DB clusters in your VPCs with IAM authentication.

**Additional controls**:

If you want to restrict access to expected networks for your identities:
* Preventative control example: Consider implementing the default network perimeter SCP, [network_perimeter_sourcevpc_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/network_perimeter_sourcevpc_scp.json), which lists [neptune-db:*](https://docs.aws.amazon.com/service-authorization/latest/reference/list_neptunedata.html#list_neptunedata-actions-as-permissions) in the `NotAction` element. See [Services and actions that require an exception to the network perimeter](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#services-and-actions-that-require-an-exception-to-the-network-perimeter) for other IAM actions that should be listed in the `NotAction` when enforcing network perimeter controls across a broad set of services.

If you want to restrict access to your resources to expected networks, consider implementing this additional control:
* Preventative control example: Consider implementing standard infrastructure security controls to restrict which networks and IP addresses can access Neptune DB clusters. These controls include [security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html), [network access control lists](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html), and firewalls such as [AWS Network Firewall](https://aws.amazon.com/network-firewall/).

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* CancelIndexRebuild
* DeletePropertygraphStatistics
* DeleteSparqlStatistics
* ExecuteFastReset
* ExecuteGremlinExplainQuery
* ExecuteGremlinProfileQuery
* ExecuteGremlinQuery
* ExecuteOpenCypherExplainQuery
* ExecuteOpenCypherQuery
* GetEngineStatus
* GetIndexRebuildStatus
* GetLoaderJobStatus
* GetOpenCypherQueryStatus
* GetPropertygraphStatistics
* GetPropertygraphStream
* GetPropertygraphSummary
* GetRDFGraphSummary
* GetSparqlStatistics
* GetStorageInfo
* ListGremlinQueries
* ListIndexRebuilds
* ListLoaderJobs
* ListMLDataProcessingJobs
* ListMLEndpoints
* ListMLModelTrainingJobs
* ListMLModelTransformJobs
* ListOpenCypherQueries
* ManagePropertygraphStatistics
* ManageSparqlStatistics
* StartIndexRebuild
* StartLoaderJob
* StartMLModelTrainingJob
* StartMLModelTransformJob
