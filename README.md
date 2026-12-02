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


# ==================================================
# Q1: JENKINS PIPELINE - BUILD AND TEST (5 MARKS)
# ==================================================

# Create GitHub repository: GLA-Saksham-Portal

# Create index.html and Jenkinsfile in GitHub

# Jenkins Dashboard > New Item > Pipeline
# Enter name: GLA-Saksham-Portal
# Definition: Pipeline script from SCM
# SCM: Git
# Repository URL: Your GitHub repository URL
# Branch Specifier: */main
# Script Path: Jenkinsfile
# Apply > Save > Build Now

# Verify Checkout, Build, Test and SUCCESS

# Take screenshots


  docker and kubernetes:

  sudo dnf update -y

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


<!DOCTYPE html>
<html>
<head>
    <title>GLA Student Portal</title>
</head>
<body>
    <h1>Welcome to GLA Student Portal</h1>
    <p>Docker and Kubernetes Deployment Practical</p>
    <h2>Created by Paridhi</h2>
</body>
</html>


nano Dockerfile

FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

ls

cat Dockerfile

docker build -t gla-paridhi-portal:latest .

docker images

docker run -d --name gla-portal-container -p 8081:80 gla-paridhi-portal:latest

docker ps

curl http://localhost:8081

docker ps

docker stop gla-portal-container

docker ps -a

docker rm gla-portal-container

docker ps -a

docker images

docker network create gla-network

docker network ls

docker run -dit --name gla-web --network gla-network nginx

docker run -dit --name gla-client --network gla-network busybox sh

docker ps

docker network inspect gla-network

docker exec gla-client ping -c 4 gla-web

docker exec gla-client wget -qO- http://gla-web

free -h

nproc

df -h

docker --version

docker ps

docker images


cd ~

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-latest.x86_64.rpm

sudo dnf install -y ./minikube-latest.x86_64.rpm

minikube version

minikube config set driver docker

minikube start --driver=docker --cpus=2 --memory=3072 --disk-size=20g

minikube status

minikube kubectl -- get nodes

grep -qxF 'alias kubectl="minikube kubectl --"' ~/.bashrc || echo 'alias kubectl="minikube kubectl --"' >> ~/.bashrc

source ~/.bashrc

kubectl get nodes

kubectl cluster-info

docker images

minikube image load gla-paridhi-portal:latest

minikube image ls

cd ~/GLA-paridhi-Portal

cat > deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gla-student-portal
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gla-student-portal
  template:
    metadata:
      labels:
        app: gla-student-portal
    spec:
      containers:
        - name: student-portal
          image: gla-paridhi-portal:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
EOF

cat deployment.yaml


kubectl apply -f deployment.yaml

kubectl rollout status deployment/gla-student-portal --timeout=180s

kubectl get deployments

kubectl get pods

kubectl get replicasets

kubectl describe deployment gla-student-portal

kubectl describe pod $(kubectl get pods -l app=gla-student-portal -o jsonpath='{.items[0].metadata.name}')


kubectl get all

cd ~/GLA-paridhi-Portal

cat > service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: gla-student-portal-service
spec:
  type: ClusterIP
  selector:
    app: gla-student-portal
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
EOF

cat > service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: gla-student-portal-service
spec:
  type: ClusterIP
  selector:
    app: gla-student-portal
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
EOF
cat service.yaml
kubectl apply -f service.yaml
kubectl get services
kubectl describe service gla-student-portal-service
kubectl get endpoints gla-student-portal-service
kubectl port-forward --address 0.0.0.0 service/gla-student-portal-service 8082:80
curl http://localhost:8082




























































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

