# Cluster Architecture, Installation & Configuration

**CKA Exam Weight: 25%**

This domain covers the design, installation, configuration, and lifecycle management of Kubernetes clusters.
It is the second-largest domain by weight and underpins every other topic in the exam.

---

## Table of Contents

1. [Kubernetes Architecture Overview](#1-kubernetes-architecture-overview)
2. [Control Plane Components](#2-control-plane-components)
3. [Node Components](#3-node-components)
4. [kubeadm: Cluster Bootstrap](#4-kubeadm-cluster-bootstrap)
5. [High Availability Control Plane](#5-high-availability-control-plane)
6. [etcd: Architecture, Backup, and Restore](#6-etcd-architecture-backup-and-restore)
7. [Cluster Upgrade with kubeadm](#7-cluster-upgrade-with-kubeadm)
8. [Certificate Management](#8-certificate-management)
9. [RBAC: Roles, Bindings, Users, ServiceAccounts](#9-rbac-roles-bindings-users-serviceaccounts)
10. [Helm: Package Management](#10-helm-package-management)
11. [Kustomize: Configuration Management](#11-kustomize-configuration-management)
12. [Extension Interfaces: CNI, CSI, CRI](#12-extension-interfaces-cni-csi-cri)
13. [CRDs and Operators](#13-crds-and-operators)
14. [Practice Questions](#14-practice-questions)

> **DescomplicandoKubernetes cross-references:** day-1, day-5, day-11+

---

## 1. Kubernetes Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE                                │
│                                                                     │
│  ┌─────────────────┐   ┌──────────────┐   ┌─────────────────────┐  │
│  │   kube-apiserver│   │  etcd (DB)   │   │  kube-scheduler     │  │
│  │  (REST gateway) │◄──►  (key-value) │   │  (pod placement)    │  │
│  └────────┬────────┘   └──────────────┘   └─────────────────────┘  │
│           │                                                         │
│  ┌────────▼───────────────────────────────────────────────────────┐ │
│  │          kube-controller-manager (reconciliation loops)        │ │
│  │  Node / Deployment / ReplicaSet / Endpoint / Job / SA / etc.  │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌──────────────────────────────┐                                   │
│  │  cloud-controller-manager    │  (optional, cloud providers)      │
│  └──────────────────────────────┘                                   │
└─────────────────────────────────────────────────────────────────────┘
                         │ HTTPS (port 6443)
         ┌───────────────┴───────────────┐
         ▼                               ▼
┌─────────────────┐             ┌─────────────────┐
│   WORKER NODE   │             │   WORKER NODE   │
│                 │             │                 │
│  ┌───────────┐  │             │  ┌───────────┐  │
│  │  kubelet  │  │             │  │  kubelet  │  │
│  └───────────┘  │             │  └───────────┘  │
│  ┌───────────┐  │             │  ┌───────────┐  │
│  │kube-proxy │  │             │  │kube-proxy │  │
│  └───────────┘  │             │  └───────────┘  │
│  ┌───────────┐  │             │  ┌───────────┐  │
│  │ container │  │             │  │ container │  │
│  │  runtime  │  │             │  │  runtime  │  │
│  └───────────┘  │             │  └───────────┘  │
└─────────────────┘             └─────────────────┘
```

### Communication flow

| Direction | Protocol | Port | Notes |
|-----------|----------|------|-------|
| kubectl → apiserver | HTTPS | 6443 | All client traffic |
| apiserver → kubelet | HTTPS | 10250 | Exec, logs, port-forward |
| apiserver → etcd | HTTPS | 2379 | Read/write cluster state |
| etcd peer | HTTPS | 2380 | etcd leader election |
| kubelet → apiserver | HTTPS | 6443 | Node registration, status |
| kube-scheduler → apiserver | HTTPS | 6443 | Watch unscheduled pods |
| controller-manager → apiserver | HTTPS | 6443 | Reconciliation |

---

## 2. Control Plane Components

### kube-apiserver

The single entry point for all cluster operations. It:

- Validates and processes REST requests
- Authenticates via certificates, bearer tokens, OIDC
- Authorizes via RBAC, ABAC, Node, Webhook
- Persists state to etcd (only component that writes to etcd)
- Serves as the API aggregation layer (aggregated APIs, CRDs)

```bash
# View apiserver manifest (kubeadm clusters)
cat /etc/kubernetes/manifests/kube-apiserver.yaml

# Check apiserver flags
kubectl -n kube-system get pod kube-apiserver-<node> -o yaml | grep -A 50 command

# Check apiserver health
curl -k https://localhost:6443/healthz
```

### kube-scheduler

Watches for unscheduled pods and assigns them to nodes based on:

1. **Filtering** — eliminate nodes that don't satisfy constraints (resources, taints, affinity)
2. **Scoring** — rank remaining nodes (LeastRequestedPriority, SpreadPriority, etc.)
3. **Binding** — write the node assignment to apiserver

```bash
cat /etc/kubernetes/manifests/kube-scheduler.yaml
kubectl -n kube-system logs kube-scheduler-<node>
```

### kube-controller-manager

Runs all built-in control loops. Each controller watches apiserver and reconciles actual → desired state.

| Controller | Responsibility |
|------------|---------------|
| Node | Marks nodes NotReady, evicts pods |
| ReplicaSet | Maintains desired pod count |
| Deployment | Manages rolling updates via ReplicaSets |
| StatefulSet | Ordered pod management with stable identity |
| Job/CronJob | Batch workload completion |
| ServiceAccount | Creates default SAs per namespace |
| EndpointSlice | Populates endpoints for Services |
| Namespace | Lifecycle management |
| PersistentVolume | Binding PVs to PVCs |

```bash
cat /etc/kubernetes/manifests/kube-controller-manager.yaml
kubectl -n kube-system logs kube-controller-manager-<node>
```

### cloud-controller-manager

Decouples cloud-provider logic from core Kubernetes. Manages:

- Node lifecycle (cloud instance existence checks)
- Route creation in cloud VPC
- LoadBalancer Service provisioning

---

## 3. Node Components

### kubelet

Agent running on every node. Responsibilities:

- Registers the node with apiserver
- Watches PodSpecs assigned to the node
- Ensures containers described in PodSpecs are running and healthy
- Reports node and pod status to apiserver
- Handles liveness/readiness/startup probes
- Manages volumes (mounts, unmounts)

```bash
# kubelet is NOT a static pod — it's a systemd service
systemctl status kubelet
journalctl -u kubelet -f
cat /var/lib/kubelet/config.yaml
cat /etc/kubernetes/kubelet.conf    # kubeconfig for kubelet→apiserver auth
```

### kube-proxy

Maintains network rules on each node for Service IP routing. Modes:

| Mode | Mechanism | Notes |
|------|-----------|-------|
| iptables | iptables NAT rules | Default, random load balancing |
| ipvs | Linux IPVS | Better performance, more LB algorithms |
| nftables | nftables rules | Newer, K8s 1.29+ alpha |

```bash
kubectl -n kube-system get pod -l k8s-app=kube-proxy
kubectl -n kube-system logs <kube-proxy-pod>
kubectl -n kube-system get configmap kube-proxy -o yaml
```

### Container Runtime

Kubernetes uses the **Container Runtime Interface (CRI)** to interact with container runtimes.

| Runtime | Notes |
|---------|-------|
| containerd | Default in most distributions |
| CRI-O | OpenShift default |
| Docker (via cri-dockerd) | Deprecated direct support, needs shim |

```bash
# Check runtime on a node
kubectl get node <node> -o jsonpath='{.status.nodeInfo.containerRuntimeVersion}'
# e.g.: containerd://1.7.x

# Interact with containerd directly
crictl ps
crictl pods
crictl images
crictl logs <container-id>
```

---

## 4. kubeadm: Cluster Bootstrap

### kubeadm init — phase breakdown

```bash
# Full init (single control plane)
kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.96.0.0/12 \
  --apiserver-advertise-address=<control-plane-ip> \
  --kubernetes-version=v1.34.0
```

| Phase | What happens |
|-------|-------------|
| preflight | System checks (swap, ports, kernel modules) |
| certs | Generates CA and component certificates in `/etc/kubernetes/pki/` |
| kubeconfig | Creates admin/kubelet/scheduler/controller-manager kubeconfigs |
| kubelet-start | Writes kubelet config, starts kubelet |
| control-plane | Creates static pod manifests in `/etc/kubernetes/manifests/` |
| etcd | Creates etcd static pod manifest |
| upload-config | Uploads kubeadm config to `kube-system` ConfigMap |
| upload-certs | (HA only) Encrypts and uploads certs to Secret |
| mark-control-plane | Taints and labels the node as control-plane |
| bootstrap-token | Creates bootstrap tokens for node joining |
| kubelet-finalize | Updates kubelet kubeconfig after certs are ready |
| addons | Deploys CoreDNS and kube-proxy |

```bash
# Run individual phases
kubeadm init phase certs all
kubeadm init phase kubeconfig all
kubeadm init phase control-plane all

# After init — set up kubectl
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Install a CNI (example: Flannel)
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

# Generate a new join token
kubeadm token create --print-join-command
```

### kubeadm join — worker node

```bash
# Output from kubeadm init — run on each worker
kubeadm join <control-plane-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# Verify join completed
kubectl get nodes
```

### Key files created by kubeadm

| Path | Contents |
|------|----------|
| `/etc/kubernetes/pki/` | CA cert/key, apiserver cert, etcd CA, SA keypair |
| `/etc/kubernetes/manifests/` | Static pod YAMLs: apiserver, controller-manager, scheduler, etcd |
| `/etc/kubernetes/admin.conf` | Admin kubeconfig |
| `/etc/kubernetes/kubelet.conf` | kubelet kubeconfig |
| `/var/lib/kubelet/config.yaml` | kubelet runtime config |
| `/var/lib/etcd/` | etcd data directory |

---

## 5. High Availability Control Plane

### Stacked etcd topology

All control plane nodes run etcd alongside other control plane components.

```
┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
│   Control Plane 1    │  │   Control Plane 2    │  │   Control Plane 3    │
│  ┌────────────────┐  │  │  ┌────────────────┐  │  │  ┌────────────────┐  │
│  │  apiserver     │  │  │  │  apiserver     │  │  │  │  apiserver     │  │
│  │  scheduler     │  │  │  │  scheduler     │  │  │  │  scheduler     │  │
│  │  ctrl-manager  │  │  │  │  ctrl-manager  │  │  │  │  ctrl-manager  │  │
│  │  etcd          │◄─┼──┼─►│  etcd          │◄─┼──┼─►│  etcd          │  │
│  └────────────────┘  │  │  └────────────────┘  │  │  └────────────────┘  │
└──────────────────────┘  └──────────────────────┘  └──────────────────────┘
              ▲                       ▲                       ▲
              └───────────────────────┼───────────────────────┘
                                      │
                               ┌──────▼──────┐
                               │  Load       │
                               │  Balancer   │
                               │  :6443      │
                               └──────┬──────┘
                                      │
                              Worker Nodes / Clients
```

### External etcd topology

etcd runs on dedicated nodes, separate from control plane components.

```
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│  etcd node 1   │  │  etcd node 2   │  │  etcd node 3   │
│  etcd          │◄─►  etcd          │◄─►  etcd          │
└────────────────┘  └────────────────┘  └────────────────┘
         ▲                  ▲                  ▲
         └──────────────────┼──────────────────┘
                            │ (etcd client port 2379)
┌──────────────────────┐  ┌──────────────────────┐
│   Control Plane 1    │  │   Control Plane 2    │
│  apiserver           │  │  apiserver           │
│  scheduler           │  │  scheduler           │
│  ctrl-manager        │  │  ctrl-manager        │
└──────────────────────┘  └──────────────────────┘
```

### HA init with kubeadm

```bash
# First control plane node
kubeadm init \
  --control-plane-endpoint "lb.example.com:6443" \
  --upload-certs \
  --pod-network-cidr=10.244.0.0/16

# Additional control plane nodes (output from init includes this)
kubeadm join lb.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <cert-key>

# Worker nodes (same as single CP)
kubeadm join lb.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

---

## 6. etcd: Architecture, Backup, and Restore

### etcd overview

- Distributed key-value store using the **Raft** consensus algorithm
- Stores ALL cluster state: pods, services, secrets, configmaps, RBAC rules, etc.
- Uses MVCC (multi-version concurrency control)
- **Quorum:** needs `(N/2)+1` members alive to process writes
  - 3 members → tolerates 1 failure
  - 5 members → tolerates 2 failures

### etcd ports

| Port | Purpose |
|------|---------|
| 2379 | Client communication (apiserver ↔ etcd) |
| 2380 | Peer communication (etcd ↔ etcd) |

### Interacting with etcd

```bash
# Install etcdctl (or use it inside the etcd pod)
export ETCDCTL_API=3

# Check etcd member list
etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  member list

# Check cluster health
etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health

# Get a key
etcdctl get /registry/pods/default/my-pod \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

### etcd backup (snapshot)

```bash
ETCDCTL_API=3 etcdctl snapshot save /opt/etcd-backup/snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify the snapshot
ETCDCTL_API=3 etcdctl snapshot status /opt/etcd-backup/snapshot.db \
  --write-out=table
```

Expected output:

```
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| 1a2b3c4d |    12345 |       1234 |    4.2 MB  |
+----------+----------+------------+------------+
```

### etcd restore

> **Note:** Restore stops the cluster temporarily. Always back up first. Do not restore to the live data directory.

```bash
# Step 1: Stop apiserver (move manifest away from watched dir)
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/

# Step 2: Restore snapshot to new directory
ETCDCTL_API=3 etcdctl snapshot restore /opt/etcd-backup/snapshot.db \
  --data-dir=/var/lib/etcd-restore \
  --initial-cluster=master=https://127.0.0.1:2380 \
  --initial-advertise-peer-urls=https://127.0.0.1:2380 \
  --name=master

# Step 3: Update etcd manifest to point to new data dir
# Edit /etc/kubernetes/manifests/etcd.yaml
# Change: --data-dir=/var/lib/etcd
# To:     --data-dir=/var/lib/etcd-restore
# Also update the hostPath volume to /var/lib/etcd-restore

# Step 4: Restore apiserver manifest
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/

# Step 5: Verify cluster is back
kubectl get nodes
kubectl get pods -A
```

---

## 7. Cluster Upgrade with kubeadm

> **Note:** Kubernetes supports upgrading **one minor version at a time** only (e.g., 1.33 → 1.34, not 1.32 → 1.34).

### Upgrade sequence

```
Control Plane → Worker Nodes (one at a time)
```

### Step 1: Upgrade control plane

```bash
# Check available versions
apt-cache madison kubeadm | head -5

# Upgrade kubeadm first
apt-mark unhold kubeadm
apt-get update
apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm

# Verify upgrade plan
kubeadm upgrade plan

# Apply the upgrade
kubeadm upgrade apply v1.34.0

# Upgrade kubelet and kubectl on the control plane node
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl

# Restart kubelet
systemctl daemon-reload
systemctl restart kubelet
```

### Step 2: Upgrade worker nodes (repeat per node)

```bash
# Drain the node (from control plane)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# On the worker node:
apt-mark unhold kubeadm
apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm

kubeadm upgrade node

apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl

systemctl daemon-reload
systemctl restart kubelet

# Uncordon node (from control plane)
kubectl uncordon <node-name>
```

### Verify upgrade

```bash
kubectl get nodes
# NAME       STATUS   ROLES           AGE   VERSION
# master     Ready    control-plane   10d   v1.34.0
# worker-1   Ready    <none>          10d   v1.34.0
```

---

## 8. Certificate Management

### Certificate locations (kubeadm)

```
/etc/kubernetes/pki/
├── ca.crt / ca.key                    ← Cluster CA
├── apiserver.crt / apiserver.key      ← apiserver TLS
├── apiserver-kubelet-client.crt/key   ← apiserver→kubelet auth
├── apiserver-etcd-client.crt/key      ← apiserver→etcd auth
├── front-proxy-ca.crt/key             ← API aggregation CA
├── front-proxy-client.crt/key         ← API aggregation client
├── sa.pub / sa.key                    ← Service Account signing keys
└── etcd/
    ├── ca.crt / ca.key                ← etcd CA
    ├── server.crt / server.key        ← etcd server TLS
    ├── peer.crt / peer.key            ← etcd peer TLS
    └── healthcheck-client.crt/key     ← etcd health check
```

### Check certificate expiry

```bash
kubeadm certs check-expiration

# Example output:
# CERTIFICATE                EXPIRES                  RESIDUAL TIME
# admin.conf                 Mar 20, 2026 10:00 UTC   364d
# apiserver                  Mar 20, 2026 10:00 UTC   364d
# etcd-ca                    Mar 18, 2036 10:00 UTC   9y
```

### Renew certificates

```bash
# Renew all certificates (1 year validity)
kubeadm certs renew all

# Renew specific certificate
kubeadm certs renew apiserver

# After renewal, restart control plane components
# (static pods auto-restart when manifest changes)
# Force restart:
kubectl -n kube-system delete pod kube-apiserver-<node>
kubectl -n kube-system delete pod kube-controller-manager-<node>
kubectl -n kube-system delete pod kube-scheduler-<node>
```

### Create a user certificate (CSR workflow)

```bash
# Step 1: Generate user private key and CSR
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane/O=dev-team"

# Step 2: Base64 encode the CSR
cat jane.csr | base64 | tr -d '\n'

# Step 3: Create CertificateSigningRequest object
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: <base64-encoded-csr>
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages:
  - client auth
EOF

# Step 4: Approve the CSR
kubectl certificate approve jane

# Step 5: Retrieve the signed certificate
kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt

# Step 6: Create kubeconfig for jane
kubectl config set-credentials jane --client-key=jane.key --client-certificate=jane.crt --embed-certs=true
kubectl config set-context jane@kubernetes --cluster=kubernetes --user=jane
```

---

## 9. RBAC: Roles, Bindings, Users, ServiceAccounts

### RBAC object model

```
┌──────────────┐    ┌──────────────────┐    ┌──────────────┐
│   Subject    │    │   RoleBinding or │    │  Role or     │
│              │    │  ClusterRoleB.   │    │  ClusterRole │
│  - User      ├───►│                  ├───►│              │
│  - Group     │    │  binds subject   │    │  defines     │
│  - ServiceAc.│    │  to role         │    │  permissions │
└──────────────┘    └──────────────────┘    └──────────────┘
```

| Object | Scope | Purpose |
|--------|-------|---------|
| Role | Namespace | Permissions within one namespace |
| ClusterRole | Cluster-wide | Permissions across all namespaces or non-namespaced resources |
| RoleBinding | Namespace | Binds Role or ClusterRole to a subject within a namespace |
| ClusterRoleBinding | Cluster-wide | Binds ClusterRole to a subject across entire cluster |

### Role example

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: pod-reader
rules:
- apiGroups: [""]          # "" = core API group
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list"]
```

### ClusterRole example

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-viewer
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["metrics.k8s.io"]
  resources: ["nodes", "pods"]
  verbs: ["get", "list"]
```

### RoleBinding example

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jane-pod-reader
  namespace: production
subjects:
- kind: User
  name: jane                 # Must match CN in certificate
  apiGroup: rbac.authorization.k8s.io
- kind: Group
  name: dev-team             # Must match O in certificate
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### ClusterRoleBinding example

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: jane-node-viewer
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: node-viewer
  apiGroup: rbac.authorization.k8s.io
```

### ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: production
automountServiceAccountToken: false   # Disable auto-mount (security best practice)
```

```yaml
# Pod using a ServiceAccount
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: production
spec:
  serviceAccountName: my-app-sa
  automountServiceAccountToken: true
  containers:
  - name: app
    image: nginx:1.27
```

```yaml
# RoleBinding for a ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-sa-binding
  namespace: production
subjects:
- kind: ServiceAccount
  name: my-app-sa
  namespace: production
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### RBAC imperative commands (exam shortcuts)

```bash
# Create a Role
kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  --namespace=production

# Create a ClusterRole
kubectl create clusterrole node-viewer \
  --verb=get,list,watch \
  --resource=nodes

# Create a RoleBinding
kubectl create rolebinding jane-pod-reader \
  --role=pod-reader \
  --user=jane \
  --namespace=production

# Create a ClusterRoleBinding
kubectl create clusterrolebinding jane-node-viewer \
  --clusterrole=node-viewer \
  --user=jane

# Bind a ClusterRole within a single namespace (scoped down)
kubectl create rolebinding dev-read-secrets \
  --clusterrole=secret-reader \
  --group=dev-team \
  --namespace=staging

# Create ServiceAccount
kubectl create serviceaccount my-app-sa -n production

# Check permissions
kubectl auth can-i list pods --namespace=production --as=jane
kubectl auth can-i create deployments --as=system:serviceaccount:production:my-app-sa

# List all permissions a user has
kubectl auth can-i --list --namespace=production --as=jane

# Describe a RoleBinding
kubectl describe rolebinding jane-pod-reader -n production
```

### Common built-in ClusterRoles

| ClusterRole | Access Level |
|-------------|-------------|
| `cluster-admin` | Full access to everything |
| `admin` | Full namespace access (can manage roles within namespace) |
| `edit` | Read/write most resources, cannot manage roles |
| `view` | Read-only access to most resources |
| `system:node` | Used by kubelets |
| `system:kube-scheduler` | Used by scheduler |
| `system:kube-controller-manager` | Used by controller-manager |

---

## 10. Helm: Package Management

### Concepts

| Term | Definition |
|------|-----------|
| Chart | Package of pre-configured Kubernetes resources |
| Repository | Collection of charts (like apt repo) |
| Release | Deployed instance of a chart in a cluster |
| Values | Configuration parameters for a chart |
| Template | Go-template Kubernetes manifests |

### Common Helm commands

```bash
# Add a chart repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable
helm repo update

# Search for charts
helm search repo nginx
helm search hub wordpress

# Show chart information
helm show chart bitnami/nginx
helm show values bitnami/nginx

# Install a release
helm install my-nginx bitnami/nginx \
  --namespace web \
  --create-namespace \
  --set replicaCount=2 \
  --set service.type=ClusterIP

# Install with custom values file
helm install my-nginx bitnami/nginx \
  --namespace web \
  -f custom-values.yaml

# Upgrade a release
helm upgrade my-nginx bitnami/nginx \
  --set replicaCount=3 \
  --namespace web

# Upgrade or install (idempotent)
helm upgrade --install my-nginx bitnami/nginx \
  --namespace web \
  --create-namespace

# List releases
helm list -A           # all namespaces
helm list -n web

# Rollback a release
helm rollback my-nginx 1 -n web     # rollback to revision 1
helm history my-nginx -n web        # see release history

# Uninstall a release
helm uninstall my-nginx -n web

# Render templates without installing (dry-run)
helm template my-nginx bitnami/nginx -f custom-values.yaml

# Download chart locally
helm pull bitnami/nginx --untar

# Check release status
helm status my-nginx -n web
```

### Basic chart structure

```
my-chart/
├── Chart.yaml          ← Chart metadata (name, version, appVersion)
├── values.yaml         ← Default configuration values
├── templates/
│   ├── deployment.yaml ← Kubernetes resource templates
│   ├── service.yaml
│   ├── _helpers.tpl    ← Template helper functions
│   └── NOTES.txt       ← Post-install notes
└── charts/             ← Chart dependencies (subcharts)
```

```yaml
# Chart.yaml example
apiVersion: v2
name: my-app
description: A Helm chart for my application
type: application
version: 0.1.0        # Chart version
appVersion: "1.27.0"  # App version (e.g., nginx version)
```

```yaml
# values.yaml example
replicaCount: 2
image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
resources:
  limits:
    cpu: 500m
    memory: 128Mi
```

```yaml
# templates/deployment.yaml (using values)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - containerPort: 80
```

---

## 11. Kustomize: Configuration Management

### Concepts

Kustomize is built into `kubectl` (no separate install needed). It uses a `kustomization.yaml` file to define transformations on base resources.

```bash
# Apply a kustomization
kubectl apply -k ./overlays/production/

# Preview what will be applied
kubectl kustomize ./overlays/production/

# Generate output to file
kubectl kustomize ./overlays/production/ > generated.yaml
```

### Base and overlay pattern

```
kustomize/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    ├── staging/
    │   ├── kustomization.yaml
    │   └── patch-replicas.yaml
    └── production/
        ├── kustomization.yaml
        └── patch-replicas.yaml
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
commonLabels:
  app: my-app
```

```yaml
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
bases:
- ../../base
namespace: production
namePrefix: prod-
replicas:
- name: my-app
  count: 5
images:
- name: nginx
  newTag: "1.27-alpine"
patchesStrategicMerge:
- patch-resources.yaml
configMapGenerator:
- name: app-config
  literals:
  - ENV=production
  - LOG_LEVEL=warn
```

```yaml
# overlays/production/patch-resources.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      containers:
      - name: my-app
        resources:
          limits:
            cpu: 1000m
            memory: 512Mi
          requests:
            cpu: 500m
            memory: 256Mi
```

### Kustomize common operations

```yaml
# Secret generator (avoids committing raw secrets)
secretGenerator:
- name: db-secret
  literals:
  - DB_PASSWORD=supersecret
  - DB_USER=admin
  type: Opaque

# ConfigMap generator
configMapGenerator:
- name: app-config
  files:
  - config.properties
  literals:
  - LOG_LEVEL=info

# JSON6902 patch (surgical patching)
patches:
- target:
    kind: Deployment
    name: my-app
  patch: |-
    - op: replace
      path: /spec/replicas
      value: 3
    - op: add
      path: /spec/template/spec/containers/0/env/-
      value:
        name: NEW_VAR
        value: new-value
```

---

## 12. Extension Interfaces: CNI, CSI, CRI

### Container Network Interface (CNI)

CNI plugins handle pod networking. The kubelet calls the CNI plugin binary when a pod is created/deleted.

| Plugin | Notes |
|--------|-------|
| Flannel | Simple overlay, VXLAN, good for learning |
| Calico | Policy-rich, BGP routing, production-grade |
| Cilium | eBPF-based, high performance, L7 policy |
| Weave | Simple mesh, auto-discovery |
| Canal | Flannel networking + Calico policy |

```bash
# CNI config location
ls /etc/cni/net.d/
ls /opt/cni/bin/

# Check which CNI is in use
cat /etc/cni/net.d/*.conf*

# Troubleshoot pod networking
kubectl describe pod <pod> | grep -A5 Events
kubectl exec -it <pod> -- ip addr
kubectl exec -it <pod> -- ip route
```

### Container Storage Interface (CSI)

CSI plugins allow external storage providers to integrate with Kubernetes.

```bash
# List CSI drivers
kubectl get csidrivers

# List CSI nodes
kubectl get csinodes

# Check storage classes (CSI-backed)
kubectl get storageclass
```

### Container Runtime Interface (CRI)

```bash
# Check runtime socket in use
cat /var/lib/kubelet/config.yaml | grep containerRuntime
# or inspect kubelet args:
ps aux | grep kubelet | grep container-runtime

# Common sockets
# containerd: unix:///run/containerd/containerd.sock
# CRI-O:      unix:///var/run/crio/crio.sock

# crictl — CRI-compatible CLI
crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps
crictl images
crictl pods
crictl inspect <container-id>
```

---

## 13. CRDs and Operators

### Custom Resource Definitions (CRDs)

CRDs extend the Kubernetes API with custom resource types without modifying core code.

```yaml
# Define a CRD
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backups.storage.example.com
spec:
  group: storage.example.com
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              source:
                type: string
              destination:
                type: string
              schedule:
                type: string
  scope: Namespaced
  names:
    plural: backups
    singular: backup
    kind: Backup
    shortNames:
    - bk
```

```yaml
# Create a custom resource instance
apiVersion: storage.example.com/v1
kind: Backup
metadata:
  name: daily-backup
  namespace: production
spec:
  source: /var/data
  destination: s3://my-bucket/backups
  schedule: "0 2 * * *"
```

```bash
# Interact with CRDs
kubectl get crd
kubectl get backups -n production
kubectl describe backup daily-backup -n production
kubectl delete crd backups.storage.example.com
```

### Operators

An Operator is a controller that uses CRDs to manage complex stateful applications. It encodes operational knowledge.

```
CRD definition  →  Custom Controller  →  Manages application lifecycle
(Backup type)      (watches Backups)      (creates Jobs, manages storage)
```

```bash
# Install an operator (example: cert-manager)
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.0/cert-manager.yaml

# Check operator pods
kubectl get pods -n cert-manager

# Use CRDs created by the operator
kubectl get clusterissuers
kubectl get certificates -A
```

---

## 14. Practice Questions

These are representative of actual CKA exam tasks for this domain.

---

**Q1.** Bootstrap a single-node Kubernetes cluster using `kubeadm` with pod CIDR `192.168.0.0/16`. Install Calico as the CNI. Ensure the control plane node is schedulable.

<details>
<summary>Solution</summary>

```bash
kubeadm init --pod-network-cidr=192.168.0.0/16

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Install Calico
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

# Make control plane schedulable (remove taint)
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

</details>

---

**Q2.** Back up the etcd database to `/opt/backup/etcd-snapshot.db`. The etcd server is at `https://127.0.0.1:2379`. Use the certificates at `/etc/kubernetes/pki/etcd/`.

<details>
<summary>Solution</summary>

```bash
mkdir -p /opt/backup
ETCDCTL_API=3 etcdctl snapshot save /opt/backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ETCDCTL_API=3 etcdctl snapshot status /opt/backup/etcd-snapshot.db --write-out=table
```

</details>

---

**Q3.** Create a user `bob` with read-only access to pods in the `testing` namespace. Use the CSR workflow.

<details>
<summary>Solution</summary>

```bash
# Generate key and CSR
openssl genrsa -out bob.key 2048
openssl req -new -key bob.key -out bob.csr -subj "/CN=bob"

# Create CSR object
kubectl apply -f - <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: bob
spec:
  request: $(cat bob.csr | base64 | tr -d '\n')
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
EOF

kubectl certificate approve bob
kubectl get csr bob -o jsonpath='{.status.certificate}' | base64 -d > bob.crt

# Create Role and RoleBinding
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n testing
kubectl create rolebinding bob-pod-reader --role=pod-reader --user=bob -n testing

# Test
kubectl auth can-i list pods -n testing --as=bob
```

</details>

---

**Q4.** Create a ServiceAccount `cicd-sa` in namespace `ci`. Grant it permission to create, list, and delete Deployments in the `ci` namespace only.

<details>
<summary>Solution</summary>

```bash
kubectl create namespace ci
kubectl create serviceaccount cicd-sa -n ci
kubectl create role deploy-manager \
  --verb=create,list,delete \
  --resource=deployments \
  -n ci
kubectl create rolebinding cicd-sa-deploy-manager \
  --role=deploy-manager \
  --serviceaccount=ci:cicd-sa \
  -n ci

# Verify
kubectl auth can-i create deployments -n ci \
  --as=system:serviceaccount:ci:cicd-sa
```

</details>

---

**Q5.** Upgrade the cluster from v1.33 to v1.34. There is one control plane node and one worker node.

<details>
<summary>Solution</summary>

```bash
# --- Control plane node ---
apt-mark unhold kubeadm && apt-get update
apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm

kubeadm upgrade plan
kubeadm upgrade apply v1.34.0

apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet

# --- Worker node (run drain from control plane) ---
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# On worker-1:
apt-mark unhold kubeadm && apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm
kubeadm upgrade node
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet

# Uncordon from control plane
kubectl uncordon worker-1
kubectl get nodes
```

</details>

---

**Q6.** Install the Helm chart `bitnami/nginx` as release name `web-server` in namespace `web-prod`. Set `replicaCount=3` and `service.type=ClusterIP`.

<details>
<summary>Solution</summary>

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

helm install web-server bitnami/nginx \
  --namespace web-prod \
  --create-namespace \
  --set replicaCount=3 \
  --set service.type=ClusterIP

helm status web-server -n web-prod
kubectl get pods -n web-prod
```

</details>

---

> **DescomplicandoKubernetes references:**
> - day-1: K8s architecture components, kubectl basics, Kind cluster setup
> - day-5: kubeadm installation, CNI plugins
> - day-11+: RBAC deep dive, service accounts, advanced topics
>
> _Cross-reference your fork: <https://github.com/triplom/DescomplicandoKubernetes/tree/main>_

---

_Next: [Troubleshooting](./troubleshooting.md) — 30% weight (highest priority domain)_
