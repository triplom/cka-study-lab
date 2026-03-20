# Services & Networking

**CKA Exam Weight: 20%**

This domain covers how Kubernetes routes traffic to pods, exposes applications inside and outside the cluster,
manages DNS, enforces network policies, and integrates with Ingress controllers.

---

## Table of Contents

1. [Kubernetes Networking Model](#1-kubernetes-networking-model)
2. [Services](#2-services)
3. [DNS and CoreDNS](#3-dns-and-coredns)
4. [Ingress](#4-ingress)
5. [Gateway API](#5-gateway-api)
6. [NetworkPolicy](#6-networkpolicy)
7. [kube-proxy and Service Routing](#7-kube-proxy-and-service-routing)
8. [Pod-to-Pod Communication](#8-pod-to-pod-communication)
9. [Practice Questions](#9-practice-questions)

> **DescomplicandoKubernetes cross-references:** day-7 (Services, Endpoints), day-9 (Ingress), day-10 (Ingress TLS, cert-manager)

---

## 1. Kubernetes Networking Model

Kubernetes mandates a flat networking model:

- Every pod gets its own unique IP address
- All pods can communicate with all other pods without NAT
- All nodes can communicate with all pods without NAT
- The IP a pod sees for itself is the same IP others use to reach it

```
┌─────────────────────────────────────────────────────────────────┐
│ Node A (10.0.0.1)                                               │
│  Pod A: 10.244.0.2  ──────────────────────────────────────────► │
│  Pod B: 10.244.0.3                                              │
└─────────────────────────────────────────────────────────────────┘
                         │ CNI overlay / BGP
┌─────────────────────────────────────────────────────────────────┐
│ Node B (10.0.0.2)                                               │
│  Pod C: 10.244.1.2  ◄─────────────────────────────────────────  │
│  Pod D: 10.244.1.3                                              │
└─────────────────────────────────────────────────────────────────┘
```

### IP address spaces

| Range | Default | Purpose |
|-------|---------|---------|
| Node CIDR | varies (e.g., 10.0.0.0/24) | Host networking |
| Pod CIDR | 10.244.0.0/16 (Flannel) | Pod IP allocation |
| Service CIDR | 10.96.0.0/12 | ClusterIP virtual IPs |

---

## 2. Services

A Service provides a stable virtual IP (ClusterIP) and DNS name for a dynamic set of pods.

### Service types

| Type | Reachability | Use Case |
|------|-------------|----------|
| ClusterIP | Inside cluster only | Default; internal microservice communication |
| NodePort | `<NodeIP>:<NodePort>` | Expose via node's IP (dev/testing) |
| LoadBalancer | External LB IP | Cloud environments; production external access |
| ExternalName | DNS CNAME alias | Proxy to external service by hostname |
| Headless | No ClusterIP (DNS returns pod IPs) | StatefulSets, direct pod access |

### ClusterIP Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
  namespace: production
spec:
  type: ClusterIP         # default if omitted
  selector:
    app: backend          # must match pod labels
    tier: api
  ports:
  - name: http
    protocol: TCP
    port: 80              # port Service listens on
    targetPort: 8080      # port container listens on
  - name: metrics
    protocol: TCP
    port: 9090
    targetPort: 9090
```

### NodePort Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: production
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - protocol: TCP
    port: 80              # ClusterIP port
    targetPort: 8080      # container port
    nodePort: 30080       # node port (30000-32767); auto-assigned if omitted
```

Access: `http://<any-node-ip>:30080`

### LoadBalancer Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: public-api
  namespace: production
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb  # cloud-specific
spec:
  type: LoadBalancer
  selector:
    app: api
  ports:
  - protocol: TCP
    port: 443
    targetPort: 8443
  loadBalancerSourceRanges:
  - 0.0.0.0/0             # restrict to specific CIDRs in production
```

### ExternalName Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
  namespace: production
spec:
  type: ExternalName
  externalName: db.prod.example.com   # CNAME target
```

Pods in the cluster use `external-db.production.svc.cluster.local` → resolves to `db.prod.example.com`.

### Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cassandra
  namespace: data
spec:
  clusterIP: None         # headless — no VIP allocated
  selector:
    app: cassandra
  ports:
  - port: 9042
    targetPort: 9042
```

DNS query for `cassandra.data.svc.cluster.local` returns all pod IPs directly.
Used by StatefulSets — each pod gets a stable DNS: `<pod-name>.<headless-svc>.<namespace>.svc.cluster.local`

### Endpoints and EndpointSlices

```bash
# View endpoints for a service (auto-managed when selector matches pods)
kubectl get endpoints backend-svc -n production
kubectl describe endpoints backend-svc -n production

# EndpointSlices (more scalable, default since K8s 1.21)
kubectl get endpointslices -n production

# Manual endpoint (for services without a selector — external resources)
```

```yaml
# Service without selector
apiVersion: v1
kind: Service
metadata:
  name: legacy-db
  namespace: production
spec:
  ports:
  - port: 5432
---
# Manually managed Endpoints
apiVersion: v1
kind: Endpoints
metadata:
  name: legacy-db
  namespace: production
subsets:
- addresses:
  - ip: 192.168.1.100    # external IP
  ports:
  - port: 5432
```

### Imperative Service commands

```bash
# Expose a deployment as a ClusterIP service
kubectl expose deployment backend \
  --port=80 --target-port=8080 \
  --name=backend-svc \
  -n production

# Expose as NodePort
kubectl expose deployment web \
  --type=NodePort \
  --port=80 --target-port=8080 \
  --name=web-svc

# Quick test — create a pod and test service
kubectl run test --image=busybox:1.35 --restart=Never -it --rm -- \
  wget -qO- http://backend-svc.production.svc.cluster.local:80

# Get service YAML
kubectl get svc backend-svc -n production -o yaml

# Get service endpoints
kubectl get ep backend-svc -n production

# Delete service
kubectl delete svc backend-svc -n production
```

---

## 3. DNS and CoreDNS

### DNS naming convention

```
<service-name>.<namespace>.svc.<cluster-domain>
```

Default cluster domain: `cluster.local`

| Resource | DNS Name | Example |
|----------|---------|---------|
| Service | `<svc>.<ns>.svc.cluster.local` | `db.production.svc.cluster.local` |
| Pod | `<pod-ip-dashes>.<ns>.pod.cluster.local` | `10-244-0-5.default.pod.cluster.local` |
| StatefulSet pod | `<pod>.<headless-svc>.<ns>.svc.cluster.local` | `web-0.web.production.svc.cluster.local` |

### CoreDNS

CoreDNS is the default DNS server for Kubernetes clusters. It runs as a Deployment in `kube-system`.

```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check CoreDNS service (all pods use this for DNS)
kubectl get svc -n kube-system kube-dns
# ClusterIP is injected into pod /etc/resolv.conf as nameserver

# View CoreDNS configuration
kubectl -n kube-system get configmap coredns -o yaml
```

```yaml
# CoreDNS ConfigMap (Corefile)
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health {
           lameduck 5s
        }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
           ttl 30
        }
        prometheus :9153
        forward . /etc/resolv.conf {
           max_concurrent 1000
        }
        cache 30
        loop
        reload
        loadbalance
    }
```

```bash
# Test DNS from within a pod
kubectl run dns-test --image=busybox:1.35 --restart=Never -it --rm -- \
  nslookup kubernetes.default.svc.cluster.local

# Check pod's DNS configuration
kubectl exec -it <pod> -- cat /etc/resolv.conf
# nameserver 10.96.0.10     ← CoreDNS ClusterIP
# search default.svc.cluster.local svc.cluster.local cluster.local
# options ndots:5

# Test cross-namespace DNS
kubectl run dns-test --image=busybox:1.35 --restart=Never -it --rm -- \
  nslookup backend-svc.production.svc.cluster.local

# Restart CoreDNS
kubectl -n kube-system rollout restart deployment coredns
```

---

## 4. Ingress

Ingress exposes HTTP/HTTPS routes from outside the cluster to Services inside the cluster.
Requires an **Ingress Controller** to be installed (nginx, traefik, HAProxy, etc.).

```
Internet → LoadBalancer/NodePort → Ingress Controller → Service → Pods
```

### Install nginx Ingress Controller (for kind/local)

```bash
# For kind clusters
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# For bare-metal
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml

# Check ingress controller pod
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

### Basic Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend-svc
            port:
              number: 8080
```

### Path types

| pathType | Behavior |
|----------|---------|
| Exact | Must match path exactly (`/foo` ≠ `/foo/bar`) |
| Prefix | Prefix match (`/foo` matches `/foo`, `/foo/bar`) |
| ImplementationSpecific | Controller decides |

### Multi-host Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-host-ingress
  namespace: production
spec:
  ingressClassName: nginx
  rules:
  - host: www.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: www-svc
            port:
              number: 80
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 8080
```

### TLS Ingress

```bash
# Create TLS Secret (self-signed for testing)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=app.example.com/O=example"

kubectl create secret tls web-tls \
  --cert=tls.crt \
  --key=tls.key \
  -n production
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - app.example.com
    secretName: web-tls        # must contain tls.crt and tls.key
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              number: 80
```

### Ingress commands

```bash
kubectl get ingress -A
kubectl describe ingress web-ingress -n production
kubectl get ingress web-ingress -n production -o yaml

# Check ingress controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx -f

# Test (add to /etc/hosts if no real DNS)
echo "127.0.0.1 app.example.com" | sudo tee -a /etc/hosts
curl http://app.example.com
```

---

## 5. Gateway API

The Gateway API is the next-generation replacement for Ingress — more expressive, role-oriented, and extensible.
It is stable (GA) since Kubernetes 1.28.

```
GatewayClass → Gateway → HTTPRoute/TCPRoute/GRPCRoute → Service
```

| Object | Role | Managed by |
|--------|------|-----------|
| GatewayClass | Defines controller type | Cluster admin |
| Gateway | Defines listener (port, protocol, TLS) | Infra team |
| HTTPRoute | Defines routing rules | App developer |

### Install Gateway API CRDs

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml
```

### GatewayClass

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: nginx
spec:
  controllerName: k8s.nginx.org/nginx-gateway-controller
```

### Gateway

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: prod-gateway
  namespace: production
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    protocol: HTTP
    port: 80
  - name: https
    protocol: HTTPS
    port: 443
    tls:
      certificateRefs:
      - kind: Secret
        name: web-tls
```

### HTTPRoute

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
  namespace: production
spec:
  parentRefs:
  - name: prod-gateway
  hostnames:
  - "app.example.com"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /api
    backendRefs:
    - name: api-svc
      port: 8080
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: frontend-svc
      port: 80
```

---

## 6. NetworkPolicy

NetworkPolicy controls which pods can communicate with which other pods and external endpoints.
**Without a NetworkPolicy, all pods can communicate with all other pods.**

> **Note:** NetworkPolicy requires a CNI that supports it (Calico, Cilium, Weave). Flannel does NOT support NetworkPolicy natively.

### NetworkPolicy concepts

```
podSelector     → which pods this policy applies to (empty = all pods in namespace)
policyTypes     → Ingress, Egress, or both
ingress rules   → allowed incoming traffic
egress rules    → allowed outgoing traffic
```

### Default deny all (namespace isolation)

```yaml
# Deny all ingress to all pods in namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: production
spec:
  podSelector: {}        # applies to ALL pods in namespace
  policyTypes:
  - Ingress
```

```yaml
# Deny all egress from all pods in namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Egress
```

```yaml
# Deny ALL traffic (ingress + egress)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

### Allow specific ingress

```yaml
# Allow traffic to backend pods from frontend pods only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      tier: backend                  # applies to backend pods
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: frontend             # allow from frontend pods
    ports:
    - protocol: TCP
      port: 8080
```

### Allow from a different namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: monitoring     # namespace label
      podSelector:
        matchLabels:
          app: prometheus
    ports:
    - port: 9090
```

> **Note:** When `namespaceSelector` and `podSelector` are in the same `- from` item (same list element), they are ANDed. If they are separate list items, they are ORed.

### AND vs OR in `from` rules

```yaml
# AND: pod must be in monitoring namespace AND have label app: prometheus
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: monitoring
    podSelector:                        # same item → AND
      matchLabels:
        app: prometheus

# OR: pod from monitoring namespace OR any pod labeled app: prometheus
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: monitoring
  - podSelector:                        # separate item → OR
      matchLabels:
        app: prometheus
```

### Allow egress to specific IP range

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-external-db
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 10.0.0.0/8
        except:
        - 10.0.0.0/24           # exclude management subnet
    ports:
    - port: 5432
  - to:                          # also allow DNS
    - namespaceSelector: {}
    ports:
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
```

### Allow all traffic to a pod (whitelist-style)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-all-to-web
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
  - Ingress
  ingress:
  - {}             # empty rule = allow all
```

### NetworkPolicy commands

```bash
kubectl get networkpolicy -A
kubectl get netpol -n production      # netpol is the short name
kubectl describe netpol allow-frontend-to-backend -n production
kubectl delete netpol default-deny-all -n production
```

---

## 7. kube-proxy and Service Routing

kube-proxy manages iptables/ipvs rules that implement Service virtual IPs.

```
Client Pod → Service ClusterIP:port → iptables DNAT → Pod IP:containerPort
```

### How ClusterIP routing works (iptables mode)

```bash
# View iptables rules for a service
iptables-save | grep <service-name>

# View KUBE-SERVICES chain (all service rules)
iptables -t nat -L KUBE-SERVICES -n --line-numbers

# View kube-proxy configmap
kubectl -n kube-system get configmap kube-proxy -o yaml
# mode: "" (empty) or "iptables" or "ipvs"

# Change to IPVS mode
kubectl -n kube-system edit configmap kube-proxy
# Set: mode: "ipvs"
kubectl -n kube-system rollout restart daemonset kube-proxy

# View IPVS rules (if mode is ipvs)
ipvsadm -ln
```

---

## 8. Pod-to-Pod Communication

```bash
# Get pod IP addresses
kubectl get pods -o wide -n <namespace>

# Test pod-to-pod connectivity
kubectl exec -it pod-a -n production -- ping 10.244.1.5
kubectl exec -it pod-a -n production -- wget -qO- http://10.244.1.5:8080

# Test via service name (DNS)
kubectl exec -it pod-a -n production -- \
  wget -qO- http://backend-svc.production.svc.cluster.local:80

# Test from a debug pod (disposable)
kubectl run netdebug \
  --image=nicolaka/netshoot \
  --restart=Never -it --rm \
  -- /bin/bash

# Inside netshoot: full network debug tools (ping, dig, curl, ss, netstat, tcpdump)
dig backend-svc.production.svc.cluster.local
curl http://backend-svc.production.svc.cluster.local
tcpdump -i eth0 port 80
ss -tnp
```

---

## 9. Practice Questions

---

**Q1.** Create a Service of type `ClusterIP` named `api-svc` in namespace `backend`, exposing port `8080` and targeting pods with label `app=api` on port `3000`. Verify that endpoints are populated.

<details>
<summary>Solution</summary>

```bash
kubectl create service clusterip api-svc \
  --tcp=8080:3000 \
  -n backend

# OR using expose (requires existing deployment/pod):
kubectl expose deployment api \
  --name=api-svc \
  --port=8080 \
  --target-port=3000 \
  -n backend

# Verify endpoints
kubectl get endpoints api-svc -n backend

# Test from a pod
kubectl run test --image=busybox:1.35 --restart=Never -it --rm -- \
  wget -qO- http://api-svc.backend.svc.cluster.local:8080
```

</details>

---

**Q2.** Create a NetworkPolicy named `restrict-db` in namespace `data` that:
- Applies to pods with label `app=database`
- Allows ingress only from pods with label `tier=backend` in the same namespace on port `5432`
- Denies all egress

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: restrict-db
  namespace: data
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: backend
    ports:
    - protocol: TCP
      port: 5432
```

```bash
kubectl apply -f restrict-db.yaml
kubectl describe netpol restrict-db -n data
```

</details>

---

**Q3.** Create an Ingress named `app-ingress` in namespace `web` that routes:
- `app.example.com/` → Service `frontend-svc:80`
- `app.example.com/api` → Service `api-svc:8080`

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: web
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              number: 80
```

```bash
kubectl apply -f app-ingress.yaml
kubectl describe ingress app-ingress -n web
```

</details>

---

**Q4.** A pod `client` in namespace `app` cannot connect to service `db-svc` in namespace `data`. Diagnose and fix.

<details>
<summary>Solution</summary>

```bash
# Check if service exists
kubectl get svc db-svc -n data

# Check endpoints
kubectl get endpoints db-svc -n data
# If empty → selector mismatch, fix the service selector

# Check NetworkPolicy
kubectl get netpol -n data
kubectl describe netpol <policy> -n data
# If egress from app namespace is blocked or ingress to data namespace is blocked

# Test DNS from client pod
kubectl exec -it client -n app -- nslookup db-svc.data.svc.cluster.local

# Fix egress policy in app namespace (allow DNS + db port)
# Fix ingress policy in data namespace (allow from app namespace)

# Verify after fix
kubectl exec -it client -n app -- \
  wget -qO- http://db-svc.data.svc.cluster.local:5432
```

</details>

---

**Q5.** Create a TLS Ingress for `secure.example.com` using a self-signed certificate stored in Secret `tls-secret` in namespace `web`.

<details>
<summary>Solution</summary>

```bash
# Create the TLS secret
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=secure.example.com/O=example"

kubectl create secret tls tls-secret \
  --cert=tls.crt \
  --key=tls.key \
  -n web
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
  namespace: web
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - secure.example.com
    secretName: tls-secret
  rules:
  - host: secure.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              number: 80
```

```bash
kubectl apply -f secure-ingress.yaml
kubectl describe ingress secure-ingress -n web
```

</details>

---

**Q6.** Explain the difference between a default-deny NetworkPolicy and having no NetworkPolicy at all.

<details>
<summary>Answer</summary>

**No NetworkPolicy:** All pods in the cluster can communicate with all other pods and can reach external endpoints freely. There is no restriction.

**Default-deny NetworkPolicy (empty `podSelector: {}`):** Selecting all pods in the namespace with a policyType but no rules creates a whitelist model — all traffic not explicitly allowed is denied. You must then create additional NetworkPolicies to explicitly permit each allowed flow (e.g., DNS egress, database ingress, etc.).

This is the recommended production security posture: start with deny-all, then selectively allow.

</details>

---

> **DescomplicandoKubernetes references:**
> - day-7: Services, Endpoints, StatefulSet DNS
> - day-9: Ingress controllers, path-based routing
> - day-10: TLS Ingress, cert-manager, Labels/Selectors
>
> _Cross-reference: <https://github.com/triplom/DescomplicandoKubernetes/tree/main>_

---

_Next: [Workloads & Scheduling](./workloads-scheduling.md) — 15% weight_
