
---
title: "Project Proposal"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# CoupleLife AI – Intelligent Couple Activity Discovery & Itinerary Planning Platform

## 2.1. Proposal Overview

CoupleLife AI is a platform designed to help couples discover places, choose activities, and plan outings in Ho Chi Minh City. The system combines location data, routing services, and artificial intelligence to provide recommendations based on users' preferences, available time, and budget.

**Main Features**

- **Place Discovery:** Search, normalize, and rank Points of Interest (POIs) based on preferences, categories, and trip purposes.
- **Route-Based Place Discovery:** Recommend suitable stops along the route between an origin and a destination.
- **Itinerary Planning and Optimization:** Add, remove, and reorder stops, optimize travel order, and preserve the original starting point and destination.
- **Time and Budget Management:** Check opening hours, estimated costs, and detect scheduling conflicts.
- **AI Assistance:** Suggest itinerary adjustments based on candidate location data provided by the system.
- **Account Management:** Authenticate users, save itineraries, and support password recovery through email OTP.

The application is built using React, Vite, and FastAPI, with PostgreSQL for data storage, and is deployed on AWS infrastructure in the Singapore Region.

## 2.2. Problem Statement

- Location information is scattered across maps, social media, and review platforms, making it time-consuming for users to search for and compare places.
- Choosing places that match personal preferences, trip purposes, and travel routes can be challenging.
- Travel distances, transportation time, opening hours, and budgets often need to be checked manually.
- AI tools may recommend places that do not exist or are unsuitable for the actual travel route.

CoupleLife AI brings place discovery, routing, and itinerary planning together in a single interface, helping users reduce preparation time and adjust their plans more easily.

## 2.3. Objectives and Scope

**Objectives**

- Develop a web application that supports place discovery and itinerary planning based on couples' needs.
- Combine real-world location data, routing services, and AI to improve recommendation quality.
- Deploy highly available AWS infrastructure with network segmentation and user data protection.
- Automate application testing, deployment, and monitoring while keeping operating costs within a budget of USD 120 for 14 days.

**Project Scope**

The project focuses on locations in Ho Chi Minh City, including POI search, itinerary planning, multi-stop routing, time and budget validation, user authentication, and password recovery.

The infrastructure includes the Frontend, Backend, AI Service, database, and CI/CD pipeline deployed on AWS.

In the long term, the system can expand its location data to other regions, introduce more personalized features, and support trip history management.

## 2.4. AWS Solution Architecture

The system uses a three-tier VPC architecture consisting of Public, Private Application, and Private Database layers, with six subnets across two Availability Zones in the Singapore Region (`ap-southeast-1`).

![CoupleLife AI AWS Architecture](./image/couplelife-aws-architecture.png)

| Architecture Layer | Services and Responsibilities |
|---|---|
| Content Delivery and Security | CloudFront delivers the frontend over HTTPS, AWS WAF provides edge protection, and a private S3 bucket stores static content accessed through Origin Access Control (OAC). The website uses the default CloudFront domain name. |
| Application and Load Balancing | CloudFront forwards API requests over HTTP to an Application Load Balancer (ALB). The ALB distributes traffic to two EC2 instances managed by an Auto Scaling Group. Each EC2 instance runs the FastAPI Backend and FastAPI AI Service in Docker containers that communicate through an internal network. |
| Networking and Data | Amazon VPC, Internet Gateway, two NAT Gateways, and an S3 Gateway Endpoint manage network connectivity. Both Backend instances access the same Amazon RDS for PostgreSQL Multi-AZ endpoint, with the standby database supporting synchronization and failover. |
| Deployment and Access Management | GitHub Actions uses IAM OIDC to run tests, push container images to ECR, synchronize S3 content, invalidate CloudFront caches, execute Alembic migrations, and perform rolling deployments through Systems Manager. Secrets Manager manages credentials, while health checks and rollback procedures support safer updates. |
| AI and External Services | Location data comes from OpenStreetMap and internal sources. OSRM provides routing, the Groq API supports language processing, Cloudflare Workers AI (BGE-M3) generates embeddings, and Gmail SMTP sends password recovery OTP emails. |
| Monitoring and Cost Management | CloudWatch monitors the system, SNS delivers notifications, CloudTrail Event History supports AWS API activity review, and AWS Budgets and Cost Explorer track spending. |

**AWS Well-Architected Framework**

| Pillar | Application in the Design |
|---|---|
| Operational Excellence | CI/CD, CloudWatch monitoring, rolling deployments, and rollback procedures. |
| Security | Private subnets, AWS WAF, S3 OAC, IAM OIDC, Secrets Manager, and HTTPS at CloudFront. |
| Reliability | Two Availability Zones, ALB health checks, an Auto Scaling Group, and Amazon RDS Multi-AZ. |
| Performance Efficiency | CloudFront CDN, load balancing, and external AI APIs. |
| Cost Optimization | AWS Budgets, AWS Pricing Calculator, S3 Gateway Endpoint, and resource cleanup. |
| Sustainability | Running two containers on shared EC2 instances, selecting resources based on actual needs, and releasing unused resources. |

## 2.5. Implementation Plan and Roadmap

The project is developed and tested in the local environment before being deployed to AWS. The implementation phases are organized as follows:

