# Satellite Service - Solution Documentation

## Overview

This document provides instructions for running the Satellite Service Docker container locally and deploying it to Kubernetes using Helm.

## Prerequisites

- Docker Desktop (running)
- Local Kubernetes cluster (minikube recommended)
- kubectl configured
- Helm v3.x

## 1. Running the Docker Image with Correct Configuration

### Issue Identified

The container initially fails to start due to missing environment variables.

### Solution

The service requires two environment variables:
- `SATELLITE_NAME` - Name of the satellite (e.g., "Hubble")
- `SATELLITE_DESTINATION` - Destination for satellite data (e.g., "Earth")

### Commands

```bash
# Load the Docker image
docker load -i devops-takehome-arm64.tar

# Run the container with proper configuration
docker run -d \
  -p 8080:8080 \
  -e SATELLITE_NAME=Hubble \
  -e SATELLITE_DESTINATION=Earth \
  --name satellite-server \
  satellite-server:arm64

# Verify the service is running
docker ps | grep satellite

# Test the endpoints
curl http://localhost:8080/
# Expected: {"satellite_destination":"Earth","satellite_name":"Hubble"}

curl http://localhost:8080/satellite/status
# Expected: {"mirrors":["Operational","Recalibration in progress","Operational","Offline"]}

# View logs
docker logs satellite-server

# Stop and remove container
docker stop satellite-server && docker rm satellite-server
```

## 2. Deploying to Kubernetes Using Helm

### Helm Chart Structure

The chart includes:
- **Deployment** - 2 replicas with resource limits and health probes
- **Service** - ClusterIP for internal cluster access
- **CronJob** - Monitors satellite status every 2 minutes

### Deployment Steps

```bash
# 1. Start your Kubernetes cluster (minikube example)
minikube start --driver=docker

# 2. Load the Docker image into the cluster
minikube image load satellite-server:arm64

# 3. Deploy using Helm
helm install satellite helm/satellite-service

# 4. Verify deployment
kubectl get all

# Expected output should show:
# - 2 running pods (satellite-satellite-service-*)
# - 1 service (satellite-satellite-service)
# - 1 deployment (satellite-satellite-service)
# - 1 cronjob (satellite-satellite-service-status-monitor)
```

### Environment-Specific Deployments

Deploy with environment-specific configurations:

```bash
# Development (1 replica, lower resources)
helm install satellite helm/satellite-service -f helm/satellite-service/values-dev.yaml

# Staging (2 replicas, medium resources)
helm install satellite helm/satellite-service -f helm/satellite-service/values-staging.yaml

# Production (3 replicas, higher resources)
helm install satellite helm/satellite-service -f helm/satellite-service/values-prod.yaml
```

### Upgrading and Managing the Release

```bash
# Upgrade the release
helm upgrade satellite helm/satellite-service

# View release history
helm history satellite

# Rollback to previous version
helm rollback satellite

# Uninstall the release
helm uninstall satellite
```

## 3. Testing and Validation Steps

### Verify Deployment Health

```bash
# Check all resources
kubectl get all

# Check pod status (should show READY 1/1, STATUS Running)
kubectl get pods -l app.kubernetes.io/name=satellite-service

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=satellite-service --timeout=60s

# View pod details and events
kubectl describe pod -l app.kubernetes.io/name=satellite-service
```

### Test Service Endpoints

```bash
# Port forward to access the service
kubectl port-forward svc/satellite-satellite-service 8080:8080 &

# Wait for port forward to establish
sleep 2

# Test root endpoint
curl http://localhost:8080/
# Expected: {"satellite_destination":"Earth","satellite_name":"Hubble"}

# Test status endpoint
curl http://localhost:8080/satellite/status
# Expected: {"mirrors":["...","...","...","..."]}

# Stop port forwarding
pkill -f "kubectl port-forward"
```

### Verify CronJob Monitoring

```bash
# View CronJob status
kubectl get cronjob

# List all job executions
kubectl get jobs -l app.kubernetes.io/component=cronjob

# View logs from the latest CronJob run (wait 2 minutes for first execution)
kubectl logs -l app.kubernetes.io/component=cronjob --tail=50

# Expected output shows:
# - Satellite status check with timestamp
# - HTTP Status: 200
# - Mirror status analysis
# - Health determination (HEALTHY/WARNING/UNHEALTHY)
```

### Manually Trigger CronJob (For Testing)

```bash
# Create a manual job from the CronJob
kubectl create job --from=cronjob/satellite-satellite-service-status-monitor manual-test

# View the job logs
kubectl logs job/manual-test

# Cleanup manual test job
kubectl delete job manual-test
```

### Validate Resource Usage

```bash
# Check resource consumption
kubectl top pods -l app.kubernetes.io/name=satellite-service

# Verify resource limits are applied
kubectl describe pod -l app.kubernetes.io/name=satellite-service | grep -A 5 "Limits"
```

### Test Service Within Cluster

```bash
# Run a debug pod to test internal connectivity
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -- sh

# Inside the debug pod, test the service:
curl http://satellite-satellite-service:8080/
curl http://satellite-satellite-service:8080/satellite/status
exit
```

## Troubleshooting

### Pods Not Starting

```bash
# Check pod events
kubectl describe pod -l app.kubernetes.io/name=satellite-service

# Check pod logs
kubectl logs -l app.kubernetes.io/name=satellite-service

# Common issues:
# - ImagePullBackOff: Ensure image is loaded into cluster
# - CrashLoopBackOff: Check environment variables are set
```

### Service Not Accessible

```bash
# Verify service endpoints exist
kubectl get endpoints satellite-satellite-service

# Check service configuration
kubectl get svc satellite-satellite-service -o yaml
```

### CronJob Not Running

```bash
# Check CronJob status and schedule
kubectl describe cronjob satellite-satellite-service-status-monitor

# View recent jobs
kubectl get jobs -l app.kubernetes.io/component=cronjob --sort-by=.metadata.creationTimestamp
```

## Configuration

### Key Helm Values

Customize the deployment by modifying `helm/satellite-service/values.yaml`:

```yaml
# Number of replicas
replicaCount: 2

# Satellite configuration
satellite:
  name: "Hubble"
  destination: "Earth"

# Resource limits
resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi

# CronJob schedule (cron format)
cronjob:
  enabled: true
  schedule: "*/2 * * * *"  # Every 2 minutes
```

## Summary

This solution provides:
- ✅ Docker container with proper environment variable configuration
- ✅ Complete Helm chart with Deployment, Service, and CronJob
- ✅ Multi-environment support (dev/staging/prod)
- ✅ Automated health monitoring with intelligent status analysis
- ✅ Production-ready resource management and health checks
- ✅ Comprehensive testing and validation procedures

All components follow Kubernetes best practices and are ready for production deployment.

