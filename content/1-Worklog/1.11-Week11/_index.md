
---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Learn about AWS Elastic Beanstalk and web application deployment.
- Explore Docker, Amazon ECR, and Amazon ECS.
- Complete the main features of the CoupleLife AI project.
- Design the AWS architecture, estimate costs, and deploy the system.
- Complete the CI/CD pipeline, test the application, and monitor operational costs.
- Finalize the Proposal and Workshop documentation.

### Tasks to Complete This Week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Learn about Elastic Beanstalk, Application, Environment, and Platform. Review the source code and deployment status of the LoveSpot project. | 23/11/2026 | 23/11/2026 | [AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html), Source code |
| Tuesday | Learn about Docker Images, Containers, Amazon ECR, ECS, Clusters, Task Definitions, Services, and Fargate. | 24/11/2026 | 24/11/2026 | [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html), [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) |
| Wednesday | **Project development:** Complete the CoupleLife AI version, configure the AI Service, improve the user interface, and test location recommendation and itinerary planning features. | 25/11/2026 | 25/11/2026 | CoupleLife AI source code, Groq API, OSRM |
| Thursday | **Project development:** Review and refine the AWS architecture. Identify the required services, network configuration, compute resources, and database. | 26/11/2026 | 26/11/2026 | Draw.io, AWS architecture documentation |
| Friday | **Project development:** Review and clean up old AWS resources, estimate costs, configure budgets, and deploy the CoupleLife AI infrastructure on AWS. | 27/11/2026 | 27/11/2026 | [AWS Pricing Calculator](https://calculator.aws/), AWS Management Console |
| Saturday | **Project development:** Complete the CI/CD pipeline using GitHub Actions, configure Gmail SMTP in Secrets Manager, deploy the updated version, and verify system health. | 28/11/2026 | 28/11/2026 | GitHub Actions, AWS Secrets Manager, CloudWatch |
| Sunday | **Project development:** Test the forgot password feature using email OTP, review the architecture diagram, and finalize the Proposal, Workshop, and project summary. | 29/11/2026 | 29/11/2026 | CoupleLife AI website, Draw.io, Workshop documentation |

### Week 11 Results:

**AWS Knowledge:**

- Understood the differences between Docker Images and Containers and the roles of Amazon ECR and Amazon ECS.
- Learned how to organize VPCs, Public Subnets, Private Subnets, and NAT Gateways.
- Understood how ALB, Auto Scaling Groups, and RDS Multi-AZ work together to improve system availability.
- Understood the OIDC authentication mechanism between GitHub Actions and AWS.
- Learned how to estimate costs, monitor AWS spending, and configure budget alerts.

**CoupleLife AI Project Activities:**

- Completed and deployed the application in the AWS Singapore Region.
- Deployed two EC2 instances across two Availability Zones, using ALB and Amazon RDS PostgreSQL Multi-AZ.
- Delivered the frontend through Amazon S3 and CloudFront.
- Completed the automated CI/CD pipeline using GitHub Actions.
- Configured Gmail SMTP and tested email OTP delivery for password recovery.
- Finalized the AWS architecture diagram and deployment documentation.
- Estimated an operational cost of approximately 103 USD for 14 days.
- Reviewed and finalized the Proposal, Workshop, and project summary.

**Challenges and Solutions:**

- Encountered OIDC authentication, AWS permission, and Docker image update issues during CI/CD execution. Reviewed the configuration, adjusted IAM permissions, and updated the deployment workflow.
- Experienced difficulties testing email OTP due to unregistered or invalid email addresses. Verified user accounts and tested with valid email addresses.
- NAT Gateways accounted for a significant portion of the estimated costs. Used an S3 Gateway Endpoint and monitored expenses regularly to minimize unexpected charges.
- The architecture diagram required several revisions to accurately reflect the AWS resources used in the deployment.
- Continued system monitoring and timely resource cleanup are necessary after the operational period ends.
