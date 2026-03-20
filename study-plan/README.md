# Study Plan -- Certified Kubernetes Administrator (CKA)

**Total Duration:** 12 weeks  
**Recommended:** 1-2 hours/day, 5 days/week  
**Exam:** CKA (Kubernetes v1.34) | Linux Foundation / CNCF  
**Strategy:** Study by weight -- heaviest domains first

> **Cross-reference:** Days marked with `[DK day-N]` map to your [DescomplicandoKubernetes](https://github.com/triplom/DescomplicandoKubernetes) fork.

---

## Week-by-Week Breakdown

---

### Week 1 -- Kubernetes Architecture & Core Concepts (Cluster Architecture, 25%)

**Goal:** Understand the control plane, data plane, key components, and the Kubernetes API request lifecycle.

| Day | Topic |
|-----|-------|
| Mon | K8s architecture: control plane (kube-apiserver, etcd, scheduler, controller-manager) vs data plane (kubelet, kube-proxy, container runtime) `[DK day-1]` |
| Tue | The Kubernetes API: resource types, API groups, versioning, `kubectl explain`, API discovery |
| Wed | Namespaces, Labels, Selectors, Annotations -- when and how each is used |
| Thu | Container runtimes (CRI): containerd vs CRI-O; `crictl` CLI basics |
| Fri | Extension interfaces: CNI (networking), CSI (storage), CRI (runtime) -- what each does and why |

**Lab:** [Lab 1 -- Multi-node Kind cluster setup](../labs/README.md#lab-1-multi-node-kind-cluster-setup)

**Commands to know:**

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl api-resources
kubectl api-versions
kubectl explain pod.spec.containers
kubectl get events --sort-by='.lastTimestamp'
crictl ps
crictl images
crictl info
```

---

### Week 2 -- Cluster Installation with kubeadm (Cluster Architecture, 25%)

**Goal:** Bootstrap a production-grade cluster from scratch using kubeadm.

| Day | Topic |
|-----|-------|
| Mon | Pre-flight checks: swap, kernel modules (`overlay`, `br_netfilter`), sysctl params, container runtime install `[DK day-5]` |
| Tue | `kubeadm init` -- phases, `--control-plane-endpoint`, `--pod-network-cidr`, `--upload-certs` |
| Wed | Installing a CNI plugin (Calico / Flannel / Weave) after `kubeadm init`; `kubeadm join` for worker nodes |
| Thu | Kubeconfig management: `~/.kube/config`, multiple contexts, `kubectl config use-context` |
| Fri | Cluster validation: `kubectl get componentstatuses`, `kubectl get nodes`, static pod inspection in `/etc/kubernetes/manifests/` |

**Lab:** [Lab 2 -- kubeadm cluster bootstrap (k3s alternative)](../labs/README.md#lab-2-kubeadm-cluster-bootstrap)

**Commands to know:**

```bash
# Pre-flight
swapoff -a
modprobe overlay && modprobe br_netfilter
sysctl --system

# Bootstrap
kubeadm init --pod-network-cidr=10.244.0.0/16 --control-plane-endpoint=<LB_IP>
kubeadm token create --print-join-command
kubeadm join <endpoint> --token <token> --discovery-token-ca-cert-hash sha256:<hash>

# Kubeconfig
kubectl config get-contexts
kubectl config use-context <name>
kubectl config set-credentials / set-cluster / set-context
```

---

### Week 3 -- RBAC, Security Contexts & ServiceAccounts (Cluster Architecture, 25%)

**Goal:** Implement and troubleshoot Role-Based Access Control; understand ServiceAccount identity and Pod security.

| Day | Topic |
|-----|-------|
| Mon | RBAC fundamentals: Roles vs ClusterRoles, RoleBindings vs ClusterRoleBindings, verbs, resources, resourceNames |
| Tue | Practical RBAC: creating users via CSR (certificates), `kubectl auth can-i`, testing permissions |
| Wed | ServiceAccounts: how pods use SAs, automounting tokens, imageRegistryCredentials, projected volumes |
| Thu | Security contexts: `runAsUser`, `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation`, `capabilities` |
| Fri | Pod admission: `LimitRange`, `ResourceQuota` per namespace; PodDisruptionBudgets |

**Lab:** [Lab 3 -- RBAC: Roles, Bindings, Users, ServiceAccounts](../labs/README.md#lab-3-rbac-roles-bindings-users-serviceaccounts)

**Commands to know:**

```bash
# RBAC
kubectl create role pod-reader --verb=get,list,watch --resource=pods
kubectl create rolebinding dev-pod-reader --role=pod-reader --user=jane
kubectl create clusterrole node-reader --verb=get,list --resource=nodes
kubectl create clusterrolebinding node-reader-binding --clusterrole=node-reader --user=jane
kubectl auth can-i list pods --as=jane
kubectl auth can-i create deployments --as=system:serviceaccount:default:mysa

# CSR-based user creation
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane/O=developers"
kubectl certificate approve <csr-name>

# ResourceQuota
kubectl create quota dev-quota --hard=pods=10,requests.cpu=4,limits.memory=8Gi -n dev
```

---

### Week 4 -- etcd, HA Control Plane & Cluster Upgrades (Cluster Architecture, 25%)

**Goal:** Backup and restore etcd; design a high-availability control plane; perform cluster upgrades safely.

| Day | Topic |
|-----|-------|
| Mon | etcd architecture: raft consensus, leader election, key-value store; `etcdctl` API v3 |
| Tue | etcd backup: `etcdctl snapshot save`; restore: `etcdctl snapshot restore` + update static pod manifest |
| Wed | HA control plane: stacked etcd topology vs external etcd topology; load balancer for API server |
| Thu | Cluster upgrade with kubeadm: `kubeadm upgrade plan`, `kubeadm upgrade apply`, drain and uncordon nodes |
| Fri | Certificate management: `kubeadm certs check-expiration`, `kubeadm certs renew all`; `openssl` cert inspection |

**Lab:** [Lab 4 -- etcd backup and restore](../labs/README.md#lab-4-etcd-backup-and-restore) | [Lab 5 -- Cluster upgrade](../labs/README.md#lab-5-cluster-upgrade-with-kubeadm)

**Commands to know:**

```bash
# etcd backup
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# etcd restore
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-restore

# Cluster upgrade
kubeadm upgrade plan
kubeadm upgrade apply v1.34.0
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
apt-get install -y kubelet=1.34.0-1.1 kubectl=1.34.0-1.1
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon <node>

# Certificate inspection
kubeadm certs check-expiration
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout | grep -A2 Validity
```

---

### Week 5 -- Helm, Kustomize, CRDs & Operators (Cluster Architecture, 25%)

**Goal:** Use Helm and Kustomize to manage cluster components; understand CRDs and how operators extend Kubernetes.

| Day | Topic |
|-----|-------|
| Mon | Helm: charts, repositories, `helm install/upgrade/rollback/uninstall`, values overrides (`--set`, `-f values.yaml`) |
| Tue | Helm: `helm template`, `helm lint`, `helm diff`, chart structure (`Chart.yaml`, `templates/`, `values.yaml`) |
| Wed | Kustomize: `kustomization.yaml`, bases and overlays, `commonLabels`, `namePrefix`, `patches` |
| Thu | Custom Resource Definitions (CRDs): `kubectl get crds`, creating and applying custom resources |
| Fri | Operators: what they are, how they use CRDs + controllers; `kubectl get csv` (OLM), installing an operator |

**Lab:** [Lab 6 -- Helm and Kustomize deployments](../labs/README.md#lab-6-helm-and-kustomize-deployments)

**Commands to know:**

```bash
# Helm
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/nginx
helm install my-nginx bitnami/nginx --set service.type=NodePort
helm upgrade my-nginx bitnami/nginx --set replicaCount=3
helm rollback my-nginx 1
helm list -A
helm uninstall my-nginx

# Kustomize
kubectl apply -k ./overlays/prod/
kubectl kustomize ./overlays/prod/
kustomize build ./overlays/prod/ | kubectl apply -f -

# CRDs
kubectl get crds
kubectl describe crd <name>
kubectl get <custom-resource>
```

---

### Week 6 -- Workloads: Deployments, StatefulSets, DaemonSets (Workloads & Scheduling, 15%)

**Goal:** Deploy and manage all workload types; understand rolling updates, self-healing, and workload-specific behaviors.

| Day | Topic |
|-----|-------|
| Mon | Deployments: `spec.strategy` (RollingUpdate vs Recreate), `maxSurge`, `maxUnavailable`, rollout history `[DK day-3]` |
| Tue | ReplicaSets, self-healing; StatefulSets: stable network identity, ordered pod creation, volumeClaimTemplates `[DK day-7]` |
| Wed | DaemonSets: one pod per node, tolerations for control-plane scheduling `[DK day-4]` |
| Thu | Jobs and CronJobs: `completions`, `parallelism`, `restartPolicy`, `concurrencyPolicy`, `successfulJobsHistoryLimit` |
| Fri | Probes: liveness, readiness, startup -- `httpGet`, `exec`, `tcpSocket`; `initialDelaySeconds`, `failureThreshold` `[DK day-4]` |

**Lab:** [Lab 7 -- Deployments, rolling updates, and StatefulSets](../labs/README.md#lab-7-deployments-rolling-updates-and-statefulsets)

**Commands to know:**

```bash
kubectl create deployment nginx --image=nginx:1.25 --replicas=3
kubectl set image deployment/nginx nginx=nginx:1.26
kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
kubectl rollout undo deployment/nginx --to-revision=2
kubectl scale deployment/nginx --replicas=5
kubectl autoscale deployment/nginx --min=2 --max=10 --cpu-percent=70

# Dry-run YAML generation (critical exam skill)
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deploy.yaml
kubectl run pod1 --image=busybox --dry-run=client -o yaml -- sleep 3600
```

---

### Week 7 -- ConfigMaps, Secrets & Resource Management (Workloads & Scheduling, 15%)

**Goal:** Configure applications with ConfigMaps and Secrets; manage CPU/memory resources and quotas.

| Day | Topic |
|-----|-------|
| Mon | ConfigMaps: create from literal, file, directory; consume as env vars, envFrom, volume mounts `[DK day-8]` |
| Tue | Secrets: types (generic, tls, docker-registry), base64 encoding, consume as env vars and volumes `[DK day-8]` |
| Wed | Resource requests and limits: `cpu`, `memory` in SI units; `resources.requests` vs `resources.limits` |
| Thu | LimitRange (default limits per namespace) and ResourceQuota (aggregate limits per namespace) |
| Fri | Horizontal Pod Autoscaler (HPA): `kubectl autoscale`, `metrics-server` dependency, `targetCPUUtilizationPercentage` |

**Lab:** [Lab 8 -- ConfigMaps, Secrets, resource limits and quotas](../labs/README.md#lab-8-configmaps-secrets-resource-limits-and-quotas)

**Commands to know:**

```bash
# ConfigMaps
kubectl create configmap app-config --from-literal=ENV=prod --from-file=config.properties
kubectl get configmap app-config -o yaml

# Secrets
kubectl create secret generic db-creds --from-literal=user=admin --from-literal=pass=secret123
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key
kubectl create secret docker-registry regcred --docker-server=docker.io --docker-username=user --docker-password=pass

# Resource management
kubectl top pods --containers
kubectl top nodes
kubectl describe limitrange
kubectl describe resourcequota
```

---

### Week 8 -- Scheduling: Affinity, Taints, Tolerations & Priority (Workloads & Scheduling, 15%)

**Goal:** Control exactly where and how pods are scheduled using all available scheduling mechanisms.

| Day | Topic |
|-----|-------|
| Mon | Node selectors (`nodeSelector`) and Node Affinity (`requiredDuringScheduling`, `preferredDuringScheduling`) |
| Tue | Pod Affinity and Pod Anti-Affinity: schedule together or spread apart; `topologyKey` |
| Wed | Taints and Tolerations: `NoSchedule`, `PreferNoSchedule`, `NoExecute`; use cases (dedicated nodes, GPU nodes) |
| Thu | PodDisruptionBudgets (PDB): `minAvailable`, `maxUnavailable`; protecting workloads during maintenance |
| Fri | Priority classes: `PriorityClass`, `preemptionPolicy`; static pod manifests for critical system components |

**Lab:** [Lab 9 -- Scheduling: affinity, taints, tolerations, PDB](../labs/README.md#lab-9-scheduling-affinity-taints-tolerations-pdb)

**Commands to know:**

```bash
# Taints
kubectl taint nodes node1 dedicated=gpu:NoSchedule
kubectl taint nodes node1 dedicated=gpu:NoSchedule-          # Remove taint

# Labels (for nodeSelector / affinity)
kubectl label nodes node1 disktype=ssd
kubectl label nodes node1 disktype-                           # Remove label

# PDB
kubectl create poddisruptionbudget web-pdb --selector=app=web --min-available=2

# Check scheduling
kubectl describe pod <name> | grep -A10 Events
kubectl get events --field-selector reason=FailedScheduling
```

---

### Week 9 -- Services & Networking (Services & Networking, 20%)

**Goal:** Understand all service types, pod-to-pod networking, and how CoreDNS resolves names.

| Day | Topic |
|-----|-------|
| Mon | Pod networking: how pods communicate across nodes (CNI overlay network), pod CIDR vs service CIDR `[DK day-7]` |
| Tue | Service types: ClusterIP, NodePort, LoadBalancer, ExternalName, Headless Services; Endpoints and EndpointSlices |
| Wed | CoreDNS: `<svc>.<ns>.svc.cluster.local` DNS format, ConfigMap customization, `dnsPolicy`, `dnsConfig` |
| Thu | NetworkPolicy: ingress/egress rules, `podSelector`, `namespaceSelector`, `ipBlock`; default-deny patterns |
| Fri | kube-proxy modes: iptables vs ipvs; how Services are implemented at the Linux networking level |

**Lab:** [Lab 10 -- Services, CoreDNS, and NetworkPolicy](../labs/README.md#lab-10-services-coredns-and-networkpolicy)

**Commands to know:**

```bash
kubectl expose deployment nginx --port=80 --target-port=80 --type=ClusterIP
kubectl expose deployment nginx --port=80 --type=NodePort
kubectl get endpoints <service-name>
kubectl get endpointslices

# DNS debugging
kubectl run dnstest --image=busybox:1.28 --rm -it -- nslookup kubernetes
kubectl run dnstest --image=busybox:1.28 --rm -it -- nslookup <svc-name>.<namespace>.svc.cluster.local
kubectl get configmap coredns -n kube-system -o yaml

# NetworkPolicy
kubectl get networkpolicy -A
```

---

### Week 10 -- Ingress, Gateway API & TLS (Services & Networking, 20%)

**Goal:** Route external HTTP/HTTPS traffic into the cluster using Ingress and the Gateway API.

| Day | Topic |
|-----|-------|
| Mon | Ingress resources: `rules`, `host`, `path`, `pathType` (Prefix vs Exact), `defaultBackend` `[DK day-9]` |
| Tue | Ingress Controllers: NGINX, Traefik; installing via Helm; IngressClass resource |
| Wed | TLS termination at Ingress: `spec.tls`, TLS Secret format; cert-manager basics `[DK day-10]` |
| Thu | Gateway API: `GatewayClass`, `Gateway`, `HTTPRoute` -- how it improves on Ingress |
| Fri | Review: Services vs Ingress vs Gateway API -- choosing the right abstraction |

**Lab:** [Lab 11 -- Ingress controller, TLS, and Gateway API](../labs/README.md#lab-11-ingress-controller-tls-and-gateway-api)

**Commands to know:**

```bash
# Ingress
kubectl create ingress web-ingress --rule="myapp.example.com/=web-svc:80" --class=nginx
kubectl get ingress -A
kubectl describe ingress web-ingress

# Gateway API CRDs check
kubectl api-resources | grep gateway

# Port-forwarding (for local testing)
kubectl port-forward svc/web-svc 8080:80
kubectl port-forward pod/web-pod 8080:80
```

---

### Week 11 -- Storage: PV, PVC, StorageClass (Storage, 10%)

**Goal:** Provision and bind persistent storage; understand the full PV/PVC lifecycle.

| Day | Topic |
|-----|-------|
| Mon | Volume types: `emptyDir`, `hostPath`, `configMap`, `secret`, `persistentVolumeClaim` `[DK day-6]` |
| Tue | PersistentVolumes (PV): `capacity`, `accessModes` (RWO/ROX/RWX/RWOP), `persistentVolumeReclaimPolicy` |
| Wed | PersistentVolumeClaims (PVC): `storageClassName`, `accessModes`, binding to PVs; static vs dynamic provisioning |
| Thu | StorageClass: provisioners, `reclaimPolicy`, `volumeBindingMode` (Immediate vs WaitForFirstConsumer) |
| Fri | StatefulSets with `volumeClaimTemplates`: each pod gets its own PVC; ordering guarantees |

**Lab:** [Lab 12 -- PV, PVC, StorageClass, and dynamic provisioning](../labs/README.md#lab-12-pv-pvc-storageclass-and-dynamic-provisioning)

**Commands to know:**

```bash
kubectl get pv
kubectl get pvc -A
kubectl get storageclass
kubectl describe pv <name>
kubectl describe pvc <name>
kubectl patch pv <name> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

---

### Week 12 -- Troubleshooting: Clusters, Nodes & Components (Troubleshooting, 30%)

**Goal:** Diagnose and fix broken clusters, unhealthy nodes, and failed control plane components.

| Day | Topic |
|-----|-------|
| Mon | Troubleshoot control plane components: check static pod manifests in `/etc/kubernetes/manifests/`, inspect logs with `journalctl` and `kubectl logs -n kube-system` |
| Tue | Troubleshoot nodes: `NotReady` state, kubelet service, certificate issues, `/var/log/syslog`, `systemctl status kubelet` |
| Wed | Troubleshoot application pods: `CrashLoopBackOff`, `OOMKilled`, `ImagePullBackOff`, `Pending` -- debug each |
| Thu | Monitor resource usage: `kubectl top pods`, `kubectl top nodes`, `metrics-server`; container output streams |
| Fri | Troubleshoot Services and networking: Service selectors, Endpoints, DNS resolution, kube-proxy, CNI plugin |

**Lab:** [Lab 13 -- Troubleshooting scenarios (broken cluster, failing pods, DNS)](../labs/README.md#lab-13-comprehensive-troubleshooting-scenarios)

**Commands to know:**

```bash
# Control plane
kubectl get pods -n kube-system
kubectl logs -n kube-system kube-apiserver-<node>
kubectl describe pod -n kube-system kube-scheduler-<node>
ls /etc/kubernetes/manifests/
journalctl -u kubelet -f --since "10m ago"
systemctl status kubelet

# Node troubleshooting
kubectl describe node <node-name>
kubectl get node <node> -o yaml | grep -A10 conditions
ssh <node> "systemctl status kubelet"

# Pod troubleshooting
kubectl describe pod <name>
kubectl logs <pod> --previous
kubectl logs <pod> -c <container>
kubectl exec -it <pod> -- /bin/sh

# Networking
kubectl run nettest --image=nicolaka/netshoot --rm -it -- bash
kubectl get endpoints <svc>
nslookup <svc>.<ns>.svc.cluster.local
```

---

### Week 12 (continued) -- Mock Exams & Final Review

| Day | Topic |
|-----|-------|
| Mon | Full mock exam 1 (2 hours, simulate exam conditions) -- use killer.sh or [practice-tests.md](../resources/practice-tests.md) |
| Tue | Review weak areas from mock exam 1; revisit relevant exam-objectives files |
| Wed | Full mock exam 2 (2 hours) -- Killer.sh session 2 |
| Thu | Review weak areas from mock exam 2; focus on Troubleshooting and Cluster Architecture |
| Fri | Light review: cheatsheets, kubectl shortcuts, YAML templates; rest before exam |

---

## Suggested Daily Routine

```
30 min  -- Read exam-objectives section for today's topic
15 min  -- Review relevant kubectl commands / YAML templates
45 min  -- Lab work (hands-on practice in kind cluster)
15 min  -- Self-assessment questions from practice-tests.md
05 min  -- Note any gaps in a personal "review later" list
```

---

## 12-Week Milestones

| Week | Milestone |
|------|-----------|
| 1 | Can explain K8s architecture components and their roles from memory |
| 2 | Can bootstrap a cluster with kubeadm end-to-end |
| 3 | Can implement RBAC for users and ServiceAccounts; test with `kubectl auth can-i` |
| 4 | Can perform etcd backup/restore and cluster upgrade without documentation |
| 5 | Can deploy, upgrade, and rollback applications using Helm and Kustomize |
| 6 | Can create and manage all workload types (Deployment, StatefulSet, DaemonSet, Job) |
| 7 | Can configure application with ConfigMaps/Secrets; set resource limits and quotas |
| 8 | Can use node affinity, taints, tolerations, and PDB to control pod scheduling |
| 9 | Can configure all service types and write NetworkPolicy rules |
| 10 | Can set up Ingress with TLS and understand Gateway API resources |
| 11 | Can create PVs, PVCs, StorageClasses and bind them to workloads |
| 12 | Can troubleshoot broken clusters, failing pods, and DNS issues under time pressure |

---

## DescomplicandoKubernetes Day-by-Week Mapping

| Study Week | DescomplicandoKubernetes Days |
|------------|-------------------------------|
| Week 1 (Architecture) | day-1 |
| Week 2 (kubeadm) | day-5 |
| Week 3 (RBAC) | day-11+ |
| Week 4 (etcd/HA/upgrades) | day-5, advanced content |
| Week 5 (Helm/Kustomize) | day-11+ |
| Week 6 (Workloads) | day-3, day-4, day-7 |
| Week 7 (ConfigMaps/Secrets) | day-8 |
| Week 8 (Scheduling) | day-2, day-4 |
| Week 9 (Services/DNS/NetworkPolicy) | day-7 |
| Week 10 (Ingress/Gateway) | day-9, day-10 |
| Week 11 (Storage) | day-6 |
| Week 12 (Troubleshooting) | day-4 (probes), day-5, day-7 |
