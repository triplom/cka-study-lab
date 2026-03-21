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

## Girus Warm-Up Index

Run these guided exercises in Girus **before** the corresponding lab to build muscle memory.

| Warm-Up | Girus Lab ID | Maps to CKA Lab |
|---------|-------------|----------------|
| [WU-1: Kubernetes Fundamentals](girus-warmups.md#wu-1-kubernetes-fundamentals) | `kubernetes-fundamentos` | Lab 1, Lab 2 |
| [WU-2: Deployments Deep Dive](girus-warmups.md#wu-2-deployments-deep-dive) | `kubernetes-deployments` | Lab 7 |
| [WU-3: ConfigMaps and Secrets](girus-warmups.md#wu-3-configmaps-and-secrets) | `kubernetes-configmaps-secrets` | Lab 8 |
| [WU-4: CronJobs and Scheduling](girus-warmups.md#wu-4-cronjobs-and-scheduling) | `kubernetes-cronjobs` | Lab 9 |
| [WU-5: Services and Networking](girus-warmups.md#wu-5-services-and-networking) | `kubernetes-servicos-redes` | Lab 10, Lab 11 |
| [WU-6: Resource Exploration](girus-warmups.md#wu-6-resource-exploration) | `kubernetes-exploracao-recursos` | Lab 13 |
| [WU-7: Deployment Strategy](girus-warmups.md#wu-7-deployment-strategy) | `kubernetes-deployment` | Lab 7 |

```bash
# Start any warm-up exercise
girus lab start kubernetes-fundamentos
# Open browser
xdg-open http://localhost:8000
```

---

## Lab 1: Multi-node Kind Cluster

> **Girus Warmup:** Run `girus lab start kubernetes-fundamentos` before this lab.

**Goal:** Create a 3-node Kind cluster (1 control plane, 2 workers) with Calico CNI.

**Prerequisites:** Docker running, `kind` and `kubectl` installed.

### Step 1: Create the cluster config

```bash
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
  disableDefaultCNI: true
  podSubnet: "192.168.0.0/16"
EOF
```

### Step 2: Create the cluster

```bash
kind create cluster --config kind-config.yaml
```

**Expected output:**
```
Creating cluster "cka-lab" ...
 ✓ Ensuring node image (kindest/node:v1.30.0) 🖼
 ✓ Preparing nodes 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-cka-lab"
...
```

```bash
kubectl get nodes
```

**Expected output (all NotReady — no CNI yet):**
```
NAME                    STATUS     ROLES           AGE   VERSION
cka-lab-control-plane   NotReady   control-plane   30s   v1.30.0
cka-lab-worker          NotReady   <none>          10s   v1.30.0
cka-lab-worker2         NotReady   <none>          10s   v1.30.0
```

### Step 3: Install Calico CNI

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

# Wait for Calico pods to be ready
kubectl wait --for=condition=Ready pods -l k8s-app=calico-node -n kube-system --timeout=120s
```

**Expected output:**
```
pod/calico-node-abc12 condition met
pod/calico-node-def34 condition met
pod/calico-node-ghi56 condition met
```

```bash
kubectl get nodes
```

**Expected output (all Ready):**
```
NAME                    STATUS   ROLES           AGE   VERSION
cka-lab-control-plane   Ready    control-plane   2m    v1.30.0
cka-lab-worker          Ready    <none>          90s   v1.30.0
cka-lab-worker2         Ready    <none>          90s   v1.30.0
```

### Step 4: Exercises

```bash
# Label the nodes
kubectl label node cka-lab-worker disktype=ssd
kubectl label node cka-lab-worker2 disktype=hdd

# Inspect node capacity
kubectl describe node cka-lab-control-plane | grep -A10 Capacity
kubectl describe node cka-lab-control-plane | grep -A10 Allocatable

# Check system pods
kubectl get pods -n kube-system -o wide
```

**Expected output (labels):**
```
node/cka-lab-worker labeled
node/cka-lab-worker2 labeled
```

**Expected output (system pods):**
```
NAME                                            READY   STATUS    RESTARTS   AGE
calico-kube-controllers-...                     1/1     Running   0          3m
calico-node-...                                 1/1     Running   0          3m
coredns-...                                     1/1     Running   0          3m
etcd-cka-lab-control-plane                      1/1     Running   0          3m
kube-apiserver-cka-lab-control-plane            1/1     Running   0          3m
kube-controller-manager-cka-lab-control-plane   1/1     Running   0          3m
kube-proxy-...                                  1/1     Running   0          3m
kube-scheduler-cka-lab-control-plane            1/1     Running   0          3m
```

### Validation Checklist

- [ ] `kind get clusters` shows `cka-lab`
- [ ] All 3 nodes show `STATUS=Ready`
- [ ] Calico pods are `Running` in `kube-system`
- [ ] CoreDNS pods are `Running`
- [ ] Both worker nodes have `disktype` labels

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `ERROR: failed to create cluster: failed to init node...` | Docker not running | `sudo systemctl start docker` |
| Nodes stuck `NotReady` after 3 min | Calico not installed or image pull failing | `kubectl describe pod -n kube-system -l k8s-app=calico-node` |
| `port is already allocated` | Port 80/443 in use | Stop conflicting service or change `hostPort` in config |
| `command not found: kind` | kind not in PATH | `sudo mv kind /usr/local/bin/kind` |

---

## Lab 2: kubeadm Cluster Bootstrap

**Goal:** Practice kubeadm init/join workflow using Kind nodes as VMs.

> **Note:** On Kali with Kind, we simulate the kubeadm experience. For full kubeadm practice,
> use `k3s` or `kubeadm` on VMs (Vagrant + VirtualBox is the recommended approach for this lab).

### Option A: k3s (quick, kubeadm-like experience)

#### Step 1: Install k3s

```bash
curl -sfL https://get.k3s.io | sh -
```

**Expected output:**
```
[INFO]  Finding release for channel stable
[INFO]  Using v1.30.x+k3s1 as release
[INFO]  Downloading hash ...
[INFO]  Downloading binary k3s
[INFO]  Verifying binary download
[INFO]  Installing k3s to /usr/local/bin/k3s
...
[INFO]  systemd: Starting k3s
```

#### Step 2: Configure kubectl

```bash
sudo k3s kubectl get nodes

mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
kubectl get nodes
```

**Expected output:**
```
NAME          STATUS   ROLES                  AGE   VERSION
kali-laptop   Ready    control-plane,master   30s   v1.30.x+k3s1
```

#### Step 3: Get join token for workers

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
kubeadm token create --print-join-command
```

**Expected output (node-token):**
```
K10abc123def456::server:xyz789...
```

### Option B: Vagrant + kubeadm (full practice)

```bash
sudo apt-get install -y vagrant virtualbox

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
```

#### Step 4: Explore kubeadm artifacts

```bash
# After kubeadm init completes on master:
ls /etc/kubernetes/
ls /etc/kubernetes/manifests/
ls /etc/kubernetes/pki/
kubeadm init phase --help
kubeadm token create --print-join-command
```

**Expected output (`ls /etc/kubernetes/`):**
```
admin.conf  controller-manager.conf  kubelet.conf  manifests  pki  scheduler.conf
```

**Expected output (`ls /etc/kubernetes/manifests/`):**
```
etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
```

### Validation Checklist

- [ ] k3s/kubeadm cluster has at least 1 node in `Ready` state
- [ ] `kubectl get nodes` works without sudo
- [ ] Static pod manifests exist in `/etc/kubernetes/manifests/`
- [ ] PKI directory has `ca.crt`, `apiserver.crt`, `etcd/` folder

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `k3s: command not found` | Install script failed | Check internet access; retry `curl -sfL https://get.k3s.io \| sh -` |
| `permission denied` on `~/.kube/config` | Wrong ownership | `sudo chown $USER ~/.kube/config` |
| `VBoxManage: error` | VirtualBox kernel module not loaded | `sudo modprobe vboxdrv` |
| `kubeadm init` fails on swap | Swap enabled | `sudo swapoff -a` |

---

## Lab 3: RBAC

> **No direct Girus mapping** — practice manually in the Kind cluster.

**Goal:** Create users, roles, and service accounts with specific permissions.

**Prerequisites:** `cka-lab` Kind cluster running (Lab 1).

### Step 1: Create namespace

```bash
kubectl create namespace rbac-lab
```

**Expected output:**
```
namespace/rbac-lab created
```

### Step 2: Create user Alice with CSR

```bash
openssl genrsa -out alice.key 2048
openssl req -new -key alice.key -out alice.csr -subj "/CN=alice/O=developers"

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
```

**Expected output (CSR creation):**
```
certificatesigningrequest.certificates.k8s.io/alice created
```

**Expected output (approve):**
```
certificatesigningrequest.certificates.k8s.io/alice approved
```

```bash
kubectl config set-credentials alice --client-key=alice.key --client-certificate=alice.crt --embed-certs=true
kubectl config set-context alice@cka-lab --cluster=kind-cka-lab --user=alice
```

### Step 3: Create Role and RoleBinding

```bash
kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  -n rbac-lab

kubectl create rolebinding alice-pod-reader \
  --role=pod-reader \
  --user=alice \
  -n rbac-lab
```

**Expected output:**
```
role.rbac.authorization.k8s.io/pod-reader created
rolebinding.rbac.authorization.k8s.io/alice-pod-reader created
```

### Step 4: Test RBAC permissions

```bash
kubectl auth can-i list pods -n rbac-lab --as=alice
kubectl auth can-i create pods -n rbac-lab --as=alice
kubectl auth can-i list pods -n default --as=alice
```

**Expected output:**
```
yes
no
no
```

### Step 5: ServiceAccount with deployment access

```bash
kubectl create serviceaccount deploy-manager -n rbac-lab

kubectl create role deploy-admin \
  --verb=create,get,list,update,delete \
  --resource=deployments \
  -n rbac-lab

kubectl create rolebinding deploy-manager-binding \
  --role=deploy-admin \
  --serviceaccount=rbac-lab:deploy-manager \
  -n rbac-lab

kubectl auth can-i create deployments \
  --as=system:serviceaccount:rbac-lab:deploy-manager \
  -n rbac-lab
```

**Expected output (final command):**
```
yes
```

### Validation Checklist

- [ ] `kubectl get csr alice` shows `Approved,Issued`
- [ ] `alice.crt` file exists and is valid (`openssl x509 -in alice.crt -noout -text`)
- [ ] `kubectl auth can-i list pods -n rbac-lab --as=alice` → `yes`
- [ ] `kubectl auth can-i create pods -n rbac-lab --as=alice` → `no`
- [ ] ServiceAccount `deploy-manager` can create deployments in `rbac-lab`

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Error from server: certificatesigningrequests is forbidden` | Wrong API version | Ensure `signerName: kubernetes.io/kube-apiserver-client` |
| `certificate not yet signed` | CSR pending approval | `kubectl certificate approve alice` |
| `Base64 encoding error` | Trailing newlines in CSR | Use `tr -d '\n'` in the base64 pipe |
| `no matches for kind "Role"` | Wrong namespace context | Add `-n rbac-lab` to commands |

---

## Lab 4: etcd Backup and Restore

**Goal:** Back up etcd and restore it, simulating disaster recovery.

> **Note:** For Kind clusters, etcd runs inside the control-plane container. Access it via `docker exec`.

**Prerequisites:** `cka-lab` cluster running with resources inside it.

### Step 1: Verify etcd is accessible

```bash
docker exec -it cka-lab-control-plane bash -c '
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  member list
'
```

**Expected output:**
```
abc123def, started, cka-lab-control-plane, https://172.18.0.2:2380, https://127.0.0.1:2379, false
```

### Step 2: Create resources to track

```bash
kubectl create namespace pre-backup
kubectl create deployment test-app --image=nginx -n pre-backup
kubectl get pods -n pre-backup
```

**Expected output:**
```
NAME                        READY   STATUS    RESTARTS   AGE
test-app-7d8b9c4f5-xyz12    1/1     Running   0          30s
```

### Step 3: Take the snapshot

```bash
docker exec -it cka-lab-control-plane bash -c '
ETCDCTL_API=3 etcdctl snapshot save /tmp/snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
ETCDCTL_API=3 etcdctl snapshot status /tmp/snapshot.db --write-out=table
'
```

**Expected output:**
```
{"level":"info","ts":"...","msg":"created snapshot db"}
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| 1a2b3c4d |     1234 |        512 |     2.1 MB |
+----------+----------+------------+------------+
```

### Step 4: Copy snapshot to host

```bash
docker cp cka-lab-control-plane:/tmp/snapshot.db ./etcd-snapshot.db
ETCDCTL_API=3 etcdctl snapshot status ./etcd-snapshot.db --write-out=table
```

### Step 5: Simulate disaster and restore

```bash
# Delete resources
kubectl delete namespace pre-backup

# Verify deletion
kubectl get namespace pre-backup 2>&1
# Expected: Error from server (NotFound)

# Restore inside the container
docker exec -it cka-lab-control-plane bash
```

Inside container:
```bash
# 1. Stop apiserver
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
# Wait ~15s for apiserver to stop
sleep 15

# 2. Restore
ETCDCTL_API=3 etcdctl snapshot restore /tmp/snapshot.db \
  --data-dir=/var/lib/etcd-new \
  --initial-cluster=cka-lab-control-plane=https://127.0.0.1:2380 \
  --initial-advertise-peer-urls=https://127.0.0.1:2380 \
  --name=cka-lab-control-plane

# 3. Update etcd manifest to use new data dir
sed -i 's|/var/lib/etcd|/var/lib/etcd-new|g' /etc/kubernetes/manifests/etcd.yaml

# 4. Restore apiserver
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/

exit
```

### Step 6: Verify restore

```bash
# Wait ~30s for API server to restart
sleep 30
kubectl get namespace pre-backup
kubectl get pods -n pre-backup
```

**Expected output:**
```
NAME         STATUS   AGE
pre-backup   Active   5m

NAME                        READY   STATUS    RESTARTS   AGE
test-app-7d8b9c4f5-xyz12    1/1     Running   0          5m
```

### Validation Checklist

- [ ] Snapshot file `etcd-snapshot.db` exists locally
- [ ] `etcdctl snapshot status` shows non-zero `TOTAL KEYS`
- [ ] After restore, `pre-backup` namespace exists
- [ ] `test-app` deployment is back with pods running
- [ ] API server restarted within 60 seconds

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `authentication handshake failed` | Wrong cert paths | Use exactly `/etc/kubernetes/pki/etcd/` paths |
| `snapshot.db: permission denied` | Writing to read-only path | Use `/tmp/snapshot.db` inside container |
| API server won't come back | etcd manifest broken | Check `sed` replaced only the data-dir path |
| `connection refused` after restore | etcd still starting | `sleep 30` then retry |

---

## Lab 5: Cluster Upgrade

**Goal:** Practice upgrading a Kubernetes cluster with kubeadm.

> For full kubeadm upgrade practice, use the Vagrant setup from Lab 2 with an older Kubernetes version.

**Prerequisites:** A kubeadm-based cluster at v1.33.x (Vagrant from Lab 2).

### Step 1: Check current version

```bash
kubectl version
kubeadm version
```

**Expected output:**
```
Client Version: v1.33.0
Server Version: v1.33.0
kubeadm version: v1.33.0
```

### Step 2: Plan the upgrade

```bash
kubeadm upgrade plan
```

**Expected output (excerpt):**
```
COMPONENT                 CURRENT   TARGET
kube-apiserver            v1.33.0   v1.34.0
kube-controller-manager   v1.33.0   v1.34.0
kube-scheduler            v1.33.0   v1.34.0
kube-proxy                v1.33.0   v1.34.0
CoreDNS                   v1.11.x   v1.11.x
etcd                      3.5.x     3.5.x
```

### Step 3: Upgrade control plane

```bash
# Unhold kubeadm and upgrade
apt-mark unhold kubeadm
apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm

# Apply upgrade
kubeadm upgrade apply v1.34.0
```

**Expected output (on success):**
```
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.34.0". Enjoy!
[upgrade/kubelet] Now that your control plane is upgraded, please proceed with upgrading your kubelets if you haven't already done so.
```

### Step 4: Upgrade kubelet and kubectl on control plane

```bash
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
```

### Step 5: Upgrade worker node

```bash
# On control plane: drain the worker
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data
```

**Expected output:**
```
node/worker1 cordoned
evicting pod default/nginx-xxx
pod/nginx-xxx evicted
node/worker1 drained
```

```bash
# SSH to worker1, then:
apt-mark unhold kubeadm && apt-get install -y kubeadm=1.34.0-1.1 && apt-mark hold kubeadm
kubeadm upgrade node
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet

# Back on control plane:
kubectl uncordon worker1
kubectl get nodes
```

**Expected final output:**
```
NAME      STATUS   ROLES           AGE   VERSION
master    Ready    control-plane   1h    v1.34.0
worker1   Ready    <none>          1h    v1.34.0
```

### Validation Checklist

- [ ] `kubectl version` shows both client and server at `v1.34.0`
- [ ] All nodes show `STATUS=Ready` and `VERSION=v1.34.0`
- [ ] No pods stuck in `Terminating` or `Pending` after uncordon
- [ ] `kubeadm upgrade plan` shows no more available upgrades

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `apt-get: package kubeadm=1.34.0-1.1 not found` | Wrong package repo | Add Kubernetes apt repo for v1.34 |
| `unable to upgrade connection: pod not running` | Pod eviction stuck | Use `--force` flag on drain |
| `node not found` | Wrong node name | `kubectl get nodes` to get exact names |
| `kubeadm upgrade node` fails on worker | kubeadm version mismatch | Upgrade kubeadm on worker first |

---

## Lab 6: Helm and Kustomize

**Goal:** Deploy and manage applications using Helm and Kustomize.

**Prerequisites:** `cka-lab` Kind cluster running.

### Part 1: Helm

#### Step 1: Add repositories

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

**Expected output:**
```
"bitnami" has been added to your repositories
"ingress-nginx" has been added to your repositories
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "bitnami" chart repository
Update Complete. ⎈Happy Helming!⎈
```

#### Step 2: Install and verify

```bash
helm install my-nginx bitnami/nginx \
  --namespace helm-lab \
  --create-namespace \
  --set replicaCount=2 \
  --set service.type=ClusterIP

helm list -n helm-lab
kubectl get pods -n helm-lab
```

**Expected output (`helm list`):**
```
NAME       NAMESPACE  REVISION  UPDATED   STATUS    CHART        APP VERSION
my-nginx   helm-lab   1         ...       deployed  nginx-x.x.x  1.x.x
```

**Expected output (`kubectl get pods`):**
```
NAME                        READY   STATUS    RESTARTS   AGE
my-nginx-xxx-yyy            1/1     Running   0          60s
my-nginx-xxx-zzz            1/1     Running   0          60s
```

#### Step 3: Upgrade and rollback

```bash
helm upgrade my-nginx bitnami/nginx \
  --namespace helm-lab \
  --set replicaCount=3

helm history my-nginx -n helm-lab
```

**Expected output:**
```
REVISION  UPDATED    STATUS      CHART        APP VERSION  DESCRIPTION
1         ...        superseded  nginx-x.x.x  1.x.x        Install complete
2         ...        deployed    nginx-x.x.x  1.x.x        Upgrade complete
```

```bash
helm rollback my-nginx 1 -n helm-lab
helm uninstall my-nginx -n helm-lab
```

### Part 2: Kustomize

#### Step 1: Create base and overlays

```bash
mkdir -p kustomize-lab/base kustomize-lab/overlays/staging kustomize-lab/overlays/production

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
```

#### Step 2: Preview and apply

```bash
kubectl kustomize kustomize-lab/overlays/production/
```

**Expected output (excerpt):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prod-web-app
  namespace: production
spec:
  replicas: 3
  ...
  containers:
  - image: nginx:1.27-alpine
```

```bash
kubectl create namespace production 2>/dev/null || true
kubectl apply -k kustomize-lab/overlays/production/
kubectl get pods -n production
```

**Expected output:**
```
NAME                          READY   STATUS    RESTARTS   AGE
prod-web-app-xxx-aaa          1/1     Running   0          30s
prod-web-app-xxx-bbb          1/1     Running   0          30s
prod-web-app-xxx-ccc          1/1     Running   0          30s
```

### Validation Checklist

- [ ] `helm list -n helm-lab` shows `STATUS=deployed`
- [ ] `helm history my-nginx -n helm-lab` shows 2 revisions
- [ ] Rollback succeeds and replica count returns to 2
- [ ] `kubectl kustomize` shows `prod-` prefix and 3 replicas
- [ ] Production namespace has 3 running pods with `nginx:1.27-alpine`

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Error: chart "nginx" not found` | Repo not updated | `helm repo update` |
| `Error: INSTALLATION FAILED: cannot re-use a name` | Release already exists | `helm uninstall my-nginx -n helm-lab` first |
| `bases` field deprecated warning | Old Kustomize API | Use `resources:` instead of `bases:` |
| `namespace "production" not found` | Missing namespace | `kubectl create namespace production` |

---

## Lab 7: Deployments and StatefulSets

> **Girus Warmup:** Run `girus lab start kubernetes-deployments` before this lab.

**Goal:** Practice deployment strategies and StatefulSet management.

**Prerequisites:** `cka-lab` Kind cluster with Calico (Lab 1).

### Part 1: Rolling Updates and Rollback

#### Step 1: Create namespace and deployment

```bash
kubectl create namespace workloads-lab

kubectl create deployment web \
  --image=nginx:1.26 \
  --replicas=3 \
  -n workloads-lab

kubectl get pods -n workloads-lab
```

**Expected output:**
```
NAME                   READY   STATUS    RESTARTS   AGE
web-7b9d4c4f5-abc12    1/1     Running   0          30s
web-7b9d4c4f5-def34    1/1     Running   0          30s
web-7b9d4c4f5-ghi56    1/1     Running   0          30s
```

#### Step 2: Rolling update

```bash
kubectl get pods -n workloads-lab -w &

kubectl set image deployment/web web=nginx:1.27 -n workloads-lab
kubectl rollout status deployment/web -n workloads-lab
```

**Expected output (rollout status):**
```
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

```bash
kubectl rollout history deployment/web -n workloads-lab
```

**Expected output:**
```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

#### Step 3: Rollback

```bash
kubectl rollout undo deployment/web -n workloads-lab
kubectl rollout status deployment/web -n workloads-lab
kill %1   # stop the watch
```

**Expected output:**
```
deployment.apps/web rolled back
deployment "web" successfully rolled out
```

```bash
kubectl describe deployment web -n workloads-lab | grep Image
```

**Expected output:**
```
    Image:        nginx:1.26
```

### Part 2: StatefulSet

#### Step 1: Create headless service and StatefulSet

```bash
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
```

#### Step 2: Verify ordered creation

```bash
kubectl get sts -n workloads-lab
kubectl get pods -n workloads-lab -l app=nginx-sts
```

**Expected output (`get sts`):**
```
NAME        READY   AGE
nginx-sts   3/3     90s
```

**Expected output (`get pods`):**
```
NAME          READY   STATUS    RESTARTS   AGE
nginx-sts-0   1/1     Running   0          90s
nginx-sts-1   1/1     Running   0          75s
nginx-sts-2   1/1     Running   0          60s
```

#### Step 3: Verify DNS entries

```bash
kubectl run dns-test --image=busybox:1.35 --restart=Never -it --rm -- \
  nslookup nginx-sts-0.nginx-headless.workloads-lab.svc.cluster.local
```

**Expected output:**
```
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      nginx-sts-0.nginx-headless.workloads-lab.svc.cluster.local
Address 1: 192.168.x.x nginx-sts-0.nginx-headless.workloads-lab.svc.cluster.local
```

### Validation Checklist

- [ ] `kubectl rollout history deployment/web -n workloads-lab` shows 2 revisions
- [ ] After rollback, pod images revert to `nginx:1.26`
- [ ] StatefulSet pods are named `nginx-sts-0`, `nginx-sts-1`, `nginx-sts-2` (ordinal)
- [ ] Each StatefulSet pod has its own PVC (`kubectl get pvc -n workloads-lab`)
- [ ] DNS resolves individual pod FQDNs via headless service

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `rollout undo` reverts wrong version | Multiple revisions | `kubectl rollout undo deployment/web --to-revision=1 -n workloads-lab` |
| StatefulSet pods stuck `Pending` | No storage provisioner | Use Kind's default StorageClass; check `kubectl get sc` |
| DNS test pod fails | CoreDNS not ready | `kubectl get pods -n kube-system -l k8s-app=kube-dns` |
| PVCs not created | `volumeClaimTemplates` misconfigured | Check `kubectl describe sts nginx-sts -n workloads-lab` |

---

## Lab 8: ConfigMaps, Secrets, Resource Limits

> **Girus Warmup:** Run `girus lab start kubernetes-configmaps-secrets` before this lab.

**Goal:** Practice ConfigMap/Secret mounting and resource constraints.

**Prerequisites:** `cka-lab` Kind cluster running.

### Step 1: Create namespace and resources

```bash
kubectl create namespace config-lab

kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=APP_PORT=8080 \
  -n config-lab

kubectl create secret generic db-creds \
  --from-literal=username=admin \
  --from-literal=password=s3cr3t \
  -n config-lab
```

**Expected output:**
```
namespace/config-lab created
configmap/app-config created
secret/db-creds created
```

```bash
kubectl get configmap app-config -n config-lab -o yaml
```

**Expected output (excerpt):**
```yaml
data:
  APP_PORT: "8080"
  LOG_LEVEL: debug
```

### Step 2: Create pod using ConfigMap and Secret

```bash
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

kubectl wait pod config-pod -n config-lab --for=condition=Ready --timeout=60s
```

### Step 3: Verify environment variables

```bash
kubectl exec config-pod -n config-lab -- env | grep -E 'LOG|APP|username|password'
```

**Expected output:**
```
APP_PORT=8080
LOG_LEVEL=debug
password=s3cr3t
username=admin
```

### Step 4: Apply ResourceQuota

```bash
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

**Expected output:**
```
Name:            lab-quota
Namespace:       config-lab
Resource         Used   Hard
--------         ----   ----
limits.cpu       200m   2
limits.memory    64Mi   1Gi
pods             1      10
requests.cpu     50m    1
requests.memory  32Mi   512Mi
```

### Step 5: Mount ConfigMap as volume (file-based config)

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: volume-config-pod
  namespace: config-lab
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "cat /etc/config/LOG_LEVEL; sleep 3600"]
    volumeMounts:
    - name: config-vol
      mountPath: /etc/config
  volumes:
  - name: config-vol
    configMap:
      name: app-config
EOF

kubectl exec volume-config-pod -n config-lab -- ls /etc/config
kubectl exec volume-config-pod -n config-lab -- cat /etc/config/LOG_LEVEL
```

**Expected output:**
```
APP_PORT
LOG_LEVEL

debug
```

### Validation Checklist

- [ ] `kubectl get configmap app-config -n config-lab` exists
- [ ] `kubectl get secret db-creds -n config-lab` exists
- [ ] `config-pod` env shows both ConfigMap and Secret values
- [ ] `kubectl describe resourcequota lab-quota -n config-lab` shows correct `Used` values
- [ ] `volume-config-pod` mounts ConfigMap as files in `/etc/config/`

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| Pod `Pending` with ResourceQuota | Quota exceeded | Check `kubectl describe quota -n config-lab` |
| `env: not found` in pod | Wrong busybox version | Use `busybox:1.35` specifically |
| Secret values not decoding | Base64 encoding issue | Kubectl auto-encodes from-literal; check with `kubectl get secret db-creds -o jsonpath='{.data.username}' \| base64 -d` |
| ConfigMap not updating in pod | Cached volume mount | Delete and recreate pod after CM update |

---

## Lab 9: Scheduling

> **Girus Warmup:** Run `girus lab start kubernetes-cronjobs` before this lab (covers scheduling concepts).

**Goal:** Practice affinity, taints, tolerations, and PodDisruptionBudgets.

**Prerequisites:** `cka-lab` Kind cluster with 2 worker nodes.

### Step 1: Setup and label nodes

```bash
kubectl create namespace scheduling-lab

kubectl label node cka-lab-worker zone=us-east
kubectl label node cka-lab-worker2 zone=us-west

kubectl get nodes --show-labels | grep zone
```

**Expected output:**
```
cka-lab-worker    Ready   <none>  ...  zone=us-east,...
cka-lab-worker2   Ready   <none>  ...  zone=us-west,...
```

### Step 2: Apply a taint

```bash
kubectl taint nodes cka-lab-worker2 dedicated=gpu:NoSchedule

kubectl describe node cka-lab-worker2 | grep Taints
```

**Expected output:**
```
Taints:             dedicated=gpu:NoSchedule
```

### Step 3: Pod with node affinity and toleration

```bash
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
```

**Expected output:**
```
NAME           READY   STATUS    NODE               ...
affinity-pod   1/1     Running   cka-lab-worker     ...
```

_The pod prefers `zone=us-east` (cka-lab-worker) and can tolerate the GPU taint on worker2._

### Step 4: PodDisruptionBudget

```bash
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
```

**Expected output:**
```
NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
web-pdb   3               N/A               1                     15s
```

### Step 5: Test PDB enforcement

```bash
# Drain a node — PDB should restrict how many pods are evicted
kubectl drain cka-lab-worker --ignore-daemonsets --delete-emptydir-data --dry-run=client
```

**Expected output:**
```
node/cka-lab-worker cordoned (dry run)
evicting pod scheduling-lab/web-xxx (dry run)
...
```

### Step 6: Cleanup taints

```bash
kubectl taint nodes cka-lab-worker2 dedicated:NoSchedule-
kubectl uncordon cka-lab-worker
```

**Expected output:**
```
node/cka-lab-worker2 untainted
node/cka-lab-worker uncordoned
```

### Validation Checklist

- [ ] Both worker nodes have `zone` labels
- [ ] `affinity-pod` scheduled on `cka-lab-worker` (zone=us-east)
- [ ] `kubectl get pdb -n scheduling-lab` shows `ALLOWED DISRUPTIONS: 1`
- [ ] Taint removed from `cka-lab-worker2` after cleanup
- [ ] Nodes are `Ready` and uncordoned

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| Pod scheduled on wrong node | Affinity is `preferred` not `required` | Change to `requiredDuringSchedulingIgnoredDuringExecution` for hard rule |
| `no nodes available to schedule pods` | All nodes tainted, no tolerations | Ensure pod has the correct toleration |
| PDB blocks drain | `minAvailable` too high | Reduce replicas or adjust `minAvailable` |
| `unknown field "dedicated"` | Wrong taint format | Use `key=value:effect` format |

---

## Lab 10: Services, DNS, and NetworkPolicy

> **Girus Warmup:** Run `girus lab start kubernetes-servicos-redes` before this lab.

**Goal:** Practice Service types, DNS resolution, and NetworkPolicy enforcement.

**Prerequisites:** `cka-lab` Kind cluster with Calico CNI (required for NetworkPolicy).

### Step 1: Create namespace and deployments

```bash
kubectl create namespace net-lab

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
```

### Step 2: Test DNS resolution

```bash
kubectl run test --image=busybox:1.35 --restart=Never -n net-lab -it --rm -- \
  wget -qO- http://backend-svc.net-lab.svc.cluster.local
```

**Expected output:**
```html
<!DOCTYPE html>
<html>
<head><title>Welcome to nginx!</title></head>
...
</html>
```

### Step 3: Check service endpoints

```bash
kubectl get endpoints backend-svc -n net-lab
```

**Expected output:**
```
NAME          ENDPOINTS                       AGE
backend-svc   192.168.x.x:80,192.168.x.x:80  2m
```

### Step 4: Apply NetworkPolicy (deny-all + allow frontend→backend)

```bash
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

kubectl get netpol -n net-lab
```

**Expected output:**
```
NAME                     POD-SELECTOR   AGE
allow-dns-egress         <none>         5s
allow-frontend-backend   tier=api       5s
deny-all                 <none>         5s
```

### Step 5: Verify NetworkPolicy enforcement

```bash
# From a frontend pod — should succeed
FRONTEND_POD=$(kubectl get pods -n net-lab -l tier=web -o jsonpath='{.items[0].metadata.name}')
kubectl exec $FRONTEND_POD -n net-lab -- wget -qO- --timeout=3 http://backend-svc.net-lab.svc.cluster.local
```

**Expected output:**
```html
<!DOCTYPE html>
<html>...nginx welcome page...
```

```bash
# From an external pod (no tier=web label) — should time out
kubectl run blocked --image=busybox:1.35 --restart=Never -n net-lab -it --rm -- \
  wget -qO- --timeout=3 http://backend-svc
```

**Expected output:**
```
wget: download timed out
```

### Validation Checklist

- [ ] `kubectl get endpoints backend-svc -n net-lab` shows 2 IPs
- [ ] DNS query resolves `backend-svc.net-lab.svc.cluster.local`
- [ ] Frontend pods can reach backend after NetworkPolicy applied
- [ ] External (unlabeled) pods cannot reach backend
- [ ] `kubectl get netpol -n net-lab` shows 3 policies

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| NetworkPolicy has no effect | CNI doesn't enforce policies | Calico must be installed (kindnet does not enforce) |
| DNS resolution fails after deny-all | DNS egress not allowed | Add `allow-dns-egress` policy (port 53 UDP/TCP) |
| `wget: bad address` | Service DNS not resolving | Use full FQDN: `backend-svc.net-lab.svc.cluster.local` |
| Empty endpoints | Service selector mismatch | `kubectl get pods --show-labels -n net-lab` to check labels |

---

## Lab 11: Ingress, TLS, and Gateway API

> **Girus Warmup:** Run `girus lab start kubernetes-servicos-redes` before this lab.

**Goal:** Set up nginx Ingress with path-based routing and TLS.

**Prerequisites:** `cka-lab` Kind cluster with `ingress-ready=true` label on control plane (Lab 1 config).

### Step 1: Install nginx ingress controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

**Expected output:**
```
pod/ingress-nginx-controller-xxx condition met
```

### Step 2: Create backends

```bash
kubectl create namespace ingress-lab
kubectl create deployment frontend --image=nginx:alpine -n ingress-lab
kubectl create deployment backend --image=nginx:alpine -n ingress-lab
kubectl expose deployment frontend --port=80 -n ingress-lab
kubectl expose deployment backend --port=80 -n ingress-lab

kubectl get pods,svc -n ingress-lab
```

**Expected output:**
```
NAME                            READY   STATUS    AGE
pod/backend-xxx                 1/1     Running   30s
pod/frontend-xxx                1/1     Running   30s

NAME               TYPE        CLUSTER-IP     PORT(S)   AGE
service/backend    ClusterIP   10.96.x.x      80/TCP    15s
service/frontend   ClusterIP   10.96.x.x      80/TCP    15s
```

### Step 3: Create Ingress with path routing

```bash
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

kubectl get ingress -n ingress-lab
```

**Expected output:**
```
NAME          CLASS   HOSTS             ADDRESS     PORTS   AGE
lab-ingress   nginx   lab.example.com   localhost   80      15s
```

### Step 4: Test HTTP routing

```bash
echo "127.0.0.1 lab.example.com" | sudo tee -a /etc/hosts
curl -s http://lab.example.com | grep -o '<title>[^<]*</title>'
curl -s http://lab.example.com/api | grep -o '<title>[^<]*</title>'
```

**Expected output:**
```
<title>Welcome to nginx!</title>
<title>Welcome to nginx!</title>
```

### Step 5: Add TLS

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=lab.example.com"

kubectl create secret tls lab-tls \
  --cert=tls.crt --key=tls.key \
  -n ingress-lab

kubectl patch ingress lab-ingress -n ingress-lab --type=json -p='[
  {"op": "add", "path": "/spec/tls", "value": [{"hosts": ["lab.example.com"], "secretName": "lab-tls"}]}
]'

curl -k https://lab.example.com | grep -o '<title>[^<]*</title>'
```

**Expected output:**
```
<title>Welcome to nginx!</title>
```

### Validation Checklist

- [ ] `kubectl get pods -n ingress-nginx` shows controller `Running`
- [ ] `kubectl get ingress -n ingress-lab` shows `ADDRESS=localhost`
- [ ] `curl http://lab.example.com` returns nginx page
- [ ] `curl http://lab.example.com/api` routes to backend service
- [ ] `curl -k https://lab.example.com` works after TLS setup
- [ ] `kubectl get secret lab-tls -n ingress-lab` shows `kubernetes.io/tls` type

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `curl: (7) Failed to connect` | Ingress controller not ready | `kubectl get pods -n ingress-nginx -w` |
| `404 Not Found` from nginx | Ingress path not matching | Check `pathType: Prefix` and `rewrite-target` annotation |
| `ADDRESS` column empty | Controller not yet assigned | Wait 30s after controller pod is Ready |
| TLS certificate untrusted | Self-signed cert | Use `-k` flag with curl for self-signed certs |

---

## Lab 12: Storage

**Goal:** Practice PV/PVC lifecycle and dynamic provisioning.

**Prerequisites:** `cka-lab` Kind cluster running.

### Step 1: Create namespace

```bash
kubectl create namespace storage-lab
```

### Step 2: Static PV and PVC

```bash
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
```

```bash
kubectl get pv lab-pv
kubectl get pvc lab-pvc -n storage-lab
```

**Expected output (`get pv`):**
```
NAME     CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                    STORAGECLASS   AGE
lab-pv   1Gi        RWO            Retain           Bound    storage-lab/lab-pvc      manual         30s
```

**Expected output (`get pvc`):**
```
NAME      STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
lab-pvc   Bound    lab-pv   1Gi        RWO            manual         30s
```

### Step 3: Use PVC in a pod

```bash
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

kubectl wait pod storage-pod -n storage-lab --for=condition=Ready --timeout=60s
kubectl exec storage-pod -n storage-lab -- cat /data/file.txt
```

**Expected output:**
```
persistent data
```

### Step 4: Dynamic provisioning

```bash
kubectl get storageclass
```

**Expected output:**
```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false
```

```bash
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

kubectl get pvc dynamic-pvc -n storage-lab
```

**Expected output:**
```
NAME          STATUS    VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
dynamic-pvc   Pending   ...                                        500Mi      RWO            standard       10s
```

> **Note:** Kind uses `WaitForFirstConsumer` binding — the PVC stays `Pending` until a pod requests it.

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: dynamic-pod
  namespace: storage-lab
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sleep", "3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: dynamic-pvc
EOF

kubectl get pvc dynamic-pvc -n storage-lab
```

**Expected output (after pod is scheduled):**
```
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
dynamic-pvc   Bound    pvc-xxxx-xxxx-xxxx-xxxx                   500Mi      RWO            standard       60s
```

### Validation Checklist

- [ ] `lab-pv` shows `STATUS=Bound` after PVC created
- [ ] `lab-pvc` shows `STATUS=Bound` with `VOLUME=lab-pv`
- [ ] `storage-pod` writes and reads from `/data/file.txt`
- [ ] `dynamic-pvc` binds automatically after `dynamic-pod` scheduled
- [ ] `kubectl get pv` shows auto-created PV for dynamic claim

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| PVC stuck `Pending` (static) | StorageClass mismatch | Ensure PV and PVC use same `storageClassName: manual` |
| PV shows `Available` not `Bound` | PVC in different namespace | PVC must be in same namespace as pod; PV is cluster-scoped |
| Pod fails to mount | PVC still `Pending` | Wait for PVC to bind; check `kubectl describe pvc` |
| Dynamic PVC stuck `Pending` | No pod requesting it | `WaitForFirstConsumer` — create a pod first |

---

## Lab 13: Comprehensive Troubleshooting

> **Girus Warmup:** Run `girus lab start kubernetes-exploracao-recursos` before this lab.

**Goal:** Diagnose and fix pre-broken Kubernetes resources. These simulate real CKA exam scenarios.

**Prerequisites:** `cka-lab` Kind cluster with all previous lab namespaces.

### Setup

```bash
kubectl create namespace ts-lab
```

---

### Scenario 1: Selector Mismatch in Deployment

```bash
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
        app: broken        # INTENTIONAL BUG: label doesn't match selector
    spec:
      containers:
      - name: app
        image: nginx:alpine
EOF
```

**Diagnose:**

```bash
kubectl get pods -n ts-lab
kubectl describe deployment broken-app -n ts-lab
```

**Expected output (describe, excerpt):**
```
Conditions:
  Type             Status  Reason
  ----             ------  ------
  Available        False   MinimumReplicasUnavailable
  ReplicaFailure   True    FailedCreate
Events:
  ... selector does not match template labels
```

**Fix:**
```bash
kubectl patch deployment broken-app -n ts-lab --type=json -p='[
  {"op": "replace", "path": "/spec/template/metadata/labels/app", "value": "broken-app"}
]'

kubectl rollout status deployment/broken-app -n ts-lab
kubectl get pods -n ts-lab
```

**Expected output after fix:**
```
NAME                          READY   STATUS    RESTARTS   AGE
broken-app-xxx-aaa            1/1     Running   0          15s
broken-app-xxx-bbb            1/1     Running   0          15s
```

---

### Scenario 2: Service with Wrong Selector (Empty Endpoints)

```bash
kubectl create deployment api --image=nginx:alpine -n ts-lab

kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: api-svc
  namespace: ts-lab
spec:
  selector:
    app: wrong-label      # INTENTIONAL BUG: selector doesn't match pod
  ports:
  - port: 80
EOF
```

**Diagnose:**

```bash
kubectl get endpoints api-svc -n ts-lab
```

**Expected output (broken):**
```
NAME      ENDPOINTS   AGE
api-svc   <none>      10s
```

```bash
kubectl get pods --show-labels -n ts-lab
```

**Expected output:**
```
NAME             READY   STATUS    LABELS
api-xxx          1/1     Running   app=api,...
```

**Fix:**
```bash
kubectl patch svc api-svc -n ts-lab -p '{"spec":{"selector":{"app":"api"}}}'
kubectl get endpoints api-svc -n ts-lab
```

**Expected output after fix:**
```
NAME      ENDPOINTS          AGE
api-svc   192.168.x.x:80    30s
```

---

### Scenario 3: CrashLoopBackOff

```bash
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
    command: ["sh", "-c", "exit 1"]   # INTENTIONAL BUG
EOF
```

**Diagnose:**

```bash
kubectl get pod crash-pod -n ts-lab
```

**Expected output:**
```
NAME         READY   STATUS             RESTARTS   AGE
crash-pod    0/1     CrashLoopBackOff   3          60s
```

```bash
kubectl logs crash-pod -n ts-lab
kubectl logs crash-pod -n ts-lab --previous
kubectl describe pod crash-pod -n ts-lab | grep -A5 "Last State"
```

**Expected output (describe):**
```
Last State:  Terminated
  Reason:    Error
  Exit Code: 1
  Started:   ...
  Finished:  ...
```

**Fix:**
```bash
kubectl delete pod crash-pod -n ts-lab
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
    command: ["sh", "-c", "echo hello; sleep 3600"]
EOF

kubectl get pod crash-pod -n ts-lab
```

**Expected output after fix:**
```
NAME         READY   STATUS    RESTARTS   AGE
crash-pod    1/1     Running   0          15s
```

---

### Scenario 4: Pod Pending Due to Excessive Resource Requests

```bash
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
        cpu: "100"        # INTENTIONAL BUG: 100 cores
        memory: "100Gi"   # INTENTIONAL BUG: 100 GiB
EOF
```

**Diagnose:**

```bash
kubectl get pod resource-hog -n ts-lab
kubectl describe pod resource-hog -n ts-lab | grep -A10 Events
```

**Expected output (`get pod`):**
```
NAME           READY   STATUS    RESTARTS   AGE
resource-hog   0/1     Pending   0          30s
```

**Expected output (Events):**
```
Events:
  Type     Reason            Message
  ----     ------            -------
  Warning  FailedScheduling  0/3 nodes are available: 3 Insufficient cpu, 3 Insufficient memory
```

**Fix:**
```bash
kubectl delete pod resource-hog -n ts-lab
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
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
EOF

kubectl get pod resource-hog -n ts-lab
```

**Expected output after fix:**
```
NAME           READY   STATUS    RESTARTS   AGE
resource-hog   1/1     Running   0          15s
```

---

### Scenario 5: ImagePullBackOff (Typo in Image Name)

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: image-error-pod
  namespace: ts-lab
spec:
  containers:
  - name: app
    image: ngnix:alpine     # INTENTIONAL BUG: typo in image name
EOF
```

**Diagnose:**

```bash
kubectl get pod image-error-pod -n ts-lab
kubectl describe pod image-error-pod -n ts-lab | grep -A5 Events
```

**Expected output:**
```
NAME               READY   STATUS             RESTARTS   AGE
image-error-pod    0/1     ImagePullBackOff   0          30s

Events:
  Warning  Failed  Failed to pull image "ngnix:alpine": rpc error: ... not found
```

**Fix:**
```bash
kubectl delete pod image-error-pod -n ts-lab
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: image-error-pod
  namespace: ts-lab
spec:
  containers:
  - name: app
    image: nginx:alpine
EOF

kubectl get pod image-error-pod -n ts-lab
```

---

### Troubleshooting Quick Reference

| Symptom | First Command | Likely Cause |
|---------|--------------|-------------|
| Pod `Pending` | `kubectl describe pod -n <ns>` | Resource requests, no nodes match affinity, PVC not bound |
| Pod `CrashLoopBackOff` | `kubectl logs <pod> --previous` | App error (exit code != 0), wrong command, missing config |
| Pod `ImagePullBackOff` | `kubectl describe pod` → Events | Image name typo, private registry, rate limit |
| Service empty `ENDPOINTS` | `kubectl get endpoints <svc>` | Selector mismatch, pods not Ready |
| Deployment not progressing | `kubectl rollout status` | Image pull failure, resource quota exceeded |
| Node `NotReady` | `kubectl describe node` → Conditions | kubelet stopped, disk/memory pressure, network issue |

### Validation Checklist

- [ ] `broken-app` deployment has 2 Running pods after selector fix
- [ ] `api-svc` endpoints show backend pod IP after selector patch
- [ ] `crash-pod` runs without restarting after command fix
- [ ] `resource-hog` is `Running` with realistic resource requests
- [ ] `image-error-pod` is `Running` with correct image name
- [ ] You can describe each fix's root cause from memory

---

## Cleanup

```bash
# Delete all lab namespaces
kubectl delete namespace rbac-lab config-lab scheduling-lab net-lab \
  ingress-lab storage-lab ts-lab workloads-lab helm-lab production 2>/dev/null || true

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
