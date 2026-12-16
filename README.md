# Docker, Kubernetes & CI/CD Practice

A personal container/DevOps lab using a Vite frontend, multi-stage Docker build, GitHub Actions, GitHub Container Registry (GHCR), Trivy scanning, and Kubernetes/Prometheus configuration.

> This repository demonstrates CI and Kubernetes manifests. It does **not** implement automatic deployment to a live Kubernetes cluster or claim enterprise/AKS production use.

## Pipeline and components

```text
Git push to master
  └─ GitHub Actions
      ├─ Build Docker image (Node/Vite → Nginx)
      ├─ Scan local image with Trivy (HIGH/CRITICAL)
      └─ Publish the scanned image to GHCR only after a passing scan

Kubernetes (manual deployment)
  ├─ Deployment: 4 Nginx frontend replicas, HTTP probes and resource settings
  ├─ nginx-prometheus-exporter sidecar
  ├─ Service: HTTP + metrics
  ├─ ServiceMonitor: Prometheus Operator discovery
  └─ PrometheusRule: app availability alert
```

## Repository contents

- `Dockerfile`: multi-stage application build and Nginx image, with Alpine runtime security updates.
- `nginx.conf`: SPA fallback and Nginx status endpoint.
- `.github/workflows/CI.yml`: image build, pre-publication Trivy scan, GHCR publish.
- `k8s/deployment.yml`: Deployment, exporter sidecar, and Service.
- `k8s/servicemonitor.yml` and `k8s/prometheusrule.yml`: monitoring and alert configuration.

## Build locally

```bash
docker build -t frontend-app:local .
docker run --rm -p 8080:80 frontend-app:local
# Open http://localhost:8080
```

## Kubernetes setup (manual)

1. Prepare a Kubernetes cluster with `kubectl` access.
2. Install a compatible Prometheus Operator stack if using `ServiceMonitor`/`PrometheusRule`.
3. Update the image reference in `k8s/deployment.yml` to an image that exists in your registry.
4. If the image is private, create an image pull secret named `ghcr-secret` in the deployment namespace; otherwise remove the `imagePullSecrets` reference.
5. Apply the manifests and verify the workloads:

```bash
kubectl apply -f k8s/deployment.yml
kubectl get deployment,svc,pods
kubectl apply -f k8s/servicemonitor.yml
kubectl apply -f k8s/prometheusrule.yml
```

The monitoring manifests assume a Prometheus release label `release: monitoring` and a default application namespace. Adapt these selectors to your cluster.

## CI evidence

[Historical successful build and image publishing run (previous workflow)](https://github.com/SunTao2022/frontend-app/actions/runs/32654323711).

## Known limitations / next steps

- Review build-stage npm audit results separately from runtime image scanning; the Vite development dependency and its lockfile need periodic updates.

- The revised workflow scans the exact local image before publishing it. Pull requests do not publish. A separate publishing job uses the repository-scoped `GITHUB_TOKEN`; existing GHCR packages may need to grant this repository Actions write access. Review the latest Actions results before relying on the new workflow.
- Deployment manifests pin a specific image SHA and are **not** automatically updated by CI.
- The main container has HTTP readiness/liveness probes and example resource requests and limits; tune them against measured workload performance.
- The Trivy action is pinned to the verified v0.36.0 commit. Review and update dependencies periodically.
- Confirm that the Nginx exporter can access `stub_status` and that Prometheus correctly discovers the metrics Service.

## Author

[Tao Sun](https://www.linkedin.com/in/tao-sun-3437462b6/) · [GitHub](https://github.com/SunTao2022)
