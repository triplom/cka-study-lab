# Networking Reference Cheatsheet

Quick reference for Kubernetes networking concepts, ports, DNS, and diagnostic commands.

---

## Table of Contents

1. [Key Ports Reference](#1-key-ports-reference)
2. [IP Address Ranges](#2-ip-address-ranges)
3. [DNS Naming Conventions](#3-dns-naming-conventions)
4. [Service Routing Flow](#4-service-routing-flow)
5. [CNI Plugins Comparison](#5-cni-plugins-comparison)
6. [Network Diagnostic Commands](#6-network-diagnostic-commands)
7. [NetworkPolicy Quick Reference](#7-networkpolicy-quick-reference)
8. [Ingress Quick Reference](#8-ingress-quick-reference)
9. [iptables / IPVS Rules](#9-iptables--ipvs-rules)

---

## 1. Key Ports Reference

### Control Plane

| Component | Port | Protocol | Purpose |
|-----------|------|----------|---------|
| kube-apiserver | 6443 | HTTPS | Client communication (kubectl, nodes) |
| kube-apiserver | 8080 | HTTP | Insecure (disabled by default) |
| etcd | 2379 | HTTPS | Client API (apiserver → etcd) |
| etcd | 2380 | HTTPS | Peer communication |
| kube-scheduler | 10259 | HTTPS | Metrics, health check |
| kube-controller-manager | 10257 | HTTPS | Metrics, health check |

### Node Components

| Component | Port | Protocol | Purpose |
|-----------|------|----------|---------|
| kubelet | 10250 | HTTPS | API (exec, logs, metrics) |
| kubelet | 10255 | HTTP | Read-only (disabled by default) |
| kube-proxy | 10256 | HTTP | Health check |
| kube-proxy (metrics) | 10249 | HTTP | Metrics |
| CoreDNS | 53 | UDP/TCP | DNS resolution |
| CoreDNS (metrics) | 9153 | HTTP | Prometheus metrics |

### Common Application Ports

| Service | Port |
|---------|------|
| HTTP | 80 |
| HTTPS | 443 |
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MongoDB | 27017 |
| Redis | 6379 |
| Kafka | 9092 |
| Elasticsearch | 9200 |
| node-exporter | 9100 |
| Prometheus | 9090 |
| Grafana | 3000 |

---

## 2. IP Address Ranges

| CIDR | Default | Purpose |
|------|---------|---------|
| Pod CIDR | 10.244.0.0/16 | Pod IP allocation (Flannel default) |
| Pod CIDR | 192.168.0.0/16 | Pod IP allocation (Calico default) |
| Service CIDR | 10.96.0.0/12 | ClusterIP virtual IPs |
| DNS ClusterIP | 10.96.0.10 | CoreDNS Service IP |
| Kubernetes API | 10.96.0.1 | First IP in service CIDR |
| NodePort range | 30000-32767 | NodePort Services |

---

## 3. DNS Naming Conventions

```
<service>.<namespace>.svc.cluster.local
<pod-ip-dashes>.<namespace>.pod.cluster.local
<pod>.<headless-svc>.<namespace>.svc.cluster.local
```

### Examples

| Resource | Full DNS Name |
|----------|--------------|
| Service `db` in `production` | `db.production.svc.cluster.local` |
| Service `api` in `default` | `api.default.svc.cluster.local` |
| Short form (same namespace) | `api` (resolves via search domain) |
| Cross-namespace short form | `api.default` (may work with ndots) |
| Pod IP 10.244.0.5 in `default` | `10-244-0-5.default.pod.cluster.local` |
| StatefulSet pod `mysql-0` | `mysql-0.mysql-headless.data.svc.cluster.local` |
| Kubernetes API server | `kubernetes.default.svc.cluster.local` |

### Pod /etc/resolv.conf

```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

With `ndots:5`: if the name has fewer than 5 dots, search domains are tried first.

---

## 4. Service Routing Flow

```
Client Pod
    │
    │ (1) DNS lookup: api-svc.production → 10.96.x.x (ClusterIP)
    ▼
  CoreDNS (10.96.0.10)
    │
    │ (2) Returns ClusterIP: 10.96.45.12
    ▼
Client Pod sends packet to 10.96.45.12:80
    │
    │ (3) iptables/IPVS DNAT on the node
    │     10.96.45.12:80 → 10.244.1.5:8080 (random pod)
    ▼
  Target Pod (10.244.1.5:8080)
```

### Service → Pod selection

Service `spec.selector` must match Pod `metadata.labels` exactly.

```bash
# Check Service selector
kubectl get svc api-svc -o jsonpath='{.spec.selector}'
# {"app":"api"}

# Check matching pods
kubectl get pods -l app=api -n production -o wide

# Check endpoints (auto-populated when selector matches pods)
kubectl get endpoints api-svc -n production
# NAME      ENDPOINTS              AGE
# api-svc   10.244.1.5:8080,...    10m
# If ENDPOINTS is <none> → selector mismatch
```

---

## 5. CNI Plugins Comparison

| Plugin | Overlay | NetworkPolicy | BGP | eBPF | Notes |
|--------|---------|--------------|-----|------|-------|
| Flannel | VXLAN/host-gw | No | No | No | Simple, no policy support |
| Calico | VXLAN/IPIP | Yes | Yes | No | Most popular, production-grade |
| Cilium | VXLAN | Yes | No | Yes | Best performance, L7 policy |
| Weave | Mesh | Yes | No | No | Easy setup, auto-discovery |
| Canal | Flannel+Calico | Yes | No | No | Combines Flannel routing + Calico policy |

### CNI installation commands

```bash
# Flannel (pod-cidr must be 10.244.0.0/16)
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

# Calico (pod-cidr 192.168.0.0/16)
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

# Cilium (via Helm)
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium --namespace kube-system

# CNI config location
ls /etc/cni/net.d/
ls /opt/cni/bin/
```

---

## 6. Network Diagnostic Commands

### From a debug pod

```bash
# Launch netshoot (full network toolbox)
kubectl run netdebug --image=nicolaka/netshoot \
  --restart=Never -it --rm -- bash

# Launch busybox (lightweight)
kubectl run tmp --image=busybox:1.35 \
  --restart=Never -it --rm -- /bin/sh

# Inside debug pod:
# DNS
nslookup kubernetes.default.svc.cluster.local
dig api-svc.production.svc.cluster.local
host api-svc.production

# Connectivity
wget -qO- http://api-svc.production.svc.cluster.local:8080
curl -v http://api-svc.production.svc.cluster.local:8080
nc -zv api-svc.production.svc.cluster.local 8080

# Routing
ip addr
ip route
route -n

# Socket connections
ss -tnp
netstat -tnp

# Packet capture (requires netshoot)
tcpdump -i eth0 port 80
```

### From the node (SSH required)

```bash
# Check iptables service rules
iptables -t nat -L KUBE-SERVICES -n --line-numbers | grep <svc-name>
iptables -t nat -L KUBE-SVC-<hash> -n

# Check IPVS rules
ipvsadm -ln
ipvsadm -ln | grep <cluster-ip>

# Check CNI networking
ip addr show
ip route show
bridge fdb show
```

### CoreDNS troubleshooting

```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns

# Restart CoreDNS
kubectl rollout restart deployment/coredns -n kube-system

# Edit CoreDNS config
kubectl edit configmap coredns -n kube-system

# Test DNS from a pod
kubectl run dns-test --image=busybox:1.35 --restart=Never -it --rm -- \
  nslookup kubernetes.default.svc.cluster.local
```

---

## 7. NetworkPolicy Quick Reference

```
No NetworkPolicy → All traffic allowed (default)
NetworkPolicy exists → Only explicitly allowed traffic passes (whitelist)
```

### Testing NetworkPolicy

```bash
# Test before policy
kubectl exec -it pod-a -n ns1 -- wget -qO- http://pod-b-svc.ns2:8080

# Apply policy
kubectl apply -f netpol.yaml

# Test after policy
kubectl exec -it pod-a -n ns1 -- wget -qO- http://pod-b-svc.ns2:8080
# Should fail if egress/ingress rules don't allow it

# Verify policy exists
kubectl get netpol -A
kubectl describe netpol <name> -n <namespace>

# Temporarily disable for testing (delete and re-apply)
kubectl delete netpol <name> -n <namespace>
```

### NetworkPolicy selector cheatsheet

```yaml
# All pods in namespace
podSelector: {}

# Specific pods
podSelector:
  matchLabels:
    app: api

# All pods in specific namespace
namespaceSelector:
  matchLabels:
    kubernetes.io/metadata.name: production

# Specific IP range
ipBlock:
  cidr: 10.0.0.0/8
  except:
  - 10.0.0.0/24

# Allow all ingress (open ingress policy)
ingress:
- {}

# Allow all egress (open egress policy)
egress:
- {}
```

---

## 8. Ingress Quick Reference

```bash
# List all ingresses
kubectl get ingress -A

# Describe (shows rules and backend services)
kubectl describe ingress <name> -n <namespace>

# Check ingress controller
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx

# Test ingress (add to /etc/hosts)
echo "127.0.0.1 app.example.com" | sudo tee -a /etc/hosts
curl http://app.example.com
curl -k https://app.example.com

# Port-forward ingress controller for local testing
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80

# Create TLS secret for Ingress
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=app.example.com"
kubectl create secret tls tls-secret --cert=tls.crt --key=tls.key -n production
```

### Ingress annotations (nginx)

```yaml
annotations:
  nginx.ingress.kubernetes.io/rewrite-target: /
  nginx.ingress.kubernetes.io/ssl-redirect: "true"
  nginx.ingress.kubernetes.io/proxy-body-size: "10m"
  nginx.ingress.kubernetes.io/proxy-connect-timeout: "60"
  nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
  nginx.ingress.kubernetes.io/rate-limit: "100"
  nginx.ingress.kubernetes.io/auth-type: basic
  nginx.ingress.kubernetes.io/auth-secret: basic-auth
```

---

## 9. iptables / IPVS Rules

### iptables (default kube-proxy mode)

```bash
# List all Kubernetes NAT rules
iptables -t nat -L -n --line-numbers | grep KUBE

# ClusterIP → pod DNAT rules
# KUBE-SERVICES chain routes to per-service chains
# KUBE-SVC-* chains do random selection
# KUBE-SEP-* chains do the actual DNAT

# Example: trace traffic to ClusterIP 10.96.45.12
iptables -t nat -L KUBE-SERVICES -n | grep 10.96.45.12
# → KUBE-SVC-ABC123...
iptables -t nat -L KUBE-SVC-ABC123 -n
# → KUBE-SEP-XYZ456... (endpoint entries)
iptables -t nat -L KUBE-SEP-XYZ456 -n
# → DNAT to 10.244.1.5:8080
```

### IPVS mode

```bash
# Switch kube-proxy to IPVS
kubectl edit configmap kube-proxy -n kube-system
# Set: mode: "ipvs"
kubectl rollout restart daemonset kube-proxy -n kube-system

# View IPVS rules
ipvsadm -ln
# TCP  10.96.45.12:80 rr
#   -> 10.244.1.5:8080     Masq    1      0          0
#   -> 10.244.2.3:8080     Masq    1      0          0

# List IPVS services
ipvsadm -ln | grep -A2 <cluster-ip>
```
