# Service-specific guidance: AWS Lambda Web


This document outlines service-specific guidance for implementing a data perimeter for AWS Lambda Web.

AWS Lambda is a serverless compute service that runs code without provisioning or managing servers; the `lambda-web` API covers Lambda Web Functions, a Lambda capability for running web applications and API backends as serverless HTTP servers. Lambda exposes each Web Function through HTTPS endpoints, manages its execution environments, and scales it with traffic (including to zero when idle), optionally across multiple AWS Regions behind a single endpoint.

The following table specifies whether additional considerations apply to a specific data perimeter control objective, followed by the list of considerations and recommended controls, if any.

| Perimeter type     | Security objective                                             | Applied on | Policy type         | Additional considerations |
|--------------------|----------------------------------------------------------------|------------|---------------------|---------------------------|
| Identity perimeter | Only trusted identities can access my resources                | Resource   | RCP                 | Y |
| Identity perimeter | Only trusted identities are allowed from my network            | Network    | VPC endpoint policy | Y |
| Resource perimeter | My identities can access only trusted resources                | Identity   | SCP                 | N |
| Resource perimeter | Only trusted resources can be accessed from my network         | Network    | VPC endpoint policy | Y |
| Network perimeter  | My identities can access resources only from expected networks | Identity   | SCP                 | Y |
| Network perimeter  | My resources can be accessed only from expected networks       | Resource   | RCP                 | Y |

*Y - Additional considerations apply. N - No additional considerations apply.

## CreateWebFunction
### Code execution within a VPC

**Perimeter type applicability**: identity and resource perimeter on network, network perimeter.

**Description**: [CreateWebFunction](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_CreateWebFunction.html) allows you to associate a web function with an Amazon VPC to run your code.

**Additional controls**:

