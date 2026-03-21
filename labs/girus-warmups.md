# Girus Warm-Up Exercises — CKA Study Lab

Practice the core Kubernetes concepts interactively in Girus **before** tackling the full Kind-based CKA labs.
Girus provides an in-browser terminal with guided tasks and automatic validation — no setup required.

> **Prerequisites:** Girus cluster running locally.
>
> ```bash
> # Verify Girus is running
> girus list clusters
> # Expected: girus cluster listed as active
>
> # Open the Girus web interface
> xdg-open http://localhost:8000
> ```

---

## Warm-Up Index

| Exercise | Girus Lab ID | Duration | Before CKA Lab |
|----------|-------------|----------|----------------|
| [WU-1: Kubernetes Fundamentals](#wu-1-kubernetes-fundamentals) | `kubernetes-fundamentos` | 15 min | Lab 1, Lab 2 |
| [WU-2: Deployment Mastery](#wu-2-deployment-mastery) | `kubernetes-deployments` | 35 min | Lab 7 |
| [WU-3: Deployment Challenge](#wu-3-deployment-challenge) | `kubernetes-deployment` | 15 min | Lab 7 |
| [WU-4: Services and Networking](#wu-4-services-and-networking) | `kubernetes-servicos-redes` | 30 min | Lab 10, Lab 11 |
| [WU-5: ConfigMaps and Secrets](#wu-5-configmaps-and-secrets) | `kubernetes-configmaps-secrets` | 30 min | Lab 8 |
| [WU-6: CronJob Automation](#wu-6-cronjob-automation) | `kubernetes-cronjobs` | 30 min | Lab 9 |
| [WU-7: Resource Explorer Challenge](#wu-7-resource-explorer-challenge) | `kubernetes-exploracao-recursos` | 15 min | Lab 13 |

**Total warm-up time:** ~2.5 hours

---

## WU-1: Kubernetes Fundamentals

**Girus Lab:** `kubernetes-fundamentos` | **Duration:** 15 min | **Prepares you for:** CKA Labs 1 and 2

### Launch

```bash
girus lab start kubernetes-fundamentos
# Then open http://localhost:8000 and follow the guided tasks in the browser terminal
```

### What You Will Practice

- Cluster inspection with `kubectl cluster-info` and `kubectl get nodes`
- Creating and inspecting Pods
- Understanding namespaces (`kubectl get ns`)
- Reading pod logs and describing resources

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Inspect the cluster**

```bash
kubectl cluster-info
```

Expected output:

```
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

```bash
kubectl get nodes -o wide
```

Expected output:

```
NAME                 STATUS   ROLES           AGE   VERSION   INTERNAL-IP   ...
girus-control-plane  Ready    control-plane   5m    v1.27.3   172.18.0.2    ...
```

**Step 2 — List all namespaces**

```bash
kubectl get namespaces
```

Expected output:

```
NAME              STATUS   AGE
default           Active   5m
kube-node-lease   Active   5m
kube-public       Active   5m
kube-system       Active   5m
```

**Step 3 — Create your first Pod**

```bash
kubectl run nginx-test \
  --image=nginx:alpine \
  --restart=Never \
  --port=80
```

Expected output:

```
pod/nginx-test created
```

**Step 4 — Inspect the Pod**

```bash
kubectl get pod nginx-test -o wide
```

Expected output:

```
NAME         READY   STATUS    RESTARTS   AGE   IP           NODE
nginx-test   1/1     Running   0          30s   10.244.0.5   girus-control-plane
```

```bash
kubectl describe pod nginx-test
```

Look for:
- `Node:` — which node it is running on
- `IP:` — the pod IP
- `Containers > Image:` — `nginx:alpine`
- `Events:` — should show `Pulled`, `Created`, `Started`

**Step 5 — Read pod logs**

```bash
kubectl logs nginx-test
```

Expected output: nginx startup log lines, including:

```
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
...
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
...
```

**Step 6 — Execute a command inside the pod**

```bash
kubectl exec nginx-test -- nginx -v
```

Expected output:

```
nginx version: nginx/1.xx.x
```

**Step 7 — Delete the Pod**

```bash
kubectl delete pod nginx-test
```

Expected output:

```
pod "nginx-test" deleted
```

### Validation Checklist

- [ ] `kubectl get nodes` shows the node in `Ready` status
- [ ] Pod was created and reached `Running` state
- [ ] `kubectl logs` returned nginx output
- [ ] `kubectl exec` ran a command successfully inside the pod

### What You Learned

- How to inspect cluster nodes and namespaces
- The `run`, `get`, `describe`, `logs`, `exec`, `delete` kubectl verbs
- Pod lifecycle: Pending → Running → Terminated

### Next

Proceed to **[CKA Lab 1: Multi-node Kind Cluster](./README.md#lab-1-multi-node-kind-cluster)** where you build a 3-node cluster with Calico CNI.

---

## WU-2: Deployment Mastery

**Girus Lab:** `kubernetes-deployments` | **Duration:** 35 min | **Prepares you for:** CKA Lab 7

### Launch

```bash
girus lab start kubernetes-deployments
```

### What You Will Practice

- Creating Deployments with `kubectl create deployment`
- Scaling replicas up and down
- Performing rolling updates (changing container image)
- Rolling back to a previous revision
- Inspecting rollout history

### Step-by-Step Guide

**Step 1 — Create a Deployment**

```bash
kubectl create deployment web \
  --image=nginx:1.24 \
  --replicas=3
```

Expected output:

```
deployment.apps/web created
```

**Step 2 — Verify the Deployment**

```bash
kubectl get deployment web
```

Expected output:

```
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    3/3     3            3           20s
```

```bash
kubectl get pods -l app=web
```

Expected output — 3 pods, all `Running`:

```
NAME                   READY   STATUS    RESTARTS   AGE
web-7d9f4b6c8b-2kxm9   1/1     Running   0          25s
web-7d9f4b6c8b-jpt9f   1/1     Running   0          25s
web-7d9f4b6c8b-wv4nz   1/1     Running   0          25s
```

**Step 3 — Scale the Deployment**

```bash
kubectl scale deployment web --replicas=5
kubectl get pods -l app=web --watch
```

Press `Ctrl+C` once all 5 pods are Running.

Expected: 5 pods total.

**Step 4 — Perform a Rolling Update**

```bash
kubectl set image deployment/web nginx=nginx:1.25
kubectl rollout status deployment/web
```

Expected output:

```
Waiting for deployment "web" rollout to finish: 1 out of 5 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 5 new replicas have been updated...
...
deployment "web" successfully rolled out
```

**Step 5 — Verify the new image**

```bash
kubectl get pods -l app=web -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}'
```

Expected — all pods running `nginx:1.25`:

```
nginx:1.25
nginx:1.25
nginx:1.25
nginx:1.25
nginx:1.25
```

**Step 6 — Check rollout history**

```bash
kubectl rollout history deployment/web
```

Expected output:

```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

**Step 7 — Roll back to previous version**

```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
```

Expected output:

```
deployment "web" successfully rolled out
```

```bash
# Verify rolled back to nginx:1.24
kubectl get pods -l app=web -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}'
```

Expected:

```
nginx:1.24
nginx:1.24
...
```

**Step 8 — Annotate a rollout (CKA best practice)**

```bash
kubectl set image deployment/web nginx=nginx:1.26 \
  --record=false
kubectl annotate deployment/web \
  kubernetes.io/change-cause="Upgrade to nginx 1.26 for CVE fix"
kubectl rollout history deployment/web
```

Expected output showing the change cause:

```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         Upgrade to nginx 1.26 for CVE fix
```

### Validation Checklist

- [ ] Deployment created with 3 replicas, all `Ready`
- [ ] Scaled to 5 replicas successfully
- [ ] Rolling update to `nginx:1.25` completed without downtime
- [ ] Rollout history shows 2+ revisions
- [ ] Rollback to revision 1 completed successfully

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `ErrImagePull` or `ImagePullBackOff` | Wrong image tag or registry unreachable | Check image name with `kubectl describe pod <name>` |
| Pods stuck in `Pending` | Insufficient resources | `kubectl describe pod <name>` → check Events |
| Rollout stuck | maxUnavailable=0 and no capacity | Scale up first, or check resource requests |

### What You Learned

- Full deployment lifecycle: create → scale → update → rollback
- `kubectl rollout status`, `rollout history`, `rollout undo`
- `kubectl set image` for rolling updates
- Annotating rollouts for auditability

### Next

Proceed to **[CKA Lab 7: Deployments and StatefulSets](./README.md#lab-7-deployments-and-statefulsets)** for StatefulSet practice and more advanced strategies.

---

## WU-3: Deployment Challenge

**Girus Lab:** `kubernetes-deployment` | **Duration:** 15 min | **Prepares you for:** CKA Lab 7 (exam speed)

### Launch

```bash
girus lab start kubernetes-deployment
```

### What You Will Practice

This is a **timed challenge** — do the tasks without step-by-step hints. Practice the speed you need for the CKA exam.

### Challenge Tasks

Attempt each task in under 2 minutes without looking at the solution:

**Task 1:** Create a Deployment named `api` using image `nginx:1.26` with `4` replicas in namespace `challenge`.

```bash
kubectl create namespace challenge
kubectl create deployment api \
  --image=nginx:1.26 \
  --replicas=4 \
  -n challenge
```

**Task 2:** Update the image to `nginx:1.27` and verify the rollout completes.

```bash
kubectl set image deployment/api nginx=nginx:1.27 -n challenge
kubectl rollout status deployment/api -n challenge
```

**Task 3:** Scale down to 2 replicas.

```bash
kubectl scale deployment api --replicas=2 -n challenge
```

**Task 4:** Expose the deployment as a ClusterIP service on port 80.

```bash
kubectl expose deployment api --port=80 -n challenge
kubectl get svc -n challenge
```

**Task 5:** Verify the endpoints are populated.

```bash
kubectl get endpoints api -n challenge
```

Expected — 2 IP:port entries (one per replica):

```
NAME   ENDPOINTS                         AGE
api    10.244.0.7:80,10.244.0.8:80       30s
```

### Validation Checklist

- [ ] All 4 original pods reached `Running`
- [ ] Rolling update to `nginx:1.27` completed
- [ ] Service created and endpoints are populated with 2 IPs

### Next

Proceed to **[WU-2: Deployment Mastery](#wu-2-deployment-mastery)** if you struggled, or move on to WU-4.

---

## WU-4: Services and Networking

**Girus Lab:** `kubernetes-servicos-redes` | **Duration:** 30 min | **Prepares you for:** CKA Labs 10, 11

### Launch

```bash
girus lab start kubernetes-servicos-redes
```

### What You Will Practice

- Creating ClusterIP, NodePort, and headless Services
- DNS resolution between pods using the Service FQDN
- Understanding endpoints and how selectors work
- Debugging Service connectivity

### Step-by-Step Guide

**Step 1 — Create a backend Deployment and ClusterIP Service**

```bash
kubectl create deployment backend \
  --image=nginx:alpine \
  --replicas=2

kubectl expose deployment backend \
  --port=80 \
  --target-port=80 \
  --name=backend-svc
```

Expected output:

```
deployment.apps/backend created
service/backend-svc exposed
```

**Step 2 — Inspect the Service**

```bash
kubectl get svc backend-svc
```

Expected output:

```
NAME          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
backend-svc   ClusterIP   10.96.xxx.xxx   <none>        80/TCP    10s
```

```bash
kubectl get endpoints backend-svc
```

Expected — 2 endpoints (one per replica):

```
NAME          ENDPOINTS                       AGE
backend-svc   10.244.0.3:80,10.244.0.4:80    15s
```

**Step 3 — Test DNS resolution from a temporary pod**

```bash
kubectl run dns-test \
  --image=busybox:1.35 \
  --restart=Never \
  --rm \
  -it \
  -- wget -qO- http://backend-svc.default.svc.cluster.local
```

Expected output: nginx default HTML page.

> **Note:** The FQDN format is `<service>.<namespace>.svc.cluster.local`. Short form `backend-svc` also works within the same namespace.

**Step 4 — Create a NodePort Service**

```bash
kubectl expose deployment backend \
  --port=80 \
  --target-port=80 \
  --type=NodePort \
  --name=backend-nodeport
```

```bash
kubectl get svc backend-nodeport
```

Expected output:

```
NAME               TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
backend-nodeport   NodePort   10.96.yyy.yyy  <none>        80:3xxxx/TCP   10s
```

Note the `NodePort` value (e.g., 30080).

**Step 5 — Understand selector-to-endpoint mapping**

Break the service intentionally:

```bash
kubectl patch svc backend-svc -p '{"spec":{"selector":{"app":"wrong"}}}'
kubectl get endpoints backend-svc
```

Expected — empty endpoints:

```
NAME          ENDPOINTS   AGE
backend-svc   <none>      1m
```

Fix it:

```bash
kubectl patch svc backend-svc -p '{"spec":{"selector":{"app":"backend"}}}'
kubectl get endpoints backend-svc
```

Expected — endpoints restored.

**Step 6 — Inspect CoreDNS**

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get svc -n kube-system kube-dns
```

Expected:

```
NAME       TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)         AGE
kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP   60m
```

### Validation Checklist

- [ ] ClusterIP Service created with correct endpoints
- [ ] DNS resolution worked from a temporary pod using FQDN
- [ ] NodePort Service created and port assigned
- [ ] Endpoint changes when selector is wrong (empty) and correct (populated)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Endpoints: <none>` | Selector doesn't match pod labels | `kubectl get pods --show-labels` and compare with `kubectl get svc -o yaml` |
| DNS not resolving | CoreDNS pod not running | `kubectl get pods -n kube-system -l k8s-app=kube-dns` |
| Connection refused | TargetPort wrong | Verify the container port with `kubectl describe pod` |

### Next

Proceed to **[CKA Lab 10: Services, DNS, and NetworkPolicy](./README.md#lab-10-services-dns-and-networkpolicy)** to add NetworkPolicy enforcement.

---

## WU-5: ConfigMaps and Secrets

**Girus Lab:** `kubernetes-configmaps-secrets` | **Duration:** 30 min | **Prepares you for:** CKA Lab 8

### Launch

```bash
girus lab start kubernetes-configmaps-secrets
```

### What You Will Practice

- Creating ConfigMaps from literals, files, and YAML manifests
- Creating Secrets and understanding base64 encoding
- Injecting data as environment variables (`envFrom`, `env.valueFrom`)
- Mounting ConfigMaps and Secrets as files in volumes

### Step-by-Step Guide

**Step 1 — Create a ConfigMap from literals**

```bash
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info \
  --from-literal=APP_PORT=8080 \
  --from-literal=ENVIRONMENT=production
```

Inspect it:

```bash
kubectl get configmap app-config -o yaml
```

Expected output:

```yaml
apiVersion: v1
data:
  APP_PORT: "8080"
  ENVIRONMENT: production
  LOG_LEVEL: info
kind: ConfigMap
metadata:
  name: app-config
  ...
```

**Step 2 — Create a ConfigMap from a file**

```bash
cat > app.properties <<'EOF'
database.host=postgres
database.port=5432
database.name=myapp
EOF

kubectl create configmap db-config --from-file=app.properties
kubectl describe configmap db-config
```

Expected — `app.properties` appears as a key with file content as value.

**Step 3 — Create a Secret**

```bash
kubectl create secret generic db-creds \
  --from-literal=username=admin \
  --from-literal=password='S3cur3P@ss!'
```

Inspect:

```bash
kubectl get secret db-creds -o yaml
```

Expected — values are base64-encoded:

```yaml
data:
  password: UzNjdXIzUEBzcyE=
  username: YWRtaW4=
```

Decode manually to verify:

```bash
echo "YWRtaW4=" | base64 -d
```

Expected:

```
admin
```

**Step 4 — Use ConfigMap as environment variables in a Pod**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: env-pod
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "env | sort && sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-config
    env:
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: db-creds
          key: username
    - name: DB_PASS
      valueFrom:
        secretKeyRef:
          name: db-creds
          key: password
EOF
```

Wait for the pod to be Running:

```bash
kubectl get pod env-pod
```

**Step 5 — Verify environment variables are injected**

```bash
kubectl logs env-pod | grep -E 'LOG_LEVEL|APP_PORT|ENVIRONMENT|DB_USER|DB_PASS'
```

Expected output:

```
APP_PORT=8080
DB_PASS=S3cur3P@ss!
DB_USER=admin
ENVIRONMENT=production
LOG_LEVEL=info
```

**Step 6 — Mount ConfigMap as a volume (file-based injection)**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: volume-pod
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "cat /config/app.properties && sleep 3600"]
    volumeMounts:
    - name: config-vol
      mountPath: /config
  volumes:
  - name: config-vol
    configMap:
      name: db-config
EOF

kubectl wait --for=condition=Ready pod/volume-pod --timeout=60s
kubectl logs volume-pod
```

Expected output:

```
database.host=postgres
database.port=5432
database.name=myapp
```

**Step 7 — Mount Secret as a volume**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: secret-vol-pod
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "ls /secrets && cat /secrets/username && sleep 3600"]
    volumeMounts:
    - name: secret-vol
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: db-creds
EOF

kubectl wait --for=condition=Ready pod/secret-vol-pod --timeout=60s
kubectl logs secret-vol-pod
```

Expected output:

```
password
username
admin
```

### Validation Checklist

- [ ] ConfigMap created and shows correct keys in `kubectl get configmap -o yaml`
- [ ] Secret created and values appear base64-encoded
- [ ] `env-pod` logs show all 5 env vars injected correctly
- [ ] `volume-pod` logs show file content from ConfigMap
- [ ] `secret-vol-pod` logs show decoded secret value

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Error: couldn't find key X in ConfigMap` | Key name typo in `valueFrom.configMapKeyRef.key` | Check exact key names with `kubectl get configmap -o yaml` |
| Pod stuck in `Pending` or `CreateContainerConfigError` | Secret or ConfigMap referenced but doesn't exist | Verify with `kubectl get configmap,secret` |
| Wrong value in env var | Base64 encoding issues with manual secrets | Use `--from-literal` instead of creating secrets manually |

### Next

Proceed to **[CKA Lab 8: ConfigMaps, Secrets, Resource Limits](./README.md#lab-8-configmaps-secrets-resource-limits)** to add ResourceQuota and LimitRange.

---

## WU-6: CronJob Automation

**Girus Lab:** `kubernetes-cronjobs` | **Duration:** 30 min | **Prepares you for:** CKA Lab 9 (scheduling concepts)

### Launch

```bash
girus lab start kubernetes-cronjobs
```

### What You Will Practice

- Creating CronJobs with cron schedule expressions
- Understanding the relationship between CronJob → Job → Pod
- Managing job history (successfulJobsHistoryLimit, failedJobsHistoryLimit)
- Triggering a manual Job from a CronJob
- Suspending and resuming CronJobs

### Step-by-Step Guide

**Step 1 — Create a CronJob**

```bash
kubectl create cronjob hello \
  --image=busybox:1.35 \
  --schedule="*/1 * * * *" \
  -- sh -c 'echo "Hello from CronJob at $(date)"'
```

Expected output:

```
cronjob.batch/hello created
```

**Step 2 — Inspect the CronJob**

```bash
kubectl get cronjob hello
```

Expected output:

```
NAME    SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
hello   */1 * * * *   False     0        <none>          10s
```

**Step 3 — Wait for first execution and check the Job**

```bash
# Wait about 60-90 seconds for the first run
kubectl get jobs --watch
```

Press `Ctrl+C` once you see a completed Job. Then:

```bash
kubectl get jobs
```

Expected output:

```
NAME             COMPLETIONS   DURATION   AGE
hello-xxxxxxxxx  1/1           5s         90s
```

**Step 4 — Read the Job's Pod logs**

```bash
# Get the pod name created by the Job
POD=$(kubectl get pods --selector=job-name=$(kubectl get jobs -o name | head -1 | cut -d/ -f2) -o name | head -1)
kubectl logs $POD
```

Expected output:

```
Hello from CronJob at Sat Mar 21 12:34:00 UTC 2026
```

**Step 5 — Manually trigger a Job from the CronJob**

```bash
kubectl create job hello-manual --from=cronjob/hello
kubectl get jobs
kubectl logs $(kubectl get pods -l job-name=hello-manual -o name)
```

Expected — immediate execution without waiting for schedule.

**Step 6 — Suspend the CronJob**

```bash
kubectl patch cronjob hello -p '{"spec":{"suspend":true}}'
kubectl get cronjob hello
```

Expected — `SUSPEND` column shows `True`. No new jobs will be created.

**Step 7 — Update history limits**

```bash
kubectl patch cronjob hello -p \
  '{"spec":{"successfulJobsHistoryLimit":2,"failedJobsHistoryLimit":1}}'
kubectl describe cronjob hello | grep -E 'Successful|Failed'
```

Expected:

```
Successful Job History Limit:  2
Failed Job History Limit:      1
```

**Step 8 — Resume and clean up**

```bash
kubectl patch cronjob hello -p '{"spec":{"suspend":false}}'
kubectl delete cronjob hello
kubectl delete job hello-manual
```

### Validation Checklist

- [ ] CronJob created and shows correct schedule
- [ ] At least one Job was automatically created and completed
- [ ] Pod logs show the expected output
- [ ] Manual Job trigger worked immediately
- [ ] Suspend/resume worked correctly

### Cron Schedule Reference

| Schedule | Meaning |
|----------|---------|
| `*/1 * * * *` | Every minute |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Every day at midnight |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 8-17 * * 1-5` | Every hour 8-17, Mon-Fri |

### Next

Proceed to **[CKA Lab 9: Scheduling](./README.md#lab-9-scheduling)** for node affinity, taints, tolerations, and PodDisruptionBudgets.

---

## WU-7: Resource Explorer Challenge

**Girus Lab:** `kubernetes-exploracao-recursos` | **Duration:** 15 min | **Prepares you for:** CKA Lab 13 (troubleshooting speed)

### Launch

```bash
girus lab start kubernetes-exploracao-recursos
```

### What You Will Practice

This is a speed challenge. Master `kubectl` output formatting — critical for CKA exam efficiency.

### Step-by-Step Guide

**Step 1 — jsonpath output**

```bash
# Get all pod names
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# Get pod IPs
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'

# Get node names and their taints
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.taints}{"\n"}{end}'
```

**Step 2 — custom-columns output**

```bash
kubectl get pods -o custom-columns='POD:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName'
```

Expected output:

```
POD             STATUS    NODE
nginx-test      Running   girus-control-plane
```

**Step 3 — Sorting output**

```bash
# Sort pods by creation time
kubectl get pods --sort-by='.metadata.creationTimestamp'

# Sort pods by restart count
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
```

**Step 4 — Field selectors**

```bash
# Get only Running pods
kubectl get pods --field-selector=status.phase=Running

# Get pods on a specific node
kubectl get pods --field-selector=spec.nodeName=girus-control-plane -A
```

**Step 5 — Label selectors**

```bash
# Create labeled pods
kubectl run app1 --image=nginx:alpine --labels=app=web,tier=frontend
kubectl run app2 --image=nginx:alpine --labels=app=web,tier=backend

# Select by label
kubectl get pods -l tier=frontend
kubectl get pods -l 'app in (web)'
kubectl get pods -l 'tier notin (frontend)'
```

**Step 6 — kubectl explain (exam essential)**

```bash
# Explore any resource field
kubectl explain pod.spec.containers.resources
kubectl explain deployment.spec.strategy
kubectl explain networkpolicy.spec.ingress
```

Use `kubectl explain --recursive` for full field trees.

**Step 7 — Bulk operations**

```bash
# Get all resources in a namespace
kubectl get all -n kube-system | head -20

# Delete multiple resources at once
kubectl delete pod app1 app2

# Apply multiple files at once
# kubectl apply -f ./manifests/   # applies all YAML in directory
```

### Validation Checklist

- [ ] `jsonpath` output formatted correctly
- [ ] `custom-columns` output shows named columns
- [ ] `field-selector` filtered pods correctly
- [ ] `label-selector` returned only matching pods
- [ ] `kubectl explain` returned field documentation

### CKA Exam Speed Tips

> **Time saver:** Set up aliases before the exam starts:
>
> ```bash
> alias k=kubectl
> alias kgp='kubectl get pods'
> alias kgs='kubectl get svc'
> alias kgd='kubectl get deployment'
> export do='--dry-run=client -o yaml'
> ```
>
> Then use: `k run test --image=nginx $do > pod.yaml`

### Next

Proceed to **[CKA Lab 13: Comprehensive Troubleshooting](./README.md#lab-13-comprehensive-troubleshooting)** to apply all your kubectl skills under realistic exam pressure.

---

## Quick Reference — All Girus Lab Commands

```bash
# List all available Kubernetes labs
girus lab list | grep kubernetes

# Start a specific lab
girus lab start kubernetes-fundamentos
girus lab start kubernetes-deployments
girus lab start kubernetes-deployment
girus lab start kubernetes-servicos-redes
girus lab start kubernetes-configmaps-secrets
girus lab start kubernetes-cronjobs
girus lab start kubernetes-exploracao-recursos

# Check Girus cluster status
girus list clusters

# Open the web interface
xdg-open http://localhost:8000
```

---

## Recommended Practice Schedule

| Day | Girus Warm-Up | CKA Lab |
|-----|---------------|---------|
| 1 | WU-1 (Fundamentals) | Lab 1 (Kind cluster) |
| 2 | WU-2 + WU-3 (Deployments) | Lab 7 (Deployments/StatefulSets) |
| 3 | WU-5 (ConfigMaps/Secrets) | Lab 8 (Config + Resources) |
| 4 | WU-6 (CronJobs) | Lab 9 (Scheduling) |
| 5 | WU-4 (Services/Networking) | Lab 10 (Services + NetworkPolicy) |
| 6 | WU-7 (Explorer Challenge) | Lab 13 (Troubleshooting) |
| 7 | Repeat WU-3 + WU-7 timed | Full review run |
