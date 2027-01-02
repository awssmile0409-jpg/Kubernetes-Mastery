# Phase 1 — Development Setup

## 1. Overview

Phase 1 establishes the application foundation and Kubernetes development
environment for the Kubernetes Mastery project.

During this phase:

- The frontend runs directly on AWS EC2 using React + Vite.
- The backend runs directly on AWS EC2 using Python + FastAPI.
- PostgreSQL runs inside a kubeadm-based Kubernetes development cluster.
- The backend connects to PostgreSQL through `kubectl port-forward`.

> Environment: These instructions target an EC2 instance running Amazon Linux.
> Run the development commands on that instance, not in local Windows PowerShell.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React + Vite |
| Backend | Python + FastAPI |
| Database | PostgreSQL |
| Infrastructure | AWS EC2 |
| Operating system | Amazon Linux |
| Kubernetes | kubeadm-based development cluster |
| Version control | Git |
| Remote repository | GitHub |

## 3. Architecture

### 3.1 Application Overview

```text
User
  |
  v
React + Vite
  |
  | HTTP
  v
Python + FastAPI
  |
  | PostgreSQL protocol
  v
PostgreSQL
```

### 3.2 Development Environment

```text
AWS EC2 — Amazon Linux
|
+-- React + Vite Development Server
|   +-- Port: 5173
|
+-- FastAPI Development Server
|   +-- Port: 8000
|
+-- kubectl port-forward
|   +-- Local port: 15432
|
+-- Kubernetes Development Cluster
    |
    +-- Namespace: kubernetes-mastery
        |
        +-- PostgreSQL
            +-- Port: 5432
```

The frontend and backend run outside Kubernetes during Phase 1.
PostgreSQL runs inside the Kubernetes development cluster.

### 3.3 Application Communication Flow

```text
React Application
  |
  | /api requests
  v
Vite Development Proxy
  |
  | HTTP — 127.0.0.1:8000
  v
FastAPI
  |
  | PostgreSQL — 127.0.0.1:15432
  v
kubectl port-forward
  |
  v
Kubernetes API Server
  |
  v
Selected PostgreSQL Pod:5432
```

1. Vite forwards application API requests to FastAPI.
2. FastAPI connects to PostgreSQL through the local port-forward.
3. The PostgreSQL Service selects a backing Pod and resolves the target
   port for the port-forward connection.

### 3.4 Development Ports

| Component | Port |
|---|---|
| Vite development server | `5173` |
| FastAPI development server | `8000` |
| PostgreSQL local port-forward | `15432` |
| PostgreSQL Service | `5432` |

## 4. Repository and Application Configuration

### 4.1 Repository

| Setting | Value |
|---|---|
| Project directory | `~/Kubernetes-Mastery` |
| Primary Git branch | `main` |

### 4.2 Configuration Files

| File | Purpose |
|---|---|
| `backend/app/config.py` | Centralized backend configuration |
| `backend/.env` | Environment-specific backend configuration |
| `backend/.env.example` | Backend environment configuration template |
| `frontend/vite.config.js` | Frontend development and proxy configuration |

### 4.3 Database Connection

The backend uses the local PostgreSQL port-forward address:

```dotenv
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=15432
```

### 4.4 Credential Handling

- Do not store actual credentials in this documentation.
- Do not commit `backend/.env` to Git.
- Do not include actual credentials in `backend/.env.example`.

## 5. Kubernetes Resources

### 5.1 Resource Organization

```text
Kubernetes Cluster
|
+-- Namespace: kubernetes-mastery
|   |
|   +-- PostgreSQL Deployment
|   |   |
|   |   +-- PostgreSQL ReplicaSet
|   |       |
|   |       +-- PostgreSQL Pod
|   |
|   +-- PostgreSQL Service
|   +-- PostgreSQL Secret
|   +-- PostgreSQL PVC: postgresql-pvc
|
+-- PostgreSQL PV: postgresql-pv
```

Resource relationships:

- The Deployment manages the ReplicaSet.
- The ReplicaSet maintains the desired PostgreSQL Pod.
- The PersistentVolumeClaim binds to the PersistentVolume.
- The PersistentVolume is cluster-scoped.
- The PersistentVolumeClaim is namespace-scoped.

### 5.2 PostgreSQL Development Storage

| Configuration | Value |
|---|---|
| PersistentVolume | `postgresql-pv` |
| PersistentVolumeClaim | `postgresql-pvc` |
| Capacity | `5Gi` |
| Access mode | `ReadWriteOnce` |
| Reclaim policy | `Retain` |
| Storage type | `hostPath` |
| Storage path | `/var/lib/kubernetes-mastery/postgresql` |

PostgreSQL uses persistent storage backed by the EC2 node's local filesystem.

Data can survive Pod replacement on the same node, provided the underlying
storage remains available.

> This storage configuration is intended for a single-node development
> environment. It is not production-grade database storage.

## 6. Development Workflow

Run the following commands on the EC2 Amazon Linux instance.

### 6.1 Verify Kubernetes

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace kubernetes-mastery
kubectl get deployment,pods,service,pvc -n kubernetes-mastery
```

Confirm that the current context corresponds to the intended development
cluster before proceeding.

### 6.2 Terminal 1 — Start PostgreSQL Port Forwarding

```bash
kubectl port-forward \
  -n kubernetes-mastery \
  service/postgresql 15432:5432
```

Keep this terminal running.

### 6.3 Terminal 2 — Start FastAPI

```bash
cd ~/Kubernetes-Mastery/backend
source .venv/bin/activate
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Keep this terminal running.

### 6.4 Terminal 3 — Start React + Vite

```bash
cd ~/Kubernetes-Mastery/frontend
npm run dev
```

Keep this terminal running.

Use the URL displayed by Vite.

When accessing the application from a local browser through VS Code
Remote SSH, forward the Vite development port using the Ports tab.

### 6.5 Terminal 4 — Verify Backend Connectivity

Check application health:

```bash
curl --fail-with-body http://127.0.0.1:8000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

Check database connectivity:

```bash
curl --fail-with-body http://127.0.0.1:8000/health/database
```

Expected response:

```json
{
  "status": "healthy",
  "database": "connected"
}
```

### 6.6 Review Git Changes

```bash
cd ~/Kubernetes-Mastery
git status
git diff
```

Stage, review, commit, and push only the intended project changes.

## 7. Operational Guidelines

### 7.1 Kubernetes CLI Safety

- Manage Kubernetes resources using `kubectl`.
- Verify the current context before important Kubernetes operations.
- Explicitly specify `-n kubernetes-mastery` when operating on
  namespace-scoped application resources.

### 7.2 Development Environment Limitations

- The frontend and backend run directly on EC2.
- PostgreSQL runs inside the Kubernetes development cluster.
- PostgreSQL connectivity depends on an active `kubectl port-forward` session.
- PostgreSQL storage uses node-local `hostPath` storage.
- The environment is intended for development.
- Development ports do not need to be exposed publicly.

## 8. Phase 1 Outcome

Phase 1 establishes:

- The application architecture.
- The EC2-based development workflow.
- The Kubernetes development foundation.
- The PostgreSQL environment and persistent storage.
- Backend-to-database connectivity.

Subsequent phases progressively introduce:

- Application containerization.
- Additional Kubernetes workloads.
- Networking.
- Configuration management.
- Deployment automation.
- Production infrastructure.
