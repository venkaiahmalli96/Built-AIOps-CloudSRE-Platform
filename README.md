# AIOps-CloudSRE Platform

> An end-to-end, production-grade Site Reliability Engineering (SRE) platform built on AWS — featuring microservices architecture, full CI/CD automation, GitOps deployment, real-time monitoring, and AI-powered incident response.

---

## What Is This Project?

This project simulates a **real-world e-commerce platform** the way it is built and operated inside top technology companies. It is not just an app — it is the entire ecosystem around the app:

- How the app is **built** (microservices)
- How it is **containerized** (Docker)
- How it is **deployed** (Kubernetes on AWS)
- How it is **automated** (CI/CD pipelines)
- How it is **monitored** (Prometheus + Grafana)
- How **incidents are investigated** (AI Agent using AWS Bedrock)

Every technology used here is used by companies like Netflix, Uber, Amazon, and Google in their production systems.

---

## Architecture Overview

```
Developer Machine
       |
       | git push
       v
   GitHub Repo
       |
       | triggers
       v
GitHub Actions (CI Pipeline)
  - builds Docker images
  - runs tests
  - pushes images to ECR
       |
       | updates image tags
       v
   Git Repository
       |
       | ArgoCD watches
       v
  AWS EKS Cluster (Kubernetes)
  ┌─────────────────────────────────────────┐
  │                                         │
  │  ┌──────────┐     ┌──────────────────┐  │
  │  │ Frontend │────>│   Auth Service   │  │
  │  │ (React)  │     │  (Login/Signup)  │  │
  │  └──────────┘     └──────────────────┘  │
  │       │                                 │
  │       ├──────────> Product Service      │
  │       ├──────────> Cart Service         │
  │       ├──────────> Order Service        │
  │       ├──────────> Payment Service      │
  │       └──────────> Notification Service │
  │                                         │
  └─────────────────────────────────────────┘
       |                    |
       |                    | logs + metrics
       v                    v
  Prometheus            CloudWatch
  + Grafana             (AWS Logs)
  (Dashboards)               |
                             |
                        AWS Bedrock
                        (Kira AI Agent)
                        - Investigates incidents
                        - Analyzes logs
                        - Finds root cause
```

---

## Technology Stack

### 1. Node.js — Application Runtime
**What it is:** JavaScript runtime that powers all 7 backend microservices.
**What it brings:** Fast, lightweight services that handle thousands of requests per second.
**End result:** Each microservice is an independent Node.js app running in its own container.

---

### 2. React — Frontend Framework
**What it is:** JavaScript library for building user interfaces.
**What it brings:** A fast, interactive web app that users interact with.
**End result:** A fully functional e-commerce frontend that talks to all backend services.

---

### 3. Docker — Containerization
**What it is:** Packages each microservice and all its dependencies into a container.
**What it brings:** "Works on my machine" problem is eliminated — containers run identically everywhere.
**End result:** Each of the 7 services runs in its own isolated container, locally and in the cloud.

---

### 4. Docker Compose — Local Development
**What it is:** Tool that runs all containers together on your laptop with one command.
**What it brings:** Full local development environment without touching the cloud.
**End result:** Run `docker compose up` and the entire platform starts on your machine in minutes.

---

### 5. Kubernetes (AWS EKS) — Container Orchestration
**What it is:** System that manages, scales, and heals containers in production.
**What it brings:** If a container crashes, Kubernetes restarts it automatically. If traffic spikes, it adds more containers.
**End result:** All 7 microservices run on AWS EKS with automatic scaling and self-healing.

---

### 6. Terraform — Infrastructure as Code
**What it is:** Tool that creates AWS infrastructure by writing code instead of clicking in the console.
**What it brings:** Entire AWS environment (VPC, EKS, ECR, etc.) can be created or destroyed with one command.
**End result:** All AWS infrastructure is version-controlled, reproducible, and automated.

---

### 7. GitHub Actions — CI/CD Pipeline
**What it is:** Automation tool built into GitHub that runs tasks when you push code.
**What it brings:** Every code push automatically builds Docker images, runs tests, and pushes to AWS ECR.
**End result:** Zero manual steps from code push to deployment — fully automated pipeline.

---

### 8. ArgoCD — GitOps Deployment
**What it is:** Tool that watches your Git repository and automatically deploys changes to Kubernetes.
**What it brings:** Git becomes the single source of truth — no manual kubectl commands in production.
**End result:** Push to Git = automatic deployment to EKS. Every change is auditable via Git history.

