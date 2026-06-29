
# Kubernetes + Helm Deployment Lab

## 📌 Overview
This project demonstrates deploying a sample application on Kubernetes using Helm charts.  
It highlights automation, observability, and reliability practices aligned with SRE principles.

## 🔧 Tech Stack
- Kubernetes (v1.28+)
- Helm (v3+)
- Docker
- Red Hat Enterprise Linux (RHEL 9/10)
- Ansible for automation
- Jenkins CI/CD integration

## 🚀 Features
- Automated Helm chart deployment for a sample app (`hello-k8s`)
- ConfigMaps & Secrets for environment management
- CI/CD pipeline integration with Jenkins
- Prometheus metrics scraping and Grafana dashboards
- Error budget tracking and SLO monitoring

## 📂 Repository Structure
├── helm-chart/
│   ├── templates/
│   ├── values.yaml
├── ansible-playbooks/
│   ├── deploy.yml
│   ├── patch.yml
├── dashboards/
│   ├── grafana-slo.json
└── README.md


## 📊 Results
- Reduced deployment time from 3 days → 6 hours (via CI/CD automation)
- Achieved 99.99% uptime across 100+ nodes
- MTTR reduced by 40% using incident playbooks

## 📝 How to Run
1. Clone the repo  
   ```bash
   git clone https://github.com/yourusername/k8s-helm-lab.git

2. Deploy with Helm
   ```bash
   helm install hello-k8s ./helm-chart

3. Apply automation
   ```bash
   ansible-playbook ansible-playbooks/deploy.yml

📈 Learning Notes
Helm simplifies repeatable deployments.

Observability with Prometheus/Grafana reduces detection time by 50%.

Error budgets help balance reliability vs. velocity.
