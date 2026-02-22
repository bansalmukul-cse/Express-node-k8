# Express Node.js Kubernetes Demo

A demonstration of deploying a Node.js Express application on Kubernetes with Docker containerization.

## 📋 Overview

This project showcases best practices for containerizing and deploying a Node.js Express application to a Kubernetes cluster. It includes:

- **Express.js Server**: Lightweight Node.js HTTP server
- **Docker Containerization**: Complete Docker setup for containerizing the application
- **Kubernetes Deployment**: Production-ready Kubernetes manifests for deployment and service configuration
- **Service Exposure**: Kubernetes service configuration for external access

## 🏗️ Architecture

```
Express API
    ↓
Docker Container (Node.js Runtime)
    ↓
Kubernetes Pod
    ↓
Kubernetes Service (Load Balancer)
```

## 🚀 Quick Start

### Prerequisites
- Docker
- Kubernetes cluster (Minikube, Docker Desktop, or cloud provider)
- kubectl CLI
- Node.js (optional, for local development)

### Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run the application:**
   ```bash
   npm start
   ```

   The application will be available at `http://localhost:3000`

## 🐳 Docker

### Build the Docker Image

```bash
docker build -t express-node-app:latest .
```

### Run Container Locally

```bash
docker run -p 3000:3000 express-node-app:latest
```

## ☸️ Kubernetes Deployment

### Deploy to Kubernetes

1. **Apply the deployment:**
   ```bash
   kubectl apply -f deployment-node-app.yml
   ```

2. **Create the service:**
   ```bash
   kubectl apply -f service-node-app.yml
   ```

3. **Check deployment status:**
   ```bash
   kubectl get deployments
   kubectl get pods
   kubectl get services
   ```

### Access the Application

Depending on your Kubernetes setup:

**Minikube:**
```bash
minikube service express-node-service
```

**Load Balancer (Cloud Provider):**
```bash
kubectl get services express-node-service
# Use the EXTERNAL-IP
```

**Port Forward (Development):**
```bash
kubectl port-forward svc/express-node-service 3000:3000
```

## 📁 Project Structure

```
express-demo/
├── index.js                    # Main Express application
├── package.json                # Node.js dependencies and metadata
├── package-lock.json           # Dependency lock file
├── Dockerfile                  # Docker image definition
├── deployment-node-app.yml     # Kubernetes Deployment manifest
├── service-node-app.yml        # Kubernetes Service manifest
└── README.md                   # This file
```

## 📝 Key Files

### index.js
Entry point for the Express application with basic HTTP server setup.

### Dockerfile
Contains instructions to build a Docker image:
- Uses official Node.js runtime
- Sets working directory
- Installs dependencies
- Exposes port 3000
- Starts the application

### Kubernetes Manifests

**deployment-node-app.yml**: Defines:
- Number of replicas
- Container image and port
- Resource requests and limits
- Environment variables

**service-node-app.yml**: Defines:
- Service type (ClusterIP, NodePort, or LoadBalancer)
- Port mapping
- Label selectors for pod communication

## 🔧 Configuration

### Environment Variables
Configure the following as needed:
- `NODE_ENV`: Set to `production` in Kubernetes
- `PORT`: Application port (default: 3000)

### Scaling
Adjust replicas in `deployment-node-app.yml`:
```yaml
spec:
  replicas: 3  # Change this value
```

## 📊 Monitoring & Debugging

### View Deployment Logs
```bash
kubectl logs -f deployment/express-node-deployment
```

### Describe Pod Details
```bash
kubectl describe pod <pod-name>
```

### Access Deployment Events
```bash
kubectl get events
```

## 🔄 Updating the Application

1. **Update code**
2. **Build new Docker image:**
   ```bash
   docker build -t express-node-app:v2 .
   ```
3. **Update deployment image reference**
4. **Apply changes:**
   ```bash
   kubectl apply -f deployment-node-app.yml
   ```

## 📦 Dependencies

- **express**: Web application framework
- **Node.js**: JavaScript runtime

See `package.json` for complete dependency list.

## 🤝 Contributing

Feel free to fork, modify, and submit pull requests.

## 📄 License

This project is open source and available under the MIT License.

## 📞 Support

For issues or questions, please create an issue in the repository.

---

**Last Updated:** February 2026
