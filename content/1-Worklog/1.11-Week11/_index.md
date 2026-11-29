---
title: "Week 11 Worklog"
date: 2026-11-05
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

### Week 11 Objectives:

* Publish Blog 3 comparing the Amazon RDS options for high availability and read scaling.
* Finalize the AWS v3 architecture of the team workshop, SEAL Hackathon Management System, with the team lead.
* Align the whole worklog with the official FCJ template.
* Finish planning the workshop: cost estimate approach, clean-up, testing, and monitoring.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Blog 3:** finished and posted *Amazon RDS: Multi-AZ or read replica? Choosing between high availability and read scaling* to AWS Study Group <br>&emsp; + Compared the Multi-AZ DB instance, Multi-AZ DB cluster, and read replica by replication mode, failover, readable copies, placement, and supported engines <br>&emsp; + Multi-AZ DB instance: synchronous standby that serves no reads, DNS-based failover in about 60–120 seconds, backups taken from the standby <br>&emsp; + Multi-AZ DB cluster: one writer and two readers in three AZs, semisynchronous replication, failover usually under 35 seconds, writer/reader/instance endpoints and its limitations <br>&emsp; + Read replica: asynchronous replication, up to 15 replicas (5 for Oracle), cross-Region, manual promotion to a standalone instance <br>&emsp; + Listed what the application must do: connect through endpoints, keep the DNS TTL at 60 seconds or less, reconnect and retry, separate reads from writes, alarm on `ReplicaLag`, and test failover <br>&emsp; + Added two diagrams from the RDS User Guide with their sources | 11/23/2026 | 11/23/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/posts/2347065196058439> <br> <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html> <br> <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html> <br> <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html> <br> <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html> <br> <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Monitoring.html> |
| 3 | - **SEAL – AWS v3 architecture review (PR #30):** <br>&emsp; + Reviewed and revised the team's AWS v3 diagram in draw.io: the browser goes straight to CloudFront, Route 53 is linked as DNS and AWS WAF as the web ACL, label ③ lists every path routed to the ALB, the ALB is linked to its ACM certificate in ap-southeast-1, and the legend and the ①–⑰ flow table are restored <br>&emsp; + Colored the diagram zones and drew the NAT gateway path for AZ B <br>&emsp; + Removed the synchronous Gemini judge assistant from the backend (`AiController`, `AiJudgeAssistantService`, `GitHubRepoService`) so that v3 keeps a single AI path: SQS → Lambda → DeepSeek <br>&emsp; + Wrote the BE1–BE2 work-split plan and the BE1 fix plan for v3; the backend build passed with 608 tests and no failures <br>- **Workshop planning – cost and clean-up:** <br>&emsp; + Learned how AWS Pricing Calculator works: groups that follow the architecture, the calculation behind each price, a saved link to share, and export to CSV or PDF <br>&emsp; + Planned the estimate from a realistic load: number of requests, storage, and network traffic, with the Region and date of the estimate <br>&emsp; + Listed cost optimizations to evaluate: Free Tier, pay-per-use serverless services, S3 Lifecycle policies, and right-sized compute <br>&emsp; + Drafted the clean-up checklist (delete stacks, empty and delete S3 buckets, delete alarms, release Elastic IPs), reusing the lessons from Blog 1 | 11/24/2026 | 11/24/2026 | <https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/30> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/838bbcf> <br> <https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is-pricing-calculator.html> <br> <https://calculator.aws/#/> <br> <https://hcm-rules.awsfcaj.com/project/standard> |
| 4 | - **SEAL – AWS v3 architecture:** continued refining the architecture with the team lead <br>&emsp; + Checked the network layout: one VPC across two AZs with public, private app, and private DB subnets, and security groups chained from the ALB to the API on port 8443 and from the API to RDS on port 3306 <br>&emsp; + Checked that API file traffic reaches S3 through an S3 Gateway Endpoint instead of the NAT gateway <br>&emsp; + Checked the seasonal modes: the second API instance, the second NAT gateway, and the RDS Multi-AZ standby run only in contest season <br>- Compared the worklog with the official FCJ template and sample site <br>- Kept each week to exactly five weekday rows; Saturday events stay in the Events section <br>- Changed dates to the template formats: MM/DD/YYYY in English and DD/MM/YYYY in Vietnamese | 11/25/2026 | 11/25/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html> <br> <https://github.com/thienluhoan/fcj-workshop-template> <br> <https://workshop-sample.awsfcaj.com/1-worklog/> |
| 5 | - **SEAL – AWS v3 architecture:** reviewed the service choices with the team lead <br>&emsp; + Database: kept Amazon RDS for MySQL because judge, mentor, and round assignments rely on joins, foreign keys, and transactions in the existing schema; DynamoDB would require redesigned access patterns <br>&emsp; + Compute: kept EC2 Auto Scaling behind an ALB for this release and recorded Amazon ECS, with AWS Fargate as an option, as the direction after admin feedback <br>&emsp; + AI: SQS Jobs and Results queues, each with a dead-letter queue, so the API never waits for the model <br>- **Workshop planning – testing and observability:** <br>&emsp; + Read the updated Lab08 CloudWatch workshop to plan monitoring: metrics with search and math expressions, Logs Insights queries, metric filters that turn error lines into a metric, an alarm that emails through Amazon SNS, and a dashboard <br>&emsp; + Planned the test cases: the main flow plus error cases such as malformed requests and overload, sent with cURL or Postman and checked in CloudWatch Logs and the stored data <br>&emsp; + Planned the demo evidence (live link or recorded video) and set the Week 12 timeline: build, test, COST, clean-up, and demo | 11/26/2026 | 11/26/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-relational-modeling.html> <br> <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/clusters.html> <br> <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/> <br> <https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/> <br> <https://000008.awsfcaj.com/4-cloud-watch-logs/4.3-metric-filter/> <br> <https://000008.awsfcaj.com/5-cloud-watch-alarm/> <br> <https://000008.awsfcaj.com/6-cloud-watch-dashboard/> |
| 6 | - **SEAL – AWS v3 architecture:** finalized the architecture with the team lead; the admins approved the diagram <br>- Updated the Blogs Posted section: <br>&emsp; + Added the AWS Study Group post link and posting date to the English and Vietnamese pages of all three blogs <br>&emsp; + Checked each link against the post on Facebook to confirm the title and posting time <br>- Brought the worklog up to date with the blogs: <br>&emsp; + Added the Blog 1 posting to Week 9 (11/13) <br>&emsp; + Wrote the Blog 2 research and posting days in Week 10 (11/16–11/17) and the Blog 3 posting and template alignment days in Week 11 (11/23, 11/25) <br>&emsp; + Linked each task to the AWS documentation the blog cites and updated the Week 10 and Week 11 titles on the Worklog page <br>- Aligned the whole report with the FCJ sample site and template: <br>&emsp; + Worklog: described the three-month internship (09/14–12/14/2026), listed the weekly achievements as sentences, and used bare URLs in the Reference Material column <br>&emsp; + Blogs: moved each post link and posting date to the end of the article <br>&emsp; + Events: used the template headings and removed the source notes <br>&emsp; + Workshop: switched the section page to Overview and Content and used the template headings and page names <br>- Filled in the Self-Assessment and Sharing and Feedback pages following the template <br>- Updated the home page with my class (FCAJ - FPT - Season 4) and profile photo <br>- Checked all 211 links in the worklog and made the Lab01 links readable <br>- Installed Hugo 0.134.3, the version used by the deploy workflow, to build and check the site locally before publishing | 11/27/2026 | 11/27/2026 | <https://huukhanh2608.github.io/fcaj-workshop-khanhnlh/5-workshop/5.3-architecture/> <br> <https://www.facebook.com/groups/awsstudygroupfcj/posts/2336113367153622> <br> <https://www.facebook.com/groups/awsstudygroupfcj/posts/2340606156704343> <br> <https://www.facebook.com/groups/awsstudygroupfcj/posts/2347065196058439> <br> <https://github.com/thienluhoan/fcj-workshop-template> <br> <https://workshop-sample.awsfcaj.com/> <br> <https://github.com/gohugoio/hugo/releases/tag/v0.134.3> |

### Week 11 Achievements:

* Understood the following concepts:
  * Multi-AZ is for surviving failures, while read replicas are for sharing read load; the two can be combined
  * The standby of a Multi-AZ DB instance cannot serve reads, and synchronous replication adds write and commit latency
  * A Multi-AZ DB cluster commits once at least one reader acknowledges a change and fails over faster, but it supports only MySQL and PostgreSQL on certain instance classes
  * A read replica can lag behind its source, and promoting it is manual and one-way
  * Failover changes the IP behind an endpoint, so applications must use endpoints, a short DNS TTL, and reconnect logic
  * AWS Pricing Calculator estimates are grouped by architecture, can be shared by link, and exported to CSV or PDF
  * CloudWatch can turn error log lines into a metric with a metric filter and alert on it through an alarm and SNS
  * An S3 Gateway Endpoint keeps S3 traffic off the NAT gateway and has no hourly or data processing charge
  * Decoupling slow AI calls with SQS and dead-letter queues keeps web requests fast and keeps failed jobs for replay

* Wrote and posted a third technical blog based on the Amazon RDS User Guide.

* Finalized the AWS v3 architecture of SEAL Hackathon Management System with the team lead; the admins approved the diagram on 11/27/2026.

* Removed the synchronous Gemini path from the backend and added the reviewed v3 diagram and work plans to the team repository (PR #30).

* On 11/28/2026, rewrote the SEAL README with the project overview and the AWS v3 deployment steps: roles, event lifecycle, CloudFormation stacks in order, the release workflow, and the migration gate (PR #57).

* Reviewed all 12 weekly tables against the official template.

* Completed the Blogs Posted section with verified post links and dates for all three blogs.

* Aligned the whole report with the FCJ template and filled in the Self-Assessment and Sharing and Feedback pages.

* Set up Hugo locally to build the site and check links before deploying.

* Planned the cost estimate, clean-up, test cases, monitoring, and demo for the workshop.

* Identified the next steps:
  * Bring the team's Proposal and Workshop into my report
  * Review the deployment, test results, COST, clean-up, and demo of the team workshop
