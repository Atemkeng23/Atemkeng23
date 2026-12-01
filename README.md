<h1 align="center">Hi, I'm Franck 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=640&lines=DevOps+Engineer;CI%2FCD+%C2%B7+Kubernetes+%C2%B7+Terraform+%C2%B7+Observability;From+commit+to+production+on+Azure+AKS;Every+change+through+a+PR+and+a+green+pipeline" alt="DevOps Engineer. CI/CD, Kubernetes, Terraform, observability.">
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

### Tools I use

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,docker,kubernetes,terraform,azure,githubactions,jenkins,prometheus,grafana,postgres,sqlite,linux,bash,powershell,git,github,vscode&perline=9&theme=dark#gh-dark-mode-only" alt="Python, FastAPI, Docker, Kubernetes, Terraform, Azure, GitHub Actions, Jenkins, Prometheus, Grafana, PostgreSQL, SQLite, Linux, Bash, PowerShell, Git, GitHub, VS Code">
  <img src="https://skillicons.dev/icons?i=python,fastapi,docker,kubernetes,terraform,azure,githubactions,jenkins,prometheus,grafana,postgres,sqlite,linux,bash,powershell,git,github,vscode&perline=9&theme=light#gh-light-mode-only" alt="Python, FastAPI, Docker, Kubernetes, Terraform, Azure, GitHub Actions, Jenkins, Prometheus, Grafana, PostgreSQL, SQLite, Linux, Bash, PowerShell, Git, GitHub, VS Code">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm">
  <img src="https://img.shields.io/badge/kind-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="kind">
  <img src="https://img.shields.io/badge/AKS-0078D4?style=for-the-badge&logo=kubernetes&logoColor=white" alt="AKS">
  <img src="https://img.shields.io/badge/Cilium-F8C517?style=for-the-badge&logo=cilium&logoColor=white" alt="Cilium">
  <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/GHCR-181717?style=for-the-badge&logo=github&logoColor=white" alt="GHCR">
  <img src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white" alt="Azure DevOps">
  <img src="https://img.shields.io/badge/Entra%20ID%20%2B%20OIDC-0078D4?style=for-the-badge&logo=openid&logoColor=white" alt="Entra ID + OIDC">
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=trivy&logoColor=white" alt="Trivy">
  <img src="https://img.shields.io/badge/cosign%20%2F%20Sigstore-2E2E2E?style=for-the-badge&logo=sigstore&logoColor=white" alt="cosign / Sigstore">
  <img src="https://img.shields.io/badge/Dependabot-025E8C?style=for-the-badge&logo=dependabot&logoColor=white" alt="Dependabot">
  <img src="https://img.shields.io/badge/kubeconform-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="kubeconform">
  <img src="https://img.shields.io/badge/Alertmanager-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Alertmanager">
  <img src="https://img.shields.io/badge/PromQL-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="PromQL">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=white" alt="Ruff">
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Uvicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white" alt="Uvicorn">
</p>

### How I work

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

- Every change goes through a branch, a pull request and a green CI before reaching `main`.
- Versions are pinned: images to a tag or a digest, actions to a commit SHA.
- No secret in Git: short-lived tokens, OIDC and secret stores.
- Cloud resources are created as code and destroyed after the demo.

### Activity

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<!-- Redrawn every day by .github/workflows/snake.yml -->
<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/output/github-contribution-grid-snake-dark.svg#gh-dark-mode-only" alt="Snake eating my GitHub contribution graph" width="100%">
<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/output/github-contribution-grid-snake.svg#gh-light-mode-only" alt="Snake eating my GitHub contribution graph" width="100%">

### Just for fun

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random developer quote">
</p>