| Phase | Implementation Details |
|---|---|
| Phase 1 – Backend Safety & Configuration | Isolate the test database, standardize the SECRET_KEY, and configure the AI provider. |
| Phase 2 – Routing & Application Integration | Investigate POI data and Google Maps integration, resolve data integrity issues, improve navigation links, standardize origin/destination coordinates (A/B), and integrate the Routing API with the Frontend. |
| Task 2.8 – Route-Based Itinerary Planning | Integrate the Routing Engine, discover and rank POIs along routes, manage stops, implement multi-waypoint routing, validate time and budget constraints, and refine itineraries using AI. |
| Phase 3 – Route-Based POI Discovery Foundation | Complete route-based POI discovery, category filtering, deduplication, and Top 50 POI validation. Synchronize the map, search results, and selected stops; handle changes to origin/destination, route recalculation, and prevent outdated requests from overwriting newer results. |
| Phase 4 – Google Places Identity Resolution | Review the architecture, define specifications, integrate server-side place identification using Place IDs and matching, and perform verification and testing. |
| Phase 5 – Hybrid POI Intelligence & Ranking | Normalize categories, evaluate relevance to trip purposes, validate opening hours and budgets, and perform regression testing for ranking and itinerary planning. |
| Phase 6 – Itinerary Optimization | Support stop reordering using drag-and-drop or keyboard controls; apply Two-Opt optimization and route-based ordering while preserving A/B; implement multi-waypoint routing, conflict detection, acceptance or rejection of suggestions, map synchronization, and revision control. |
| Testing and Security | Perform end-to-end testing, input validation, external provider failure testing, and build verification; finalize production configuration, secrets management, logging, JWT/session authentication, PostgreSQL integration, and Alembic migrations. |
| AWS Deployment and Validation | Package applications with Docker, configure VPC, EC2, RDS, and supporting AWS services; complete CI/CD, email OTP functionality, real-world operational testing, and budget monitoring. |
| Operations and Project Closure | Operate the system for 14 days, monitor application health and costs, back up necessary data, and clean up AWS resources. |

**Technologies Used:** React, Vite, TypeScript (Frontend); Python, FastAPI, Pydantic, REST APIs (Backend and AI Service); PostgreSQL and Alembic (data); OpenStreetMap, Overpass API, OSRM, GeoJSON, and Google Places Identity Resolution (location data and routing during development); Groq API, Cloudflare Workers AI, and Gmail SMTP; Docker, AWS, and GitHub Actions (deployment).

## 2.6. Budget and Cost Estimation

![AWS Cost Estimation](./image/caculate.png)

The cost estimate was prepared using AWS Pricing Calculator for the Singapore Region, including two EC2 `t3.small` instances (20 GiB gp3 each), Amazon RDS for PostgreSQL `db.t3.micro` Multi-AZ (20 GiB gp3), two NAT Gateways, and one Application Load Balancer.

The estimate assumes 730 operating hours per month.

| Service | Estimated Cost (USD/month) |
|---|---:|
| VPC, NAT Gateway, and public IPv4 | 101.32 |
| Amazon RDS for PostgreSQL | 46.40 |
| Amazon EC2 and EBS | 42.38 |
| Application Load Balancer | 24.24 |
| AWS WAF | 7.60 |
| AWS Secrets Manager | 1.70 |
| Amazon ECR | 0.10 |
| Amazon S3 | 0.03 |
| Amazon SNS | 0.00 |
| Amazon CloudFront | 0.00 |
| **Total** | **223.77** |

| Budget Plan | Cost (USD) |
|---|---:|
| Estimated cost for 14 days (336 hours) | 103.00 |
| Internal budget | 120.00 |
| Contingency | 17.00 |

[CoupleLife AI Estimate on AWS Pricing Calculator](https://calculator.aws/#/estimate?id=01ec0aee30504f4a008d08d0db765ffb13d06485)

The project is expected to use AWS Promotional Credits with a limit of USD 200, subject to the account's eligibility and conditions.

The estimated costs are calculated before credits and taxes, based on assumed resource configurations and traffic. Actual costs depend on resource usage.

**Cost Optimization Strategies:** Cache static content through CloudFront, reduce NAT Gateway traffic using an S3 Gateway Endpoint, run the Backend and AI Service on shared EC2 instances, and use external AI APIs within their free usage limits.

The architecture retains two NAT Gateways and Amazon RDS Multi-AZ to maintain high availability.

AWS Bills, Cost Explorer, and remaining Credits will be monitored, with AWS Budgets alerts configured at 50%, 80%, and 100% of the budget. Resources will be cleaned up on schedule to avoid unnecessary charges.

## 2.7. Risk Assessment and Mitigation Strategies

| Risk | Impact | Mitigation Strategy |
|---|---|---|
| Missing, inaccurate, or duplicate POI data | High | Normalize, deduplicate, validate, and cross-check location data. |
| Routing or AI API failures, or exceeded quotas | High | Limit requests and timeouts, validate output data, use fallback mechanisms where supported, and notify users when services are unavailable. |
| Itineraries exceeding the budget or containing scheduling conflicts | Medium | Validate constraints and opening hours before applying suggestions. |
| Credential leakage, unauthorized access, or HTTP origin connections | High | Use IAM, Secrets Manager, private subnets, and Backend authentication; restrict origin access and consider HTTPS between CloudFront and the ALB when expanding the system. |
| Server or database failures | High | Deploy across two Availability Zones, use ALB health checks, Auto Scaling Group, Amazon RDS Multi-AZ, and backups; perform failover or data recovery when necessary. |
| Deployment or migration failures | High | Perform testing, verify database schema compatibility, use rolling deployments, and apply appropriate image rollback procedures. |
| Alerts not reaching recipients | Medium | Confirm SNS email subscriptions and verify notification delivery. |
| AWS costs exceeding the budget | High | Monitor costs daily, configure budget alerts, back up necessary data, and clean up resources on schedule. |

**Expected Outcomes:** Complete an application that supports place discovery and itinerary planning based on real-world data; operate it on highly available Multi-AZ AWS infrastructure with CI/CD, monitoring, and cost management.

The separation of the Frontend, Backend, and AI Service provides a foundation for easier maintenance and future expansion of personalized features.
