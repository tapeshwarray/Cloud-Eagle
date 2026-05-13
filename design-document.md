
# CloudEagle DevOps Assignment

# Part 1 – Deployment & CI/CD Design

## Application Overview

Application Name: sync-service  
Framework: Spring Boot  
Database: MongoDB  
Hosting: GCP  
CI/CD Tool: Jenkins  
Environments:
- QA
- Staging
- Production

---

# 1. Branching Strategy

## Branch Model

| Branch | Purpose | Environment |
|---|---|---|
| feature/* | Feature development | PR Validation |
| develop | Integration branch | QA |
| staging | Pre-production testing | Staging |
| main | Stable production code | Production |

## Deployment Flow

feature/* -> Pull Request -> develop -> staging -> main

## Preventing Accidental Production Deployments

The following controls are implemented:

- Protected `main` branch
- Mandatory Pull Request reviews
- Jenkins manual approval before production deployment
- Separate production credentials
- Restricted IAM roles for production deployment
- Production deployment allowed only from `main`

---

# 2. Jenkins CI/CD Pipeline

## Pipeline Stages

1. Checkout Source Code
2. Maven Build
3. Unit Testing
4. Static Code Analysis (SonarQube)
5. Security Scan
6. Docker Image Build
7. Push Image to Artifact Registry
8. Deploy to Environment
9. Smoke Testing
10. Rollback if failure occurs

---

## PR Workflow

When a Pull Request is created:

- Code checkout
- Build validation
- Unit testing
- SonarQube analysis
- Security scan
- No deployment

Purpose:
- Early validation
- Prevent broken code merge

---

## Merge Workflow

### Merge into develop
- Deploy automatically to QA

### Merge into staging
- Deploy automatically to Staging

### Merge into main
- Manual approval required
- Deploy to Production

---

## Rollback Strategy

Rollback approach:
- Store previous Docker image versions
- Use health checks after deployment
- If deployment fails:
  - Rollback to previous stable image
- Automated Jenkins rollback stage

---

# 3. Configuration Management

## Environment-Specific Configuration

Separate Spring profiles:

- application-qa.yml
- application-staging.yml
- application-prod.yml

## Configuration Storage

| Type | Storage |
|---|---|
| Non-sensitive configs | Git repository |
| Secrets | GCP Secret Manager |

---

## Secrets Handling

Secrets include:
- MongoDB credentials
- API keys
- JWT secrets

Approach:
- GCP Secret Manager
- Jenkins Credentials Store
- Never hardcode secrets in Git

---

# 4. Deployment Strategy

## Selected Strategy: Rolling Deployment

### Why Rolling Deployment?

| Strategy | Reason |
|---|---|
| Rolling | Minimal downtime and lower cost |
| Blue/Green | Higher infrastructure cost |
| Recreate | Causes downtime |

Rolling deployment is best for startup constraints because:
- Cost efficient
- Easy rollback
- Minimal downtime
- Supported natively in Kubernetes

---

## Zero/Minimal Downtime

Achieved using:
- Multiple replicas
- Readiness probes
- Health checks
- Rolling updates
- Load balancing

---

# Part 2 – Infrastructure Design

# 1. Compute Choice

## Recommended Platform: GKE

### Why GKE?

| Feature | Benefit |
|---|---|
| Auto Scaling | Dynamically scale pods |
| Self Healing | Restart failed containers |
| Rolling Updates | Minimal downtime |
| Managed Kubernetes | Reduced operational overhead |

### Why not Compute Engine?

- More manual maintenance
- No native orchestration
- Scaling complexity

### Why not Cloud Run?

- Better suited for simpler stateless workloads
- Less control over networking and runtime

---

# 2. MongoDB Hosting

## Recommended: MongoDB Atlas

Benefits:
- Managed service
- Automated backups
- High availability
- Auto scaling
- Lower operational effort

Alternative:
- Self-hosted MongoDB Replica Set on Compute Engine

---

# 3. Networking

## VPC Design

- Separate VPC for environments
- Private GKE nodes
- Controlled ingress access

## Ingress

Use:
- GCP HTTP(S) Load Balancer
- TLS termination
- Domain routing

---

# 4. Secrets & IAM

## Secrets

Use:
- GCP Secret Manager

## IAM Best Practices

- Least privilege access
- Separate service accounts
- Separate production permissions
- Jenkins deploy-only roles

---

# 5. Logging & Monitoring

## Logging

- GCP Cloud Logging

## Monitoring

- Prometheus
- Grafana
- GCP Cloud Monitoring

Metrics:
- CPU
- Memory
- Error rate
- Request latency

Alerts:
- Pod crash
- High latency
- High CPU usage

---

# Final Recommended Stack

| Component | Technology |
|---|---|
| CI/CD | Jenkins |
| Containerization | Docker |
| Orchestration | GKE |
| Registry | Artifact Registry |
| Secrets | GCP Secret Manager |
| Monitoring | Prometheus + Grafana |
| Logging | Cloud Logging |
| Database | MongoDB Atlas |

