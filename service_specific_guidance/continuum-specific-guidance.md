# Service-specific guidance: AWS Continuum


This document outlines service-specific guidance for implementing a data perimeter for AWS Continuum.

AWS Continuum helps enterprises defend against security exposures at machine speed by continuously prioritizing exposures (correlating vulnerabilities, threats, and exploit activity) and automatically remediating high-priority exposures based on business risk. Its capabilities include finding, validating, and remediating first-party code vulnerabilities, penetration testing that validates exploitability against your environment, and software supply chain (preview) allow/deny decisions on packages before installation.

The following table specifies whether additional considerations apply to a specific data perimeter control objective, followed by the list of considerations and recommended controls, if any.

| Perimeter type     | Security objective                                             | Applied on | Policy type         | Additional considerations |
|--------------------|----------------------------------------------------------------|------------|---------------------|---------------------------|
| Identity perimeter | Only trusted identities can access my resources                | Resource   | RCP                 | Y |
| Identity perimeter | Only trusted identities are allowed from my network            | Network    | VPC endpoint policy | N |
| Resource perimeter | My identities can access only trusted resources                | Identity   | SCP                 | Y |
| Resource perimeter | Only trusted resources can be accessed from my network         | Network    | VPC endpoint policy | N |
| Network perimeter  | My identities can access resources only from expected networks | Identity   | SCP                 | N |
| Network perimeter  | My resources can be accessed only from expected networks       | Resource   | RCP                 | Y |

*Y - Additional considerations apply. N - No additional considerations apply.

## CreateIntegration
### Configuration of a non-AWS resource

**Perimeter type applicability**: resource perimeter applied on identity.

**Description**: [CreateIntegration](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateIntegration.html) allows you to specify a non-AWS source provider, such as GitHub or GitLab, as the value for the `providerConfiguration` request parameter. Because the subsequent requests against the non-AWS source provider are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in an SCP.

**Additional controls**:

If you want to restrict access to trusted resources, consider implementing this additional control:
* Preventative control example: Consider restricting [CreateIntegration](https://docs.aws.amazon.com/continuum/latest/APIReference/API_CreateIntegration.html) permissions to select principals using an SCP. See [restrict_untrusted_endpoints_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_untrusted_endpoints_scp.json) for an example policy.

## PutResourcePolicy
### No RCP support

**Perimeter type applicability**: identity and network perimeter applied on resource.

**Description**: [PutResourcePolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_PutResourcePolicy.html) allows you to apply a resource-based policy to grant access to a collector. The service currently does not support RCPs.

**Additional controls**:

If you want to restrict access to trusted identities, consider implementing this additional control:
* Preventative control example: Consider restricting [PutResourcePolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_PutResourcePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.

If you want to restrict access to expected networks, consider implementing this additional control:
* Preventative control example: Consider restricting [PutResourcePolicy](https://docs.aws.amazon.com/continuum/latest/APIReference/API_PutResourcePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* AssociateCollector
* CreateCodeFinding
* CreateCodeScan
* CreateCollector
* CreateEnvironment
* CreateIntegration
* DeleteCollector
* DeleteEnvironment
* DeleteIntegration
* DisassociateCollector
* GetCodeFinding
* GetCodeIssue
* GetCodeIssueArtifact
* GetCodeScan
* GetCollector
* GetCollectorDataAccessAuthorization
* GetEnvironment
* GetIntegration
* GetResourcePolicy
* ListAssociatedCollectors
* ListAssociatedEnvironments
* ListCodeFindings
* ListCodeIssueArtifacts
* ListCodeIssues
* ListCodeScans
* ListCollectors
* ListEnvironments
* ListIntegrations
* PutResourcePolicy
* StartIntegrationAuthorization
* UpdateCollector
* UpdateEnvironment
* UpdateIntegration
