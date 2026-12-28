# AWS FinSecure DevSecOps Platform

[![AWS](https://shields.io)](https://amazon.com)
[![Terraform](https://shields.io)](https://terraform.io)
[![Kubernetes](https://shields.io)](https://kubernetes.io)
[![CI/CD](https://shields.io)](https://github.com)
[![Security](https://shields.io)](https://sonarsource.com)
[![Java](https://shields.io)](https://spring.io)
[![License: MIT](https://shields.io)](LICENSE)

An end-to-end automated **DevSecOps delivery platform on AWS** designed for a containerized **Java Spring Boot & PostgreSQL** banking microservice. This project demonstrates enterprise-grade application delivery, shift-left security gates, Infrastructure as Code (IaC), event-driven incident automation, and centralized observability.

---

## Architecture Overview

![AWS FinSecure DevSecOps Architecture](docs/architecture.png)

---

## Key Engineering & Governance Capabilities

* **Shift-Left Quality & Security Gates:** Automated **SonarQube** static code analysis (SAST with a strict `>80%` unit test coverage threshold) and **Trivy** container vulnerability scanning halt non-compliant builds before artifacts reach the registry.
* **Keyless OIDC Authentication:** CI/CD runners authenticate to AWS using **OpenID Connect (OIDC)** and short-lived IAM roles rather than static long-lived AWS access keys.
* **Modular Infrastructure as Code (IaC):** Provisioned multi-tier AWS networking (**VPC** with isolated Public and Private subnets), **Amazon EKS**, **Amazon RDS (PostgreSQL)**, **Amazon ECR**, and **AWS Secrets Manager** using **Terraform** and **Ansible**.
* **Hardened Container Delivery:** Multi-stage Docker builds running as an unprivileged **non-root user**, deployed to Kubernetes via **Helm** with rolling updates and readiness/liveness probes.
* **Event-Driven Incident Automation:** A **Python** webhook service listens for failed security gates or pipeline errors and automatically dispatches structured alerts to **Jira / Slack**.
* **Centralized Observability & Runbooks:** Application and audit logs stream to an **ELK Stack (Elasticsearch, Logstash, Kibana)**, backed by documented security controls and production rollback runbooks.

---

## Repository Structure

```text
aws-finsecure-devsecops-platform/
├── .github/workflows/          # CI/CD pipeline workflows (GitHub Actions / Jenkinsfile)
├── app/                        # Java Spring Boot Transaction & Ledger microservice + Dockerfile
├── infrastructure/
│   ├── terraform/              # Modular AWS IaC (VPC, EKS, RDS, ECR, IAM OIDC)
│   └── ansible/                # Configuration management playbooks for build runners
├── k8s-helm/                   # Kubernetes manifests and Helm charts for EKS deployment
├── automation-scripts/         # Python webhook handler for Jira/Slack gate-failure alerts
├── observability/              # ELK Stack pipelines and monitoring configurations
├── docs/                       # Architecture diagrams (.drawio/.png), security controls, runbooks
│   ├── architecture.drawio
│   ├── architecture.png
│   ├── SECURITY_CONTROLS.md
│   └── RUNBOOK.md
├── LICENSE
└── README.md
```

---

## Quick Start & Implementation Roadmap

1. **Application & Containerization (`app/`):** Build and test the Java Spring Boot REST API locally using Maven and Docker Compose.
2. **Shift-Left CI/CD Pipeline (`.github/workflows/`):** Run automated JUnit tests, SonarQube quality gates, and Trivy container scans on every pull request.
3. **AWS Infrastructure Provisioning (`infrastructure/terraform/`):** Deploy VPC, EKS, RDS PostgreSQL, and ECR in `ap-south-1` (Mumbai) via Terraform.
4. **Kubernetes Deployment (`k8s-helm/`):** Deploy the hardened microservice container to EKS using Helm.
5. **Automation & Observability (`automation-scripts/` & `observability/`):** Enable Python failure webhooks and ELK log aggregation.

---

## Governance & Operational Documentation

* [Architecture Source File (draw.io)](docs/architecture.drawio)
* [Security Controls & Compliance Matrix](docs/SECURITY_CONTROLS.md) *(Coming in Phase 4)*
* [Production Incident & Rollback Runbook](docs/RUNBOOK.md) *(Coming in Phase 4)*
