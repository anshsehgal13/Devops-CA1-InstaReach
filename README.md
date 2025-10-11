<h1 align="center">🚀 Instagram Reach Prediction – DevOps Pipeline</h1>

<p align="center">
  <img src="https://img.shields.io/badge/CI/CD-GitHub%20Actions-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Container-Docker-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Orchestration-Kubernetes-326ce5?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Monitoring-Prometheus%20%26%20Grafana-orange?style=for-the-badge"/>
</p>

<p align="center">
  <b>End-to-end DevOps lifecycle for a Machine Learning-powered Instagram Reach Prediction app</b>
</p>

---

## 👥 Team Members

| Name | PRN |
|:-------------------|:---------------|
| **Ansh Sehgal** | 22070122021 |
| **Aryan Bhoi** | 22070122033 |
| **Shubham Upadhyay** | 22070122209 |
| **Shrishti Bajpai** | 22070122205 |

---

## 🧩 Project Overview
This project automates the **deployment, scaling, and monitoring** of an ML-based Instagram Reach Prediction web application using **modern DevOps tools and practices**.  
The pipeline covers every stage from **CI/CD** to **monitoring**, showcasing a full lifecycle of a production-grade ML service.

---

## 📚 Table of Contents
- [Introduction](#introduction)
- [Architecture](#architecture)
- [Deployment Strategy](#deployment-strategy)
- [Configuration Management](#configuration-management)
- [Containerization & Orchestration](#containerization--orchestration)
- [Monitoring & Logging](#monitoring--logging)
- [Challenges & Lessons Learned](#challenges--lessons-learned)
- [Conclusion & Future Scope](#conclusion--future-scope)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

---

## 🧠 Introduction
**DevOps** bridges the gap between development and operations, enabling faster and more reliable delivery cycles.  
This project leverages:
- **GitHub Actions** for CI/CD  
- **Ansible** for Infrastructure as Code (IaC)  
- **Docker** & **Kubernetes** for containerization and orchestration  
- **Prometheus** & **Grafana** for observability and monitoring  

---

## 🏗️ Architecture

| Component | Tool/Technology | Description |
|------------|----------------|--------------|
| Source Control | GitHub | Repository hosting & version control |
| CI/CD | GitHub Actions | Automated build, test, and deploy workflows |
| Configuration Mgmt | Ansible | Environment provisioning |
| Containerization | Docker | Application packaging |
| Orchestration | Kubernetes | Cluster deployment & scaling |
| Monitoring | Prometheus & Grafana | Metric collection & visualization |

Every code push triggers automated builds, image pushes, and live updates in Kubernetes.

---

## 🚀 Deployment Strategy

**Pipeline Overview:**
1. Checkout latest code.  
2. Build Docker image for Flask app.  
3. Push image to Docker Hub.  
4. Deploy to Kubernetes cluster using manifests.

✅ Enables consistent, reproducible, and automated deployment with minimal manual intervention.

---

## ⚙️ Configuration Management
- Automated environment setup using **Ansible Playbooks**.  
- Handles dependencies (Python, Flask, Docker) automatically.  
- Ensures consistent configuration across all nodes via **inventory management**.  
- Eliminates manual setup errors using **Infrastructure as Code (IaC)**.

---

## 🐳 Containerization & Orchestration
- Application is containerized using **Docker** for portability.  
- **Kubernetes manifests** define deployments, services, and update policies.  
- Supports **rolling updates** & **automatic scaling** for zero downtime deployments.

---

## 📊 Monitoring & Logging
- **Prometheus** scrapes real-time app metrics (requests, latency, CPU usage).  
- **Grafana dashboards** provide live visual insights into performance and uptime.  
- Enables **alerting** and **issue diagnosis** for proactive maintenance.

---

## 🧩 Challenges & Lessons Learned

### 🧠 Challenges
- Debugging complex CI/CD pipelines.  
- Networking configuration for container metrics.  
- Writing reusable Kubernetes manifests.  
- Integrating Prometheus metrics with Grafana panels.

### 💡 Lessons Learned
- Mastered CI/CD pipeline design with GitHub Actions.  
- Gained hands-on experience with Ansible automation.  
- Strengthened understanding of Kubernetes orchestration.  
- Learned observability practices for distributed systems.

---

## 🔮 Conclusion & Future Scope
This project successfully demonstrates the **DevOps lifecycle** for an ML application, showcasing automation in deployment and observability.  

**Future Enhancements:**
- Integrate **ELK Stack** for advanced logging.  
- Enable **alert notifications** via Grafana.  
- Deploy to **cloud platforms** like AWS or GCP for production readiness.

---

## 🧰 Technologies Used
| Category | Tools |
|-----------|-------|
| Version Control | GitHub |
| CI/CD | GitHub Actions |
| Configuration Management | Ansible |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Monitoring | Prometheus, Grafana |
| Backend | Flask |
| ML Model | PassiveAggressiveRegressor |

---
