---
title: "Sharing and Feedback"
date: 2026-11-05
weight: 7
chapter: false
pre: "<b>7. </b>"
---

> These are my own impressions of First Cloud AI Journey, class FCAJ - FPT - Season 4, written on 29/11/2026. I hope they are useful to the FCAJ team when planning the next cohort.

### Overall Evaluation

**1. Working Environment**  
Most of my office days and several events took place at the AWS office in Bitexco Financial Tower. It is a quiet, professional place to work, and seeing people who build on AWS every day made the program feel real to me, not just a course. The online side, mainly the AWS Study Group community, is very active. When I got stuck on a lab, I could usually find someone who had hit the same problem. Because everyone works on different labs, office days can be quiet. A short shared activity on those days, such as a 30-minute Q&A, would help interns get to know each other and make the visit more useful.

**2. Support from Mentor / Team Admin**  
The program expects us to learn on our own. At first I was not sure what to do each week, and it took me a while to settle into a routine of studying, doing a lab, and writing it down. The mentors and admins rarely gave direct answers. They pointed me to the right documentation and let me try first, which was frustrating at times but made me much better at reading AWS documentation. The most useful support came at the end: the admins reviewed our team's AWS v3 architecture and suggested looking at ECS. That gave us a concrete next step, and they approved the diagram on 27/11/2026.

**3. Relevance of Work to Academic Major**  
At university, I study Software Engineering, so I knew how to write a backend but not where it runs. FCAJ filled that gap. In the SEAL project, my backend code had to fit the infrastructure: the database lives in a private subnet, files go to a private S3 bucket, and slow AI calls go through a queue. I now see deployment and cost as part of the software design, not something that comes after it.

**4. Learning & Skill Development Opportunities**  
I learned the most from three things:
- **Hands-on labs on a real account.** Building and deleting real resources taught me to check what keeps charging after a lab is finished. That became the topic of my first blog.
- **Writing the blogs.** To explain IAM roles, IMDSv2, and RDS Multi-AZ to other people, I had to understand them properly first.
- **The team workshop.** Turning a design into code, handing it over to a teammate, resolving merge conflicts, and defending an architecture in front of the admins are skills I could not get from labs alone.

**5. Company Culture & Team Spirit**  
People share freely. Interns post their lab notes, answer each other's questions, and go to events together. In my team, the work crossed frontend, backend, AI, and infrastructure, so we had to agree on many details. We usually settled them in a GitHub issue or a pull request, where everyone could see the reasoning and come back to it later.

**6. Internship Policies / Benefits**  
The schedule is flexible: I booked my own office days and planned my own study time, which let me move faster in some weeks and slower in others. Labs, videos, and AWS events are free for interns. The completion requirements (worklog, workshop, blogs, events, and office days) were published at the start, so I always knew what was still missing.

---

### Additional Questions

- What did you find **most satisfying** during your internship?  
  Two things. First, doing the labs on a real AWS account: building the resources myself, checking the result, and cleaning everything up. Second, seeing our team's architecture approved on 27/11 after four days of review with the team lead, knowing that the backend data layer behind it was my work.
- What do you think the company **should improve** for future interns?  
  A clearer plan for the first two weeks, and earlier guidance on the workshop: what a good topic looks like, how big the scope should be, and what the admins will check.
- If recommending to a friend, would you **suggest they intern here**? Why or why not?  
  Yes, if they can study on their own and want to work in cloud or DevOps. I would warn them that nobody will check their progress every day, so they need to plan their own weeks.

---

### Suggestions & Expectations

- Do you have any suggestions to improve the internship experience?  
  - A weekly checklist of the expected labs, so interns can tell whether they are on track
  - One short live session per week, for Q&A or a lab walkthrough, on office days
  - A sample workshop from a previous cohort, with the review comments it received
  - A mid-term check of each team's architecture, so the feedback comes before the build rather than near the end
- Would you like to continue this program in the future?  
  Yes. I want to finish the remaining weeks properly, then work toward an AWS certification, using the labs as practice.
- Any other comments (free sharing):  
  Thank you to the FCAJ admins and mentors for the reviews and feedback. Thank you also to my team, especially Nguyễn Huỳnh Minh Nhật, for trusting me with the backend data layer and for working through the architecture with me.
