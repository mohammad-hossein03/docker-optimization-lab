# Docker Optimization Lab

A hands-on project focused on building, optimizing, and securing Docker images for a Node.js application.

The project demonstrates different Docker image optimization techniques, including multi-stage builds, non-root execution, Distroless images, build caching, and container health checks.

## Project Overview

This project uses a simple Express.js application to explore Docker best practices and compare different approaches to building container images.

## Technologies Used

- Docker
- Node.js
- Express.js
- Docker Multi-stage Builds
- Distroless Images
- Trivy

## Project Structure

```text
docker-optimization-lab/
├── app.js
├── package.json
├── package-lock.json
├── Dockerfile.basic
├── Dockerfile.optimized
├── Dockerfile.production
├── .dockerignore
└── .gitignore
```

## Optimization Techniques

### 1. Basic Docker Image
- Build a basic Node.js container image.
- Understand Dockerfile instructions and image layers.

### 2. Multi-stage Build
- Separate dependency installation from the production image.
- Reduce the final image size.
- Use lightweight Alpine-based images.
- Exclude unnecessary build dependencies.

### 3. Security Analysis
- Scan Docker images using Trivy.
- Identify known vulnerabilities in image packages and dependencies.
- Compare security findings between images.

### 4. Production-Ready Optimization
- Use Distroless base images.
- Run the application as a non-root user.
- Optimize Docker layer caching.
- Add container health checks.
- Exclude unnecessary files using `.dockerignore`.

## Getting Started

### Prerequisites

- Docker Engine
- Node.js (optional, for running the application locally)
- Trivy (optional, for image vulnerability scanning)

### Build Images

Build the basic image:

```bash
docker build -f Dockerfile.basic -t app:basic .
```

Build the optimized image:

```bash
docker build -f Dockerfile.optimized -t app:optimized .
```

Build the production image:

```bash
docker build -f Dockerfile.production -t app:production .
```

### Run the Production Container

```bash
docker run -d \
  --name app-prod \
  -p 3001:3000 \
  app:production
```

### Test the Application

```bash
curl http://localhost:3001
```

Expected response:

```json
{
  "message": "Hello from optimized container!"
}
```

### Check Container Health

```bash
docker inspect --format='{{.State.Health.Status}}' app-prod
```

### Check Container User

```bash
docker inspect --format='{{.Config.User}}' app-prod
```

### Stop and Remove the Container

```bash
docker stop app-prod
docker rm app-prod
```

## Security Scanning

Scan the optimized image with Trivy:

```bash
trivy image app:optimized
```

You can also scan the production image:

```bash
trivy image app:production
```

## Learning Objectives

- Understand Docker image layers and build caching.
- Apply multi-stage builds to reduce image size.
- Improve container security using non-root users.
- Understand Distroless container images.
- Implement Docker health checks.
- Identify image vulnerabilities using Trivy.
- Apply Docker best practices for production environments.

## Author

**Mohammad Hossein Soltani**

Junior DevOps Engineer | Computer Science Graduate
