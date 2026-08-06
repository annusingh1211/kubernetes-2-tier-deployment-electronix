# 🛒 Electronix - Full Stack E-Commerce Application on Kubernetes

A production-ready full-stack E-Commerce application deployed on Kubernetes using Docker, Node.js, React, MySQL, and MongoDB.

---

## 🚀 Tech Stack

### Frontend
- React.js
- Vite
- Nginx

### Backend
- Node.js
- Express.js

### Databases
- MySQL
- MongoDB

### DevOps
- Docker
- Docker Hub
- Kubernetes (kubeadm)
- AWS EC2
- Containerd

---

# 📁 Project Structure

```
electronix/
│
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   └── config/
│
├── frontend/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── src/
│
└── k8s/
    ├── namespace.yaml
    │
    ├── mysql/
    │   ├── mysql-secret.yaml
    │   ├── mysql-pv.yaml
    │   ├── mysql-pvc.yaml
    │   ├── mysql-deployment.yaml
    │   └── mysql-service.yaml
    │
    ├── mongodb/
    │   ├── mongodb-pv.yaml
    │   ├── mongodb-pvc.yaml
    │   ├── mongodb-deployment.yaml
    │   └── mongodb-service.yaml
    │
    ├── backend/
    │   ├── backend-configmap.yaml
    │   ├── backend-secret.yaml
    │   ├── backend-deployment.yaml
    │   └── backend-service.yaml
    │
    └── frontend/
        ├── frontend-deployment.yaml
        └── frontend-service.yaml
```

---

# 🏗 Kubernetes Architecture

```
                    User
                      │
                      ▼
        Frontend Service (NodePort)
                      │
                      ▼
               React Frontend Pod
                      │
                      ▼
        Backend Service (ClusterIP)
                      │
                      ▼
              Node.js Backend Pod
               │                 │
               ▼                 ▼
      MySQL Service       MongoDB Service
               │                 │
               ▼                 ▼
          MySQL Pod        MongoDB Pod
               │                 │
               ▼                 ▼
          Persistent Volume  Persistent Volume
```

---

# ☁ Infrastructure

- AWS EC2
- kubeadm Kubernetes Cluster
- 1 Control Plane
- 1 Worker Node
- Container Runtime: containerd

---

# Docker Images

| Component | Docker Image |
|-----------|--------------|
| Frontend | annusingh12112003/ecommerce-frontend:v1 |
| Backend | annusingh12112003/ecommerce-backend:v1 |

---

# Kubernetes Resources

### Namespace

- ecommerce

### Deployments

- Frontend
- Backend
- MySQL
- MongoDB

### Services

- Frontend (NodePort)
- Backend (ClusterIP)
- MySQL (ClusterIP)
- MongoDB (ClusterIP)

### Storage

- Persistent Volume
- Persistent Volume Claim

### Configuration

- ConfigMap
- Secret

---

# Deployment Steps

### Clone Repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

---

### Deploy Namespace

```bash
kubectl apply -f k8s/namespace.yaml
```

---

### Deploy MySQL

```bash
kubectl apply -f k8s/mysql/
```

---

### Deploy MongoDB

```bash
kubectl apply -f k8s/mongodb/
```

---

### Deploy Backend

```bash
kubectl apply -f k8s/backend/
```

---

### Deploy Frontend

```bash
kubectl apply -f k8s/frontend/
```

---

# Verify Deployment

Pods

```bash
kubectl get pods -n ecommerce
```

Services

```bash
kubectl get svc -n ecommerce
```

Deployments

```bash
kubectl get deployments -n ecommerce
```

ReplicaSets

```bash
kubectl get replicasets -n ecommerce
```

Persistent Volumes

```bash
kubectl get pv
```

Persistent Volume Claims

```bash
kubectl get pvc -n ecommerce
```

---

# Useful Kubernetes Commands

Logs

```bash
kubectl logs <pod-name> -n ecommerce
```

Describe Pod

```bash
kubectl describe pod <pod-name> -n ecommerce
```

Exec into Pod

```bash
kubectl exec -it <pod-name> -n ecommerce -- sh
```

Restart Deployment

```bash
kubectl rollout restart deployment backend -n ecommerce
```

Deployment Status

```bash
kubectl rollout status deployment backend -n ecommerce
```

Scale Deployment

```bash
kubectl scale deployment backend --replicas=3 -n ecommerce
```

---

# Features

- User Authentication
- Product Management
- Shopping Cart
- Order Management
- MySQL Integration
- MongoDB Integration
- Persistent Storage
- Kubernetes Deployment
- Dockerized Microservices
- ConfigMap & Secrets
- Self-Healing Pods
- Rolling Updates
- NodePort Service Exposure

---

# Learning Outcomes

During this project I learned:

- Docker Image Creation
- Docker Hub
- Kubernetes Pods
- Deployments
- ReplicaSets
- Services
- ClusterIP
- NodePort
- ConfigMaps
- Secrets
- Persistent Volumes
- Persistent Volume Claims
- Kubernetes Debugging
- Pod Logs
- kubectl exec
- Rollout Restart
- Self-Healing
- Scaling Applications

---

# Future Improvements

- GitHub Actions CI/CD
- Helm Charts
- Ingress Controller
- HTTPS with TLS
- Horizontal Pod Autoscaler
- Prometheus Monitoring
- Grafana Dashboard

---

# Author

**Aditya Kumar Singh**

Artificial Intelligence & Machine Learning

Walchand College of Engineering, Sangli

GitHub: https://github.com/<your-github-username>

LinkedIn: https://linkedin.com/in/<your-linkedin>