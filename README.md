
##  Kubernetes Architecture (K8s)

### 💡 Fun Fact First
> **Why is Kubernetes called K8s?**
> "Kubernetes" has **8 letters** between K and S → `K[ubernete]s = K8s`

---

## 🧠 What I Learned

Kubernetes is a **container orchestration platform** that goes beyond Docker by offering:

| Feature | Docker | Kubernetes |
|---|---|---|
| Deployment | Single host | Cluster (multi-node) |
| Healing | Manual restart | ✅ Auto Healing |
| Scaling | Manual | ✅ Auto Scaling |
| Load Balancing | Basic | ✅ Enterprise-grade |
| Networking | Bridge (Docker0) | ✅ Advanced (Kube-Proxy) |

---

## 🏗️ Kubernetes Architecture

Kubernetes is divided into two planes:

```
┌─────────────────────────────────────────────────────────┐
│                     CONTROL PLANE                        │
│              (Master Node — Brain of K8s)                │
│                                                          │
│   🔐 API Server   💾 etcd   📅 Scheduler                │
│   🔄 Controller Manager   ☁️ Cloud Controller Manager   │
└─────────────────────┬───────────────────────────────────┘
                      │  gRPC / REST
┌─────────────────────▼───────────────────────────────────┐
│                      DATA PLANE                          │
│              (Worker Node — Muscle of K8s)               │
│                                                          │
│        🔧 Kubelet   🌐 Kube-Proxy   🐳 Container Runtime │
└─────────────────────────────────────────────────────────┘
```

---

## ⚙️ Control Plane Components

### 🔐 API Server
- The **heart** of Kubernetes
- Every request (kubectl, UI, CI/CD pipelines) goes through here
- Handles authentication & authorization
- Exposes the Kubernetes cluster to the external world

### 💾 etcd
- A distributed **key-value store**
- Stores the **entire cluster state and configuration**
- Source of truth — if the cluster breaks, restore from etcd
- Think of it as the **backup brain** of Kubernetes

### 📅 Scheduler
- Decides **which worker node** a pod will run on
- Considers: resource availability, affinity rules, taints & tolerations
- API Server makes the decision → Scheduler executes it

### 🔄 Controller Manager
- Manages all built-in **Kubernetes controllers**
- Examples: ReplicaSet, Deployment, DaemonSet controllers
- Ensures **desired state = actual state** at all times
- Enables Auto Healing and Auto Scaling behaviour

### ☁️ Cloud Controller Manager (CCM)
- Bridges Kubernetes with **cloud provider APIs** (AWS, Azure, GCP)
- Handles cloud-specific resources: Load Balancers, Storage, Routes
- **Not required** for on-premise Kubernetes clusters
- Open source — cloud providers implement their own CCM logic

---

## 🔧 Data Plane (Worker Node) Components

### 🔧 Kubelet
- Agent that runs on **every worker node**
- Ensures pods are **always in running state**
- Reports pod health back to the API Server
- Triggers Auto Healing by notifying the control plane when a pod fails

### 🌐 Kube-Proxy
- Manages **networking** on each worker node
- Assigns **IP addresses** to pods using Linux iptables
- Provides **default load balancing** across multiple pod replicas
- Equivalent to Docker's bridge networking (docker0), but more powerful

### 🐳 Container Runtime
- The engine that **actually runs containers** inside pods
- Kubernetes is runtime-agnostic — supports:
  - `containerd` ✅
  - `CRI-O` ✅
  - `Docker shim` ✅ (any CRI-compliant runtime)
- Must implement the **Container Runtime Interface (CRI)** standard

---

## 🔄 Pod Creation — Step by Step

This is what happens under the hood when you run `kubectl apply -f pod.yaml`:

```
Step 1 → User runs:          kubectl apply -f pod.yaml
Step 2 → API Server:         Authenticates request → writes pod spec to etcd
Step 3 → etcd:               Stores pod definition as key-value pair
Step 4 → Scheduler:          Watches API Server → picks best worker node
Step 5 → Kubelet:            Detects pod assigned to its node → calls container runtime
Step 6 → Container Runtime:  Pulls image → creates & starts container
Step 7 → Kube-Proxy:         Assigns pod IP via iptables → pod is network-reachable
Step 8 → Kubelet:            Reports pod status = Running back to API Server
```