If you want to achieve data perimeter control objectives, consider implementing these additional controls:
* Detective control example: Consider implementing a custom AWS Config rule to help detect web functions not associated with a VPC or use [advanced queries](https://docs.aws.amazon.com/config/latest/developerguide/querying-AWS-resources.html) to get a one-time view of incorrectly configured resources. If necessary, remediate with the responsive controls of your choice.
* Detective control example: Consider using CloudTrail management events to monitor the [CreateWebFunction](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_CreateWebFunction.html) API calls in your environment (specifically, the [revisionConfig.serviceConfig.egressNetworkConnectorArn](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_ServiceConfig.html#lambdaweb-Type-ServiceConfig-egressNetworkConnectorArn) request parameter). If necessary, remediate with the responsive controls of your choice.

### Service role calls from expected networks

**Perimeter type applicability**: network perimeter on identity.

**Description**: [CreateWebFunction](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_CreateWebFunction.html) allows you to specify a service role, referred to as the web function's execution role, as the value for the `revisionConfig.serviceConfig.executionRoleArn` request parameter for your web function operations. The role's credentials are provided to the compute environment, which uses them to call AWS APIs on your behalf.

**Additional controls**:

If you want to restrict access to expected networks, consider implementing this control:
* Preventative control example: Consider using the service-specific SCP, [network_perimeter_lambda_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/network_perimeter_lambda_scp.json). This policy lists `logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents` in the `NotAction` element because the service makes direct calls from its network to Amazon CloudWatch Logs on your behalf. If the service role assumes another role as part of its operations, consider restricting access to expected networks for the assumed role by following the [network perimeter guidance](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/README.md#sidenforcenetworkperimetervpceorgid).

## CreateWebFunctionRevision
### Code execution within a VPC

**Perimeter type applicability**: identity and resource perimeter on network, network perimeter.

**Description**: [CreateWebFunctionRevision](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_CreateWebFunctionRevision.html) allows you to associate a web function with an Amazon VPC to run your code.

**Additional controls**:

If you want to achieve data perimeter control objectives, consider implementing these additional controls:
* Proactive control example: Consider implementing CloudFormation Hooks to help ensure that developers specify the [ServiceConfig.EgressNetworkConnectorArn](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-lambda-webfunctionrevision-serviceconfig.html#cfn-lambda-webfunctionrevision-serviceconfig-egressnetworkconnectorarn) property of the [AWS::Lambda::WebFunctionRevision](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-webfunctionrevision.html) resource.
* Detective control example: Consider implementing a custom AWS Config rule to help detect web functions not associated with a VPC or use [advanced queries](https://docs.aws.amazon.com/config/latest/developerguide/querying-AWS-resources.html) to get a one-time view of incorrectly configured resources. If necessary, remediate with the responsive controls of your choice.
* Detective control example: Consider using CloudTrail management events to monitor the [CreateWebFunctionRevision](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_CreateWebFunctionRevision.html) API calls in your environment (specifically, the [serviceConfig.egressNetworkConnectorArn](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_ServiceConfig.html#lambdaweb-Type-ServiceConfig-egressNetworkConnectorArn) request parameter). If necessary, remediate with the responsive controls of your choice.

### Service role calls from expected networks

**Perimeter type applicability**: network perimeter on identity.

**Description**: [CreateWebFunctionRevision](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_CreateWebFunctionRevision.html) allows you to specify a service role, referred to as the web function's execution role, as the value for the `serviceConfig.executionRoleArn` request parameter for your web function operations. The role's credentials are provided to the compute environment, which uses them to call AWS APIs on your behalf.

**Additional controls**:

If you want to restrict access to expected networks, consider implementing this control:
* Preventative control example: Consider using the service-specific SCP, [network_perimeter_lambda_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/network_perimeter_lambda_scp.json). This policy lists `logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents` in the `NotAction` element because the service makes direct calls from its network to Amazon CloudWatch Logs on your behalf. If the service role assumes another role as part of its operations, consider restricting access to expected networks for the assumed role by following the [network perimeter guidance](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/README.md#sidenforcenetworkperimetervpceorgid).

## PutResourcePolicy
### No RCP support

**Perimeter type applicability**: identity and network perimeter applied on resource.

**Description**: [PutResourcePolicy](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_PutResourcePolicy.html) allows you to apply a resource-based policy to grant access to a web function. The service currently does not support RCPs.

**Additional controls**:

If you want to restrict access to trusted identities, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutResourcePolicy](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_PutResourcePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [PolicyDocument](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-resourcepolicy.html#cfn-lambda-resourcepolicy-policydocument) property for the [AWS::Lambda::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-resourcepolicy.html) resource that grants permissions to untrusted identities.
* Detective control example: Consider using CloudTrail management events to monitor the [PutResourcePolicy](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_PutResourcePolicy.html) API calls in your environment (specifically, the [Policy](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_PutResourcePolicy.html#lambdaweb-PutResourcePolicy-request-Policy) request parameter). If necessary, remediate with the responsive controls of your choice.

If you want to restrict access to expected networks, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutResourcePolicy](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_PutResourcePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [PolicyDocument](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-resourcepolicy.html#cfn-lambda-resourcepolicy-policydocument) property for the [AWS::Lambda::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-resourcepolicy.html) resource that grants permissions to unexpected networks.
* Detective control example: Consider using CloudTrail management events to monitor the [PutResourcePolicy](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_PutResourcePolicy.html) API calls in your environment (specifically, the [Policy](https://docs.aws.amazon.com/lambda/latest/lambda-web/API_PutResourcePolicy.html#lambdaweb-PutResourcePolicy-request-Policy) request parameter). If necessary, remediate with the responsive controls of your choice.

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* CreateWebFunction
* CreateWebFunctionEndpoint
* CreateWebFunctionRevision
* DeleteResourcePolicy
* DeleteWebFunction
* DeleteWebFunctionEndpoint
* DeleteWebFunctionRevision
* GetResourcePolicy
* GetWebAccountSettings
* GetWebFunction
* GetWebFunctionEndpoint
* GetWebFunctionRevision
* ListTags
* ListWebFunctionEndpoints
* ListWebFunctionRevisions
* ListWebFunctions
* PutResourcePolicy
* TagResource
* UntagResource
* UpdateWebFunctionEndpoint
