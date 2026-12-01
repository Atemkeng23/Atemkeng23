# Hi, I'm Franck 👋

Strong passion for technology and computer science. I work in the open on DevOps topics: CI/CD, containers, Kubernetes, infrastructure as code and observability.

## Featured: DonorLink

[**DonorLink**](https://github.com/Atemkeng23/donorlink) ties everything together on a real use case: blood donation centres that must never run out of O-. A FastAPI service with business rules (56-day donation interval, stock levels per blood type), delivered end to end:

- CI with tests, Trivy, SBOM and a cosign-signed image on GHCR;
- Helm chart with probes, autoscaling and NetworkPolicies;
- AKS created with Terraform (Entra ID only, OIDC deploy identity, least privilege);
- continuous delivery from GitHub Actions with a signature gate and automatic rollback;
- Grafana dashboard and Prometheus alerts on blood stock, a runbook, and a Jenkins pipeline;
- deployed on Azure, documented with screenshots and evidence, then destroyed.

## DevOps learning path

Six projects built around one small FastAPI service, each one adding a layer:

| # | Project | What it shows | Release |
|---|---|---|---|
| 1 | [task-api-cicd](https://github.com/Atemkeng23/task-api-cicd) | FastAPI app with tests and CI/CD pipelines (GitHub Actions and Azure DevOps) | v1.0.0 |
| 2 | [task-api-docker](https://github.com/Atemkeng23/task-api-docker) | Slim non-root image, Trivy scan, publication to GitHub Container Registry, Prometheus metrics, Jenkinsfile | v1.1.0 |
| 3 | [task-api-kubernetes](https://github.com/Atemkeng23/task-api-kubernetes) | Kubernetes manifests and a Helm chart with probes, hardened security context and autoscaling | v1.0.0 |
| 4 | [azure-infra-terraform](https://github.com/Atemkeng23/azure-infra-terraform) | Terraform modules, remote state, OIDC to Azure, plan and security scan in CI | v1.0.0 |
| 5 | [kubernetes-observability](https://github.com/Atemkeng23/kubernetes-observability) | Prometheus, Grafana and Alertmanager: RED dashboard as code, alerts and SLOs validated in CI | v1.0.0 |
| 6 | [jenkins-docker-setup](https://github.com/Atemkeng23/jenkins-docker-setup) | Local Jenkins lab with Docker Compose running the task-api pipeline | v1.0.0 |

## Tools

| Area | Tools |
|---|---|
| CI/CD | GitHub Actions, Jenkins, Azure DevOps |
| Containers | Docker, Docker Compose, GitHub Container Registry, Trivy |
| Kubernetes | kind, kubectl, Helm, HPA, Prometheus Operator |
| Infrastructure as code | Terraform, Azure |
| Observability | Prometheus, PromQL, Grafana, Alertmanager |
| Languages | Python (FastAPI, pytest), Bash, PowerShell |

## How I work

- Every change goes through a branch, a pull request and a green CI before reaching `main`.
- Versions are pinned: images to a tag or a digest, actions to a commit SHA.
- No secret in Git: short-lived tokens, OIDC and secret stores.
