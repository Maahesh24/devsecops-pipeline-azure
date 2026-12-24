# 🛡️ DevSecOps Pipeline for Azure

> Shift-left security gates in CI: **TruffleHog** (secrets) → **TFLint + tfsec** (Terraform) → **SonarQube** (code quality/SAST) → only then build & deploy to Azure.

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)

## 🗺️ Pipeline Flow
```mermaid
flowchart LR
    A[Push / PR] --> B[TruffleHog secret scan]
    B --> C[TFLint]
    C --> D[tfsec IaC scan]
    D --> E[SonarQube analysis + Quality Gate]
    E -->|pass| F[Build / Terraform plan]
    E -->|fail| X[Block merge]
    B -->|secret found| X
```

## 🛠️ Tech Stack
GitHub Actions · SonarQube · tfsec · TFLint (azurerm ruleset) · TruffleHog · Terraform / Azure

## ✨ Features
- Secret scanning on every push/PR — fails on verified secrets
- Terraform linting (`.tflint.hcl`) + tfsec checks for public storage, open NSGs, missing encryption
- SonarQube Quality Gate blocks merge on bugs/vulnerabilities/coverage
- SARIF-friendly outputs for GitHub code scanning (where enabled)
- No secrets in repo — `SONAR_TOKEN` / `SONAR_HOST_URL` from GitHub secrets

## 📁 Structure
```text
.github/workflows/devsecops.yml
.tflint.hcl
sonar-project.properties
terraform/            # sample IaC scanned by tfsec/TFLint
```

## ▶️ How to Run
1. Run SonarQube (Docker: `docker run -d -p 9000:9000 sonarqube:lts-community`) or use SonarCloud.
2. Add GitHub secrets `SONAR_TOKEN`, `SONAR_HOST_URL`.
3. Push / open a PR — watch each gate in the **Actions** tab.
4. Local: `tflint --init && tflint`, `tfsec terraform/`, `trufflehog git file://. --only-verified`

> ⚠️ Portfolio project — scanners run in CI; no Azure resources are deployed by this repo.

## 🎯 Interview Talking Points
- Shift-left: SAST vs IaC scanning vs secret scanning — different failure modes
- Quality gates as merge blockers; tuning false positives with documented suppressions
- Why secret scanning must cover git history, and rotate — not just delete — a leaked secret
- Least-privilege pipeline identity and OIDC for the deploy stage after gates pass

## 👤 Author
**Mahesh Potdar** — Azure DevOps Engineer · [GitHub](https://github.com/Maahesh24)
