# CI/CD Pipeline Example

This project demonstrates an end-to-end CI/CD pipeline using:
- Jenkins
- Maven
- SonarQube
- DockerHub
- Kubernetes
- ArgoCD

## Repositories

- `sample-app` → Application code + Jenkinsfile
- `manifests-repo` → Kubernetes manifests

## Flow

1. Developer pushes code to `sample-app` repo.
2. Jenkins builds & tests with Maven, runs SonarQube checks.
3. Docker image built & pushed to DockerHub.
4. Jenkins updates `manifests-repo` with new image tag.
5. ArgoCD syncs changes and deploys to Kubernetes.
