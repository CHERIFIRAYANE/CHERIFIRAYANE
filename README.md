<h1 align="center">Rayane CHERIFI</h1>

<p align="center">
  <b>M2 RES-DEVOPS · Sorbonne Université</b><br>
  DevSecOps · Kubernetes · Cloud · Secure CI/CD
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rayane-cherifi/"><img src="https://img.shields.io/badge/LinkedIn-Rayane%20CHERIFI-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:cherifirayane35@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.joig.net/show-107-510-1.html"><img src="https://img.shields.io/badge/Publication-JOIG%202026-2E7D32?style=for-the-badge" alt="Publication"/></a>
</p>

---

## 👋 About me

I deploy applications on Kubernetes and harden them step by step: secrets, network, workloads and CI pipelines.

- 🎓 Master's student at Sorbonne Université, with an engineering degree in computer science and a cybersecurity background
- 💼 Starting a **DevSecOps internship in March 2027**
- 🌱 Learning Azure AKS, workload identity and Kubernetes runtime security
- 📍 Paris area, France

---

## 🚀 Featured project

### 🔐 [movie-catalog-devsecops](https://github.com/CHERIFIRAYANE/movie-catalog-devsecops)

[![CI](https://github.com/CHERIFIRAYANE/movie-catalog-devsecops/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/CHERIFIRAYANE/movie-catalog-devsecops/actions/workflows/ci.yml)

A React, Django and PostgreSQL app on a local 3-node Kubernetes cluster, used as a DevSecOps lab.

```mermaid
flowchart LR
  U([Browser]) --> T[Traefik]
  T --> F[Frontend<br/>React]
  T --> B[Backend<br/>Django]
  B --> P[(PostgreSQL)]
  B --> O[OpenBao<br/>secrets]
```

| Area | What is in place |
|---|---|
| 🔑 **Secrets** | Django's signing key served by OpenBao, never stored in Git or etcd |
| 📦 **Workloads** | Pod Security `restricted`: non-root containers, no Linux capabilities, seccomp |
| 🌐 **Network** | Calico, default-deny in both directions, one NetworkPolicy per allowed flow |
| ⚙️ **CI** | CodeQL, gitleaks, Trivy, zizmor, kubeconform, actions pinned by SHA |

📓 [Read the learning log](https://github.com/CHERIFIRAYANE/movie-catalog-devsecops/blob/main/docs/learning-log.md): problems I hit and how I fixed them.

---

## 📂 Other projects

| Project | Description | Stack |
|---|---|---|
| 🤖 [**MLOPS-AIOPS**](https://github.com/CHERIFIRAYANE/MLOPS-AIOPS) | Anomaly detection on Kubernetes, with drift checks, automated retraining and model rollback | Python · Kubernetes · Prometheus · Grafana |
| 🎬 [**Movie-Catalog-DevOps**](https://github.com/CHERIFIRAYANE/Movie-Catalog-DevOps) | Original full-stack version of the movie app, with search, caching and autoscaling | Django · React · Redis · Elasticsearch · Kustomize |

---

## 🛠️ Tech stack

**Containers & orchestration**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)

**Security**

![OpenBao](https://img.shields.io/badge/OpenBao-1F6FEB?style=flat-square)
![Calico](https://img.shields.io/badge/Calico-FB8C00?style=flat-square)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=trivy&logoColor=white)
![CodeQL](https://img.shields.io/badge/CodeQL-24292F?style=flat-square)
![gitleaks](https://img.shields.io/badge/gitleaks-B71C1C?style=flat-square)

**CI/CD & observability**

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**Development**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

---

## 🎯 Roadmap

- [x] Secrets manager, default-deny network and restricted pods
- [x] CI with code, secret and image scanning
- [ ] Dynamic database credentials with OpenBao
- [ ] Signed images and SBOMs
- [ ] GitOps with Argo CD
- [ ] CKA certification

---

## 📄 Publication & certification

- **Secure and Efficient Tele-Radiography Based on the Fusion of a Convolutional Autoencoder and Chaotic Latent Encryption**<br>
  R. Cherifi, M. Madani, E.-B. Bourennane, K. Amara · *Journal of Image and Graphics*, vol. 14, no. 1, 2026 · [Read the paper](https://www.joig.net/show-107-510-1.html)
- **Ethical Hacking Essentials (EHE)**, EC-Council

---

<p align="center">
  📫 <a href="https://www.linkedin.com/in/rayane-cherifi/">LinkedIn</a> · <a href="mailto:cherifirayane35@gmail.com">cherifirayane35@gmail.com</a>
</p>
