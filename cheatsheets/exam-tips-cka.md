# CKA Exam Tips

Practical advice for passing the Certified Kubernetes Administrator exam.

---

## Table of Contents

1. [Exam Format and Rules](#1-exam-format-and-rules)
2. [Immediate Setup (first 5 minutes)](#2-immediate-setup-first-5-minutes)
3. [Time Management Strategy](#3-time-management-strategy)
4. [Question-solving Strategy](#4-question-solving-strategy)
5. [Common Traps and Mistakes](#5-common-traps-and-mistakes)
6. [Imperative vs Declarative: When to Use Each](#6-imperative-vs-declarative-when-to-use-each)
7. [Speed Techniques](#7-speed-techniques)
8. [Verification Habits](#8-verification-habits)
9. [docs.kubernetes.io Navigation Guide](#9-docskubernetesio-navigation-guide)
10. [Domain-specific Tips](#10-domain-specific-tips)

---

## 1. Exam Format and Rules

| Item | Detail |
|------|--------|
| Duration | 2 hours |
| Tasks | ~17 performance-based tasks |
| Passing score | 66% |
| Allowed websites | kubernetes.io (docs, blog, GitHub) |
| Allowed external | None |
| Environment | Remote Linux desktop (PSI browser) |
| Tools available | kubectl, kubeadm, etcdctl, vim, nano |
| Retake | 1 free retake included |
| Simulator | 2 Killer.sh sessions (access opens after registration) |
| Valid for | 2 years |

### Allowed Kubernetes URLs

- `kubernetes.io/docs`
- `kubernetes.io/blog`
- `github.com/kubernetes` (for `kubernetes/kubernetes` repo)

Do NOT navigate away from these during the exam.

---

## 2. Immediate Setup (first 5 minutes)

Run this block as soon as the exam environment opens:

```bash
# kubectl alias
alias k=kubectl

# Dry-run shortcut
export do='--dry-run=client -o yaml'

# Force delete shortcut
export now='--grace-period=0 --force'

# Autocomplete
source <(kubectl completion bash)
complete -F __start_kubectl k

# etcdctl
export ETCDCTL_API=3

# Verify cluster context
k config current-context
k get nodes

# Check which context/namespace each question uses
# (questions will specify — always set context first)
```

Add to `~/.bashrc` if the exam allows it:

```bash
echo "alias k=kubectl
export do='--dry-run=client -o yaml'
export now='--grace-period=0 --force'
source <(kubectl completion bash)
complete -F __start_kubectl k
export ETCDCTL_API=3" >> ~/.bashrc
source ~/.bashrc
```

---

## 3. Time Management Strategy

```
2 hours ÷ ~17 tasks = ~7 minutes per task
```

| Strategy | Action |
|----------|--------|
| Read all tasks first | Skim all questions before starting — identify easy wins |
| Score weighting | Higher-weighted tasks deserve more time |
| Skip and return | Stuck after 5 min? Flag it, move on, come back |
| Aim for 80% completion | Finishing 13-14 tasks well beats struggling on all 17 |
| Never leave a task blank | Partial credit is possible — attempt something |

### Task difficulty assessment

Before starting a task, ask:
- _Do I know exactly how to do this?_ → Do it now (2-4 min)
- _I know roughly how, need docs?_ → Do it now (4-6 min)
- _Complex multi-step I haven't practiced?_ → Do easy ones first, return here

---

## 4. Question-solving Strategy

```
1. READ — Read the full question twice. Note: namespace, context, resource names.
2. SET CONTEXT — Run: kubectl config use-context <context-from-question>
3. SET NAMESPACE — Run: kubectl config set-context --current --namespace=<ns>
4. PLAN — What resource type? Imperative or declarative?
5. EXECUTE — Run the command or apply the YAML
6. VERIFY — Confirm the result matches the requirement
```

### Checklist per question

- [ ] Correct kubectl context set
- [ ] Correct namespace specified
- [ ] Resource name matches question exactly (case-sensitive)
- [ ] Labels match (if specified)
- [ ] Task verified with `kubectl get` or `kubectl describe`

---

## 5. Common Traps and Mistakes

| Trap | Prevention |
|------|-----------|
| Wrong context/namespace | ALWAYS set context first: `k config use-context <ctx>` |
| Typo in resource name | Copy-paste from question when possible |
| Label mismatch (Selector ≠ Pod labels) | Double-check with `k get pods --show-labels` |
| Forgetting to apply (`--dry-run` only) | Always run the command without `--dry-run` to actually apply |
| PVC stuck Pending | Wrong storageClassName, wrong access mode, or no matching PV |
| Service endpoints empty | Selector doesn't match pod labels — check with `k get ep` |
| etcd backup — wrong cert path | Always verify: `/etc/kubernetes/pki/etcd/` |
| kubeadm upgrade — wrong version format | `1.34.0-1.1` not `v1.34.0` (for apt) |
| Static pod changes not taking effect | Edit the manifest in `/etc/kubernetes/manifests/` — kubelet auto-restarts |
| CrashLoopBackOff fix — no verification | Always check `k logs <pod> --previous` to confirm root cause |
| Forgetting `--ignore-daemonsets` on drain | Drain will fail without this flag |

---

## 6. Imperative vs Declarative: When to Use Each

### Use imperative (faster for simple tasks)

```bash
kubectl run <pod> --image=<img>
kubectl create deployment <name> --image=<img> --replicas=3
kubectl create service clusterip <name> --tcp=80:8080
kubectl create configmap <name> --from-literal=key=value
kubectl create secret generic <name> --from-literal=key=value
kubectl create role <name> --verb=get,list --resource=pods
kubectl create rolebinding <name> --role=<role> --user=<user>
kubectl create namespace <name>
kubectl expose deployment <name> --port=80 --target-port=8080
kubectl scale deployment <name> --replicas=5
kubectl set image deployment/<name> <container>=<image>
kubectl autoscale deployment <name> --min=2 --max=10 --cpu-percent=70
kubectl taint nodes <node> key=value:NoSchedule
kubectl label node <node> key=value
kubectl cordon/drain/uncordon <node>
```

### Use declarative (when imperative can't do it, or for complex specs)

- Any resource with complex nested spec (StatefulSet, NetworkPolicy, Ingress)
- Resources with multiple containers, volumes, probes
- Resources that need multiple fields not available via imperative flags
- When the question asks you to "create a YAML" or "apply a manifest"

### Hybrid approach (most efficient)

```bash
# 1. Generate base YAML
kubectl create deployment web --image=nginx --replicas=3 $do > deploy.yaml

# 2. Edit to add missing fields
vim deploy.yaml

# 3. Apply
kubectl apply -f deploy.yaml

# 4. Verify
kubectl get deployment web
kubectl describe deployment web
```

---

## 7. Speed Techniques

### Tab completion

```bash
k get po <TAB><TAB>          # list all pods
k get pod my-p<TAB>          # complete pod name
k describe po my-pod -n <TAB> # complete namespace
```

### Fast YAML editing

```bash
# Use vim shortcuts:
# gg = go to top
# G = go to bottom
# / = search
# n = next match
# dd = delete line
# yy = yank (copy) line
# p = paste below
# :wq = save and quit
# :q! = quit without saving
# :set number = show line numbers
# u = undo

# Set vim tab width for YAML
echo "set ts=2 sw=2 sts=2 et" > ~/.vimrc
```

### Quickly get apiVersion and kind

```bash
kubectl api-resources | grep -i deployment
# NAME          SHORTNAMES  APIVERSION  NAMESPACED  KIND
# deployments   deploy      apps/v1     true        Deployment

kubectl api-resources | grep -i networkpolicy
# networkpolicies  netpol  networking.k8s.io/v1  true  NetworkPolicy
```

### Fast namespace switching

```bash
# Set default namespace for entire session
kubectl config set-context --current --namespace=production
# Now all commands without -n use production

# Return to default
kubectl config set-context --current --namespace=default
```

### Get resource fields without docs

```bash
kubectl explain pod.spec.containers.resources
kubectl explain deployment.spec.strategy
kubectl explain networkpolicy.spec.ingress
kubectl explain pvc.spec.accessModes
```

---

## 8. Verification Habits

Always verify after completing a task:

```bash
# After creating a pod
kubectl get pod <name> -n <ns>
kubectl describe pod <name> -n <ns>    # check Events for errors

# After creating a deployment
kubectl get deployment <name> -n <ns>
kubectl get pods -l app=<name> -n <ns>

# After creating a service
kubectl get svc <name> -n <ns>
kubectl get endpoints <name> -n <ns>   # must not be empty

# After RBAC changes
kubectl auth can-i <verb> <resource> --as=<user> -n <ns>

# After etcd backup
ETCDCTL_API=3 etcdctl snapshot status /path/to/snapshot.db --write-out=table

# After cluster upgrade
kubectl get nodes                       # all nodes on new version

# After drain
kubectl get pods -n <ns> -o wide       # no pods on drained node

# After rolling update
kubectl rollout status deployment/<name>

# After PVC creation
kubectl get pvc <name> -n <ns>         # status must be Bound

# After NetworkPolicy
# Test with a curl/wget from affected pod
```

---

## 9. docs.kubernetes.io Navigation Guide

Key pages to bookmark or know by URL for the exam:

| Topic | Path on kubernetes.io/docs |
|-------|---------------------------|
| kubectl cheatsheet | `reference/kubectl/cheatsheet/` |
| kubeadm init | `reference/setup-tools/kubeadm/kubeadm-init/` |
| Cluster upgrade | `tasks/administer-cluster/kubeadm/kubeadm-upgrade/` |
| etcd backup | `tasks/administer-cluster/configure-upgrade-etcd/` |
| Certificate management | `tasks/tls/certificate-rotation/` |
| RBAC | `reference/access-authn-authz/rbac/` |
| NetworkPolicy | `concepts/services-networking/network-policies/` |
| Ingress | `concepts/services-networking/ingress/` |
| Services | `concepts/services-networking/service/` |
| Storage | `concepts/storage/persistent-volumes/` |
| StatefulSets | `concepts/workloads/controllers/statefulset/` |
| Pod spec | `reference/kubernetes-api/workload-resources/pod-v1/` |
| Taints and Tolerations | `concepts/scheduling-eviction/taint-and-toleration/` |
| Pod Affinity | `concepts/scheduling-eviction/assign-pod-node/` |

### Search strategy

1. Use `Ctrl+F` in browser to search within a page
2. Use the search bar at kubernetes.io for quick navigation
3. Know the page by heart for the 5 most common tasks (etcd backup, RBAC, kubeadm upgrade, NetworkPolicy, Ingress)

---

## 10. Domain-specific Tips

### Troubleshooting (30%)

- Always start with `kubectl describe` → look at the **Events** section
- For CrashLoopBackOff: `kubectl logs <pod> --previous`
- For Pending pods: check Events for scheduling failures (taints, resources, affinity)
- For node issues: SSH to the node, check `systemctl status kubelet` and `journalctl -u kubelet`
- For service issues: check `kubectl get endpoints` — if empty, it's a label mismatch

### Cluster Architecture (25%)

- Know the etcd backup/restore procedure by heart — it appears in most exams
- For static pod issues: edit `/etc/kubernetes/manifests/*.yaml` and wait ~30s
- For kubeadm upgrade: `apt-mark unhold` before upgrading, `hold` after
- For RBAC: always check with `kubectl auth can-i` after applying

### Services & Networking (20%)

- Always check `kubectl get endpoints <svc>` when a service isn't working
- For DNS issues: test with `kubectl run --image=busybox --rm -it -- nslookup <svc>`
- For NetworkPolicy: understand AND vs OR in `from` rules
- Remember: NetworkPolicy requires a CNI that supports it (Calico, Cilium — not Flannel)

### Workloads (15%)

- Use `--dry-run=client -o yaml` to generate templates and add missing fields
- For rolling updates: use `kubectl set image` + `kubectl rollout status`
- For rollback: `kubectl rollout undo` + verify with `kubectl rollout history`

### Storage (10%)

- PVC binds to the SMALLEST PV that satisfies its requirements
- `WaitForFirstConsumer` means PVC stays Pending until a pod requests it — this is normal
- For volume expansion: verify `allowVolumeExpansion: true` on the StorageClass first
- After PVC expansion: pod restart may be needed to resize the filesystem
