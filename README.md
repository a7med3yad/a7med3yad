<h1 align="center">Ahmed Ibrahim Ayad</h1>

<p align="center">
  <strong>Software Engineer — Backend, Cloud & Applied AI</strong><br>
  Alexandria, Egypt · AWS Certified Cloud Practitioner
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ahmedabouayad/">
    <img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn">
  </a>
  <a href="mailto:ahmed.ibrahim01974@gmail.com">
    <img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email">
  </a>
  <a href="https://codeforces.com/profile/Abou_3yad">
    <img src="https://img.shields.io/badge/Codeforces-0d1117?style=for-the-badge&logo=codeforces&logoColor=1F8ACB" alt="Codeforces">
  </a>
  <a href="https://leetcode.com/u/a7med3yad/">
    <img src="https://img.shields.io/badge/LeetCode-0d1117?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode">
  </a>
</p>

---

## About

Software engineer focused on **secure backend systems, AWS infrastructure as code, and applied AI**. I build ASP.NET Core APIs with Clean Architecture, define cloud environments in Terraform, and am extending that foundation into LLM applications and event-driven systems.

- Backend engineer on an enterprise HR management system at **Control Union** (C#, ASP.NET Core)
- Built secured APIs (JWT, OAuth 2.0, RBAC, AES-256) and AWS stacks with private databases and SSM-only server access
- B.Sc. in Computer and Data Science, **Alexandria University** (expected Jun 2027)
- Currently training in Generative AI and Agentic AI through **DEPI** and building *The Analyst*, an LLM-based PDF analysis app

---

## Experience

**Software Engineer, Backend — Control Union** · *Jul 2026 – Present*
- Develop backend functionality for an enterprise HR management system using C# and ASP.NET Core.
- Translate business requirements into application features, APIs, and database integration.
- Work across Clean Architecture layers, automated testing, and deployment on AWS Lightsail.

**Generative AI & Agentic AI Trainee — Digital Egypt Pioneers Initiative (DEPI)** · *Jul 2026 – Present*
- Training in LLM API integration, RAG concepts, LangChain, LangGraph, and Hugging Face.
- Building *The Analyst* as a graduation project (in progress).

**Cloud Engineer Intern — National Telecommunication Institute (NTI)** · *Nov 2025 – Dec 2025*
- Built AWS labs covering IAM, EC2, S3, RDS, and VPC networking with public/private subnets, route tables, and security groups.
- Applied least-privilege IAM policies and defined infrastructure as code with Terraform.

**Software Engineer Intern, Backend & DevOps — DEPI** · *Jun 2025 – Dec 2025*
- Completed a seven-month ASP.NET full-stack program (C#, EF Core, SQL Server, Clean Architecture, AWS deployment).
- Delivered 20+ REST endpoints secured with JWT and role-based access control for three user roles.
- Created GitHub Actions CI/CD workflows for three environments.
- Largest contributor to **Cartify** (183 of 303 commits) in a six-person team.

**Software Engineer Intern — Alexandria Petroleum Company** · *Summer 2025*
- Built and maintained RESTful APIs and worked on SQL Server schemas for internal enterprise workflows.

**Technical Mentor (Freelance)** · *Oct 2024 – Present*
- Mentored 50+ students in backend development, algorithms, statistics, and data science fundamentals.
- Reviewed 100+ assignments with feedback on code quality and design.

---

## Technical Skills

| Area | Technologies |
|---|---|
| **Languages** | C#, Python, Java, C++, SQL, JavaScript, TypeScript |
| **Backend** | ASP.NET Core, Web API, Entity Framework Core, REST design, FastAPI, LINQ |
| **Architecture** | Clean / Onion Architecture, CQRS, MediatR, SOLID, Repository, Unit of Work, Strategy |
| **Cloud & DevOps** | AWS (EC2, S3, RDS, VPC, IAM, Route 53, SSM, Cognito, CloudWatch, Lightsail), Terraform, Docker, GitHub Actions, Linux, Nginx |
| **Data & Streaming** | Apache Kafka, Spark Structured Streaming, MQTT, Pandas, NumPy |
| **Databases** | SQL Server, PostgreSQL, MySQL, query optimization |
| **Security** | JWT, OAuth 2.0, RBAC, AES-256, email OTP |
| **Frontend** | React, TypeScript, Vite, React Query, Tailwind CSS |
| **ML / GenAI** | scikit-learn, PyTorch, Groq API · *studying:* RAG, LangChain, LangGraph, Hugging Face |

---

## Selected Projects

### BlindIdea — Anonymous Team Collaboration Platform
Teams share and rate ideas anonymously to reduce bias in evaluation.
- 30+ endpoint ASP.NET Core API in a four-layer Clean Architecture; JWT (15-min access / 7-day refresh), email OTP with rate limiting, Google and GitHub OAuth 2.0.
- Idea content encrypted with AES-256 (random IV per message); author IDs excluded from every API response.
- AWS stack in Terraform (29 resource blocks): VPC, NAT gateway, EC2 behind Nginx, SQL Server on private RDS, S3 hosting, Route 53, SSM-based admin access with no open SSH port.
- **Stack:** ASP.NET Core 10 · SQL Server · React · TypeScript · AWS · Terraform · Nginx
- [Repository](https://github.com/a7med3yad)

### Cartify — Multi-Vendor E-Commerce Platform
Marketplace backend for customers, merchants, and admins, built with a six-person team.
- 90+ REST endpoints across 15 controllers and 20+ EF Core entities; JWT and role-based authorization.
- Multi-vendor product, variant, and inventory modeling; API in a public subnet and database in a private subnet.
- **Stack:** ASP.NET Core 9 · SQL Server · AWS (EC2, RDS, S3, VPC)

### Kafka & Spark E-Commerce Streaming Workshop
Order events streamed end to end through Kafka and Spark.
- API persists orders to SQL Server and publishes to Kafka; a Spark Structured Streaming consumer processes events and posts results back.
- Orchestrated with Docker Compose; JWT, OTP, and refresh tokens; Next.js dashboard.
- **Stack:** ASP.NET Core 10 · Kafka · Spark · Next.js · Docker Compose

### LMS — Role-Based Learning Management Backend
- 80+ endpoints across 11 controllers and 15 entities covering courses, assignments, exams, and enrollments.
- Email OTP, JWT refresh tokens, Google and Facebook OAuth, role-based authorization.
- **Stack:** ASP.NET Core · EF Core · SQL Server · [Repository](https://github.com/a7med3yad/LMS)

### The Analyst — LLM Document Analysis *(in progress)*
- Accepts uploaded PDFs and analyzes their content with LLMs through the Groq API; exploring Qwen models next.
- **Stack:** Python · Groq API

### FoodHub · OncoPredict
- **FoodHub:** 50+ endpoints, AWS Cognito authentication, S3 image storage, centralized exception-handling middleware (ASP.NET Core, MySQL).
- **OncoPredict:** compared logistic regression, KNN, SVM, and a PyTorch network for tumor classification, prioritizing low false negatives; Streamlit app (Python).

---

## Research

- **Framework Integration and Wound-Image Evaluation for Multimodal Pre-Hospital Decision Support** — Alexandria University, research contributor (certificate awarded).
- **Comparative Study of User-Centred Design in University Academic Portals** — co-author; interviews, a 50-participant survey, heuristic evaluation, and SUS benchmarking across three portals.

---

## Education & Certifications

- **B.Sc. Computer and Data Science** — Alexandria University (Oct 2023 – Expected Jun 2027)
- **AWS Certified Cloud Practitioner** — issued Feb 2026, valid to Feb 2029

## Competitive Programming

- 2nd place, final round — Egyptian Olympiad in Computational Science (EOCS) 2025
- 10th among ~70 teams in an ECPC edition; 13th in another

---

## Currently Exploring

Agentic AI and RAG systems · Kafka-based event-driven design · Kubernetes and microservices

---

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=a7med3yad&show_icons=true&hide_border=true&theme=github_dark&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9" alt="GitHub Statistics">
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=a7med3yad&layout=compact&theme=github_dark&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&hide_border=true" alt="Top Languages">
</p>
