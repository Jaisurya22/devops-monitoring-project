🚀 Kubernetes Monitoring Project using Prometheus & Grafana

This project demonstrates a cloud-native monitoring setup for a containerized application deployed on Kubernetes, using Prometheus for metrics collection and Grafana for visualization.

It is built to showcase real DevOps skills such as containerization, orchestration, monitoring, and troubleshooting in a local Kubernetes (Minikube) environment.

🧱 Architecture Overview
Application Pods
      ↓
Kubernetes Cluster (Minikube)
      ↓
Prometheus (Metrics Collection)
      ↓
Grafana (Visualization & Dashboards)

🛠️ Tech Stack

Docker

Kubernetes (Minikube)

Helm

Prometheus

Grafana

Node.js

GitHub

📂 Project Structure
devops-monitoring-project/
│
├── app/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── jenkins/
│   └── Jenkinsfile   (for future CI/CD integration)
│
└── README.md

⚙️ Implementation Steps
1️⃣ Containerized Application

Built a simple Node.js application

Dockerized the application using a Dockerfile

Pushed the image to Docker Hub

2️⃣ Kubernetes Deployment

Deployed the application using Kubernetes Deployment & Service

Enabled scalability with multiple replicas

Verified pod health and service exposure

3️⃣ Prometheus Monitoring

Installed Prometheus using Helm

Collected Kubernetes cluster metrics (nodes, pods, kubelet)

Fixed kubelet TLS scraping issue (Minikube self-signed certs)

4️⃣ Grafana Visualization

Installed Grafana using Helm

Connected Grafana to Prometheus as a data source

Imported dashboards to visualize:

CPU usage

Memory usage

Pod & node metrics

🧠 Key Learnings

End-to-end Kubernetes monitoring setup

Helm-based application deployment

Prometheus target debugging & TLS issues

Grafana dashboard configuration

Real-world DevOps troubleshooting

📸 Screenshots

<img width="1918" height="1078" alt="new11" src="https://github.com/user-attachments/assets/464fe49e-d2d1-4ad0-9379-4f37f8606401" />

🎯 Use Case

This project simulates production-style monitoring used by DevOps teams to:

Track system health

Detect failures early

Improve application reliability

🚀 Future Improvements

Add ServiceMonitor for application-level metrics

Enable persistent storage for Grafana

Integrate Jenkins CI/CD pipeline

Deploy on AWS EC2 / EKS

