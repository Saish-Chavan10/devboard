# DevBoard — End-to-End DevSecOps CI/CD Pipeline

An end-to-end **Shift-Left DevSecOps CI/CD pipeline** built with **GitHub Actions** for a full-stack **Go + Node.js (React/Vite) + PostgreSQL** application. Every push to `main` runs parallel matrix builds, secret scanning, dependency vulnerability audits, Dockerfile linting, container image hardening & scanning, SAST, gated Docker Hub publishing, automated EC2 deployment via a self-hosted runner, and post-deployment DAST.

> **Cloud Cost Note:** Deployed on-demand via an AWS EC2 self-hosted runner (`docker compose`); the EC2 instance is stopped when idle to keep cloud costs at zero. Full verified pipeline logs, artifacts, and live execution screenshots are documented below.

---

## DevSecOps Pipeline Architecture

```mermaid
flowchart TD
    A["Git Push to main (devSecOps.yml)"] --> B["Parallel Security & Quality Stage"]
    B --> B1["Gitleaks Secret Scan (SARIF Artifact)"]
    B --> B2["Dependency Audit (govulncheck + npm audit)"]
    B --> B3["Code Quality & Tests (Matrix: Go + Node.js/Vite)"]
    B --> B4["Docker Lint & Image Scan (Matrix: Hadolint + Trivy)"]
    B --> B5["SonarQube SAST (Quality Gate on EC2)"]
    B1 & B2 & B3 & B4 & B5 --> C["Gated Docker Build & Push (strategy.matrix -> Docker Hub)"]
    C --> D["CD Deploy on AWS EC2 Self-Hosted Runner (Docker Compose)"]
    D --> E["Post-Deploy DAST (OWASP ZAP Baseline Scan)"]
```

---

## Verified Pipeline Metrics

| Stage / Tool | Scope | Verified Result |
| :--- | :--- | :--- |
| **End-to-End Workflow (`devSecOps.yml`)** | Full CI + Security + CD + DAST | **Success in 2m 41s** (4 artifacts uploaded) |
| **Parallel Matrix CI (`strategy.matrix`)** | Go backend + Node.js/Vite frontend | **~20s reduction** in CI execution time |
| **Gitleaks (`v8.24.3`)** | Commit secret scanning | **0 leaks detected** (`gitleaks-results.sarif.zip`) |
| **`govulncheck` & `npm audit`** | Go & Node.js dependency CVEs | **6 Go CVEs flagged** (14-day artifact); **399 npm packages audited, 0 vulns** |
| **Hadolint + Trivy** | Dockerfile lint & container CVE scan | Hardened with **multi-stage / distroless** Dockerfiles |
| **SonarQube SAST** | Static code & security analysis | **Quality Gate Passed** (Reliability, Security & Maintainability: **A**) |
| **AWS EC2 Self-Hosted Runner** | Automated `docker compose` deploy | **Deployed in 23s** (Frontend, Go Backend, Postgres 16) |
| **OWASP ZAP Baseline Scan** | Live post-deploy DAST (`:8080`) | **62 PASS, 0 FAIL, 9 WARN** (`zap_scan.zip`) |

---

## Pipeline Stages (`devSecOps.yml`)

1. **Code Quality & Unit Tests (`Code-Quality`, `Code-Test`):** Runs parallel frontend (Node.js/Vite + Testing Library) and Go backend checks.
2. **Secret Scanning (`secret-scanning`):** Executes Gitleaks to catch leaked credentials/tokens and uploads the SARIF report as an artifact.
3. **Dependency Vulnerability Scanning (`dependency-Scan-checks`):** Runs `golang/govulncheck-action@v1` (with `continue-on-error: true` and 14-day artifact retention via `actions/upload-artifact@v4`) alongside `npm audit`.
4. **Container Security (`docker-lint-checks`):** Runs matrix-based **Hadolint** Dockerfile linting and **Trivy** container vulnerability scanning before any image is pushed.
5. **SAST (`SonarQube`):** Scans source code against a self-hosted SonarQube server on EC2 and verifies the Quality Gate.
6. **Gated Image Publishing (`push-to-docker-hub`):** Builds and pushes `stranger1052/devboard-fe-main:latest` and `stranger1052/devboard-backend-main:latest` using `strategy.matrix` only after upstream security checks pass (`needs`).
7. **Continuous Deployment (`Deploy`):** Triggers the AWS EC2 self-hosted GitHub Actions runner (`v2.338.2`) to pull the latest images and deploy the stack (`devboard-frontend`, `devboard-backend`, `postgres:16-alpine`) via Docker Compose.
8. **Dynamic Application Security Testing (`DAST`):** Runs an **OWASP ZAP Baseline Scan** against the live deployed EC2 application and archives the report (`zap_scan.zip`).

---

## Proof of Execution

### 1. Full Green DevSecOps Pipeline (`main` — 2m 41s)
[screenshots/01-devsecops-pipeline-graph.png]

### 2. Gitleaks Secret Scanning & SARIF Artifact Upload
[screenshots/02-vuln-and-trivy-scan.webp]

### 3. SonarQube SAST — Quality Gate Passed (All A Ratings)
[screenshots/03-sonarqube-quality-gate.png]

### 4. OWASP ZAP Post-Deployment DAST Scan (62 PASS / 0 FAIL)
[screenshots/04-owasp-zap-dast-report.webp]

### 5. Live DevBoard Application Deployed on AWS EC2
[screenshots/05-dockerhub-and-ec2-app.webp]

### 6. AWS EC2 Containers (`docker ps`) & Self-Hosted GitHub Runner
[screenshots/06-ec2-runner-and-containers.png]

---

## Tech Stack

- **CI/CD & Automation:** GitHub Actions (`strategy.matrix`, `needs`, Artifacts, Self-Hosted Runner)
- **DevSecOps Tools:** Gitleaks, `govulncheck`, `npm audit`, Hadolint, Trivy, SonarQube, OWASP ZAP
- **Containers & Cloud:** Docker, Multi-Stage/Distroless Dockerfiles, Docker Compose, Docker Hub, AWS EC2
- **Application Stack:** Go (Backend), Node.js / React / Vite (Frontend), PostgreSQL 16

---

## Author

**Saish Chavan** — DevOps & Cloud Engineer  
[LinkedIn](https://linkedin.com/in/saish-chavan) | [GitHub](https://github.com/Saish-Chavan10)