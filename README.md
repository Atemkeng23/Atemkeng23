<h1 align="center">Hi, I'm Franck </h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=640&lines=DevOps+engineer;CI%2FCD+%C2%B7+Kubernetes+%C2%B7+Terraform+%C2%B7+Observability;From+commit+to+production+on+Azure+AKS;Every+change+through+a+PR+and+a+green+pipeline" alt="DevOps engineer. CI/CD, Kubernetes, Terraform, observability.">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Based%20in-Milan-0078D4?style=flat-square&logo=googlemaps&logoColor=white" alt="Based in Milan">
  <img src="https://img.shields.io/badge/Focus-DevOps%20%26%20Cloud-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Focus: DevOps and cloud">
  <img src="https://komarev.com/ghpvc/?username=Atemkeng23&style=flat-square&label=Profile%20views&color=7B42BC" alt="Profile views">
</p>

Strong passion for technology and computer science. I work in the open on DevOps topics: CI/CD, containers, Kubernetes, infrastructure as code and observability.

### Featured: DonorLink

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<p>
  <a href="https://github.com/Atemkeng23/donorlink/actions/workflows/ci.yml"><img src="https://github.com/Atemkeng23/donorlink/actions/workflows/ci.yml/badge.svg" alt="DonorLink CI"></a>
  <a href="https://github.com/Atemkeng23/donorlink/actions/workflows/terraform.yml"><img src="https://github.com/Atemkeng23/donorlink/actions/workflows/terraform.yml/badge.svg" alt="DonorLink Terraform"></a>
  <a href="https://github.com/Atemkeng23/donorlink/releases"><img src="https://img.shields.io/github/v/release/Atemkeng23/donorlink?style=flat-square&color=2F81F7" alt="Latest release"></a>
</p>

