# Paridhi Shukla - Professional Portfolio

![Portfolio Preview](./artifacts/portfolio/public/og-image.png)

A modern, high-performance portfolio website built to showcase my projects, skills, and professional experience as a Computer Engineering Student and Developer.

## 🚀 Live Demo

[View Live Portfolio](https://paridhi-portfolio-sable.vercel.app/)

## ✨ Features

- **Modern Tech Stack**: Built with React, TypeScript, and Vite.
- **Stunning UI/UX**: Designed with Tailwind CSS, Framer Motion animations, and a sleek dark theme.
- **Interactive 3D Elements**: Custom 3D particle background using Three.js and React Three Fiber.
- **Custom Cursor**: Smooth and interactive custom cursor that adapts to hover states.
- **Responsive Design**: Fully responsive layout that looks great on mobile, tablet, and desktop.
- **SEO Optimized**: Includes meta tags and social open-graph configuration.
- **Accessible**: Semantic HTML and ARIA labels.

## 🛠️ Built With

- [React 18](https://reactjs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Framer Motion](https://www.framer.com/motion/)
- [Three.js](https://threejs.org/) & [React Three Fiber](https://docs.pmnd.rs/react-three-fiber/)
- [Lucide Icons](https://lucide.dev/)

## 💻 Running Locally

To run this project locally on your machine:

1. **Clone the repository**
   ```bash
   git clone https://github.com/Paridhi21shukla/portfolio.git
   cd portfolio
   ```

2. **Install dependencies**
   Make sure you have [pnpm](https://pnpm.io/) installed.
   ```bash
   pnpm install
   ```

3. **Start the development server**
   ```bash
   pnpm dev
   ```

4. **Build for production**
   ```bash
   pnpm build
   ```

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---
*Designed & Developed by Paridhi Shukla*

















# ==================================================
# JENKINS INSTALLATION
# ==================================================

sudo dnf update -y
sudo dnf install java-21-amazon-corretto -y
java -version

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
sudo dnf install jenkins -y
sudo dnf install git -y

# Configure Jenkins port 8081

sudo mkdir -p /etc/systemd/system/jenkins.service.d

printf '[Service]\nEnvironment="JENKINS_PORT=8081"\n' | sudo tee /etc/systemd/system/jenkins.service.d/override.conf

sudo systemctl daemon-reload
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins

# Press q to exit status

sudo ss -lntp | grep 8081
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# Open http://EC2-PUBLIC-IP:8081
# Install suggested plugins
# Create administrator account

For git and jenkins 
Html file code 
<!DOCTYPE html>
<html>
<head>
    <title>Student Portal</title>
</head>
<body>
    <h1>GLA University</h1>
    <h2>Student Portal</h2>
    <p>Student Name: Paridhi shukla</p>
    <p>University Roll Number: 2415001892</p>
    <p>Welcome to GLA Student Portal</p>
</body>
</html>

Jenkinsfile
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code retrieved successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'mkdir -p build'
                sh 'cp index.html build/'
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f build/index.html'
                sh 'grep -q "Student Portal" build/index.html'
                echo 'Testing completed successfully'
            }
        }
    }
}








# ==================================================
# Q1: JENKINS PIPELINE - BUILD AND TEST (5 MARKS)
# ==================================================

# Create GitHub repository: GLA-paridhi-Portal
# Create index.html and Jenkinsfile in GitHub
# Jenkins Dashboard > New Item > Pipeline
# Enter name: GLA-paridhi-Portal
# Definition: Pipeline script from SCM
# SCM: Git
# Repository URL: Your GitHub repository URL
# Branch Specifier: */main
# Script Path: Jenkinsfile
# Apply > Save > Build Now
# Verify Checkout, Build, Test and SUCCESS

# If built-in node is offline:
# Manage Jenkins > Nodes > Configure Monitors
# If caused by low temp space, set threshold to 100MB
# Refresh and bring node online


# ==================================================
# Q2: DOCKERFILE AND IMAGE BUILDING (5 MARKS)
# ==================================================

sudo dnf install docker -y
sudo systemctl start docker
sudo systemctl enable docker
docker --version

sudo usermod -aG docker ec2-user
newgrp docker

docker ps

mkdir -p ~/GLA-paridhi-Portal
cd ~/GLA-paridhi-Portal

nano index.html

# Paste index.html content
# Ctrl+O > Enter > Ctrl+X

nano Dockerfile

# Paste Dockerfile content
# Ctrl+O > Enter > Ctrl+X

ls
cat Dockerfile

docker build -t gla-paridhi-portal .
docker images


# ==================================================
# Q3: DOCKER CONTAINER MANAGEMENT (10 MARKS)
# ==================================================

docker run -d --name gla-portal-container -p 8080:80 gla-paridhi-portal

docker ps

# Open http://EC2-PUBLIC-IP:8080
# Take browser screenshot before stopping container

curl http://localhost:8080

docker ps
docker stop gla-portal-container
docker ps -a

docker rm gla-portal-container
docker ps -a

# Do not delete the Docker image


# ==================================================
# Q4: DOCKER NETWORKING (5 MARKS)
# ==================================================

docker network create gla-network
docker network ls

docker run -dit --name gla-web --network gla-network nginx

docker run -dit --name gla-client --network gla-network busybox sh

docker ps

docker network inspect gla-network

docker exec gla-client ping -c 4 gla-web

docker exec gla-client wget -qO- http://gla-web

# Take screenshots of successful communication


# ==================================================
# Q5: KUBERNETES DEPLOYMENT (10 MARKS)
# ==================================================

# Check EC2 resources

free -h
nproc
df -h

# Stop Jenkins and previous containers to free RAM

sudo systemctl stop jenkins
docker stop gla-web gla-client

# Install Minikube

cd ~

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube

minikube version

# Install kubectl

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -m 0755 kubectl /usr/local/bin/kubectl

kubectl version --client

# Start Minikube

minikube start --driver=docker

minikube status
kubectl cluster-info
kubectl get nodes

# Load locally created Docker image

docker images
minikube image load gla-paridhi-portal:latest
minikube image ls

# Create Kubernetes deployment

kubectl create deployment gla-portal-deployment --image=gla-paridhi-portal:latest

kubectl patch deployment gla-portal-deployment -p '{"spec":{"template":{"spec":{"containers":[{"name":"gla-paridhi-portal","imagePullPolicy":"Never"}]}}}}'

# Create two replicas

kubectl scale deployment gla-portal-deployment --replicas=2

kubectl rollout status deployment/gla-portal-deployment

kubectl get deployments
kubectl get pods

# Automatically describe the first application pod

kubectl describe pod $(kubectl get pods -l app=gla-portal-deployment -o jsonpath='{.items[0].metadata.name}')


# ==================================================
# Q6: KUBERNETES SERVICE AND ACCESS (5 MARKS)
# ==================================================

kubectl expose deployment gla-portal-deployment --type=NodePort --port=80

kubectl get services

kubectl describe service gla-portal-deployment

minikube service gla-portal-deployment --url

# Automatically use the correct NodePort

curl $(minikube service gla-portal-deployment --url)

# Port forwarding

kubectl port-forward --address 0.0.0.0 service/gla-portal-deployment 8080:80

# KEEP TERMINAL RUNNING
# DO NOT PRESS CTRL+C
# Open http://EC2-PUBLIC-IP:8080
# Take final browser screenshot

# ==================================================
# COMPLETE ASSIGNMENT
# ==================================================







<!DOCTYPE html>
<html>
<head>
    <title>Student Portal</title>
</head>
<body>
    <h1>GLA University</h1>
    <h2>Student Portal</h2>
    <p>Student Name: Paridhi shukla</p>
    <p>University Roll Number: 2415001892</p>
    <p>Welcome to GLA Student Portal</p>
</body>
</html>



Dockerfile
Dockerfile

FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80



<!DOCTYPE html>
<html>
<head>
    <title>Student Portal</title>
</head>
<body>
    <h1>GLA University</h1>
    <h2>Student Portal</h2>
    <p>Student Name: Paridhi shukla</p>
    <p>University Roll Number: 2415001892</p>
    <p>Welcome to GLA Student Portal</p>
</body>
</html>



Dockerfile
Dockerfile

FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80

