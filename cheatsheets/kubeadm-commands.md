# kubeadm Commands Cheatsheet

Quick reference for `kubeadm` commands used in cluster lifecycle management.

---

## Table of Contents

1. [Cluster Bootstrap (init)](#1-cluster-bootstrap-init)
2. [Node Join](#2-node-join)
3. [HA Control Plane](#3-ha-control-plane)
4. [Cluster Upgrade](#4-cluster-upgrade)
5. [Certificate Management](#5-certificate-management)
6. [Token Management](#6-token-management)
7. [Phase-by-Phase Commands](#7-phase-by-phase-commands)
8. [Reset](#8-reset)
9. [kubeadm Config](#9-kubeadm-config)

---

## 1. Cluster Bootstrap (init)

```bash
# Basic single-node init
kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.96.0.0/12 \
  --apiserver-advertise-address=<control-plane-ip> \
  --kubernetes-version=v1.34.0

# With Calico (requires 192.168.0.0/16)
kubeadm init \
  --pod-network-cidr=192.168.0.0/16

# After init — configure kubectl
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify
kubectl get nodes
kubectl get pods -n kube-system
```

---

## 2. Node Join

```bash
# Worker node joins cluster
# (output printed at end of kubeadm init)
kubeadm join <control-plane-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# Verify from control plane
kubectl get nodes
```

---

## 3. HA Control Plane

```bash
# First control plane (with load balancer)
kubeadm init \
  --control-plane-endpoint "lb.example.com:6443" \
  --upload-certs \
  --pod-network-cidr=10.244.0.0/16

# Additional control plane nodes
kubeadm join lb.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <cert-key>

# Re-upload certificates (if --certificate-key expired, valid 2h)
kubeadm init phase upload-certs --upload-certs
```

---

## 4. Cluster Upgrade

```bash
# --- Control plane ---

# Install new kubeadm version
apt-mark unhold kubeadm
apt-get update && apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm

# Check upgrade plan
kubeadm upgrade plan

# Apply upgrade
kubeadm upgrade apply v1.34.0

# Upgrade kubelet + kubectl
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet

# --- Worker node ---

# Drain from control plane first
kubectl drain <worker> --ignore-daemonsets --delete-emptydir-data

# On worker node:
apt-mark unhold kubeadm
apt-get install -y kubeadm=1.34.0-1.1
apt-mark hold kubeadm

kubeadm upgrade node

apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet

# Uncordon from control plane
kubectl uncordon <worker>

# Verify
kubectl get nodes
```

---

## 5. Certificate Management

```bash
# Check certificate expiry
kubeadm certs check-expiration

# Renew all certificates
kubeadm certs renew all

# Renew specific certificates
kubeadm certs renew apiserver
kubeadm certs renew apiserver-kubelet-client
kubeadm certs renew etcd-server
kubeadm certs renew front-proxy-client

# After renewal — restart control plane components
kubectl -n kube-system delete pod kube-apiserver-<node>
kubectl -n kube-system delete pod kube-controller-manager-<node>
kubectl -n kube-system delete pod kube-scheduler-<node>

# Also update kubeconfig if admin.conf changed
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
```

---

## 6. Token Management

```bash
# List bootstrap tokens
kubeadm token list

# Create new token (24h TTL by default)
kubeadm token create

# Create token and print full join command
kubeadm token create --print-join-command

# Create token with custom TTL
kubeadm token create --ttl 2h --print-join-command

# Delete a token
kubeadm token delete <token>

# Get CA cert hash (for join command)
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | \
  openssl rsa -pubin -outform der 2>/dev/null | \
  openssl dgst -sha256 -hex | sed 's/^.* //'
```

---

## 7. Phase-by-Phase Commands

```bash
# Run init phases individually
kubeadm init phase preflight
kubeadm init phase certs all
kubeadm init phase kubeconfig all
kubeadm init phase kubelet-start
kubeadm init phase control-plane all
kubeadm init phase etcd local
kubeadm init phase upload-config all
kubeadm init phase upload-certs --upload-certs
kubeadm init phase mark-control-plane
kubeadm init phase bootstrap-token
kubeadm init phase addon all

# Dry-run an init (no changes applied)
kubeadm init --dry-run

# Print default kubeadm config
kubeadm config print init-defaults
kubeadm config print join-defaults
```

---

## 8. Reset

```bash
# Reset a node (removes all kubeadm-created state)
# WARNING: destructive — used to re-initialize a node
kubeadm reset

# Non-interactive reset
kubeadm reset --force

# After reset — clean up manually
rm -rf /etc/kubernetes/ /var/lib/etcd/ ~/.kube/
iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X
ipvsadm --clear     # if using IPVS mode
```

---

## 9. kubeadm Config

```bash
# Print default init config (edit and use with --config flag)
kubeadm config print init-defaults > kubeadm-init.yaml

# Init using config file
kubeadm init --config=kubeadm-init.yaml

# Validate config file
kubeadm init --config=kubeadm-init.yaml --dry-run

# View cluster config stored in kubeadm-config ConfigMap
kubectl -n kube-system get configmap kubeadm-config -o yaml
```

### kubeadm-init.yaml template

```yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.34.0
controlPlaneEndpoint: "lb.example.com:6443"   # for HA
networking:
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
  dnsDomain: "cluster.local"
etcd:
  local:
    dataDir: /var/lib/etcd
apiServer:
  extraArgs:
    audit-log-path: /var/log/audit.log
    audit-policy-file: /etc/kubernetes/audit-policy.yaml
  certSANs:
  - "lb.example.com"
  - "10.0.0.10"
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.0.0.1
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  name: master-1
  taints:
  - key: node-role.kubernetes.io/control-plane
    effect: NoSchedule
```

---

## File Locations Reference

| File/Dir | Purpose |
|----------|---------|
| `/etc/kubernetes/manifests/` | Static pod manifests (apiserver, etcd, scheduler, controller-manager) |
| `/etc/kubernetes/pki/` | All certificates and keys |
| `/etc/kubernetes/admin.conf` | Admin kubeconfig |
| `/etc/kubernetes/kubelet.conf` | kubelet kubeconfig |
| `/etc/kubernetes/scheduler.conf` | scheduler kubeconfig |
| `/etc/kubernetes/controller-manager.conf` | controller-manager kubeconfig |
| `/var/lib/etcd/` | etcd data directory |
| `/var/lib/kubelet/config.yaml` | kubelet runtime config |
| `/etc/cni/net.d/` | CNI plugin configuration |
| `/opt/cni/bin/` | CNI plugin binaries |