[**DonorLink**](https://github.com/Atemkeng23/donorlink) ties everything together on a real use case: blood donation centres that must never run out of O-. A FastAPI service with business rules (56-day donation interval, stock levels per blood type), delivered end to end:

- CI with tests, Trivy, SBOM and a cosign-signed image on GHCR
- ⎈ Helm chart with probes, autoscaling and NetworkPolicies
- AKS created with Terraform (Entra ID only, OIDC deploy identity, least privilege)
- Continuous delivery from GitHub Actions with a signature gate and automatic rollback
- Grafana dashboard and Prometheus alerts on blood stock, a runbook, and a Jenkins pipeline
- Deployed on Azure, documented with screenshots and evidence, then destroyed

### DevOps project path

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

Six projects built around one small FastAPI service, each one adding a layer. The badges are live: they show the current state of each pipeline.

| # | Project | What it shows | Pipeline | Release |
|---|---|---|---|---|
| 1 | [task-api-cicd](https://github.com/Atemkeng23/task-api-cicd) | Tests and CI/CD pipelines (GitHub Actions and Azure DevOps) | ![CI](https://github.com/Atemkeng23/task-api-cicd/actions/workflows/ci.yml/badge.svg) | ![release](https://img.shields.io/github/v/release/Atemkeng23/task-api-cicd?style=flat-square&label=) |
| 2 | [task-api-docker](https://github.com/Atemkeng23/task-api-docker) | Slim non-root image, Trivy, GHCR, Prometheus metrics, Jenkinsfile | ![CI](https://github.com/Atemkeng23/task-api-docker/actions/workflows/ci.yml/badge.svg) | ![release](https://img.shields.io/github/v/release/Atemkeng23/task-api-docker?style=flat-square&label=) |
| 3 | [task-api-kubernetes](https://github.com/Atemkeng23/task-api-kubernetes) | Manifests and Helm chart with probes, hardened security context, autoscaling | ![CI](https://github.com/Atemkeng23/task-api-kubernetes/actions/workflows/ci.yml/badge.svg) | ![release](https://img.shields.io/github/v/release/Atemkeng23/task-api-kubernetes?style=flat-square&label=) |
| 4 | [azure-infra-terraform](https://github.com/Atemkeng23/azure-infra-terraform) | Terraform modules, remote state, OIDC to Azure, plan and security scan in CI | ![Terraform](https://github.com/Atemkeng23/azure-infra-terraform/actions/workflows/terraform.yml/badge.svg) | ![release](https://img.shields.io/github/v/release/Atemkeng23/azure-infra-terraform?style=flat-square&label=) |
| 5 | [kubernetes-observability](https://github.com/Atemkeng23/kubernetes-observability) | Prometheus, Grafana, Alertmanager: RED dashboard as code, alerts and SLOs | ![validate](https://github.com/Atemkeng23/kubernetes-observability/actions/workflows/validate.yml/badge.svg) | ![release](https://img.shields.io/github/v/release/Atemkeng23/kubernetes-observability?style=flat-square&label=) |
| 6 | [jenkins-docker-setup](https://github.com/Atemkeng23/jenkins-docker-setup) | Local Jenkins lab with Docker Compose running the pipelines | Jenkins | ![release](https://img.shields.io/github/v/release/Atemkeng23/jenkins-docker-setup?style=flat-square&label=) |

### Tech stack

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

| Area | Stack |
|---|---|
| Languages | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"> <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"> <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge" alt="PowerShell"> <img src="https://img.shields.io/badge/HCL-7B42BC?style=for-the-badge&logo=hashicorp&logoColor=white" alt="HCL"> <img src="https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white" alt="YAML"> <img src="https://img.shields.io/badge/Groovy-4298B8?style=for-the-badge&logo=apachegroovy&logoColor=white" alt="Groovy"> <img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML"> <img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS"> |
| Backend and data | <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/Uvicorn-499848?style=for-the-badge" alt="Uvicorn"> <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic"> <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy"> <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"> <img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"> <img src="https://img.shields.io/badge/Neo4j%20and%20Cypher-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j and Cypher"> |
| Testing and quality | <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright"> <img src="https://img.shields.io/badge/Cucumber%20and%20Gherkin-23D96C?style=for-the-badge&logo=cucumber&logoColor=white" alt="Cucumber and Gherkin"> <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white" alt="k6"> <img src="https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=white" alt="Ruff"> <img src="https://img.shields.io/badge/HTTPX-2F81F7?style=for-the-badge" alt="HTTPX"> |
| Containers | <img src="https://img.shields.io/badge/Docker%20and%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker and Compose"> <img src="https://img.shields.io/badge/GitHub%20Container%20Registry-24292F?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Container Registry"> |
| Kubernetes | <img src="https://img.shields.io/badge/Kubernetes%2C%20kind%2C%20AKS-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes, kind, AKS"> <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm"> <img src="https://img.shields.io/badge/Cilium-F8C517?style=for-the-badge&logo=cilium&logoColor=white" alt="Cilium"> <img src="https://img.shields.io/badge/kubeconform-5A6B7B?style=for-the-badge" alt="kubeconform"> <img src="https://img.shields.io/badge/kubelogin-0078D4?style=for-the-badge" alt="kubelogin"> |
| Cloud and IaC | <img src="https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge" alt="Microsoft Azure"> <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"> <img src="https://img.shields.io/badge/Entra%20ID%20and%20OIDC-F78C40?style=for-the-badge&logo=openid&logoColor=white" alt="Entra ID and OIDC"> |
| CI/CD | <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins"> <img src="https://img.shields.io/badge/Azure%20DevOps%20Pipelines-0078D7?style=for-the-badge" alt="Azure DevOps Pipelines"> <img src="https://img.shields.io/badge/Dependabot-025E8C?style=for-the-badge&logo=dependabot&logoColor=white" alt="Dependabot"> |
| Supply chain security | <img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=trivy&logoColor=white" alt="Trivy"> <img src="https://img.shields.io/badge/cosign%20and%20Sigstore-2E2E2E?style=for-the-badge" alt="cosign and Sigstore"> <img src="https://img.shields.io/badge/CycloneDX%20SBOM-2E5E8C?style=for-the-badge" alt="CycloneDX SBOM"> |
| Observability | <img src="https://img.shields.io/badge/Prometheus%2C%20PromQL%2C%20Alertmanager-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus, PromQL, Alertmanager"> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"> |
| Tools | <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=white" alt="Linux"> <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CCiAgPHN2ZyB3aWR0aD0iNDgiIGhlaWdodD0iNDgiIHZpZXdCb3g9IjAgMCAyNTYgMjU2IiBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiB2ZXJzaW9uPSIxLjEiPgogICAgCiAgICAgICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMCwgMCkiPgogICAgICAgICAgPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNTYiIGhlaWdodD0iMjU2IiBmaWxsPSJub25lIiB2aWV3Qm94PSIwIDAgMjU2IDI1NiI%2BPHJlY3Qgd2lkdGg9IjI1NiIgaGVpZ2h0PSIyNTYiIGZpbGw9IiMyNDI5MzgiIHJ4PSI2MCIvPjxwYXRoIGZpbGw9IiMyNDg5Q0EiIGQ9Ik0zMy43MTU4IDEwMC4yMDhDMzMuNzE1OCAxMDAuMjA4IDI4Ljk4MTQgOTYuNzk1IDM0LjY2MjcgOTIuMjM4MUw0Ny44OTk0IDgwLjQwMkM0Ny44OTk0IDgwLjQwMiA1MS42ODY5IDc2LjQxNzIgNTUuNjkxNSA3OS44ODkxTDE3Ny44NCAxNzIuMzY4VjIxNi43MTRDMTc3Ljg0IDIxNi43MTQgMTc3Ljc4MSAyMjMuNjc4IDE2OC44NDQgMjIyLjkwOEwzMy43MTU4IDEwMC4yMDhaIi8%2BPHBhdGggZmlsbD0iIzEwNzBCMyIgZD0iTTY1LjE5OTcgMTI4Ljc5MkwzMy43MTU3IDE1Ny40MTVDMzMuNzE1NyAxNTcuNDE1IDMwLjQ4MDUgMTU5LjgyMiAzMy43MTU3IDE2NC4xMjNMNDguMzMzMyAxNzcuNDE4QzQ4LjMzMzMgMTc3LjQxOCA1MS44MDUyIDE4MS4xNDcgNTYuOTM0MSAxNzYuOTA1TDkwLjMxMTkgMTUxLjU5Nkw2NS4xOTk3IDEyOC43OTJaIi8%2BPHBhdGggZmlsbD0iIzA4NzdCOSIgZD0iTTEyMC40NzQgMTI5LjAyOUwxNzguMjE1IDg0LjkzOTFMMTc3Ljg0IDQwLjgzQzE3Ny44NCA0MC44MyAxNzUuMzc0IDMxLjIwMzMgMTY3LjE0OCAzNi4yMTM5TDkwLjMxMiAxMDYuMTQ1TDEyMC40NzQgMTI5LjAyOVoiLz48cGF0aCBmaWxsPSIjM0M5OUQ0IiBkPSJNMTY4Ljg0NCAyMjIuOTY4QzE3Mi4xOTggMjI2LjQgMTc2LjI2MiAyMjUuMjc2IDE3Ni4yNjIgMjI1LjI3NkwyMjEuMjU5IDIwMy4xMDNDMjI3LjAxOSAxOTkuMTc3IDIyNi4yMSAxOTQuMzA1IDIyNi4yMSAxOTQuMzA1VjYxLjg5ODJDMjI2LjIxIDU2LjA3ODggMjIwLjI1MiA1NC4wNjY3IDIyMC4yNTIgNTQuMDY2N0wxODEuMjUzIDM1LjI2N0MxNzIuNzMxIDMwIDE2Ny4xNDggMzYuMjEzOSAxNjcuMTQ4IDM2LjIxMzlDMTY3LjE0OCAzNi4yMTM5IDE3NC4zMjggMzEuMDQ1NSAxNzcuODQgNDAuODNWMjE1LjkwNUMxNzcuODQgMjE3LjEwOSAxNzcuNTgzIDIxOC4yOTIgMTc3LjA3MSAyMTkuMzU4QzE3Ni4wNDUgMjIxLjQyOSAxNzMuODE2IDIyMy4zNjIgMTY4LjQ3IDIyMi41NTNMMTY4Ljg0NCAyMjIuOTY4WiIvPjwvc3ZnPgogICAgICAgIDwvZz4KICAgICAgICAKICA8L3N2Zz4KICA%3D" alt="VS Code"> <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm"> <img src="https://img.shields.io/badge/Mermaid-FF3670?style=for-the-badge&logo=mermaid&logoColor=white" alt="Mermaid"> <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown"> |

### Other projects

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

| Project | What it is | Stack |
|---|---|---|
| [shop-api](https://github.com/Atemkeng23/shop-api) | REST API for an online shop catalogue (list and create products) with unit tests, a Docker image, Terraform for Azure and a CI/CD pipeline | Python, FastAPI, Docker, Terraform, Azure |
| [Progetto-architettura-dati](https://github.com/Atemkeng23/Progetto-architettura-dati) | Neo4j causal cluster (2 core + 1 read replica): graph model of users, products and orders, ACID transactions with retries, query tuning, failover tests, k6 load tests and a Grafana dashboard | Neo4j, Cypher, Python, Docker Compose, k6, Grafana |
| [Algoan-Bank-Selection](https://github.com/Atemkeng23/Algoan-Bank-Selection) | Test automation for a bank credit decision application, with scenarios written in Gherkin | TypeScript, Playwright, Cucumber |
| [Automatisation-Project-](https://github.com/Atemkeng23/Automatisation-Project-) | End-to-end tests of an e-commerce site (login, cart, addresses, filters, language) with the page object pattern, run in GitHub Actions | TypeScript, Playwright, GitHub Actions |
| [LibraryProject](https://github.com/Atemkeng23/LibraryProject) | Library management application: NestJS API and web front end | TypeScript, NestJS, HTML, CSS |

###  How I work

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

- Every change goes through a branch, a pull request and a green CI before reaching `main`.
- Versions are pinned: images to a tag or a digest, actions to a commit SHA.
- No secret in Git: short-lived tokens, OIDC and secret stores.
- Cloud resources are created as code and destroyed after the demo.

###  Activity

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<!-- Redrawn every day by .github/workflows/snake.yml -->
<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/output/github-contribution-grid-snake-dark.svg#gh-dark-mode-only" alt="Snake eating my GitHub contribution graph" width="100%">
<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/output/github-contribution-grid-snake.svg#gh-light-mode-only" alt="Snake eating my GitHub contribution graph" width="100%">

###  Just for fun

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random developer quote">
</p>
