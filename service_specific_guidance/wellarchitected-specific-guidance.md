# Service-specific guidance: AWS Well-Architected Tool


This document outlines service-specific guidance for implementing a data perimeter for AWS Well-Architected Tool.

AWS Well-Architected Tool (AWS WA Tool) is a service in the cloud that provides a consistent process for measuring your architecture using AWS best practices, letting you document and measure your workloads against the AWS Well-Architected Framework and your own custom lenses. The same wellarchitected API namespace also serves Well-Architected optimization, an AI-powered service that delivers contextual, personalized optimization recommendations based on your specific architecture and business goals.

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

## ConfigureIntegration
### Configuration of a non-AWS resource

**Perimeter type applicability**: resource perimeter applied on identity.

**Description**: [ConfigureIntegration](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wellarchitected.html#list_wellarchitected-permission-only-actions) allows you to link a Jira account with the AWS Well-Architected Tool. Since the subsequent requests against the Jira endpoint are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in an SCP.

**Additional controls**:

If you want to restrict access to trusted resources, consider implementing these additional controls:
* Preventative control example: Consider restricting [ConfigureIntegration](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wellarchitected.html#list_wellarchitected-permission-only-actions) permissions to select principals using an SCP. See [restrict_untrusted_endpoints_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_untrusted_endpoints_scp.json) for an example policy.
* Detective control example: Consider using CloudTrail management events to monitor the [ConfigureIntegration](https://docs.aws.amazon.com/service-authorization/latest/reference/list_wellarchitected.html#list_wellarchitected-permission-only-actions) API calls in your environment. If necessary, remediate with the responsive controls of your choice.

## CreateLensShare
### Service sharing mechanism

**Perimeter type applicability**: identity perimeter applied on resource; resource perimeter applied on identity.

**Description**: [CreateLensShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateLensShare.html) allows you to share a custom lens with another account.

**Additional controls**:

If you want to restrict access so that only trusted identities can view information about your resources, consider implementing this additional control:
* Preventative control example: Consider restricting [CreateLensShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateLensShare.html) permissions to select principals using an SCP. See [data_perimeter_governance_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json) for an example policy and ["Sid":"PreventExternalResourceShare"](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare) for a list of resources that can be granted cross-account access.

If you want to restrict access so that your identities cannot view resources that were shared with your accounts by untrusted entities, consider implementing this additional control:
* Detective control example: Consider using [ListLenses](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_ListLenses.html) to monitor the custom lenses shared with your accounts (specifically, the [Owner](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_LensSummary.html#wellarchitected-Type-LensSummary-Owner) response parameter). If necessary, remediate with the responsive controls of your choice.

## CreateProfileShare
### Service sharing mechanism

**Perimeter type applicability**: identity perimeter applied on resource; resource perimeter applied on identity.

**Description**: [CreateProfileShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateProfileShare.html) allows you to share a Well-Architected Tool profile with another account.

**Additional controls**:

If you want to restrict access so that only trusted identities can view information about your resources, consider implementing this additional control:
* Preventative control example: Consider restricting [CreateProfileShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateProfileShare.html) permissions to select principals using an SCP. See [data_perimeter_governance_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json) for an example policy and ["Sid":"PreventExternalResourceShare"](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare) for a list of resources that can be granted cross-account access.

If you want to restrict access so that your identities cannot view resources that were shared with your accounts by untrusted entities, consider implementing this additional control:
* Detective control example: Consider using [ListProfiles](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_ListProfiles.html) to monitor the Well-Architected Tool profiles shared with your accounts (specifically, the [Owner](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_ProfileSummary.html#wellarchitected-Type-ProfileSummary-Owner) response parameter). If necessary, remediate with the responsive controls of your choice.

## CreateTemplateShare
### Service sharing mechanism

**Perimeter type applicability**: identity perimeter applied on resource; resource perimeter applied on identity.

**Description**: [CreateTemplateShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateTemplateShare.html) allows you to share a Well-Architected review template with another account.

**Additional controls**:

If you want to restrict access so that only trusted identities can view information about your resources, consider implementing this additional control:
* Preventative control example: Consider restricting [CreateTemplateShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateTemplateShare.html) permissions to select principals using an SCP. See [data_perimeter_governance_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json) for an example policy and ["Sid":"PreventExternalResourceShare"](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare) for a list of resources that can be granted cross-account access.

If you want to restrict access so that your identities cannot view resources that were shared with your accounts by untrusted entities, consider implementing this additional control:
* Detective control example: Consider using [ListReviewTemplates](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_ListReviewTemplates.html) to monitor the Well-Architected review templates shared with your accounts (specifically, the [Owner](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_ReviewTemplateSummary.html#wellarchitected-Type-ReviewTemplateSummary-Owner) response parameter). If necessary, remediate with the responsive controls of your choice.

## CreateWorkloadShare
### Service sharing mechanism

**Perimeter type applicability**: identity perimeter applied on resource; resource perimeter applied on identity.

**Description**: [CreateWorkloadShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateWorkloadShare.html) allows you to share a Well-Architected workload with another account.

**Additional controls**:

If you want to restrict access so that only trusted identities can view information about your resources, consider implementing this additional control:
* Preventative control example: Consider restricting [CreateWorkloadShare](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateWorkloadShare.html) permissions to select principals using an SCP. See [data_perimeter_governance_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json) for an example policy and ["Sid":"PreventExternalResourceShare"](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare) for a list of resources that can be granted cross-account access.

If you want to restrict access so that your identities cannot view resources that were shared with your accounts by untrusted entities, consider implementing this additional control:
* Detective control example: Consider using [ListWorkloads](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_ListWorkloads.html) to monitor the Well-Architected workloads shared with your accounts (specifically, the [Owner](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_WorkloadSummary.html#wellarchitected-Type-WorkloadSummary-Owner) response parameter). If necessary, remediate with the responsive controls of your choice.

## GetAgentOrganizationalReportData
### S3 presigned URLs created by service principals

**Perimeter type applicability**: network perimeter applied on resource.

**Description**: [GetAgentOrganizationalReportData](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_GetAgentOrganizationalReportData.html) returns an Amazon S3 presigned URL that users can use to download AWS Well-Architected Organizational Reports from service-owned buckets. The presigned URL is created with the AWS Well-Architected service principal.

**Additional controls**:

If you want to restrict access to expected networks, consider implementing these additional controls:
* Preventative control example: Consider restricting [GetAgentOrganizationalReportData](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_GetAgentOrganizationalReportData.html) permissions to select principals using an SCP. See [restrict_presignedURL_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_presignedURL_scp.json) for an example policy.
* Detective control example: Consider using CloudTrail management events to monitor the [GetAgentOrganizationalReportData](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_GetAgentOrganizationalReportData.html) API calls in your environment. If necessary, remediate with the responsive controls of your choice.

## PutAgentProfilePolicy
### No RCP support

**Perimeter type applicability**: identity and network perimeter applied on resource.

**Description**: [PutAgentProfilePolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentProfilePolicy.html) allows you to apply a resource-based policy to grant access to an agent profile. The service currently does not support RCPs.

**Additional controls**:

If you want to restrict access to trusted identities, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutAgentProfilePolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentProfilePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [Policy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-wellarchitected-agentprofilepolicy.html#cfn-wellarchitected-agentprofilepolicy-policy) property for the [AWS::WellArchitected::AgentProfilePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-wellarchitected-agentprofilepolicy.html) resource that grants permissions to untrusted identities.
* Detective control example: Consider using CloudTrail management events to monitor the [PutAgentProfilePolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentProfilePolicy.html) API calls in your environment (specifically, the [policy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentProfilePolicy.html#wellarchitected-PutAgentProfilePolicy-request-policy) request parameter). If necessary, remediate with the responsive controls of your choice.

If you want to restrict access to expected networks, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutAgentProfilePolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentProfilePolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Proactive control example: Consider implementing CloudFormation Hooks to help prevent developers from specifying the [Policy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-wellarchitected-agentprofilepolicy.html#cfn-wellarchitected-agentprofilepolicy-policy) property for the [AWS::WellArchitected::AgentProfilePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-wellarchitected-agentprofilepolicy.html) resource that grants permissions to unexpected networks.
* Detective control example: Consider using CloudTrail management events to monitor the [PutAgentProfilePolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentProfilePolicy.html) API calls in your environment (specifically, the [policy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentProfilePolicy.html#wellarchitected-PutAgentProfilePolicy-request-policy) request parameter). If necessary, remediate with the responsive controls of your choice.

## PutAgentRecommendationPolicy
### No RCP support

**Perimeter type applicability**: identity and network perimeter applied on resource.

**Description**: [PutAgentRecommendationPolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentRecommendationPolicy.html) allows you to apply a resource-based policy to grant access to an agent recommendation. The service currently does not support RCPs.

**Additional controls**:

If you want to restrict access to trusted identities, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutAgentRecommendationPolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentRecommendationPolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Detective control example: Consider using CloudTrail management events to monitor the [PutAgentRecommendationPolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentRecommendationPolicy.html) API calls in your environment (specifically, the [policy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentRecommendationPolicy.html#wellarchitected-PutAgentRecommendationPolicy-request-policy) request parameter). If necessary, remediate with the responsive controls of your choice.

If you want to restrict access to expected networks, consider implementing these additional controls:
* Preventative control example: Consider restricting [PutAgentRecommendationPolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentRecommendationPolicy.html) permissions to select principals using an SCP. See [restrict_resource_policy_configurations_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json) for an example policy.
* Detective control example: Consider using CloudTrail management events to monitor the [PutAgentRecommendationPolicy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentRecommendationPolicy.html) API calls in your environment (specifically, the [policy](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_PutAgentRecommendationPolicy.html#wellarchitected-PutAgentRecommendationPolicy-request-policy) request parameter). If necessary, remediate with the responsive controls of your choice.

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* AssociateLenses
* AssociateProfiles
* CreateAgentBasicProfile
* CreateAgentContext
* CreateAgentGoal
* CreateAgentProfile
* CreateLensShare
* CreateLensVersion
* CreateMilestone
* CreateProfile
* CreateProfileShare
* CreateReviewTemplate
* CreateTemplateShare
* CreateWorkload
* CreateWorkloadShare
* DeleteAgentContext
* DeleteAgentGoal
* DeleteAgentProfile
* DeleteAgentProfilePolicy
* DeleteAgentRecommendationPolicy
* DeleteLens
* DeleteProfile
* DeleteReviewTemplate
* DeleteTemplateShare
* DeleteWorkload
* DeleteWorkloadShare
* DisassociateLenses
* DisassociateProfiles
* ExportLens
* GetAgentContext
* GetAgentGoal
* GetAgentOrganizationalReportData
* GetAgentPreferences
* GetAgentProfile
* GetAgentProfilePolicy
* GetAgentRecommendation
* GetAgentRecommendationGeneration
* GetAgentRecommendationPolicy
* GetAnswer
* GetConsolidatedReport
* GetGlobalSettings
* GetLens
* GetLensReview
* GetLensReviewReport
* GetLensVersionDifference
* GetMilestone
* GetProfile
* GetReviewTemplate
* GetReviewTemplateAnswer
* GetReviewTemplateLensReview
* GetWorkload
* ImportLens
* ListAgentContexts
* ListAgentGoals
* ListAgentProfiles
* ListAgentRecommendationGenerations
* ListAgentRecommendationItems
* ListAgentRecommendations
* ListAnswers
* ListLensReviewImprovements
* ListLensReviews
* ListLensShares
* ListLenses
* ListMilestones
* ListNotifications
* ListProfileNotifications
* ListProfileShares
* ListProfiles
* ListReviewTemplateAnswers
* ListReviewTemplates
* ListShareInvitations
* ListTagsForResource
* ListTemplateShares
* ListWorkloadShares
* ListWorkloads
* PutAgentProfilePolicy
* PutAgentRecommendationFeedback
* PutAgentRecommendationPolicy
* StartAgentRecommendationGeneration
* TagResource
* UntagResource
* UpdateAgentContext
* UpdateAgentGoal
* UpdateAgentProfile
* UpdateAgentRecommendationStatus
* UpdateAnswer
* UpdateGlobalSettings
* UpdateLensReview
* UpdateProfile
* UpdateReviewTemplate
* UpdateReviewTemplateAnswer
* UpdateReviewTemplateLensReview
* UpdateWorkloadShare
* UpgradeLensReview
* UpgradeProfileVersion
* UpgradeReviewTemplateLensReview
