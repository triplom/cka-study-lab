# Labs

Hands-on labs designed for Kali Linux using `kind` (Kubernetes IN Docker).
All labs are self-contained and runnable locally without cloud access.

---

## Prerequisites

```bash
# Install Docker
sudo apt-get update && sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER   # re-login after this

# Install kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
kind version

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/kubectl
kubectl version --client

# Install helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version

# Install etcdctl
ETCD_VER=v3.5.12
curl -L "https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz" \
  | tar xz -C /tmp
sudo mv /tmp/etcd-${ETCD_VER}-linux-amd64/etcdctl /usr/local/bin/
etcdctl version
```

---

## Lab Index

| Lab | Title | Domain | Estimated Time |
|-----|-------|--------|---------------|
| [Lab 1](#lab-1-multi-node-kind-cluster) | Multi-node Kind cluster setup | Cluster Architecture | 20 min |
| [Lab 2](#lab-2-kubeadm-cluster-bootstrap) | kubeadm bootstrap (via kind + kubeadm inside) | Cluster Architecture | 30 min |
| [Lab 3](#lab-3-rbac) | RBAC: Roles, Bindings, Users, ServiceAccounts | Cluster Architecture | 25 min |
| [Lab 4](#lab-4-etcd-backup-and-restore) | etcd backup and restore | Cluster Architecture | 20 min |
| [Lab 5](#lab-5-cluster-upgrade) | Cluster upgrade with kubeadm | Cluster Architecture | 30 min |
| [Lab 6](#lab-6-helm-and-kustomize) | Helm and Kustomize deployments | Cluster Architecture | 25 min |
| [Lab 7](#lab-7-deployments-and-statefulsets) | Deployments, rolling updates, StatefulSets | Workloads | 25 min |
| [Lab 8](#lab-8-configmaps-secrets-resources) | ConfigMaps, Secrets, resource limits and quotas | Workloads | 20 min |
| [Lab 9](#lab-9-scheduling) | Scheduling: affinity, taints, tolerations, PDB | Workloads | 25 min |
| [Lab 10](#lab-10-services-dns-networkpolicy) | Services, CoreDNS, and NetworkPolicy | Networking | 30 min |
| [Lab 11](#lab-11-ingress-tls-gateway-api) | Ingress controller, TLS, and Gateway API | Networking | 30 min |
| [Lab 12](#lab-12-storage) | PV, PVC, StorageClass, dynamic provisioning | Storage | 25 min |
| [Lab 13](#lab-13-troubleshooting) | Comprehensive troubleshooting scenarios | Troubleshooting | 45 min |

---

## Lab 1: Multi-node Kind Cluster

**Goal:** Create a 3-node Kind cluster (1 control plane, 2 workers) with Calico CNI.

### Setup

```bash
# kind-config.yaml
cat <<'EOF' > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: cka-lab
nodes:
- role: control-plane
  kubeadmConfigPatches:
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
- role: worker
- role: worker
networking:
  disableDefaultCNI: true       # disable kindnet — we'll install Calico
  podSubnet: "192.168.0.0/16"   # required for Calico
EOF

kind create cluster --config kind-config.yaml
kubectl get nodes   # all NotReady (no CNI yet)
```

### Install Calico

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

# Wait for Calico pods
kubectl wait --for=condition=Ready pods -l k8s-app=calico-node -n kube-system --timeout=120s

kubectl get nodes   # now Ready
kubectl get pods -A
```

### Exercises

```bash
# 1. Label the nodes
kubectl label node cka-lab-worker disktype=ssd
kubectl label node cka-lab-worker2 disktype=hdd

# 2. Inspect node info
kubectl describe node cka-lab-control-plane | grep -A10 Capacity
kubectl describe node cka-lab-control-plane | grep -A10 Allocatable

# 3. Check system pods
kubectl get pods -n kube-system -o wide

# 4. Clean up
# kind delete cluster --name cka-lab
```

---

## Lab 2: kubeadm Cluster Bootstrap

**Goal:** Practice kubeadm init/join workflow using Kind nodes as VMs.

> **Note:** On Kali with Kind, we simulate the kubeadm experience. For full kubeadm practice,
> use `k3s` or `kubeadm` on VMs (Vagrant + VirtualBox is the recommended approach for this lab).

### Option A: k3s (quick, kubeadm-like experience)

```bash
# Install k3s (single node)
curl -sfL https://get.k3s.io | sh -

# Check cluster
sudo k3s kubectl get nodes

# Configure kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
kubectl get nodes

# Add worker node (run on second machine / VM)
# First get token from master:
sudo cat /var/lib/rancher/k3s/server/node-token
# Then on worker:
curl -sfL https://get.k3s.io | K3S_URL=https://<master-ip>:6443 K3S_TOKEN=<token> sh -
```

### Option B: Vagrant + kubeadm (full practice)

```bash
# Install Vagrant
sudo apt-get install -y vagrant virtualbox

# Vagrantfile for 2-node cluster
cat <<'EOF' > Vagrantfile
Vagrant.configure("2") do |config|
  config.vm.define "master" do |m|
    m.vm.box = "ubuntu/jammy64"
    m.vm.hostname = "master"
    m.vm.network "private_network", ip: "192.168.56.10"
    m.vm.provider "virtualbox" do |v|
      v.cpus = 2
      v.memory = 2048
    end
  end
  config.vm.define "worker1" do |w|
    w.vm.box = "ubuntu/jammy64"
    w.vm.hostname = "worker1"
    w.vm.network "private_network", ip: "192.168.56.11"
    w.vm.provider "virtualbox" do |v|
      v.cpus = 1
      v.memory = 1024
    end
  end
end
EOF

vagrant up

# On master: install containerd + kubeadm + kubelet + kubectl
# Then: kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address=192.168.56.10
# On worker: kubeadm join ...
```

### Exercises

```bash
# Explore what kubeadm created
ls /etc/kubernetes/
ls /etc/kubernetes/manifests/
ls /etc/kubernetes/pki/

# Check all kubeadm phases
kubeadm init phase --help

# Generate join command
kubeadm token create --print-join-command
```

---

## Lab 3: RBAC

**Goal:** Create users, roles, and service accounts with specific permissions.

```bash
# Setup namespace
kubectl create namespace rbac-lab
```

### Part 1: Create a user with CSR

```bash
# Generate key and CSR
openssl genrsa -out alice.key 2048
openssl req -new -key alice.key -out alice.csr -subj "/CN=alice/O=developers"

# Create CertificateSigningRequest
kubectl apply -f - <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: alice
spec:
  request: $(cat alice.csr | base64 | tr -d '\n')
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
EOF

kubectl certificate approve alice
kubectl get csr alice -o jsonpath='{.status.certificate}' | base64 -d > alice.crt

# Add to kubeconfig
kubectl config set-credentials alice --client-key=alice.key --client-certificate=alice.crt --embed-certs=true
kubectl config set-context alice@cka-lab --cluster=kind-cka-lab --user=alice
```

### Part 2: Create Role and RoleBinding

```bash
# Role: allow alice to read pods in rbac-lab
kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  -n rbac-lab

kubectl create rolebinding alice-pod-reader \
  --role=pod-reader \
  --user=alice \
  -n rbac-lab

# Test
kubectl auth can-i list pods -n rbac-lab --as=alice       # yes
kubectl auth can-i create pods -n rbac-lab --as=alice     # no
kubectl auth can-i list pods -n default --as=alice        # no
```

### Part 3: ServiceAccount

```bash
# Create ServiceAccount
kubectl create serviceaccount deploy-manager -n rbac-lab

# Create Role for deployments
kubectl create role deploy-admin \
  --verb=create,get,list,update,delete \
  --resource=deployments \
  -n rbac-lab

# Bind SA to role
kubectl create rolebinding deploy-manager-binding \
  --role=deploy-admin \
  --serviceaccount=rbac-lab:deploy-manager \
  -n rbac-lab

# Test
kubectl auth can-i create deployments \
  --as=system:serviceaccount:rbac-lab:deploy-manager \
  -n rbac-lab
```

---

## Lab 4: etcd Backup and Restore

**Goal:** Back up etcd and restore it, simulating disaster recovery.

> **Note:** For Kind clusters, etcd runs inside the control-plane container. Access it via `docker exec`.

```bash
# Find the etcd container
docker exec -it cka-lab-control-plane bash

# Inside the container:
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  member list

# Create some resources to track
kubectl create namespace pre-backup
kubectl create deployment test-app --image=nginx -n pre-backup
kubectl get pods -n pre-backup

# Back up etcd
docker exec -it cka-lab-control-plane bash -c '
ETCDCTL_API=3 etcdctl snapshot save /tmp/snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
ETCDCTL_API=3 etcdctl snapshot status /tmp/snapshot.db --write-out=table
'

# Copy snapshot out of container
docker cp cka-lab-control-plane:/tmp/snapshot.db ./etcd-snapshot.db

# Verify snapshot
ETCDCTL_API=3 etcdctl snapshot status ./etcd-snapshot.db --write-out=table
```

### Restore exercise

```bash
# Delete resources created after backup
kubectl delete namespace pre-backup

# Restore inside the container
docker exec -it cka-lab-control-plane bash

# Inside container:
# 1. Stop apiserver
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
# Wait for apiserver to stop (crictl ps | grep apiserver should show nothing)

# 2. Restore
ETCDCTL_API=3 etcdctl snapshot restore /tmp/snapshot.db \
  --data-dir=/var/lib/etcd-new \
  --initial-cluster=cka-lab-control-plane=https://127.0.0.1:2380 \
  --initial-advertise-peer-urls=https://127.0.0.1:2380 \
  --name=cka-lab-control-plane

# 3. Update etcd manifest
sed -i 's|/var/lib/etcd|/var/lib/etcd-new|g' /etc/kubernetes/manifests/etcd.yaml

# 4. Restore apiserver
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/

# 5. Wait and verify
# exit container
kubectl get namespace pre-backup   # should be back
kubectl get pods -n pre-backup     # test-app should be back
```

---

## Lab 5: Cluster Upgrade

**Goal:** Practice upgrading a Kind cluster (conceptual — Kind uses fixed versions).

> For full kubeadm upgrade practice, use the Vagrant setup from Lab 2 with an older Kubernetes version.

```bash
# With Vagrant/kubeadm cluster at v1.33:

# Check current version
kubectl version

# Plan upgrade
kubeadm upgrade plan

# Upgrade steps (control plane)
apt-mark unhold kubeadm
apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm
kubeadm upgrade apply v1.34.0

# Upgrade kubelet + kubectl
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet

# Upgrade worker
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data
# (SSH to worker1, upgrade kubeadm, run kubeadm upgrade node, upgrade kubelet+kubectl)
kubectl uncordon worker1

kubectl get nodes   # all v1.34.0
```

---

## Lab 6: Helm and Kustomize

**Goal:** Deploy and manage applications using Helm and Kustomize.

### Part 1: Helm

```bash
# Add repos
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install nginx
helm install my-nginx bitnami/nginx \
  --namespace helm-lab \
  --create-namespace \
  --set replicaCount=2 \
  --set service.type=ClusterIP

# Verify
helm list -n helm-lab
kubectl get pods -n helm-lab

# Upgrade (change replica count)
helm upgrade my-nginx bitnami/nginx \
  --namespace helm-lab \
  --set replicaCount=3

# Check history
helm history my-nginx -n helm-lab

# Rollback
helm rollback my-nginx 1 -n helm-lab

# Uninstall
helm uninstall my-nginx -n helm-lab
```

### Part 2: Kustomize

```bash
mkdir -p kustomize-lab/base kustomize-lab/overlays/staging kustomize-lab/overlays/production

# Base deployment
cat > kustomize-lab/base/deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: web
        image: nginx:1.26
        ports:
        - containerPort: 80
EOF

cat > kustomize-lab/base/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
EOF

# Production overlay
cat > kustomize-lab/overlays/production/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
bases:
- ../../base
namespace: production
namePrefix: prod-
replicas:
- name: web-app
  count: 3
images:
- name: nginx
  newTag: "1.27-alpine"
EOF

# Preview
kubectl kustomize kustomize-lab/overlays/production/

# Apply
kubectl create namespace production 2>/dev/null || true
kubectl apply -k kustomize-lab/overlays/production/
kubectl get pods -n production
```

---

## Lab 7: Deployments and StatefulSets

**Goal:** Practice deployment strategies and StatefulSet management.

### Part 1: Rolling updates and rollback

```bash
kubectl create namespace workloads-lab

# Create deployment
kubectl create deployment web \
  --image=nginx:1.26 \
  --replicas=3 \
  -n workloads-lab

# Watch rollout
kubectl get pods -n workloads-lab -w &

# Update image
kubectl set image deployment/web web=nginx:1.27 -n workloads-lab
kubectl rollout status deployment/web -n workloads-lab
kubectl rollout history deployment/web -n workloads-lab

# Rollback
kubectl rollout undo deployment/web -n workloads-lab
kubectl rollout status deployment/web -n workloads-lab

# Stop watch
kill %1
```

### Part 2: StatefulSet

```bash
# Create headless service + StatefulSet
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
  namespace: workloads-lab
spec:
  clusterIP: None
  selector:
    app: nginx-sts
  ports:
  - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nginx-sts
  namespace: workloads-lab
spec:
  serviceName: nginx-headless
  replicas: 3
  selector:
    matchLabels:
      app: nginx-sts
  template:
    metadata:
      labels:
        app: nginx-sts
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 100Mi
EOF

kubectl get sts -n workloads-lab
kubectl get pods -n workloads-lab -l app=nginx-sts

# Verify ordered creation (nginx-sts-0 before nginx-sts-1 before nginx-sts-2)
# Verify DNS
kubectl run dns-test --image=busybox:1.35 --restart=Never -it --rm -- \
  nslookup nginx-sts-0.nginx-headless.workloads-lab.svc.cluster.local
```

---

## Lab 8: ConfigMaps, Secrets, Resource Limits

**Goal:** Practice ConfigMap/Secret mounting and resource constraints.

```bash
kubectl create namespace config-lab

# ConfigMap as env vars
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=APP_PORT=8080 \
  -n config-lab

# Secret
kubectl create secret generic db-creds \
  --from-literal=username=admin \
  --from-literal=password=s3cr3t \
  -n config-lab

# Pod using both
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: config-pod
  namespace: config-lab
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "env | sort; sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-config
    - secretRef:
        name: db-creds
    resources:
      requests:
        cpu: "50m"
        memory: "32Mi"
      limits:
        cpu: "200m"
        memory: "64Mi"
EOF

# Verify env vars
kubectl exec config-pod -n config-lab -- env | grep -E 'LOG|APP|username|password'

# ResourceQuota
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata:
  name: lab-quota
  namespace: config-lab
spec:
  hard:
    pods: "10"
    requests.cpu: "1"
    requests.memory: "512Mi"
    limits.cpu: "2"
    limits.memory: "1Gi"
EOF

kubectl describe resourcequota lab-quota -n config-lab
```

---

## Lab 9: Scheduling

**Goal:** Practice affinity, taints, tolerations, PDBs.

```bash
kubectl create namespace scheduling-lab

# Label nodes
kubectl label node cka-lab-worker zone=us-east
kubectl label node cka-lab-worker2 zone=us-west

# Taint one node
kubectl taint nodes cka-lab-worker2 dedicated=gpu:NoSchedule

# Pod with node affinity (prefer us-east) + toleration for gpu taint
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: affinity-pod
  namespace: scheduling-lab
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values: ["us-east"]
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
  containers:
  - name: app
    image: nginx:alpine
EOF

kubectl get pod affinity-pod -n scheduling-lab -o wide

# PodDisruptionBudget
kubectl create deployment web --image=nginx --replicas=4 -n scheduling-lab

kubectl apply -f - <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: scheduling-lab
spec:
  minAvailable: 3
  selector:
    matchLabels:
      app: web
EOF

kubectl get pdb -n scheduling-lab

# Clean up taints
kubectl taint nodes cka-lab-worker2 dedicated:NoSchedule-
```

---

## Lab 10: Services, DNS, and NetworkPolicy

**Goal:** Practice Service types, DNS resolution, and NetworkPolicy enforcement.

```bash
kubectl create namespace net-lab

# Deploy frontend and backend
kubectl apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: net-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
        tier: api
    spec:
      containers:
      - name: app
        image: nginx:alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
  namespace: net-lab
spec:
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: net-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
      tier: web
  template:
    metadata:
      labels:
        app: frontend
        tier: web
    spec:
      containers:
      - name: app
        image: nginx:alpine
        ports:
        - containerPort: 80
EOF

# Test DNS and connectivity
kubectl run test --image=busybox:1.35 --restart=Never -n net-lab -it --rm -- \
  wget -qO- http://backend-svc.net-lab.svc.cluster.local

# Apply NetworkPolicy: deny all, allow frontend → backend only
kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: net-lab
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-backend
  namespace: net-lab
spec:
  podSelector:
    matchLabels:
      tier: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: web
    ports:
    - port: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: net-lab
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector: {}
    ports:
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
  - to:
    - podSelector:
        matchLabels:
          tier: api
    ports:
    - port: 80
EOF

# Verify policies applied
kubectl get netpol -n net-lab
```

---

## Lab 11: Ingress, TLS, and Gateway API

**Goal:** Set up nginx Ingress with path-based routing and TLS.

```bash
# Install nginx ingress controller for Kind
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

kubectl create namespace ingress-lab

# Create two backend services
kubectl create deployment frontend --image=nginx:alpine -n ingress-lab
kubectl create deployment backend --image=nginx:alpine -n ingress-lab
kubectl expose deployment frontend --port=80 -n ingress-lab
kubectl expose deployment backend --port=80 -n ingress-lab

# Create Ingress
kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: lab-ingress
  namespace: ingress-lab
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: lab.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend
            port:
              number: 80
EOF

# Test (Kind maps port 80 on host to ingress controller)
echo "127.0.0.1 lab.example.com" | sudo tee -a /etc/hosts
curl http://lab.example.com
curl http://lab.example.com/api

# TLS Ingress
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=lab.example.com"

kubectl create secret tls lab-tls \
  --cert=tls.crt --key=tls.key \
  -n ingress-lab

kubectl patch ingress lab-ingress -n ingress-lab --type=json -p='[
  {"op": "add", "path": "/spec/tls", "value": [{"hosts": ["lab.example.com"], "secretName": "lab-tls"}]}
]'

curl -k https://lab.example.com
```

---

## Lab 12: Storage

**Goal:** Practice PV/PVC lifecycle and dynamic provisioning.

```bash
kubectl create namespace storage-lab

# Static PV + PVC
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: lab-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /tmp/lab-pv
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: lab-pvc
  namespace: storage-lab
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
EOF

kubectl get pv lab-pv
kubectl get pvc lab-pvc -n storage-lab   # should be Bound

# Use in a pod
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
  namespace: storage-lab
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "echo 'persistent data' > /data/file.txt && sleep 3600"]
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: lab-pvc
EOF

kubectl exec storage-pod -n storage-lab -- cat /data/file.txt

# Dynamic provisioning (Kind's default StorageClass)
kubectl get storageclass

kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
  namespace: storage-lab
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
EOF

kubectl get pvc dynamic-pvc -n storage-lab   # auto-bound via default StorageClass
```

---

## Lab 13: Comprehensive Troubleshooting

**Goal:** Diagnose and fix pre-broken Kubernetes resources. These simulate real CKA exam scenarios.

```bash
kubectl create namespace ts-lab

# --- Scenario 1: Broken Deployment ---
kubectl apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-app
  namespace: ts-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: broken-app
  template:
    metadata:
      labels:
        app: broken
    spec:
      containers:
      - name: app
        image: nginx:alpine
EOF

# Task: Find and fix the issue (hint: selector mismatch)
kubectl get pods -n ts-lab
kubectl describe deployment broken-app -n ts-lab

# --- Scenario 2: Service with empty endpoints ---
kubectl create deployment api --image=nginx:alpine -n ts-lab
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: api-svc
  namespace: ts-lab
spec:
  selector:
    app: wrong-label
  ports:
  - port: 80
EOF

# Task: Fix the service (selector doesn't match pod labels)
kubectl get endpoints api-svc -n ts-lab      # empty
kubectl get pods --show-labels -n ts-lab
kubectl patch svc api-svc -n ts-lab -p '{"spec":{"selector":{"app":"api"}}}'
kubectl get endpoints api-svc -n ts-lab      # now populated

# --- Scenario 3: CrashLoopBackOff ---
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: crash-pod
  namespace: ts-lab
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "exit 1"]
EOF

# Task: Understand why it's crashing (exit code 1)
kubectl get pod crash-pod -n ts-lab
kubectl logs crash-pod -n ts-lab
kubectl logs crash-pod -n ts-lab --previous
kubectl describe pod crash-pod -n ts-lab | grep -A5 "Last State"

# --- Scenario 4: Pending pod due to resource request ---
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: resource-hog
  namespace: ts-lab
spec:
  containers:
  - name: app
    image: nginx:alpine
    resources:
      requests:
        cpu: "100"
        memory: "100Gi"
EOF

# Task: Diagnose and fix (requests exceed node capacity)
kubectl describe pod resource-hog -n ts-lab | grep -A5 Events
kubectl edit pod resource-hog -n ts-lab
# Change requests to realistic values
```

---

## Cleanup

```bash
# Delete all lab namespaces
kubectl delete namespace rbac-lab config-lab scheduling-lab net-lab \
  ingress-lab storage-lab ts-lab workloads-lab helm-lab 2>/dev/null || true

# Delete the Kind cluster
kind delete cluster --name cka-lab

# Remove /etc/hosts entries
sudo sed -i '/lab.example.com/d' /etc/hosts

# Remove generated files
rm -f alice.key alice.crt alice.csr
rm -f tls.key tls.crt
rm -f etcd-snapshot.db
rm -rf kind-config.yaml kustomize-lab/
```
