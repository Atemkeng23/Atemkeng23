<h1 align="center">Hi, I'm Franck 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=640&lines=DevOps+engineer+in+training;CI%2FCD+%C2%B7+Kubernetes+%C2%B7+Terraform+%C2%B7+Observability;From+commit+to+production+on+Azure+AKS;Every+change+through+a+PR+and+a+green+pipeline" alt="DevOps engineer in training. CI/CD, Kubernetes, Terraform, observability.">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Based%20in-Milan-0078D4?style=flat-square&logo=googlemaps&logoColor=white" alt="Based in Milan">
  <img src="https://img.shields.io/badge/Focus-DevOps%20%26%20Cloud-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Focus: DevOps and cloud">
  <img src="https://komarev.com/ghpvc/?username=Atemkeng23&style=flat-square&label=Profile%20views&color=7B42BC" alt="Profile views">
</p>

Strong passion for technology and computer science. I work in the open on DevOps topics: CI/CD, containers, Kubernetes, infrastructure as code and observability.

### ⭐ Featured: DonorLink

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<p>
  <a href="https://github.com/Atemkeng23/donorlink/actions/workflows/ci.yml"><img src="https://github.com/Atemkeng23/donorlink/actions/workflows/ci.yml/badge.svg" alt="DonorLink CI"></a>
  <a href="https://github.com/Atemkeng23/donorlink/actions/workflows/terraform.yml"><img src="https://github.com/Atemkeng23/donorlink/actions/workflows/terraform.yml/badge.svg" alt="DonorLink Terraform"></a>
  <a href="https://github.com/Atemkeng23/donorlink/releases"><img src="https://img.shields.io/github/v/release/Atemkeng23/donorlink?style=flat-square&color=2F81F7" alt="Latest release"></a>
</p>

[**DonorLink**](https://github.com/Atemkeng23/donorlink) ties everything together on a real use case: blood donation centres that must never run out of O-. A FastAPI service with business rules (56-day donation interval, stock levels per blood type), delivered end to end:

- 🧪 CI with tests, Trivy, SBOM and a cosign-signed image on GHCR
- ⎈ Helm chart with probes, autoscaling and NetworkPolicies
- ☁️ AKS created with Terraform (Entra ID only, OIDC deploy identity, least privilege)
- 🚀 Continuous delivery from GitHub Actions with a signature gate and automatic rollback
- 📈 Grafana dashboard and Prometheus alerts on blood stock, a runbook, and a Jenkins pipeline
- 🧹 Deployed on Azure, documented with screenshots and evidence, then destroyed

### 🚀 DevOps project path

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

### 🛠️ Tools I use

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,fastapi,docker,kubernetes,terraform,azure,githubactions,jenkins,prometheus,grafana,postgres,linux,bash,git&perline=7&theme=dark">
    <img src="https://skillicons.dev/icons?i=python,fastapi,docker,kubernetes,terraform,azure,githubactions,jenkins,prometheus,grafana,postgres,linux,bash,git&perline=7&theme=light" alt="Python, FastAPI, Docker, Kubernetes, Terraform, Azure, GitHub Actions, Jenkins, Prometheus, Grafana, PostgreSQL, Linux, Bash, Git">
  </picture>
</p>

| Area | Tools |
|---|---|
| CI/CD | GitHub Actions, Jenkins, Azure DevOps |
| Containers | Docker, Docker Compose, GitHub Container Registry, Trivy, cosign |
| Kubernetes | kind, AKS, kubectl, Helm, HPA, Cilium, Prometheus Operator |
| Infrastructure as code | Terraform, Azure (Entra ID, OIDC) |
| Observability | Prometheus, PromQL, Grafana, Alertmanager |
| Languages | Python (FastAPI, pytest), Bash, PowerShell |

### 🧭 How I work

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

- Every change goes through a branch, a pull request and a green CI before reaching `main`.
- Versions are pinned: images to a tag or a digest, actions to a commit SHA.
- No secret in Git: short-lived tokens, OIDC and secret stores.
- Cloud resources are created as code and destroyed after the demo.

### 📊 Activity

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<!-- Redrawn every day by .github/workflows/snake.yml -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/output/github-contribution-grid-snake-dark.svg">
  <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/output/github-contribution-grid-snake.svg" width="100%">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Atemkeng23&theme=github-dark-blue&hide_border=true">
    <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com/?user=Atemkeng23&hide_border=true">
  </picture>
</p>

### ☕ Just for fun

<img src="https://raw.githubusercontent.com/Atemkeng23/Atemkeng23/main/assets/divider.svg" width="100%" alt="">

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random developer quote">
</p>
