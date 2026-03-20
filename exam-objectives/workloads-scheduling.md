# Workloads & Scheduling

**CKA Exam Weight: 15%**

This domain covers the workload resources that run your applications, their configuration, and how the
Kubernetes scheduler places pods on nodes.

---

## Table of Contents

1. [Pods](#1-pods)
2. [Deployments](#2-deployments)
3. [ReplicaSets](#3-replicasets)
4. [DaemonSets](#4-daemonsets)
5. [StatefulSets](#5-statefulsets)
6. [Jobs and CronJobs](#6-jobs-and-cronjobs)
7. [ConfigMaps and Secrets](#7-configmaps-and-secrets)
8. [Resource Requests and Limits](#8-resource-requests-and-limits)
9. [Scheduling: NodeSelector, Affinity, Taints](#9-scheduling-nodeselector-affinity-taints)
10. [Pod Disruption Budgets](#10-pod-disruption-budgets)
11. [Horizontal Pod Autoscaler](#11-horizontal-pod-autoscaler)
12. [Practice Questions](#12-practice-questions)

> **DescomplicandoKubernetes cross-references:** day-2 (pods, limits), day-3 (deployments), day-4 (ReplicaSets, DaemonSets, probes), day-7 (StatefulSets), day-8 (Secrets, ConfigMaps)

---

## 1. Pods

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers sharing network and storage.

### Full Pod spec reference

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  namespace: production
  labels:
    app: web
    version: "1.0"
  annotations:
    description: "Web frontend pod"
spec:
  # Scheduling
  nodeName: worker-1                   # pin to specific node (bypasses scheduler)
  nodeSelector:
    disktype: ssd                      # simple node label match
  serviceAccountName: web-sa
  automountServiceAccountToken: false

  # Init containers (run sequentially before app containers)
  initContainers:
  - name: init-db-check
    image: busybox:1.35
    command: ['sh', '-c', 'until nc -z db-svc 5432; do echo waiting; sleep 2; done']

  # App containers
  containers:
  - name: web
    image: nginx:1.27-alpine
    imagePullPolicy: IfNotPresent      # Always | IfNotPresent | Never
    ports:
    - name: http
      containerPort: 80
      protocol: TCP

    # Environment variables
    env:
    - name: ENV
      value: "production"
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    - name: APP_CONFIG
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: config.ini

    # Load all keys from ConfigMap/Secret as env vars
    envFrom:
    - configMapRef:
        name: app-config
    - secretRef:
        name: db-secret

    # Resource management
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"

    # Health probes
    livenessProbe:
      httpGet:
        path: /healthz
        port: 80
      initialDelaySeconds: 15
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3

    readinessProbe:
      httpGet:
        path: /ready
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3

    startupProbe:
      httpGet:
        path: /started
        port: 80
      failureThreshold: 30
      periodSeconds: 10

    # Volume mounts
    volumeMounts:
    - name: config-vol
      mountPath: /etc/app/config
      readOnly: true
    - name: data-vol
      mountPath: /var/data
    - name: secret-vol
      mountPath: /etc/secrets
      readOnly: true

    # Security context (container level)
    securityContext:
      runAsUser: 1000
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]

  # Security context (pod level)
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000

  # Volumes
  volumes:
  - name: config-vol
    configMap:
      name: app-config
  - name: secret-vol
    secret:
      secretName: db-secret
      defaultMode: 0400
  - name: data-vol
    emptyDir: {}              # ephemeral, lives with pod
  - name: host-vol
    hostPath:
      path: /var/log
      type: Directory

  # Restart policy
  restartPolicy: Always          # Always | OnFailure | Never

  # Graceful termination
  terminationGracePeriodSeconds: 30

  # Tolerations
  tolerations:
  - key: "node-role.kubernetes.io/control-plane"
    operator: "Exists"
    effect: "NoSchedule"

  # Priority
  priorityClassName: high-priority

  # Image pull secrets (private registry)
  imagePullSecrets:
  - name: regcred
```

### Imperative pod commands

```bash
# Create pod
kubectl run nginx --image=nginx:1.27 -n default

# Create pod with labels, port, env
kubectl run web --image=nginx:alpine \
  --labels="app=web,env=prod" \
  --port=80 \
  --env="ENV=production" \
  --env="LOG=info"

# Create pod YAML without running it
kubectl run web --image=nginx:alpine --dry-run=client -o yaml > pod.yaml

# Execute command in pod
kubectl exec -it nginx -- /bin/sh
kubectl exec nginx -- env

# Copy files to/from pod
kubectl cp nginx:/etc/nginx/nginx.conf ./nginx.conf
kubectl cp ./custom.conf nginx:/etc/nginx/custom.conf

# Port-forward to pod
kubectl port-forward pod/nginx 8080:80

# Delete pod immediately
kubectl delete pod nginx --grace-period=0 --force
```

### Multi-container patterns

| Pattern | Description | Use Case |
|---------|-------------|----------|
| Sidecar | Helper container alongside main | Log shipping, service mesh proxy |
| Ambassador | Proxy external connections | API gateways, connection pooling |
| Adapter | Transform output of main container | Log format normalization |
| Init container | Runs before app containers | DB migration, config download, wait-for-service |

---

## 2. Deployments

Deployments manage stateless applications with rolling updates, rollbacks, and scaling.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
  namespace: production
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web           # must match template labels
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # max extra pods above replicas during update
      maxUnavailable: 1  # max pods that can be unavailable during update
  minReadySeconds: 5     # wait N seconds after pod is Ready before considering it available
  revisionHistoryLimit: 10  # number of old ReplicaSets to retain for rollback
  template:
    metadata:
      labels:
        app: web          # must match selector.matchLabels
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "256Mi"
```

### Recreate strategy (downtime between versions)

```yaml
spec:
  strategy:
    type: Recreate   # kills all old pods, then creates new ones
```

### Deployment commands

```bash
# Create deployment
kubectl create deployment web --image=nginx:1.27 --replicas=3 -n production

# Scale
kubectl scale deployment web --replicas=5 -n production

# Update image (triggers rolling update)
kubectl set image deployment/web web=nginx:1.28 -n production

# Check rollout status
kubectl rollout status deployment/web -n production

# Rollout history
kubectl rollout history deployment/web -n production

# Rollback to previous version
kubectl rollout undo deployment/web -n production

# Rollback to specific revision
kubectl rollout undo deployment/web --to-revision=2 -n production

# Pause/resume rollout
kubectl rollout pause deployment/web -n production
kubectl rollout resume deployment/web -n production

# Annotate rollout for history tracking
kubectl annotate deployment/web \
  kubernetes.io/change-cause="upgrade nginx to 1.28" -n production

# Restart all pods (triggers rolling update with same image)
kubectl rollout restart deployment/web -n production
```

---

## 3. ReplicaSets

ReplicaSets maintain a stable set of replica pods. Normally managed by Deployments.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:1.27
```

```bash
kubectl get replicasets -n production
kubectl describe rs web-rs -n production
kubectl scale rs web-rs --replicas=5 -n production
```

> **Note:** Standalone ReplicaSets are rarely used directly. Prefer Deployments which wrap ReplicaSets and add rolling update/rollback support.

---

## 4. DaemonSets

DaemonSets ensure one pod runs on every node (or a subset via nodeSelector/tolerations).

**Use cases:** Log collectors (Fluentd), monitoring agents (node-exporter), CNI plugins, kube-proxy.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
      hostNetwork: true
      hostPID: true
      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.7.0
        ports:
        - containerPort: 9100
          hostPort: 9100
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
```

```bash
kubectl get daemonsets -A
kubectl describe ds node-exporter -n monitoring
kubectl rollout status ds/node-exporter -n monitoring
kubectl rollout undo ds/node-exporter -n monitoring
```

---

## 5. StatefulSets

StatefulSets manage stateful applications where each pod needs:
- A stable, unique network identity (`pod-0`, `pod-1`, `pod-2`)
- Stable persistent storage (each pod gets its own PVC)
- Ordered, graceful deployment and scaling

**Use cases:** Databases (MySQL, Cassandra, MongoDB), Kafka, Zookeeper, etcd.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  namespace: data
spec:
  serviceName: mysql-headless     # must match a headless service
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  updateStrategy:
    type: RollingUpdate
  podManagementPolicy: OrderedReady    # OrderedReady | Parallel
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: root-password
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
  volumeClaimTemplates:            # PVC template — one PVC per pod
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: standard
      resources:
        requests:
          storage: 10Gi
```

```yaml
# Headless service for StatefulSet DNS
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless
  namespace: data
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306
```

StatefulSet pod DNS (with headless service):
- `mysql-0.mysql-headless.data.svc.cluster.local`
- `mysql-1.mysql-headless.data.svc.cluster.local`
- `mysql-2.mysql-headless.data.svc.cluster.local`

```bash
kubectl get statefulsets -n data
kubectl describe sts mysql -n data
kubectl scale sts mysql --replicas=5 -n data
kubectl rollout status sts/mysql -n data
kubectl rollout undo sts/mysql -n data
```

---

## 6. Jobs and CronJobs

### Job

Runs a task to completion (one or more pods, retries on failure).

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  namespace: production
spec:
  completions: 1           # total successful completions needed
  parallelism: 1           # how many pods run in parallel
  backoffLimit: 4          # max retries on failure
  activeDeadlineSeconds: 300   # kill job after 5 min
  ttlSecondsAfterFinished: 600  # auto-delete 10min after completion
  template:
    spec:
      restartPolicy: OnFailure    # Never | OnFailure (required for Jobs)
      containers:
      - name: migration
        image: my-app:latest
        command: ["python", "manage.py", "migrate"]
        env:
        - name: DB_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
```

### Parallel Job (work queue)

```yaml
spec:
  completions: 10
  parallelism: 3      # run 3 pods at a time, 10 total completions
  backoffLimit: 3
```

### CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-backup
  namespace: production
spec:
  schedule: "0 2 * * *"           # 2am daily (standard cron syntax)
  timeZone: "Europe/Lisbon"       # K8s 1.27+
  concurrencyPolicy: Forbid       # Allow | Forbid | Replace
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  startingDeadlineSeconds: 60     # skip if can't start within 60s of schedule
  suspend: false
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: backup-tool:latest
            command: ["/bin/sh", "-c", "run-backup.sh"]
```

```bash
# CronJob commands
kubectl get cronjobs -n production
kubectl describe cronjob daily-backup -n production

# Manually trigger a CronJob
kubectl create job manual-run --from=cronjob/daily-backup -n production

# View created jobs from a CronJob
kubectl get jobs -n production -l job-name=daily-backup

# Check job logs
kubectl logs -l job-name=manual-run -n production
```

---

## 7. ConfigMaps and Secrets

### ConfigMap

Stores non-sensitive configuration data as key-value pairs.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  # Simple key-value
  LOG_LEVEL: "info"
  ENV: "production"
  MAX_CONNECTIONS: "100"
  # File-like keys (multi-line)
  config.ini: |
    [database]
    host=db.production.svc.cluster.local
    port=5432
    [server]
    port=8080
  nginx.conf: |
    server {
      listen 80;
      location / {
        proxy_pass http://backend;
      }
    }
```

```bash
# Imperative creation
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info \
  --from-literal=ENV=production \
  --from-file=config.ini \
  -n production

# View configmap data
kubectl get configmap app-config -n production -o yaml
kubectl describe configmap app-config -n production

# Edit in place
kubectl edit configmap app-config -n production
```

### Secret

Stores sensitive data (base64-encoded, not encrypted by default).

> **Note:** Secrets are only base64-encoded, not encrypted. Use etcd encryption at rest + RBAC to protect them.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: production
type: Opaque
data:
  username: YWRtaW4=          # echo -n 'admin' | base64
  password: c3VwZXJzZWNyZXQ=  # echo -n 'supersecret' | base64
stringData:                    # plain text (auto-encoded on apply)
  api-key: "my-api-key-12345"
```

| Secret type | Use |
|-------------|-----|
| Opaque | Generic (default) |
| kubernetes.io/tls | TLS cert/key pairs |
| kubernetes.io/dockerconfigjson | Registry credentials |
| kubernetes.io/service-account-token | SA tokens (auto-created) |
| kubernetes.io/basic-auth | Basic auth credentials |
| kubernetes.io/ssh-auth | SSH key |

```bash
# Create from literals
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=supersecret \
  -n production

# Create TLS secret
kubectl create secret tls tls-secret \
  --cert=tls.crt --key=tls.key \
  -n production

# Create Docker registry secret
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=pass \
  -n production

# Decode a secret value
kubectl get secret db-secret -n production \
  -o jsonpath='{.data.password}' | base64 -d
```

### Using ConfigMaps and Secrets in pods

```yaml
# As environment variables
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: password
- name: LOG_LEVEL
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: LOG_LEVEL

# Load all keys as env vars
envFrom:
- configMapRef:
    name: app-config
- secretRef:
    name: db-secret

# As mounted volume (files)
volumes:
- name: config
  configMap:
    name: app-config
    items:                    # optional: select specific keys
    - key: nginx.conf
      path: nginx.conf
- name: secrets
  secret:
    secretName: db-secret
    defaultMode: 0400         # file permissions

volumeMounts:
- name: config
  mountPath: /etc/nginx/conf.d
- name: secrets
  mountPath: /etc/secrets
  readOnly: true
```

---

## 8. Resource Requests and Limits

```
requests: minimum guaranteed resources (used for scheduling decisions)
limits:   maximum allowed resources (enforced by cgroups)
```

| Field | CPU | Memory |
|-------|-----|--------|
| request | 100m (0.1 cores) | 128Mi |
| limit | 500m (0.5 cores) | 256Mi |

CPU units: `1` = 1 core, `500m` = 0.5 core, `100m` = 0.1 core
Memory units: `Ki`, `Mi`, `Gi` (power of 2) or `K`, `M`, `G` (power of 10)

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "64Mi"
  limits:
    cpu: "1"
    memory: "256Mi"
```

### LimitRange (per-namespace defaults)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: production
spec:
  limits:
  - type: Container
    default:           # applied if no limits specified
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:    # applied if no requests specified
      cpu: "100m"
      memory: "64Mi"
    max:               # container cannot exceed these
      cpu: "2"
      memory: "1Gi"
    min:               # container must request at least these
      cpu: "50m"
      memory: "32Mi"
  - type: Pod
    max:
      cpu: "4"
      memory: "2Gi"
```

### ResourceQuota (per-namespace totals)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: production
spec:
  hard:
    pods: "20"
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    persistentvolumeclaims: "10"
    services: "10"
    secrets: "20"
    configmaps: "20"
```

```bash
# Check quota usage
kubectl describe resourcequota compute-quota -n production
kubectl get limitrange -n production
```

---

## 9. Scheduling: NodeSelector, Affinity, Taints

### NodeSelector (simple)

```yaml
spec:
  nodeSelector:
    disktype: ssd
    kubernetes.io/os: linux
```

### Node Affinity (more expressive)

```yaml
spec:
  affinity:
    nodeAffinity:
      # Pod MUST be scheduled on a matching node
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values: ["ssd", "nvme"]
          - key: kubernetes.io/arch
            operator: In
            values: ["amd64"]
      # Scheduler PREFERS matching nodes (soft rule)
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values: ["eu-west-1a"]
```

Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`

### Pod Affinity and Anti-Affinity

```yaml
spec:
  affinity:
    # Run near pods labeled app=cache (same zone)
    podAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
            - key: app
              operator: In
              values: ["cache"]
          topologyKey: topology.kubernetes.io/zone

    # Spread replicas across different nodes (hard)
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
          - key: app
            operator: In
            values: ["web"]
        topologyKey: kubernetes.io/hostname
```

### Taints and Tolerations

Taints are applied to nodes; tolerations allow pods to be scheduled on tainted nodes.

```bash
# Add taint to a node
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
kubectl taint nodes worker-2 tier=spot:PreferNoSchedule
kubectl taint nodes worker-3 maintenance=true:NoExecute

# Remove taint (append -)
kubectl taint nodes worker-1 dedicated:NoSchedule-

# Common built-in taints:
# node-role.kubernetes.io/control-plane:NoSchedule  (control plane nodes)
# node.kubernetes.io/not-ready:NoExecute            (NotReady nodes)
# node.kubernetes.io/unreachable:NoExecute          (network partition)
# node.kubernetes.io/memory-pressure:NoSchedule     (memory pressure)
# node.kubernetes.io/disk-pressure:NoSchedule       (disk pressure)
```

```yaml
spec:
  tolerations:
  # Tolerate dedicated=gpu:NoSchedule (exact match)
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
  # Tolerate any taint with key "tier" regardless of value
  - key: "tier"
    operator: "Exists"
    effect: "PreferNoSchedule"
  # Tolerate node NotReady for 60s before eviction
  - key: "node.kubernetes.io/not-ready"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 60
```

| Effect | Behavior |
|--------|---------|
| NoSchedule | Pod won't be scheduled (existing pods stay) |
| PreferNoSchedule | Scheduler tries to avoid (soft) |
| NoExecute | Pod won't be scheduled AND existing pods are evicted |

### Topology Spread Constraints

Evenly spread pods across zones or nodes:

```yaml
spec:
  topologySpreadConstraints:
  - maxSkew: 1                    # max difference in pod count between zones
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule   # or ScheduleAnyway
    labelSelector:
      matchLabels:
        app: web
```

### Manual scheduling (nodeName)

```yaml
spec:
  nodeName: worker-2    # bypasses scheduler entirely
```

### Priority Classes

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "High priority workloads"
preemptionPolicy: PreemptLowerPriority  # can evict lower-priority pods
```

```yaml
spec:
  priorityClassName: high-priority
```

---

## 10. Pod Disruption Budgets

PDBs ensure a minimum number of pods remain available during voluntary disruptions (drain, rolling updates).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: production
spec:
  # Use minAvailable OR maxUnavailable, not both
  minAvailable: 2              # at least 2 pods must remain
  # maxUnavailable: 1          # at most 1 pod can be unavailable
  selector:
    matchLabels:
      app: web
```

```bash
kubectl get poddisruptionbudget -n production
kubectl describe pdb web-pdb -n production

# PDB is enforced during:
# kubectl drain <node>
# rolling updates
# cluster autoscaler scale-down
```

---

## 11. Horizontal Pod Autoscaler

HPA scales the number of replicas based on observed metrics (CPU, memory, custom).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70   # scale out when avg CPU > 70%
  - type: Resource
    resource:
      name: memory
      target:
        type: AverageValue
        averageValue: 200Mi
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # wait 5min before scaling down
    scaleUp:
      stabilizationWindowSeconds: 60
```

```bash
# Create HPA imperatively
kubectl autoscale deployment web-deployment \
  --min=2 --max=10 --cpu-percent=70 \
  -n production

# Check HPA status
kubectl get hpa -n production
kubectl describe hpa web-hpa -n production

# HPA requires metrics-server
kubectl top pods -n production
```

---

## 12. Practice Questions

---

**Q1.** Create a Deployment named `nginx-deploy` in namespace `web` with 3 replicas using image `nginx:1.26`. Then perform a rolling update to `nginx:1.27`. Verify the rollout and rollback if needed.

<details>
<summary>Solution</summary>

```bash
kubectl create deployment nginx-deploy --image=nginx:1.26 --replicas=3 -n web

# Update image
kubectl set image deployment/nginx-deploy nginx=nginx:1.27 -n web

# Monitor rollout
kubectl rollout status deployment/nginx-deploy -n web

# View history
kubectl rollout history deployment/nginx-deploy -n web

# Rollback if needed
kubectl rollout undo deployment/nginx-deploy -n web
```

</details>

---

**Q2.** Create a ConfigMap named `app-settings` with key `LOG_LEVEL=debug` and `MAX_RETRIES=5`. Mount it as environment variables in a pod named `app-pod` using image `busybox:1.35`.

<details>
<summary>Solution</summary>

```bash
kubectl create configmap app-settings \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=MAX_RETRIES=5
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "env; sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-settings
```

```bash
kubectl apply -f app-pod.yaml
kubectl exec app-pod -- env | grep -E 'LOG_LEVEL|MAX_RETRIES'
```

</details>

---

**Q3.** Create a DaemonSet named `log-agent` using image `fluentd:v1.16` that runs on all nodes including the control plane.

<details>
<summary>Solution</summary>

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
      containers:
      - name: fluentd
        image: fluentd:v1.16
```

```bash
kubectl apply -f log-agent.yaml
kubectl get ds log-agent
kubectl get pods -l app=log-agent -o wide   # verify running on all nodes
```

</details>

---

**Q4.** Configure a pod to only be scheduled on nodes with label `zone=eu-west` and prefer nodes with `ssd=true`. Ensure anti-affinity so no two pods with label `app=api` land on the same node.

<details>
<summary>Solution</summary>

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: zone
            operator: In
            values: ["eu-west"]
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: ssd
            operator: In
            values: ["true"]
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: api
        topologyKey: kubernetes.io/hostname
```

</details>

---

**Q5.** Taint node `worker-3` with `env=staging:NoSchedule`. Create a pod that tolerates this taint.

<details>
<summary>Solution</summary>

```bash
kubectl taint nodes worker-3 env=staging:NoSchedule
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: staging-pod
spec:
  tolerations:
  - key: "env"
    operator: "Equal"
    value: "staging"
    effect: "NoSchedule"
  containers:
  - name: app
    image: nginx:alpine
```

```bash
kubectl apply -f staging-pod.yaml
kubectl get pod staging-pod -o wide   # should land on worker-3
```

</details>

---

**Q6.** Create a CronJob named `cleanup` that runs every 6 hours using image `busybox:1.35` with command `["sh", "-c", "echo cleanup done"]`. Set `successfulJobsHistoryLimit=2` and `concurrencyPolicy=Forbid`.

<details>
<summary>Solution</summary>

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: cleanup
spec:
  schedule: "0 */6 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 2
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: cleanup
            image: busybox:1.35
            command: ["sh", "-c", "echo cleanup done"]
```

```bash
kubectl apply -f cleanup-cronjob.yaml
kubectl get cronjob cleanup
kubectl create job test-cleanup --from=cronjob/cleanup
kubectl get jobs
kubectl logs -l job-name=test-cleanup
```

</details>

---

> **DescomplicandoKubernetes references:**
> - day-2: Pods, EmptyDir, resource limits
> - day-3: Deployments, rolling updates, rollback
> - day-4: ReplicaSets, DaemonSets, probes
> - day-7: StatefulSets, Services
> - day-8: Secrets, ConfigMaps
>
> _Cross-reference: <https://github.com/triplom/DescomplicandoKubernetes/tree/main>_

---

_Next: [Storage](./storage.md) — 10% weight_
