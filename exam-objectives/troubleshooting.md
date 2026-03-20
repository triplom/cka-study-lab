# Troubleshooting

**CKA Exam Weight: 30% — Highest Priority Domain**

Troubleshooting is the largest domain in the CKA exam. It tests your ability to diagnose and fix broken
clusters, nodes, pods, networking, and application failures — all under time pressure with only the
Kubernetes docs available. Systematic methodology and fast CLI muscle memory are critical.

---

## Table of Contents

1. [Troubleshooting Methodology](#1-troubleshooting-methodology)
2. [Cluster Component Failures](#2-cluster-component-failures)
3. [Node Failures](#3-node-failures)
4. [Pod and Container Failures](#4-pod-and-container-failures)
5. [Networking Failures](#5-networking-failures)
6. [Application Failures](#6-application-failures)
7. [Storage Failures](#7-storage-failures)
8. [RBAC and Permission Failures](#8-rbac-and-permission-failures)
9. [Monitoring: CPU, Memory, Logs](#9-monitoring-cpu-memory-logs)
10. [Useful Diagnostic One-liners](#10-useful-diagnostic-one-liners)
11. [Practice Scenarios](#11-practice-scenarios)

> **DescomplicandoKubernetes cross-references:** day-1 (kubectl), day-2 (pods), day-3 (deployments), day-5 (kubeadm/nodes), day-11+ (RBAC)

---

## 1. Troubleshooting Methodology

Always follow a structured approach. Jumping to conclusions wastes exam time.

```
1. READ the task carefully — what is broken? what is the expected outcome?
2. OBSERVE — kubectl get, describe, logs, events
3. IDENTIFY — narrow down: cluster? node? pod? network? config?
4. HYPOTHESIZE — form a theory based on evidence
5. FIX — apply the minimum change needed
6. VERIFY — confirm the fix solved the problem
```

### Quick cluster health check

```bash
# Nodes
kubectl get nodes -o wide

# Pods in all namespaces (spot CrashLoopBackOff, Pending, Error)
kubectl get pods -A -o wide

# Recent events (sorted by time)
kubectl get events -A --sort-by='.lastTimestamp'

# Control plane pods
kubectl get pods -n kube-system

# Component status (deprecated but still works on many clusters)
kubectl get componentstatuses
```

---

## 2. Cluster Component Failures

### Diagnosing control plane issues

Control plane components in kubeadm clusters run as **static pods**. Their manifests live in
`/etc/kubernetes/manifests/`. If a manifest is invalid or missing, the component won't run.

```bash
# Check if control plane pods are running
kubectl get pods -n kube-system | grep -E 'apiserver|scheduler|controller|etcd'

# If kubectl doesn't work (apiserver down), use crictl directly
crictl ps | grep -E 'apiserver|scheduler|controller|etcd'

# View static pod manifests
ls /etc/kubernetes/manifests/
# kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml  etcd.yaml

# Check kubelet logs (it manages static pods)
journalctl -u kubelet -n 100 --no-pager

# Check component logs via crictl
crictl logs <container-id>

# Or via kubectl (if apiserver is up)
kubectl -n kube-system logs kube-apiserver-<node>
kubectl -n kube-system logs kube-scheduler-<node>
kubectl -n kube-system logs kube-controller-manager-<node>
```

### Common apiserver failures

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| kubectl connection refused | apiserver pod not running | Check `/etc/kubernetes/manifests/kube-apiserver.yaml` syntax |
| kubectl: certificate verify failed | Certificate expired or wrong SAN | Renew certs: `kubeadm certs renew all` |
| apiserver CrashLoop | etcd unreachable | Check etcd pod, verify `--etcd-servers` flag |
| apiserver CrashLoop | Wrong port in etcd-servers | Verify etcd listens on 2379, apiserver config points there |

```bash
# Fix a broken apiserver manifest (example: wrong etcd endpoint)
cat /etc/kubernetes/manifests/kube-apiserver.yaml | grep etcd-servers
# Should be: --etcd-servers=https://127.0.0.1:2379

# If you edit the manifest, kubelet auto-restarts the static pod within ~30s
vim /etc/kubernetes/manifests/kube-apiserver.yaml

# Force restart by moving and restoring
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
# wait 10s
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
```

### Scheduler not working

```bash
kubectl -n kube-system describe pod kube-scheduler-<node>
kubectl -n kube-system logs kube-scheduler-<node>

# Symptom: pods stuck in Pending with no scheduler events
kubectl describe pod <pending-pod> | grep -A10 Events

# Common cause: scheduler manifest has wrong --kubeconfig path
grep kubeconfig /etc/kubernetes/manifests/kube-scheduler.yaml
# Should point to: /etc/kubernetes/scheduler.conf
```

### Controller manager not working

```bash
kubectl -n kube-system logs kube-controller-manager-<node>

# Symptom: ReplicaSets not scaling, Deployments not creating pods
# Common cause: wrong --kubeconfig or certificate issue
grep kubeconfig /etc/kubernetes/manifests/kube-controller-manager.yaml
```

### etcd failures

```bash
# Check etcd pod
kubectl -n kube-system describe pod etcd-<node>
kubectl -n kube-system logs etcd-<node>

# Check etcd health directly
ETCDCTL_API=3 etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Common issue: data directory permissions
ls -la /var/lib/etcd
# Should be owned by root:root

# Common issue: wrong cert paths in etcd manifest
grep -E 'cert|key|ca' /etc/kubernetes/manifests/etcd.yaml
```

---

## 3. Node Failures

### Node status diagnostics

```bash
# Check node status
kubectl get nodes
# STATUS: NotReady = node problem
# STATUS: SchedulingDisabled = cordoned (kubectl cordon)

# Describe the node — look at Conditions and Events
kubectl describe node <node-name>

# Key conditions to check:
# Ready: True/False/Unknown
# MemoryPressure: True = OOM risk
# DiskPressure: True = disk full
# PIDPressure: True = too many processes
# NetworkUnavailable: True = CNI issue

# Check node events
kubectl get events --field-selector involvedObject.name=<node-name>
```

### kubelet not running

```bash
# Check kubelet service on the node (SSH required)
systemctl status kubelet
journalctl -u kubelet -n 50 --no-pager

# Common fixes:
systemctl start kubelet
systemctl enable kubelet
systemctl daemon-reload && systemctl restart kubelet

# Check kubelet config for errors
cat /var/lib/kubelet/config.yaml
cat /etc/kubernetes/kubelet.conf

# Check for missing or wrong CA cert
ls /etc/kubernetes/pki/ca.crt
```

### Node NotReady — common causes and fixes

| Cause | Symptom | Fix |
|-------|---------|-----|
| kubelet stopped | Node NotReady | `systemctl start kubelet` |
| kubelet misconfigured | kubelet fails to start | Check `/var/lib/kubelet/config.yaml` |
| CNI plugin missing | NetworkUnavailable=True | Install/reinstall CNI plugin |
| Disk full | DiskPressure=True | Free disk space, check PVC usage |
| Out of memory | MemoryPressure=True | Check for runaway containers, OOM killer |
| Certificate expired | Node NotReady after cert renewal | `kubeadm certs renew all`, restart kubelet |
| Network partition | Node unreachable | Check physical/VM networking |

```bash
# Cordon and drain a node (before maintenance)
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --force

# Restore node after maintenance
kubectl uncordon <node>
```

---

## 4. Pod and Container Failures

### Pod lifecycle and status

```
Pending → ContainerCreating → Running → Completed/Failed
                                 ↓
                          CrashLoopBackOff (repeated restarts)
```

| Status | Meaning |
|--------|---------|
| Pending | Not scheduled yet — node selection in progress, or image pull waiting |
| ContainerCreating | Scheduled, pulling image or mounting volumes |
| Running | At least one container running |
| Completed | All containers exited with code 0 |
| Error | Container exited with non-zero code |
| CrashLoopBackOff | Container repeatedly crashing (back-off timer: 10s, 20s, 40s...) |
| OOMKilled | Container killed by kernel OOM killer — memory limit too low |
| ImagePullBackOff | Cannot pull image (wrong name, registry unreachable, no credentials) |
| ErrImagePull | First failure to pull image |
| Terminating | Pod deletion in progress (stuck = finalizer issue) |

### Pod diagnostics

```bash
# Full pod details — always start here
kubectl describe pod <pod-name> -n <namespace>

# Look for:
# - Events section: scheduling failures, image pull errors, probe failures
# - State: Last State (for crash history)
# - Conditions: Ready, ContainersReady, Initialized, PodScheduled

# Container logs (current)
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> -c <container-name>   # multi-container pod

# Container logs (previous instance — after crash)
kubectl logs <pod-name> -n <namespace> --previous
kubectl logs <pod-name> -n <namespace> -p -c <container-name>

# Follow logs in real time
kubectl logs -f <pod-name> -n <namespace>

# Exec into a running container
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh
kubectl exec -it <pod-name> -n <namespace> -c <container-name> -- /bin/bash

# Check pod resource usage
kubectl top pod <pod-name> -n <namespace>
kubectl top pod -A --sort-by=memory
```

### Pending pod — scheduling failures

```bash
kubectl describe pod <pending-pod>
# Look in Events for: FailedScheduling

# Common reasons:
# 1. Insufficient CPU/Memory
#    0/3 nodes are available: 3 Insufficient cpu
# 2. Node selector / affinity not matched
#    0/3 nodes are available: node(s) didn't match nodeSelector
# 3. Taint not tolerated
#    0/3 nodes are available: 3 node(s) had taint {key:value}
# 4. PVC not bound
#    0/3 nodes are available: pod has unbound immediate PersistentVolumeClaims
```

### CrashLoopBackOff

```bash
kubectl logs <pod> --previous   # See why it crashed
kubectl describe pod <pod>      # Check exit code, OOMKilled

# Exit code meanings:
# 0   = success
# 1   = generic error (app error)
# 137 = SIGKILL (OOMKilled or manual kill)
# 139 = Segmentation fault
# 143 = SIGTERM (graceful shutdown — normal for some apps)

# Common fix: wrong command, missing env var, wrong config
# Check image command:
kubectl get pod <pod> -o yaml | grep -A5 command

# Fix: edit the deployment
kubectl edit deployment <deployment-name>
```

### ImagePullBackOff

```bash
kubectl describe pod <pod> | grep -A5 Events
# Events will show: Failed to pull image "wrong-image:tag"

# Check image name in pod spec
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'

# If private registry — check imagePullSecrets
kubectl get pod <pod> -o yaml | grep imagePullSecrets

# Create a registry secret
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=myuser \
  --docker-password=mypassword \
  --docker-email=me@example.com \
  -n <namespace>

# Add to pod spec or default ServiceAccount
kubectl patch serviceaccount default \
  -p '{"imagePullSecrets": [{"name": "regcred"}]}' \
  -n <namespace>
```

### Stuck Terminating pods

```bash
# Pod stuck in Terminating — usually a finalizer issue or kubelet problem
kubectl get pod <pod> -o yaml | grep finalizers

# Force delete (LAST RESORT — can cause data loss for stateful apps)
kubectl delete pod <pod> --grace-period=0 --force -n <namespace>

# Remove finalizers manually
kubectl patch pod <pod> -p '{"metadata":{"finalizers":[]}}' --type=merge -n <namespace>
```

### Probes

```bash
# Liveness probe failure → container restart
# Readiness probe failure → removed from Service endpoints (traffic stops)
# Startup probe failure → container killed before startup completes

kubectl describe pod <pod> | grep -A10 'Liveness\|Readiness\|Startup'

# Fix: adjust probe timing in deployment
# initialDelaySeconds, periodSeconds, failureThreshold, timeoutSeconds
```

---

## 5. Networking Failures

### Service not reachable

```bash
# Step 1: Verify service exists and has correct selector
kubectl get svc <service-name> -n <namespace> -o yaml
kubectl describe svc <service-name> -n <namespace>

# Step 2: Check endpoints — if empty, selector doesn't match any pod labels
kubectl get endpoints <service-name> -n <namespace>
# Empty endpoints = label mismatch between Service selector and Pod labels

# Fix: compare selector and pod labels
kubectl get svc <svc> -o jsonpath='{.spec.selector}'
kubectl get pods -l app=my-app -n <namespace>   # adjust label query

# Step 3: Test DNS resolution from within a pod
kubectl run tmp-debug --image=busybox:1.35 --restart=Never -it --rm -- \
  nslookup <service-name>.<namespace>.svc.cluster.local

# Step 4: Test connectivity
kubectl run tmp-debug --image=busybox:1.35 --restart=Never -it --rm -- \
  wget -qO- http://<service-name>.<namespace>.svc.cluster.local:<port>

# Step 5: Test direct pod IP (bypass service)
kubectl get pod <pod> -o wide   # get pod IP
kubectl run tmp-debug --image=busybox:1.35 --restart=Never -it --rm -- \
  wget -qO- http://<pod-ip>:<container-port>
```

### DNS failures

```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl -n kube-system logs -l k8s-app=kube-dns

# Check CoreDNS ConfigMap
kubectl -n kube-system get configmap coredns -o yaml

# Test DNS from a pod
kubectl run dns-test --image=busybox:1.35 --restart=Never -it --rm -- \
  nslookup kubernetes.default.svc.cluster.local

# Expected: resolved to 10.96.0.1 (or cluster service CIDR first IP)

# Check /etc/resolv.conf in a pod
kubectl exec -it <pod> -- cat /etc/resolv.conf
# Should contain: nameserver <cluster-dns-ip> (usually 10.96.0.10)
# search default.svc.cluster.local svc.cluster.local cluster.local

# Check kube-proxy (handles Service ClusterIP routing)
kubectl get pods -n kube-system -l k8s-app=kube-proxy
kubectl -n kube-system logs <kube-proxy-pod>
```

### NetworkPolicy blocking traffic

```bash
# List NetworkPolicies
kubectl get networkpolicy -A

# Describe a policy — check podSelector, ingress, egress rules
kubectl describe networkpolicy <policy-name> -n <namespace>

# Test connectivity with and without the policy
# Temporarily delete policy to confirm it's the cause
kubectl delete networkpolicy <policy-name> -n <namespace>
# (restore after testing)
```

### CNI not working

```bash
# Symptoms: pods can't reach each other, node-to-pod routing broken
# All pods in Pending or ContainerCreating after CNI install

# Check CNI pods
kubectl get pods -n kube-system | grep -E 'calico|flannel|cilium|weave'

# Check node condition
kubectl describe node <node> | grep NetworkUnavailable

# Check CNI config
ls /etc/cni/net.d/
cat /etc/cni/net.d/*.conf*

# Reinstall CNI
kubectl apply -f <cni-manifest-url>
```

---

## 6. Application Failures

### Deployment not rolling out

```bash
# Check rollout status
kubectl rollout status deployment/<name> -n <namespace>

# Check events and pod status
kubectl describe deployment <name> -n <namespace>
kubectl get pods -l app=<label> -n <namespace>
kubectl logs <failed-pod> -n <namespace> --previous

# View rollout history
kubectl rollout history deployment/<name> -n <namespace>

# Rollback to previous version
kubectl rollout undo deployment/<name> -n <namespace>

# Rollback to specific revision
kubectl rollout undo deployment/<name> --to-revision=2 -n <namespace>

# Check if deployment is paused
kubectl get deployment <name> -o jsonpath='{.spec.paused}'
# If true: kubectl rollout resume deployment/<name>
```

### ConfigMap or Secret not mounted

```bash
# Check if ConfigMap/Secret exists
kubectl get configmap <name> -n <namespace>
kubectl get secret <name> -n <namespace>

# Check volume mounts in pod
kubectl get pod <pod> -o yaml | grep -A20 volumes
kubectl get pod <pod> -o yaml | grep -A20 volumeMounts

# Exec in to verify mount
kubectl exec -it <pod> -- ls /path/to/mount
kubectl exec -it <pod> -- env | grep MY_VAR

# Check if env var references correct key
kubectl get pod <pod> -o yaml | grep -A5 valueFrom
```

### Job or CronJob failures

```bash
# Check Job status
kubectl get jobs -n <namespace>
kubectl describe job <job-name> -n <namespace>

# Check pods created by the Job
kubectl get pods -l job-name=<job-name> -n <namespace>
kubectl logs <job-pod> -n <namespace>

# CronJob diagnostics
kubectl get cronjob -n <namespace>
kubectl describe cronjob <name> -n <namespace>

# Check last schedule
kubectl get cronjob <name> -o jsonpath='{.status.lastScheduleTime}'

# Manually trigger a CronJob
kubectl create job test-manual --from=cronjob/<name> -n <namespace>
```

---

## 7. Storage Failures

### PVC stuck in Pending

```bash
# Check PVC status
kubectl get pvc -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>

# Reasons for Pending:
# 1. No matching PV available (static provisioning)
# 2. StorageClass doesn't exist
# 3. Dynamic provisioner not working

# Check available PVs
kubectl get pv

# Check StorageClass
kubectl get storageclass
kubectl describe storageclass <sc-name>

# Check if provisioner pod is running (for dynamic)
kubectl get pods -A | grep provisioner
```

### Volume mount failing

```bash
kubectl describe pod <pod> | grep -A10 Events
# Look for: MountVolume.SetUp failed

# Common causes:
# - PVC not in same namespace as pod
# - ReadWriteOnce PV already mounted by another pod on different node
# - NFS/CSI driver not installed

# Check PV binding
kubectl get pv <pv-name> -o yaml | grep -E 'claimRef|status'
```

---

## 8. RBAC and Permission Failures

```bash
# Check what a user/SA can do
kubectl auth can-i list pods --as=jane -n production
kubectl auth can-i create deployments --as=system:serviceaccount:ci:cicd-sa -n ci

# List all permissions for a user in a namespace
kubectl auth can-i --list --as=jane -n production

# Check why an API call was forbidden
# Look at apiserver audit logs or describe the failing pod's ServiceAccount

# Verify RoleBinding is in the right namespace
kubectl get rolebinding -n <namespace>
kubectl describe rolebinding <binding-name> -n <namespace>

# Verify ClusterRoleBinding
kubectl get clusterrolebinding | grep <user-or-sa>

# Check ServiceAccount token automount
kubectl get sa <name> -n <namespace> -o yaml

# Debug: run a command as a ServiceAccount
kubectl run debug --image=bitnami/kubectl --restart=Never \
  --serviceaccount=<sa-name> -n <namespace> \
  -- kubectl get pods
```

---

## 9. Monitoring: CPU, Memory, Logs

### metrics-server (required for `kubectl top`)

```bash
# Check if metrics-server is installed
kubectl get pods -n kube-system | grep metrics-server

# Install metrics-server (if missing)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# For kind/minikube — may need --kubelet-insecure-tls flag:
kubectl patch deployment metrics-server -n kube-system \
  --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

```bash
# Node resource usage
kubectl top nodes

# Pod resource usage (all namespaces)
kubectl top pods -A

# Sort by CPU or memory
kubectl top pods -A --sort-by=cpu
kubectl top pods -A --sort-by=memory

# Top pods in specific namespace
kubectl top pods -n production --sort-by=memory
```

### Log collection commands

```bash
# Pod logs with timestamp
kubectl logs <pod> --timestamps -n <namespace>

# Logs since a time window
kubectl logs <pod> --since=1h -n <namespace>
kubectl logs <pod> --since-time="2026-03-20T10:00:00Z" -n <namespace>

# Tail last N lines
kubectl logs <pod> --tail=50 -n <namespace>

# All containers in a pod
kubectl logs <pod> --all-containers -n <namespace>

# System/node logs via journalctl (SSH to node)
journalctl -u kubelet --since "1 hour ago"
journalctl -u containerd -n 100

# Pod events
kubectl get events -n <namespace> --sort-by='.lastTimestamp'
kubectl get events -n <namespace> --field-selector reason=BackOff
kubectl get events -A --sort-by='.lastTimestamp' | tail -20
```

---

## 10. Useful Diagnostic One-liners

```bash
# All non-running pods
kubectl get pods -A --field-selector=status.phase!=Running | grep -v Completed

# Pods on a specific node
kubectl get pods -A -o wide | grep <node-name>

# Pods sorted by restart count
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount'

# Find pods consuming most memory
kubectl top pods -A --sort-by=memory | head -10

# All resources in a namespace
kubectl get all -n <namespace>

# All events sorted by time
kubectl get events -A --sort-by='.lastTimestamp' | tail -30

# Get pod IP and node assignment
kubectl get pods -o wide -n <namespace>

# Watch pods in real time
kubectl get pods -w -n <namespace>

# Decode a Secret value
kubectl get secret <name> -n <namespace> -o jsonpath='{.data.password}' | base64 -d

# Force recreate a static pod
kubectl delete pod <static-pod> -n kube-system

# Get all objects with a label
kubectl get all -l app=my-app -A

# Get API resources and their short names
kubectl api-resources

# Get API versions for a resource
kubectl explain pod --api-version=v1
kubectl explain deployment.spec.strategy

# Check which apiGroups a resource belongs to
kubectl api-resources | grep deployment
```

---

## 11. Practice Scenarios

These are representative CKA exam-style troubleshooting tasks.

---

**Scenario 1.** A pod named `web-app` in namespace `frontend` is in `CrashLoopBackOff`. Investigate and fix.

<details>
<summary>Investigation approach</summary>

```bash
kubectl describe pod web-app -n frontend
kubectl logs web-app -n frontend --previous

# Hypotheses based on logs:
# - Exit code 1 + "Error: ENOENT" → missing file/config
# - Exit code 137 + OOMKilled → memory limit too low
# - Exit code 1 + "cannot connect to DB" → env var or Secret misconfiguration

# Fix example (wrong ConfigMap key):
kubectl get configmap -n frontend
kubectl describe configmap app-config -n frontend

# If key is missing, add it:
kubectl edit configmap app-config -n frontend

# If memory limit too low:
kubectl edit deployment web-app -n frontend
# Increase: resources.limits.memory: 256Mi → 512Mi
```

</details>

---

**Scenario 2.** A Deployment `api-server` in namespace `backend` has 3 replicas but 0 pods are `Running`. The pods are all `Pending`. Fix the issue.

<details>
<summary>Investigation approach</summary>

```bash
kubectl get pods -n backend -l app=api-server
kubectl describe pod <pending-pod> -n backend

# Events show: 0/2 nodes are available: 2 node(s) had taint {dedicated:backend}, that the pod didn't tolerate

# Fix: add toleration to the deployment
kubectl edit deployment api-server -n backend
# Add under spec.template.spec:
# tolerations:
# - key: "dedicated"
#   operator: "Equal"
#   value: "backend"
#   effect: "NoSchedule"

# OR remove the taint from the node:
kubectl taint nodes <node> dedicated:NoSchedule-
```

</details>

---

**Scenario 3.** The node `worker-2` shows `NotReady`. Investigate and restore it.

<details>
<summary>Investigation approach</summary>

```bash
kubectl describe node worker-2
# Check Conditions: Ready=False

# SSH to worker-2
systemctl status kubelet
# Output: inactive (dead)

systemctl start kubelet
systemctl status kubelet

# If kubelet fails to start, check logs:
journalctl -u kubelet -n 50

# Common fix: misconfigured kubelet config
# /var/lib/kubelet/config.yaml has wrong clusterDNS or wrong resolvConf path
vim /var/lib/kubelet/config.yaml
systemctl daemon-reload && systemctl restart kubelet

# From control plane — verify node is back
kubectl get nodes
kubectl uncordon worker-2  # if cordoned
```

</details>

---

**Scenario 4.** A Service `db-svc` in namespace `data` is not routing traffic to its pods. The pods are Running. Fix the issue.

<details>
<summary>Investigation approach</summary>

```bash
kubectl get svc db-svc -n data -o yaml
# spec.selector: app: database

kubectl get pods -n data --show-labels
# Labels: app: db  ← MISMATCH

# Fix: update the service selector to match actual pod labels
kubectl edit svc db-svc -n data
# Change selector: app: database → app: db

# Verify endpoints are populated
kubectl get endpoints db-svc -n data

# Test connectivity
kubectl run test --image=busybox:1.35 --restart=Never -it --rm -- \
  wget -qO- http://db-svc.data.svc.cluster.local:5432
```

</details>

---

**Scenario 5.** The kube-scheduler is not scheduling pods. All new pods remain in `Pending`. Find and fix the issue.

<details>
<summary>Investigation approach</summary>

```bash
# Check scheduler pod
kubectl get pods -n kube-system | grep scheduler
# kube-scheduler-master   0/1   CrashLoopBackOff

kubectl -n kube-system logs kube-scheduler-master
# Error: error loading config: open /etc/kubernetes/scheduler-WRONG.conf: no such file

# Fix: correct the kubeconfig path in the scheduler manifest
sudo vim /etc/kubernetes/manifests/kube-scheduler.yaml
# Change: --kubeconfig=/etc/kubernetes/scheduler-WRONG.conf
# To:     --kubeconfig=/etc/kubernetes/scheduler.conf

# Wait ~30s for kubelet to restart the static pod
kubectl get pods -n kube-system | grep scheduler
# Should show Running

# Verify scheduling works
kubectl run test --image=nginx:alpine --restart=Never
kubectl get pod test
```

</details>

---

**Scenario 6.** You need to back up etcd and then restore it. After restore, verify the cluster is healthy.

<details>
<summary>Solution</summary>

```bash
# Backup
mkdir -p /opt/etcd-backup
ETCDCTL_API=3 etcdctl snapshot save /opt/etcd-backup/snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ETCDCTL_API=3 etcdctl snapshot status /opt/etcd-backup/snapshot.db --write-out=table

# Restore (to new data dir)
ETCDCTL_API=3 etcdctl snapshot restore /opt/etcd-backup/snapshot.db \
  --data-dir=/var/lib/etcd-new \
  --initial-cluster=master=https://127.0.0.1:2380 \
  --initial-advertise-peer-urls=https://127.0.0.1:2380 \
  --name=master

# Update etcd manifest to use new dir
sudo vim /etc/kubernetes/manifests/etcd.yaml
# Change --data-dir to /var/lib/etcd-new
# Change hostPath volume to /var/lib/etcd-new

# Wait for etcd and apiserver to restart
watch kubectl get pods -n kube-system

# Verify cluster
kubectl get nodes
kubectl get pods -A
```

</details>

---

**Scenario 7.** `kubectl top nodes` returns `error: metrics not available`. Fix it.

<details>
<summary>Solution</summary>

```bash
kubectl get pods -n kube-system | grep metrics-server
# Not found, or CrashLoopBackOff

# Install metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# For kind/local cluster — add insecure TLS flag
kubectl patch deployment metrics-server -n kube-system \
  --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Wait for pod to be ready
kubectl rollout status deployment/metrics-server -n kube-system

# Test
kubectl top nodes
kubectl top pods -A
```

</details>

---

**Scenario 8.** A pod cannot access a Secret. The pod is using ServiceAccount `app-sa` in namespace `payments`. Fix the RBAC issue.

<details>
<summary>Solution</summary>

```bash
# Check what app-sa can do
kubectl auth can-i get secrets \
  --as=system:serviceaccount:payments:app-sa \
  -n payments
# no

# Create a Role to read secrets
kubectl create role secret-reader \
  --verb=get,list \
  --resource=secrets \
  -n payments

# Bind it to app-sa
kubectl create rolebinding app-sa-secret-reader \
  --role=secret-reader \
  --serviceaccount=payments:app-sa \
  -n payments

# Verify
kubectl auth can-i get secrets \
  --as=system:serviceaccount:payments:app-sa \
  -n payments
# yes
```

</details>

---

> **DescomplicandoKubernetes references:**
> - day-1: kubectl basics, cluster inspection commands
> - day-2: pod concepts, resource limits, probes
> - day-3: deployment rollouts and rollbacks
> - day-5: kubeadm nodes, kubelet
> - day-11+: RBAC debugging
>
> _Cross-reference: <https://github.com/triplom/DescomplicandoKubernetes/tree/main>_

---

_Next: [Services & Networking](./services-networking.md) — 20% weight_