---

### 9. Prometheus — Metrics Collection
**What it is:** Monitoring tool that scrapes metrics from every microservice every 15 seconds.
**What it brings:** Collects data like request rate, error rate, CPU usage, memory usage over time.
**End result:** A complete metrics database of everything happening inside the platform.

---

### 10. Grafana — Monitoring Dashboards
**What it is:** Visualization tool that reads from Prometheus and draws graphs and dashboards.
**What it brings:** Beautiful, real-time dashboards showing the health of every service.
**End result:** One dashboard to see the entire platform health — requests, errors, latency, resources.

---

### 11. AWS CloudWatch — Log Management
**What it is:** AWS service that collects and stores logs from all containers.
**What it brings:** Centralized log storage — search across all 7 services from one place.
**End result:** Every log line from every service is stored in CloudWatch for debugging and auditing.

---

### 12. AWS Bedrock — AIOps AI Agent (Kira)
**What it is:** AWS managed AI service powering the Kira incident response agent.
**What it brings:** AI that automatically investigates incidents by reading logs, metrics, and cluster health.
**End result:** When something breaks, Kira analyzes all the data and tells you the root cause — no manual investigation needed.

---

## Project Services

| Service | Description | Port | Technology |
|---------|-------------|------|------------|
| Frontend | React e-commerce web app | 3000 | React, Nginx |
| Auth Service | User registration and login | 3001 | Node.js, JWT, bcrypt |
| Product Service | Product catalog and search | 3002 | Node.js, PostgreSQL |
| Cart Service | Shopping cart management | 3003 | Node.js, Redis |
| Order Service | Order placement and tracking | 3004 | Node.js, PostgreSQL |
| Payment Service | Payment processing | 3005 | Node.js, Stripe API |
| Notification Service | Email and SMS alerts | 3006 | Node.js, SendGrid |

---

## AWS Infrastructure

| Resource | Purpose |
|----------|---------|
| VPC | Private network across 3 Availability Zones |
| EKS Cluster | Managed Kubernetes control plane |
| EC2 Node Groups | Worker machines running the containers |
| ECR | Private Docker image registry |
| CloudWatch | Centralized log storage |
| Bedrock | AI foundation models for Kira agent |
| IAM Roles | Least-privilege security permissions |
| ALB | Application Load Balancer for public traffic |

---

## Project Stages

| Stage | What We Build | Status |
|-------|--------------|--------|
| Stage 1 | Environment Setup (Git, Docker, AWS CLI, Terraform, kubectl) | ✅ Complete |
| Stage 2 | Project Structure & GitHub Repository | ✅ Complete |
| Stage 3 | Build 7 Microservices with Node.js | 🔄 In Progress |
| Stage 4 | Dockerize all services + Docker Compose local run | ⏳ Pending |
| Stage 5 | GitHub Actions CI/CD Pipeline | ⏳ Pending |
| Stage 6 | Terraform — Provision AWS Infrastructure | ⏳ Pending |
| Stage 7 | Kubernetes Manifests + ArgoCD GitOps | ⏳ Pending |
| Stage 8 | Prometheus + Grafana Monitoring | ⏳ Pending |
| Stage 9 | AIOps — AWS Bedrock Kira Agent | ⏳ Pending |

---

## End Result — What You Get

After completing all stages you will have:

1. **A live public URL** — your e-commerce app running on AWS
2. **A CI/CD pipeline** — push code and it deploys automatically
3. **Real-time dashboards** — Grafana showing live metrics
4. **AI incident response** — Kira investigates and explains failures
5. **A complete GitHub portfolio** — all code, configs, and docs
6. **LinkedIn-worthy project** — real-world SRE skills demonstrated

---

## Interview Talking Points

- *"I deployed a 7-microservice e-commerce platform on AWS EKS using Kubernetes"*
- *"I built a fully automated CI/CD pipeline using GitHub Actions and ArgoCD GitOps"*
- *"I provisioned all AWS infrastructure using Terraform Infrastructure as Code"*
- *"I set up Prometheus and Grafana to monitor request rate, error rate, and latency across all services"*
- *"I integrated an AI agent using AWS Bedrock that automatically investigates and explains production incidents"*

---

## Author

**Venkaiahmalli**
- GitHub: [github.com/venkaiahmalli96](https://github.com/venkaiahmalli96)
- Email: venkaiahmalli96@gmail.com
