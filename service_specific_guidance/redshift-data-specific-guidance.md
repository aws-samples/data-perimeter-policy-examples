# Service-specific guidance: Amazon Redshift Data API


This document outlines service-specific guidance for implementing a data perimeter for Amazon Redshift Data API.

The Amazon Redshift Data API simplifies access to your Amazon Redshift data warehouse by removing the need to manage database drivers, connections, network configurations, data buffering, credentials, and more. It provides a secure HTTP endpoint and AWS SDK integration for running SQL statements asynchronously against Amazon Redshift provisioned clusters and Redshift Serverless workgroups without a persistent database connection.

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

* BatchExecuteStatement
* CancelStatement
* DescribeStatement
* DescribeTable
* ExecuteStatement
* GetStatementResult
* GetStatementResultV2
* ListDatabases
* ListSchemas
* ListSessions
* ListStatements
* ListTables
