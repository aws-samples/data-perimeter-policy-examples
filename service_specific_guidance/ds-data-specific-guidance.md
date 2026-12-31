# Service-specific guidance: AWS Directory Service Data


This document outlines service-specific guidance for implementing a data perimeter for AWS Directory Service Data.

AWS Directory Service Data is an extension of AWS Directory Service that lets you create, read, update, and delete users, groups, and group memberships in an AWS Managed Microsoft AD directory through an API, without deploying dedicated AD management instances. It also lets you perform built-in object management tasks across directories without direct network connectivity, simplifying provisioning and access management for fully automated deployments.

The following table specifies whether additional considerations apply to a specific data perimeter control objective, followed by the list of considerations and recommended controls, if any.

| Perimeter type     | Security objective                                             | Applied on | Policy type         | Additional considerations |
|--------------------|----------------------------------------------------------------|------------|---------------------|---------------------------|
| Identity perimeter | Only trusted identities can access my resources                | Resource   | RCP                 | N |
| Identity perimeter | Only trusted identities are allowed from my network            | Network    | VPC endpoint policy | N |
| Resource perimeter | My identities can access only trusted resources                | Identity   | SCP                 | N |
| Resource perimeter | Only trusted resources can be accessed from my network         | Network    | VPC endpoint policy | N |
| Network perimeter  | My identities can access resources only from expected networks | Identity   | SCP                 | N |
| Network perimeter  | My resources can be accessed only from expected networks       | Resource   | RCP                 | N |

*Y - Additional considerations apply. N - No additional considerations apply.

## List of service APIs reviewed against data perimeter control objectives

The service APIs covered in this review are based on botocore version [1.44.11](https://github.com/boto/botocore/tree/1.44.11/botocore).

* AddGroupMember
* CreateGroup
* CreateUser
* DeleteGroup
* DeleteUser
* DescribeGroup
* DescribeUser
* DisableUser
* ListGroupMembers
* ListGroups
* ListGroupsForMember
* ListUsers
* RemoveGroupMember
* SearchGroups
* SearchUsers
* UpdateGroup
* UpdateUser
