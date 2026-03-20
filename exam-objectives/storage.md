# Storage

**CKA Exam Weight: 10%**

This domain covers how Kubernetes manages persistent data through Volumes, PersistentVolumes,
PersistentVolumeClaims, StorageClasses, and dynamic provisioning.

---

## Table of Contents

1. [Volume Types Overview](#1-volume-types-overview)
2. [PersistentVolumes (PV)](#2-persistentvolumes-pv)
3. [PersistentVolumeClaims (PVC)](#3-persistentvolumeclaims-pvc)
4. [StorageClasses and Dynamic Provisioning](#4-storageclasses-and-dynamic-provisioning)
5. [Access Modes](#5-access-modes)
6. [Reclaim Policies](#6-reclaim-policies)
7. [Volume Expansion](#7-volume-expansion)
8. [CSI Drivers](#8-csi-drivers)
9. [StatefulSet Storage](#9-statefulset-storage)
10. [Practice Questions](#10-practice-questions)

> **DescomplicandoKubernetes cross-references:** day-6 (EmptyDir, StorageClass, PV, PVC)

---

## 1. Volume Types Overview

| Volume Type | Lifecycle | Use Case |
|-------------|-----------|---------|
| `emptyDir` | Pod lifetime | Shared scratch space between containers |
| `hostPath` | Node lifetime | Access node files; testing only |
| `configMap` | Pod lifetime | Mount ConfigMap keys as files |
| `secret` | Pod lifetime | Mount Secret keys as files |
| `persistentVolumeClaim` | Independent | Persistent data across pod restarts |
| `nfs` | Manual | NFS shared storage |
| `projected` | Pod lifetime | Combine multiple sources into one dir |
| `csi` | Varies | CSI driver-backed storage |

### emptyDir

Created when pod starts, deleted when pod is deleted. Survives container restarts within the pod.

```yaml
volumes:
- name: cache-vol
  emptyDir: {}

# With size limit
- name: cache-vol
  emptyDir:
    sizeLimit: 500Mi

# Memory-backed (tmpfs) — counts against container memory limit
- name: cache-vol
  emptyDir:
    medium: Memory
```

### hostPath

Mounts a file or directory from the host node. **Risk:** pods become node-specific.

```yaml
volumes:
- name: log-vol
  hostPath:
    path: /var/log/myapp
    type: DirectoryOrCreate    # Directory | File | DirectoryOrCreate | FileOrCreate | Socket | BlockDevice
```

### projected

Combine multiple volume sources into a single mount point:

```yaml
volumes:
- name: combined
  projected:
    sources:
    - configMap:
        name: app-config
    - secret:
        name: db-secret
    - serviceAccountToken:
        path: token
        expirationSeconds: 3600
```

---

## 2. PersistentVolumes (PV)

A PersistentVolume is a piece of storage in the cluster, provisioned by an admin (static) or dynamically via a StorageClass.

```
Admin creates PV → User creates PVC → K8s binds PVC to PV → Pod uses PVC
```

### Static PV (NFS example)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-01
  labels:
    type: nfs
    env: production
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem      # Filesystem | Block
  accessModes:
  - ReadWriteMany             # NFS supports multiple writers
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""         # empty = no StorageClass (manual binding)
  nfs:
    server: 10.0.0.50
    path: /exports/data
```

### Static PV (hostPath — for local testing)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-local-01
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: manual
  hostPath:
    path: /tmp/pv-data
    type: DirectoryOrCreate
```

### PV status lifecycle

```
Available → Bound → Released → (Retained/Recycled/Deleted)
```

| Status | Meaning |
|--------|---------|
| Available | PV exists but no PVC bound to it |
| Bound | PV is bound to a PVC |
| Released | PVC deleted, but PV not yet reclaimed |
| Failed | Reclaim failed |

---

## 3. PersistentVolumeClaims (PVC)

A PVC is a request for storage by a user. It binds to a matching PV.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-pvc
  namespace: production
spec:
  accessModes:
  - ReadWriteOnce
  volumeMode: Filesystem
  storageClassName: manual      # must match PV's storageClassName
  resources:
    requests:
      storage: 5Gi
  selector:                     # optional: select specific PV by label
    matchLabels:
      env: production
```

### Using a PVC in a pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: data-pod
  namespace: production
spec:
  containers:
  - name: app
    image: nginx:alpine
    volumeMounts:
    - name: data
      mountPath: /var/data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data-pvc    # reference PVC name
      readOnly: false
```

### PVC commands

```bash
# List PVCs
kubectl get pvc -n production
kubectl get pvc -A

# Describe a PVC (check binding status)
kubectl describe pvc app-data-pvc -n production

# List PVs
kubectl get pv

# Check what PVC is bound to which PV
kubectl get pvc app-data-pvc -n production -o yaml | grep volumeName

# Check PV binding details
kubectl describe pv pv-local-01

# Delete PVC (PV reclaim policy determines what happens to the PV)
kubectl delete pvc app-data-pvc -n production
```

### PVC binding rules

A PVC binds to a PV when ALL of these match:

1. **Access modes** — PVC access modes must be a subset of PV's
2. **StorageClassName** — must match (or both empty)
3. **Capacity** — PV capacity must be ≥ PVC request
4. **Selector** — if PVC has a selector, PV labels must match

---

## 4. StorageClasses and Dynamic Provisioning

StorageClasses allow dynamic provisioning — the PV is automatically created when a PVC is made.

```
PVC (with storageClassName) → StorageClass provisioner → Creates PV automatically
```

### StorageClass example

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"  # default SC for unspecified PVCs
provisioner: kubernetes.io/aws-ebs      # cloud provider driver
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
reclaimPolicy: Delete                   # Delete | Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer # Immediate | WaitForFirstConsumer
```

### StorageClass for local (kind/testing)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner   # static provisioning only
volumeBindingMode: WaitForFirstConsumer
```

### Dynamic PVC (references StorageClass)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
  namespace: production
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd     # triggers dynamic provisioning
  resources:
    requests:
      storage: 20Gi
```

### Common StorageClass provisioners

| Provisioner | Platform |
|-------------|---------|
| `kubernetes.io/aws-ebs` | AWS EBS |
| `kubernetes.io/gce-pd` | GCP Persistent Disk |
| `kubernetes.io/azure-disk` | Azure Disk |
| `disk.csi.azure.com` | Azure Disk (CSI) |
| `ebs.csi.aws.com` | AWS EBS (CSI) |
| `pd.csi.storage.gke.io` | GCP (CSI) |
| `rancher.io/local-path` | Local path (k3s default) |
| `docker.io/hostpath` | kind/Docker Desktop |
| `kubernetes.io/no-provisioner` | Static only |

```bash
# List storage classes
kubectl get storageclass
kubectl get sc

# Get default storage class
kubectl get sc -o jsonpath='{range .items[?(@.metadata.annotations.storageclass\.kubernetes\.io/is-default-class=="true")]}{.metadata.name}{"\n"}{end}'

# Set a StorageClass as default
kubectl patch storageclass fast-ssd \
  -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# Remove default annotation from old default SC
kubectl patch storageclass old-default \
  -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
```

---

## 5. Access Modes

| Mode | Short | Meaning | Typical Storage |
|------|-------|---------|----------------|
| ReadWriteOnce | RWO | R/W by one node at a time | EBS, Azure Disk, local disk |
| ReadOnlyMany | ROX | Read-only by many nodes | NFS (read-only) |
| ReadWriteMany | RWX | R/W by many nodes simultaneously | NFS, CephFS, Azure Files |
| ReadWriteOncePod | RWOP | R/W by one pod only (K8s 1.22+) | EBS (strict) |

> **Note:** Access modes constrain at the node level (not pod level, except RWOP). A RWO volume can still be used by multiple pods if they're all on the same node.

---

## 6. Reclaim Policies

What happens to the PV when its PVC is deleted:

| Policy | Behavior |
|--------|---------|
| Retain | PV is kept in Released state — admin must manually reclaim |
| Delete | PV and underlying storage are deleted automatically |
| Recycle | (deprecated) Basic scrub (`rm -rf /volume/*`) and make available |

### Manually reclaiming a Retained PV

```bash
# 1. PVC is deleted, PV is in Released state
kubectl get pv pv-nfs-01
# STATUS: Released

# 2. Remove the claimRef from the PV to make it Available again
kubectl patch pv pv-nfs-01 \
  -p '{"spec":{"claimRef": null}}'

# 3. PV status returns to Available
kubectl get pv pv-nfs-01
# STATUS: Available
```

---

## 7. Volume Expansion

Expand a PVC's size (requires `allowVolumeExpansion: true` in StorageClass).

```bash
# Edit the PVC to request more storage
kubectl edit pvc app-data-pvc -n production
# Change: storage: 5Gi → storage: 20Gi

# OR patch it
kubectl patch pvc app-data-pvc -n production \
  -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'

# Monitor expansion
kubectl describe pvc app-data-pvc -n production
# Conditions:
#   Type: FileSystemResizePending  (waiting for pod restart to expand FS)

# Expansion completes after pod restart (for most drivers)
kubectl delete pod <pod-using-pvc>
```

---

## 8. CSI Drivers

The Container Storage Interface (CSI) is the standard for integrating external storage systems.

```bash
# List installed CSI drivers
kubectl get csidrivers

# List CSI nodes (per-node capabilities)
kubectl get csinodes

# Get details of a CSI driver
kubectl describe csidriver ebs.csi.aws.com

# Check CSI driver pods (usually in kube-system)
kubectl get pods -n kube-system | grep csi
```

### VolumeSnapshot (CSI feature)

```yaml
# First: install VolumeSnapshot CRDs
# kubectl apply -f https://raw.githubusercontent.com/kubernetes-csi/external-snapshotter/...

# VolumeSnapshotClass
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: csi-aws-vsc
driver: ebs.csi.aws.com
deletionPolicy: Delete

# Take a snapshot
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: pvc-snapshot
  namespace: production
spec:
  volumeSnapshotClassName: csi-aws-vsc
  source:
    persistentVolumeClaimName: app-data-pvc

# Restore from snapshot
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: restored-pvc
  namespace: production
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 20Gi
  dataSource:
    name: pvc-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
```

---

## 9. StatefulSet Storage

Each StatefulSet pod gets its own PVC created from the `volumeClaimTemplates`. The PVC naming pattern is:
`<template-name>-<statefulset-name>-<ordinal>`

```yaml
# For StatefulSet "mysql" with volumeClaimTemplate named "data":
# mysql-0 → data-mysql-0
# mysql-1 → data-mysql-1
# mysql-2 → data-mysql-2
```

```bash
# View PVCs created by a StatefulSet
kubectl get pvc -n data -l app=mysql

# PVCs are NOT deleted when StatefulSet is deleted — must be deleted manually
kubectl delete pvc data-mysql-0 data-mysql-1 data-mysql-2 -n data
```

---

## 10. Practice Questions

---

**Q1.** Create a PersistentVolume named `pv-data` with `5Gi` capacity, `ReadWriteOnce` access mode, `Retain` reclaim policy, StorageClass `manual`, using `hostPath` at `/mnt/data`. Then create a PVC named `pvc-data` in namespace `storage-test` that binds to it.

<details>
<summary>Solution</summary>

```yaml
# PV
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-data
spec:
  capacity:
    storage: 5Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
```

```yaml
# PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-data
  namespace: storage-test
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 5Gi
```

```bash
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
kubectl get pv pv-data
kubectl get pvc pvc-data -n storage-test
# PVC status should be Bound
```

</details>

---

**Q2.** Create a pod named `data-app` in namespace `storage-test` that uses the PVC `pvc-data`, mounting it at `/app/data`. Write a file to the volume.

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: data-app
  namespace: storage-test
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ["sh", "-c", "echo 'hello storage' > /app/data/test.txt && sleep 3600"]
    volumeMounts:
    - name: storage
      mountPath: /app/data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: pvc-data
```

```bash
kubectl apply -f data-app.yaml
kubectl exec data-app -n storage-test -- cat /app/data/test.txt
```

</details>

---

**Q3.** A PVC `logs-pvc` is stuck in Pending. Diagnose and fix.

<details>
<summary>Solution</summary>

```bash
kubectl describe pvc logs-pvc -n <namespace>
# Look at Events section

# Possible causes:
# 1. No matching PV (wrong storageClassName, capacity, or access mode)
#    → Create a matching PV or fix the PVC spec

# 2. StorageClass doesn't exist
kubectl get storageclass
#    → Create the StorageClass or change PVC to use existing one

# 3. Dynamic provisioner not running
kubectl get pods -n kube-system | grep provisioner
#    → Install provisioner

# Fix example: PVC requesting RWX but only RWO PV available
kubectl edit pvc logs-pvc
# Change accessModes: [ReadWriteMany] → [ReadWriteOnce]
```

</details>

---

**Q4.** Create a StorageClass named `local-sc` using `no-provisioner` with `WaitForFirstConsumer` binding mode. Create a matching PV and PVC, then deploy a pod that uses it.

<details>
<summary>Solution</summary>

```yaml
# StorageClass
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-sc
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

```yaml
# PV
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 2Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-sc
  local:
    path: /mnt/local-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - worker-1
```

```yaml
# PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: local-sc
  resources:
    requests:
      storage: 2Gi
```

```bash
kubectl apply -f sc.yaml -f pv.yaml -f pvc.yaml
# PVC stays Pending until a pod is scheduled (WaitForFirstConsumer)

kubectl run local-app --image=busybox:1.35 \
  --dry-run=client -o yaml -- sleep 3600 > pod.yaml
# Add volume and volumeMount to pod.yaml, then:
kubectl apply -f pod.yaml
kubectl get pvc local-pvc   # should be Bound now
```

</details>

---

**Q5.** Expand PVC `app-pvc` in namespace `production` from `5Gi` to `10Gi`. Verify expansion succeeds.

<details>
<summary>Solution</summary>

```bash
# First verify StorageClass supports expansion
kubectl get sc $(kubectl get pvc app-pvc -n production -o jsonpath='{.spec.storageClassName}') \
  -o jsonpath='{.allowVolumeExpansion}'
# Must be true

# Patch the PVC
kubectl patch pvc app-pvc -n production \
  -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}'

# Monitor
kubectl describe pvc app-pvc -n production
# Look for: Conditions: FileSystemResizePending

# Restart pod to complete filesystem resize
kubectl delete pod <pod-using-app-pvc> -n production

# Verify
kubectl get pvc app-pvc -n production
# CAPACITY should show 10Gi
```

</details>

---

> **DescomplicandoKubernetes references:**
> - day-6: EmptyDir, StorageClass, PersistentVolumes, PersistentVolumeClaims
>
> _Cross-reference: <https://github.com/triplom/DescomplicandoKubernetes/tree/main>_

---

_All exam objective files complete. See [cheatsheets/](../cheatsheets/) for quick reference._
