# SmartShop Platform

A cloud-native e-commerce platform built with a modular microservices architecture. It simulates a full online store environment with independent services for user authentication, product management, order processing, and payment handling.

## 📦 Features

- Microservices for Auth, Products, Orders, and Payments
- API Gateway to route and manage requests
- Dockerized services for isolated development
- Kubernetes manifests for cloud-native deployment
- CI/CD pipeline using GitHub Actions
- Optional monitoring stack with Prometheus and Grafana

## 🚀 How to Run with Docker Compose

1. Clone the repository:
   ```bash
   git clone https://github.com/Hedil-Acheche/smartshop-platform.git
   cd smartshop-platform
   ```
2. Run all services:
   ```bash
   docker-compose up --build
   ```

## ☸️ Kubernetes Deployment (optional)

1. Ensure `kubectl` and `minikube` are installed.
2. Start Minikube:
   ```bash
   minikube start
   ```
3. Apply manifests:
   ```bash
   kubectl apply -f k8s/
   ```

## 🔄 CI/CD Pipeline

- Configured in `.github/workflows/ci-cd.yml`
- Automatically builds, tests, and deploys on push to `main`

## 📊 Monitoring

Optional setup includes Prometheus and Grafana dashboards. Configuration files are in the `monitoring/` directory.

## 📁 Project Structure

```
smartshop-platform/
├── services/        # Auth, Products, Orders, Payments
├── api-gateway/     # Central gateway for routing
├── database/        # SQL init script
├── monitoring/      # Prometheus & Grafana setup
├── .github/         # GitHub Actions workflow
├── docker-compose.yml
├── k8s/             # Kubernetes manifests
├── README.md
└── LICENSE
```

## 📝 License

This project is licensed under the MIT License.