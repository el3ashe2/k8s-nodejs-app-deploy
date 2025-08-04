# Kubernetes Node.js App Deployment 🚀

This is a demo project showing how to deploy a containerized Node.js application to Kubernetes using Helm and GitHub Actions.

## Features
- Node.js Express app
- Dockerized setup
- Kubernetes deployment using Helm
- GitHub Actions pipeline (build-only, no live deployment)

> 🔧 Note: This is a demo project. Actual deployment to a real Kubernetes cluster is disabled.

## Structure
```
k8s-nodejs-app-deploy/
├── app/
│   ├── Dockerfile
│   ├── index.js
│   └── package.json
├── charts/myapp/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       └── service.yaml
├── .github/workflows/
│   └── deploy.yml
```
