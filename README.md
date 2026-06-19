# AWS EC2 Docker Deployment Guide

## Overview

This guide explains how to deploy the backend application on AWS EC2 using Docker. By following these steps, anyone can deploy the application from the GitHub repository to a production server.

---

# Prerequisites

Before starting, ensure you have:

* AWS Account
* AWS EC2 Access
* Git Installed
* Docker Installed Locally (optional for testing)
* Backend Source Code Available on GitHub
* SSH Key Pair (.pem file)

---

# Step 1: Launch AWS EC2 Instance

1. Login to AWS Console.
2. Navigate to EC2 Dashboard.
3. Click **Launch Instance**.

### Instance Configuration

| Setting        | Value                |
| -------------- | -------------------- |
| Name           | backend-server       |
| OS             | Ubuntu 24.04 LTS     |
| Instance Type  | t3.micro (Free Tier) |
| Storage        | 20 GB                |
| Key Pair       | Create New Key Pair  |
| Security Group | Create New           |

### Security Group Rules

#### Inbound Rules

| Type       | Port                       |
| ---------- | -------------------------- |
| SSH        | 22                         |
| HTTP       | 80                         |
| HTTPS      | 443                        |
| Custom TCP | 5000 (or application port) |

Click **Launch Instance**.

---

# Step 2: Connect to EC2 Instance

Open terminal (PowerShell/Linux/macOS).

```bash
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
```

Example:

```bash
ssh -i backend-key.pem ubuntu@13.232.xxx.xxx
```

Successful connection:

```bash
ubuntu@ip-172-31-xx-xx:~$
```

---

# Step 3: Update Server

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Step 4: Install Docker

Install Docker:

```bash
sudo apt install docker.io -y
```

Enable Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Verify installation:

```bash
docker --version
```

Expected Output:

```bash
Docker version xx.xx.x
```

---

# Step 5: Allow Current User to Run Docker

```bash
sudo usermod -aG docker ubuntu
```

Apply changes:

```bash
newgrp docker
```

Verify:

```bash
docker ps
```

---

# Step 6: Install Git

```bash
sudo apt install git -y
```

Verify:

```bash
git --version
```

---

# Step 7: Clone Repository

```bash
git clone https://github.com/your-org/your-repository.git
```

Navigate to project:

```bash
cd your-repository
```

---

# Step 8: Create Environment File

Create .env file:

```bash
nano .env
```

Example:

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

NODE_ENV=production
```

Save file.

---

# Step 9: Verify Dockerfile

Ensure project contains:

```text
Dockerfile
package.json
src/
.env
```

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm","start"]
```

---

# Step 10: Build Docker Image

Build application image:

```bash
docker build -t backend-app .
```

Verify:

```bash
docker images
```

Expected:

```text
backend-app
latest
```

---

# Step 11: Run Docker Container

```bash
docker run -d \
--name backend-app \
-p 5000:5000 \
--env-file .env \
backend-app
```

Verify running container:

```bash
docker ps
```

---

# Step 12: Verify Application

Open browser:

```text
http://YOUR_PUBLIC_IP:5000
```

Or test using curl:

```bash
curl http://localhost:5000
```

Expected response:

```json
{
  "status":"success"
}
```

---

# Step 13: View Logs

```bash
docker logs backend-app
```

Live logs:

```bash
docker logs -f backend-app
```

---

# Step 14: Restart Container

```bash
docker restart backend-app
```

---

# Step 15: Stop Container

```bash
docker stop backend-app
```

---

# Step 16: Remove Container

```bash
docker rm backend-app
```

---

# Step 17: Deploy New Changes

Pull latest code:

```bash
git pull origin main
```

Stop old container:

```bash
docker stop backend-app
docker rm backend-app
```

Build new image:

```bash
docker build -t backend-app .
```

Run updated container:

```bash
docker run -d \
--name backend-app \
-p 5000:5000 \
--env-file .env \
backend-app
```

---

# Useful Docker Commands

### Running Containers

```bash
docker ps
```

### All Containers

```bash
docker ps -a
```

### Docker Images

```bash
docker images
```

### Container Logs

```bash
docker logs backend-app
```

### Enter Container

```bash
docker exec -it backend-app sh
```

---

# Production Recommendations

* Use Nginx as Reverse Proxy.
* Configure SSL using Let's Encrypt.
* Use GitHub Actions for CI/CD.
* Store secrets in AWS Secrets Manager.
* Enable CloudWatch Monitoring.
* Enable AWS Backups.
* Use Docker Compose for multi-service deployments.

---

# Deployment Flow Summary

```text
Launch EC2
    ↓
Connect via SSH
    ↓
Install Docker
    ↓
Clone GitHub Repository
    ↓
Create .env
    ↓
Build Docker Image
    ↓
Run Docker Container
    ↓
Verify Application
    ↓
Production Ready
```
