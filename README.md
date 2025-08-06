# kubeadm-jenkins-ansible-cluster
📘 kubeadm‑jenkins‑ansible‑cluster
✅ Purpose
This project demonstrates a fully manual DevOps CI/CD pipeline:

Jenkins build is triggered when code is pushed to GitHub

Ansible deploys the image on remote servers

Docker containers run your app

Kubernetes service (via kubeadm‑created cluster) manages the deployment

🛠️ Project Structure
bash
Copy
Edit
kubeadm-jenkins-ansible-cluster/
├── src/                            # Your web application code (Flask, Node.js, etc.)
├── Dockerfile                     # Builds the application into a Docker image
├── Jenkinsfile                    # CI pipeline: pull → build → deploy
├── ansible/
│   ├── inventory                  # Hosts list (master, worker nodes)
│   └── deploy.yml                 # Playbook for deploying your Docker image
└── k8s/
    ├── deployment.yaml            # Kubernetes deployment manifest
    └── service.yaml               # Kubernetes service manifest
🚀 Workflow Overview
1. Write & Push Code (Local)
Develop your app inside src/ directory

Add Dockerfile to containerize your app

Add Jenkinsfile for pipeline logic

Push everything to a GitHub repository

2. CI/CD Trigger (Jenkins)
Jenkins polls the GitHub repo

On code changes:

Builds Docker image

Saves or pushes it to a private registry or directly to host

3. Deploy via Ansible
Jenkins runs the Ansible playbook

Ansible connects to Kubernetes master node

Load the built Docker image

Apply Kubernetes manifests

4. Kubernetes Service Runs the App
Deployment creates pods with your Docker container

Service exposes your application via NodePort or LoadBalancer

