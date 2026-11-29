---
title: "Self-Assessment"
date: 2026-11-05
weight: 6
chapter: false
pre: "<b>6. </b>"
---

I am an intern in the First Cloud AI Journey Workforce Bootcamp at **Amazon Web Services Viet Nam Company Limited**, class FCAJ - FPT - Season 4, from **14/09/2026** to **14/12/2026**. This page looks back on my work up to 29/11/2026, the day before the worklog deadline.

I came in with a Software Engineering background and almost no hands-on cloud experience. Most of the program was self-study, so the first thing I had to learn was how to plan my own weeks. My work fell into four parts:

* **Labs:** I followed Modules 01–06 and then the analytics labs, more than 30 labs in total on a real AWS account. They covered VPC, EC2, S3, hybrid connectivity, IAM, KMS, RDS, DMS, DynamoDB, Glue, Athena, and QuickSight. Each one is recorded day by day in the [Worklog]({{< relref "1-Worklog" >}}).
* **Blogs:** I posted three technical blogs to AWS Study Group: the costs that remain after you "turn things off" (13/11), IAM roles on EC2 and IMDSv2 (17/11), and Amazon RDS Multi-AZ versus read replicas (23/11). Each blog grew out of a lab I had done.
* **Events:** I attended five events, from the Buildrathon kickoff on 26/09 to AWSxFPTU Cloud Mastery 1 on 14/11, and wrote a summary for each one.
* **Team workshop:** I am a Backend Developer in the team project SEAL Hackathon Management System, led by Nguyễn Huỳnh Minh Nhật.

### My part in the team workshop

* **Weeks 6–7 (issue #6):** I wrote the Backend 1 proposal. It covered where each kind of data lives (RDS for MySQL or a private S3 bucket), who may read or write it, and what an AI job record must contain. I also split the backend work into five tasks.
* **Week 7 (issue #13):** I was the team's Scrum Master for the second project week. I built the data layer: Flyway migrations V1–V3, S3 storage adapters, and AI jobs stored in the database. Then I wrote a handoff document for the teammate deploying to AWS.
* **Week 8:** I prepared a release candidate and answered that teammate's six questions before deployment. My pull request into develop (PR #23) needed 115 conflicting paths resolved after the project was renamed. I also added a GitHub Actions workflow that runs every test suite on each pull request.
* **Week 11:** I reviewed the AWS v3 architecture diagram and the backend code with the team lead (PR #30), and removed a synchronous AI path that no longer fit the design. The admins approved the diagram on 27/11/2026. On 28/11, I rewrote the project README with the deployment steps (PR #57).

The details and links are in [Week 6]({{< relref "1-Worklog/1.6-Week6" >}}), [Week 7]({{< relref "1-Worklog/1.7-Week7" >}}), [Week 8]({{< relref "1-Worklog/1.8-Week8" >}}), and [Week 11]({{< relref "1-Worklog/1.11-Week11" >}}).

### Self-assessment by criteria

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | Understanding of the field, applying knowledge in practice, proficiency with tools, work quality | ☐ | ✅ | ☐ |
| 2 | **Ability to learn** | Ability to absorb new knowledge and learn quickly | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Taking initiative, seeking out tasks without waiting for instructions | ✅ | ☐ | ☐ |
| 4 | **Sense of responsibility** | Completing tasks on time and ensuring quality | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Adhering to schedules, rules, and work processes | ✅ | ☐ | ☐ |
| 6 | **Progressive mindset** | Willingness to receive feedback and improve oneself | ✅ | ☐ | ☐ |
| 7 | **Communication** | Presenting ideas and reporting work clearly | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Working effectively with colleagues and participating in teams | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Respecting colleagues, partners, and the work environment | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | Identifying problems, proposing solutions, and showing creativity | ☐ | ✅ | ☐ |
| 11 | **Contribution to project/team** | Work effectiveness, innovative ideas, recognition from the team | ✅ | ☐ | ☐ |
| 12 | **Overall** | General evaluation of the entire internship period | ✅ | ☐ | ☐ |

### Why I chose these ratings

1. **Professional knowledge & skills – Fair.** I can now build and explain a VPC with public and private subnets, IAM roles, and an RDS database. I can also argue why SEAL uses RDS rather than DynamoDB. However, most of my AWS work still follows a lab guide or a design that someone reviewed. I have not yet operated a system under real load or handled a real failover, so I do not rate myself Good here.
2. **Ability to learn – Good.** I started from zero on cloud and finished Modules 01–06 and the analytics labs by Week 9. Writing the blogs made me read the AWS documentation itself instead of stopping at the lab steps.
3. **Proactiveness – Good.** I took the Backend 1 task in the first project week. In PR #23, I also added a workflow that tests every pull request into develop. I chose all three blog topics myself, based on the labs.
4. **Sense of responsibility – Good.** My lab and team tasks were finished in the week they were planned. Before I handed work over, I ran the tests (613 unit tests on 28/10 and 624 on 03/11) and wrote down how to deploy it.
5. **Discipline – Good.** I kept a daily record of my labs and followed the report format the program asked for. I also cleaned up the AWS resources after the labs, which is where the idea for Blog 1 came from.
6. **Progressive mindset – Good.** When the admins commented on the compute choice, the team kept EC2 for this version and recorded ECS as the next step. I also changed my worklog and report several times after comparing them with the official template.
7. **Communication – Fair.** My written handoffs and proposals are detailed, but they tend to be long, so the key decision is easy to miss. I need to put the conclusion first and keep progress reports short.
8. **Teamwork – Good.** I worked closely with the teammate deploying to AWS, answered their questions in writing, and reviewed the architecture with the team lead over four days until it was approved.
9. **Professional conduct – Good.** I followed the office and event rules. I only used the team's content in my report after the team lead agreed.
10. **Problem-solving skills – Fair.** I can find the cause of a problem when the logs point to it, as with the 115 conflicts in PR #23. However, when an error was unclear, I sometimes asked for help before I had tried a second option. I want to list possible causes and test them myself first.
11. **Contribution to project/team – Good.** The data layer, the CI workflow, the architecture review, and the README are all merged into the team repository.
12. **Overall – Good.** I met the program requirements: the worklog, three blogs, five events, and a working team workshop. I also know clearly which skills I still need to build.

### Needs Improvement

* **Write shorter reports.** Put the decision or the blocker in the first two lines, then the details. I will try this on the remaining weekly reports.
* **Debug on my own longer.** Before asking for help, write down what I have already checked and at least two possible causes.
* **Merge more often.** PR #23 showed me that a branch which lives too long becomes expensive to merge. Smaller pull requests would have avoided most of those 115 conflicts.
* **Go beyond the lab guides.** Take one service I used, such as Amazon RDS, and test a real failure scenario myself instead of only reading about it.
