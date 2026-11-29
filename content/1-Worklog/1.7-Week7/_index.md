---
title: "Week 7 Worklog"
date: 2026-11-05
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

### Week 7 Objectives:

* Encrypt data with AWS KMS and keep an audit trail with AWS CloudTrail.
* Give applications temporary credentials through IAM roles.
* Understand the AWS database services and run an application on Amazon RDS.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Practice (Lab33):** <br>&emsp; + Prepared the IAM policy, role, group, and user for the lab <br>&emsp; + Created a KMS key and uploaded data to S3 encrypted with that key <br>&emsp; + Recorded API activity with CloudTrail and queried the logs with Athena <br>&emsp; + Checked who can read the encrypted objects when they are shared <br>- **Team workshop (SEAL):** <br>&emsp; + The Backend 1 proposal (issue #6) was reviewed and the issue closed <br>&emsp; + Took issue #13 for the second project week: build the data layer on RDS and S3 with BE2, add the API to create AI jobs and read their status and results, and act as the team's Scrum Master for the week | 10/26/2026 | 10/26/2026 | <https://000033.awsfcaj.com/2-create-role-user/2.1-create-role/> <br> <https://000033.awsfcaj.com/3-create-kms/> <br> <https://000033.awsfcaj.com/4-create-s3/4.2-upload-data/> <br> <https://000033.awsfcaj.com/5-create-cloudtrail/5.1-create-cloudtrail/> <br> <https://000033.awsfcaj.com/5-create-cloudtrail/5.4-test-athena/> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/13> |
| 3 | - **Practice (Lab48):** <br>&emsp; + Accessed S3 from an EC2 instance with an access key stored on the server <br>&emsp; + Replaced the access key with an IAM role attached to the instance <br>- Reviewed Module 05 and its additional reading (05-08) | 10/27/2026 | 10/27/2026 | <https://000048.awsfcaj.com/2-accesskey/2.2-useaccesskey/> <br> <https://000048.awsfcaj.com/3-iamroleec2/3.1-createrole/> <br> <https://000048.awsfcaj.com/3-iamroleec2/3.2-useiamrole/> <br> <https://www.youtube.com/watch?v=0SdpD2GPYz4> |
| 4 | - Studied database fundamentals in Module 06-01: relational and non-relational models, OLTP and OLAP, and indexing <br>- Studied Amazon RDS and Amazon Aurora in Module 06-02: Multi-AZ deployments, read replicas, and automated backups <br>- **Team workshop (SEAL) – backend data layer and AI jobs (issue #13):** <br>&emsp; + Added Flyway migrations V1–V3: V1 creates the 31 existing tables, V2 adds 3 tables for AI jobs, and V3 adds a row_version column for optimistic locking <br>&emsp; + Added storage adapters so that files go to local disk during development and to S3 on AWS <br>&emsp; + Stored AI jobs durably in the database, with a MOCK worker for testing the job flow locally <br>&emsp; + Added access checks scoped to each user's role, required admin accounts to be provisioned explicitly, and added an initializer for an empty MySQL 8.4 database <br>&emsp; + Tested the changes: 613 unit tests, 36 MySQL lab cases, and 8 deployment-order tests <br>&emsp; + Wrote the handoff document for BE2, who prepares the AWS deployment | 10/28/2026 | 10/28/2026 | <https://www.youtube.com/watch?v=OOD2RwWuLRw> <br> <https://www.youtube.com/watch?v=qbrobQZrokY> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/bab44e5> <br> <https://documentation.red-gate.com/fd/migrations-271585107.html> |
| 5 | - Studied Amazon Redshift and Amazon ElastiCache in Module 06-03 <br>- **Practice (Lab05):** <br>&emsp; + Prepared a VPC, security groups, and a DB subnet group <br>&emsp; + Created an RDS instance and connected the sample application running on EC2 <br>&emsp; + Took a snapshot and restored the database from it | 10/29/2026 | 10/29/2026 | <https://www.youtube.com/watch?v=UvdiRW34aNI> <br> <https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/> <br> <https://000005.awsfcaj.com/3-create-rds/> <br> <https://000005.awsfcaj.com/5-deploy-app/> <br> <https://000005.awsfcaj.com/6-backup/> |
| 6 | - **Practice (Lab43 – part 1):** <br>&emsp; + Prepared the migration environment and connected to the source database <br>&emsp; + Configured the source database for migration <br>&emsp; + Converted the source schema with AWS Schema Conversion Tool and reviewed the items that need manual changes | 10/30/2026 | 10/30/2026 | <https://000043.awsfcaj.com/> <br> <https://www.youtube.com/watch?v=cxwAOP1379s> <br> <https://www.youtube.com/watch?v=cXbuxFVL6mU> <br> <https://www.youtube.com/watch?v=bTWkX3xHN4s> <br> <https://www.youtube.com/watch?v=s-6mXTFXwG8> |

### Week 7 Achievements:

* Understood the following concepts:
  * AWS KMS: a customer managed key is controlled by its key policy, and S3 can encrypt objects with it (SSE-KMS)
  * CloudTrail records API calls into an S3 bucket, and Athena can query those logs with SQL
  * An IAM role attached to EC2 provides temporary credentials through the instance profile, so no keys need to be stored on the server
  * RDS Multi-AZ keeps a synchronous standby for failover, while read replicas copy data asynchronously to scale reads
  * Redshift is a columnar data warehouse for analytics, and ElastiCache provides in-memory caching with Valkey, Redis OSS, or Memcached

* Encrypted S3 data with my own KMS key and traced access through CloudTrail logs in Athena.

* Deployed an application on EC2 backed by RDS and restored the database from a snapshot.

* Converted a database schema with AWS Schema Conversion Tool.

* Built the SEAL backend data layer: Flyway migrations V1–V3, S3 storage adapters, and durable AI jobs, tested with 613 unit tests, then handed the AWS deployment details over to BE2 (commit bab44e5).

* Served as Scrum Master for the second project week (issue #13).

* Learned the following security and cost lessons:
  * Access keys should never be stored on servers; IAM roles are the safe default
  * The database belongs in private subnets, with a security group that only accepts traffic from the application
  * RDS instances, snapshots, and KMS keys all carry ongoing costs, and a deleted KMS key enters a 7–30 day waiting period
