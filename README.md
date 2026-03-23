# DevOps Project 2 — Raw Kubernetes Cluster on AWS EC2

## Overview
A production-style Kubernetes project built from scratch on bare AWS EC2 instances — no managed services, no EKS. A 2-node cluster (1 master, 1 worker) running a Dockerized Node.js app with multiple replicas, load balancing, and live scaling demonstration.

## Architecture
```mermaid
flowchart TD
    A[Developer]:::actor -->|kubectl apply| B[Master Node\nControl Plane]:::master
    B -->|schedules pods| C[Worker Node\nip-172-31-93-175]:::worker
    C -->|pulls image| D[AWS ECR\nContainer Registry]:::registry
    D -->|returns image| C
    E[Browser]:::user -->|http:30001| C
    C -->|serves traffic| F[3x Node.js Pods]:::pods

    classDef actor    fill:#e8e0f5,stroke:#b0a0d8,color:#4a3880
    classDef master   fill:#d4eee6,stroke:#8cc4b0,color:#1a6b50
    classDef worker   fill:#fef3d4,stroke:#e0c060,color:#7a5c00
    classDef registry fill:#fde0d4,stroke:#d8a090,color:#7a2a10
    classDef user     fill:#d6e8f8,stroke:#80b0d8,color:#1a4a7a
    classDef pods     fill:#e8f5e0,stroke:#a0c878,color:#2a5010
```

## Tech Stack
- **Cluster:** Kubernetes v1.29 — raw, no managed service
- **Container Runtime:** containerd
- **Network Plugin:** Calico CNI
- **Application:** Node.js / Express (from Project 1)
- **Container Registry:** AWS ECR
- **Infrastructure:** AWS EC2 Ubuntu 22.04 (t3.medium)

## Cluster Setup — What We Built

| Step | What | Command |
|------|------|---------|
| 1 | Disabled swap | `swapoff -a` |
| 2 | Loaded kernel modules | `modprobe overlay && modprobe br_netfilter` |
| 3 | Set kernel networking params | `sysctl --system` |
| 4 | Installed container runtime | `apt install containerd` |
| 5 | Installed Kubernetes components | `apt install kubelet kubeadm kubectl` |
| 6 | Initialized control plane | `kubeadm init` |
| 7 | Installed network plugin | `kubectl apply -f calico.yaml` |
| 8 | Joined worker node | `kubeadm join` |

## Project Structure
```
devops-project-2-kubernetes/
├── README.md
├── manifests/
│   ├── deployment.yaml     # 3 replica Node.js deployment with resource limits
│   └── service.yaml        # NodePort service exposing app on port 30001
└── screenshots/
    ├── cluster-nodes.png   # Both nodes in Ready state
    ├── pods-running.png    # 3 pods running
    ├── app-browser.png     # App accessible from browser
    └── scaling-demo.png    # Scaling from 3 to 6 to 2 replicas
```

## Deployment

### Apply manifests
```bash
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
```

### Verify deployment
```bash
kubectl get nodes
kubectl get pods
kubectl get svc
```

### Access the app
```
http://<worker-public-ip>:30001
```

## Scaling Demo
```bash
# Scale up to 6 replicas
kubectl scale deployment nodejs-app --replicas=6

# Scale back down to 2
kubectl scale deployment nodejs-app --replicas=2

# Watch in real time
kubectl get pods -w
```

## Troubleshooting — Real Issues We Hit

### ImagePullBackOff — ECR Authentication
**Problem:** Pods couldn't pull image from private ECR repository

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Look at Events section — shows exact error
```

**Error:** `pull access denied, no basic auth credentials`

**Fix:**
- Attach `AmazonEC2ContainerRegistryReadOnly` IAM role to worker EC2 instance
- Configure containerd with ECR credentials in `/etc/containerd/config.toml`
- Restart containerd: `sudo systemctl restart containerd`

**Prevention:** Always attach ECR read permissions to worker node IAM role at cluster creation time

---

## Key Concepts Demonstrated
- **Raw Kubernetes setup** — understanding every component that managed services hide
- **Desired state management** — Kubernetes constantly reconciles actual vs desired state
- **Pod scheduling** — scheduler places pods on nodes based on available resources
- **Self healing** — deleted pods are automatically recreated by the deployment controller
- **Horizontal scaling** — scale replicas up and down with a single command
- **Resource limits** — CPU and memory requests/limits for proper scheduling
- **CNI networking** — Calico plugin enabling pod-to-pod communication across nodes
- **NodePort service** — exposing apps to external traffic through a fixed port

## Screenshots
### Cluster — Both Nodes Ready
![Cluster Nodes](screenshots/cluster-nodes.png)

### Pods Running
![Pods Running](screenshots/pods-running.png)

### Application Live
![App Browser](screenshots/app-browser.png)

### Scaling Demo
![Scaling Demo](screenshots/scaling-demo.png)

## Lessons Learned
- Raw Kubernetes requires manual kernel module setup, swap disabling, and network parameter tuning that managed services handle automatically
- containerd does not automatically use IAM roles for ECR authentication — explicit credential configuration is required
- `kubectl describe pod` Events section is the most important debugging tool in Kubernetes
- Resource requests and limits are essential — without them the scheduler can't make intelligent placement decisions

## Author
Karmani Sethi — [LinkedIn](http://www.linkedin.com/in/karmanisethi) | [GitHub](https://github.com/karmanisethi)
