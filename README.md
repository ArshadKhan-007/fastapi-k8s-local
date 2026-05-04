# K8s-Project — Task Engine

A FastAPI backend deployed locally using Kubernetes (KinD).

---

## Stack

- **App**: FastAPI
- **Image**: `arshadkhan007/task-engine-v1:v2` (Docker Hub)
- **Orchestration**: Kubernetes (KinD)
- **Cluster**: 1 Control Plane + 2 Worker Nodes

---

## Project Structure

```
├── kind-config.yaml        # KinD cluster config (1 control plane + 2 workers)
└── k8s/
    ├── namespace.yaml      # Namespace: task-engine
    ├── deployment.yaml     # FastAPI deployment (2 replicas)
    └── service.yaml        # ClusterIP service
```

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [KinD](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

## Setup

**1. Create the cluster**

Create a `kind-config.yaml` file:
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

Optionally, add port mappings to worker nodes if you want to access the app without `port-forward`:
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
    extraPortMappings:
      - containerPort: 8000
        hostPort: 8000
        protocol: TCP
  - role: worker
    extraPortMappings:
      - containerPort: 8000
        hostPort: 8001
        protocol: TCP
```

Then run:
```bash
kind create cluster --name task-engine --config=kind-config.yaml
```

**2. Apply manifests**
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
```

**3. Verify**
```bash
kubectl get nodes
kubectl get pods -n task-engine
kubectl get svc -n task-engine
```

**4. Access the app**
```bash
kubectl port-forward service/task-engine-svc 8000:8000 -n task-engine
```

Open `http://localhost:8000` in your browser.

---

## Useful Commands

| Command | Description |
|---|---|
| `kubectl get pods -n task-engine` | List all pods |
| `kubectl logs <pod-name> -n task-engine` | View pod logs |
| `kubectl scale deployment/task-engine --replicas=3 -n task-engine` | Scale deployment |
| `kubectl rollout undo deployment/task-engine -n task-engine` | Rollback deployment |
| `kind delete cluster --name task-engine` | Delete cluster |

---

## Architecture

```
Browser
   ↓
kubectl port-forward
   ↓
ClusterIP Service (task-engine-svc)
   ↓
Deployment (2 replicas)
   ↓
Pods (FastAPI containers)
```
