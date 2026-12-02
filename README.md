# Manual Local Run
```
pip install -r requirements.txt
python app.py
Access URL: http://127.0.0.1:5000
```

# Manual Local Docker deployment
```
docker build -t python-jenkins-app .
docker run -d -p 5000:5000 --name python-jenkins-app python-jenkins-app
Access URL: http://127.0.0.1:5000/
docker container rm -f python-jenkins-app
```

# Prerequisite: Install docker and restart jenkins service
```
        Install docker for jenkins user

        login with ubuntu user: 
        https://get.docker.com/
        curl -fsSL https://get.docker.com -o install-docker.sh
        sudo usermod -aG docker $USER
        sudo usermod -aG docker Jenkins
        # Restart Jenkins so it picks up the new group (this step is required)
        sudo systemctl restart Jenkins


        # Check that it worked
        sudo -u jenkins docker ps
        sudo -u jenkins docker info

        sudo -i
        su jenkins
        docker info
```


# Jenkins Project
```
Refer: https://www.jenkins.io/doc/tutorials/build-a-python-app-with-pyinstaller/
Type Pipeline
Pipeline Definition : Pipeline script for SCM
SCM: Git
Repostory URL: https://github.com/welikesingh/3_pipelinePython.git
Branch Specifier: */main
Script Path: Jenkinsfile
  this is case sensitive so enter as per filename where pipeline is written


Build now and verify: 
http://<VM_PUBLIC_IP>:5000
http://184.72.210.13:5000
```

# Turn on the trigger in Jenkins

```
pipeline {
    agent any
    triggers {
        githubPush()
    }
    stages {
        // ... your existing stages
    }
}


1. Commit and push the new Jenkinsfile to main.
2. Click Build Now once in Jenkins. Jenkins only picks up the trigger after it has run the new
  Jenkinsfile, so this first build has to be started by hand. After it finishes, pipelineApp → Configure → Triggers should show "GitHub hook trigger for GITScm polling" already checked.
3. Add the webhook in GitHub: repo Settings → Webhooks → Add webhook
  Payload URL: http://184.72.210.13:8080/github-webhook/ (keep the slash at the end)
  Content type: application/json
  Event: Just the push event


```
![Alt text](Webhook.png)


🚀 Jenkins CI/CD for Containerized AWS Deployments
(Docker • Terraform • ECR • ECS)

This repository demonstrates production-style CI/CD pipelines using Jenkins to build, push, and deploy Python applications as containers on AWS.

The focus is on modern container workflows, using Terraform, Amazon ECR, and Amazon ECS (Fargate)—not legacy EC2-based deployments.

🧠 What This Repository Covers

✔ Jenkins Declarative Pipelines
✔ Dockerized Python applications
✔ Infrastructure as Code using Terraform
✔ Secure AWS access using IAM Roles
✔ Amazon ECR for container images
✔ Amazon ECS (Fargate) for deployment
✔ Parameter-based Apply / Destroy workflows

🏗️ Supported Deployment Models
1️⃣ Jenkins + Terraform + Docker (Build Stage)

Jenkins builds a Docker image for a Python application

Image is versioned and prepared for deployment

Same Docker image used across environments

Use case: Standardized container builds

2️⃣ Jenkins + Terraform + ECR + ECS (Fargate)

Jenkins builds Docker image

Pushes image to Amazon ECR

Terraform deploys application to Amazon ECS (Fargate)

Jenkins supports Apply / Destroy using parameters

Use case:
✔ Production-grade deployments
✔ Serverless containers (no EC2 management)

🧩 High-Level Architecture
GitHub
  ↓
Jenkins (CI/CD)
  ├── Docker Build
  ├── Push Image to ECR
  └── Terraform
        ├── APPLY  → Deploy ECS
        └── DESTROY → Tear Down
  ↓
Amazon ECS (Fargate)

📁 Repository Structure
.
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── terraform/
│   ├── provider.tf
│   ├── main.tf
│   ├── variables.tf
│   ├── terraform.tfvars
│   └── outputs.tf
│
└── Jenkinsfile

🔐 Security Best Practices Used

✅ IAM Roles for Jenkins (no AWS access keys)

✅ No secrets in Jenkinsfile

✅ Terraform .tfvars for environment config

✅ Parameter-based approval (no input() issues)

▶️ Jenkins Pipeline Controls
Deploy Infrastructure & App
Build with Parameters → ACTION=apply

Destroy Infrastructure
Build with Parameters → ACTION=destroy


This approach avoids Jenkins UI deadlocks and is CI/CD friendly.

🧪 Jenkins Patterns Used

Declarative pipelines

Docker build & push

Terraform lifecycle management

Environment isolation using tfvars

Idempotent deployments

🧠 Interview-Ready Summary

“This project demonstrates a Jenkins-driven CI/CD pipeline that builds Docker images, pushes them to Amazon ECR, and deploys containerized applications on Amazon ECS Fargate using Terraform.”

🛠️ Prerequisites

Jenkins (running on EC2)

Docker

Terraform

AWS CLI

IAM Role attached to Jenkins EC2 with:

ECR

ECS

IAM

CloudWatch

VPC permissions

🚀 When to Use This Approach
Requirement	Solution
Containerized apps	Docker
Secure image storage	ECR
Serverless containers	ECS Fargate
Repeatable infra	Terraform
Safe approvals	Jenkins parameters
🏁 Final Notes

This repository is designed to reflect:

Modern DevOps practices

Production-ready container deployments

Secure AWS authentication

Clean, maintainable Jenkins pipelines

