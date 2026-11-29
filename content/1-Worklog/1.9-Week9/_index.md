---
title: "Week 9 Worklog"
date: 2026-11-05
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

### Week 9 Objectives:

* Finish the remaining analytics labs.
* Review the workshop requirements and prepare for my part in the team workshop.
* Bring the internship report in line with the official template.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - **Practice (Lab70):** <br>&emsp; + Profiled and cleaned the lab dataset with AWS Glue DataBrew <br>&emsp; + Converted the data to Parquet with AWS Glue <br>&emsp; + Compared Athena queries with and without partitioning and a columnar format | 11/09/2026 | 11/09/2026 | <https://000070.awsfcaj.com/2-datapre/2.2-profiling/> <br> <https://000070.awsfcaj.com/2-datapre/2.3-cleantransform/> <br> <https://000070.awsfcaj.com/3-ingestglue/3.3-transformparquet/> <br> <https://000070.awsfcaj.com/5-athena/5.6-partition/> <br> <https://000070.awsfcaj.com/5-athena/5.7-columnar/> |
| 3 | - **Practice (Lab72 – Analytics on AWS):** <br>&emsp; + Ingested streaming data with Firehose and catalogued it with Glue <br>&emsp; + Transformed the data with Glue Studio and DataBrew <br>&emsp; + Queried the results with Athena and exposed them through a Lambda function | 11/10/2026 | 11/10/2026 | <https://000072.awsfcaj.com/3.ingestandstore/3.1-create-kinesis-firehose/> <br> <https://000072.awsfcaj.com/4.catalogdata/4.2-create-aws-glue-crawlers/> <br> <https://000072.awsfcaj.com/6-graphical-interface/> <br> <https://000072.awsfcaj.com/9-athena/> <br> <https://000072.awsfcaj.com/12-lambda/> |
| 4 | - Reviewed Modules 01 → 07 and noted the services I am most confident with <br>- Re-read the workshop requirements: architecture, reproducible guide, monitoring, cost estimate, clean-up, and demo <br>- Mapped the AWS services I had practiced to what the team workshop needs (at least 3 AWS services) | 11/11/2026 | 11/11/2026 | <https://www.youtube.com/watch?v=mXRqgMr_97U> <br> <https://hcm-rules.awsfcaj.com/project/requirement> |
| 5 | - Compared my report with the official FCJ workshop template <br>- Restructured the Worklog, Proposal, Blogs, and Self-assessment pages to follow the template <br>- Planned the 12-week timeline based on the FCJ playlist and labs | 11/12/2026 | 11/12/2026 | <https://github.com/thienluhoan/fcj-workshop-template> <br> <https://workshop-sample.awsfcaj.com/> |
| 6 | - Watched the guide on drawing AWS architecture diagrams with draw.io <br>- Practiced sketching a first draft of an AWS architecture diagram in draw.io for the team workshop <br>- **Blog 1:** posted *Cleaning up AWS resources: The costs that continue after you "turn things off"* to AWS Study Group <br>&emsp; + Checked the official pricing pages for the costs that remain after a lab: NAT gateway hours, public IPv4 addresses, EBS snapshots and AMIs, DMS replication instances, Quick Sight users, and Athena query results <br>&emsp; + Explained why a stopped EC2 instance still incurs EBS and Elastic IP charges, and why AWS Budgets only sends alerts <br>&emsp; + Proposed a clean-up order and a final check with AWS Resource Explorer and Billing | 11/13/2026 | 11/13/2026 | <https://www.youtube.com/watch?v=l8isyDe-GwY> <br> <https://www.facebook.com/groups/awsstudygroupfcj/posts/2336113367153622> <br> <https://aws.amazon.com/vpc/pricing/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |

### Week 9 Achievements:

* Understood the following concepts:
  * Glue DataBrew profiles a dataset and applies cleaning steps as a reusable recipe
  * Parquet stores data by column, so Athena reads only the columns a query needs; partitions let it skip whole folders
  * An analytics platform can combine streaming ingestion, ETL with Glue or EMR, SQL with Athena, a warehouse in Redshift, and an API through Lambda
  * A stopped instance still pays for its EBS volumes and Elastic IP; NAT gateways and public IPv4 addresses are billed by the hour even with no traffic
  * The workshop must show an architecture diagram, a reproducible guide, monitoring with logs, metrics, and alerts, a cost estimate, clean-up steps, and a working demo

* Built an ETL flow that turns raw data into partitioned Parquet tables.

* Queried and served analytics results with Athena and Lambda.

* Restructured the internship report to match the official template.

* Wrote and posted my first blog to AWS Study Group, based on official AWS documentation and pricing pages.

* Identified the next steps:
  * Contribute to the team's architecture diagram
  * Contribute to the team proposal and its cost estimate with AWS Pricing Calculator
