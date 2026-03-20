# Practice Tests & Mock Exams

Resources for CKA exam simulation and practice.

---

## Killer.sh (Included with Registration)

The gold-standard CKA simulator. Harder than the real exam on purpose.

- **Access:** Linux Foundation portal after CKA registration
- **Sessions:** 2 sessions × 36 hours each
- **Difficulty:** Harder than real exam (pass Killer.sh → very likely to pass CKA)
- **Session 1:** Use in weeks 9-10 (identify gaps)
- **Session 2:** Use in week 11-12 (final calibration, 1 week before exam)

**Key practice habit:** After each Killer.sh session, review EVERY task — both ones you got right
and wrong. Read the official solution explanation even if you answered correctly.

---

## Free Practice Resources

### KodeKloud CKA Practice Tests

Interactive browser-based labs with immediate feedback. No local cluster needed.

- **URL:** <https://kodekloud.com/courses/certified-kubernetes-administrator-cka/>
- Covers all 5 domains with progressive difficulty
- Lightning labs and mock exams included

### Certified Kubernetes Practice (GitHub)

Community-maintained practice questions with solutions.

- **URL:** <https://github.com/dgkanatsios/CKAD-exercises>
  (CKAD-focused but exercises overlap significantly with CKA)
- **URL:** <https://github.com/walidshaari/Kubernetes-Certified-Administrator>
  (CKA-specific resource list)

### Kubernetes the Hard Way

Build a cluster from scratch without kubeadm — deep understanding of components.

- **URL:** <https://github.com/kelseyhightower/kubernetes-the-hard-way>
- **Recommendation:** Do this ONCE during weeks 3-4 for deep understanding.
  Not required for the exam but gives excellent intuition for troubleshooting.

---

## Practice Question Bank

Work through these every week. Time yourself — aim for under 6 minutes per task.

### Cluster Architecture (25%)

| Task | Target Time |
|------|------------|
| Bootstrap cluster with kubeadm | 8 min |
| Back up and restore etcd | 6 min |
| Create CSR-based user with RBAC | 8 min |
| Upgrade cluster (1 control plane, 1 worker) | 10 min |
| Install Helm chart with custom values | 4 min |
| Apply a Kustomize overlay | 5 min |
| Create Role, ClusterRole, RoleBinding | 5 min |
| Create ServiceAccount with permissions | 5 min |

### Troubleshooting (30%)

| Task | Target Time |
|------|------------|
| Fix CrashLoopBackOff pod | 5 min |
| Fix Pending pod (scheduling issue) | 5 min |
| Restore NotReady node | 6 min |
| Fix service with empty endpoints | 4 min |
| Fix broken scheduler (wrong kubeconfig path) | 5 min |
| Fix broken etcd | 8 min |
| Debug image pull failure | 4 min |
| Fix RBAC Forbidden error | 5 min |

### Services & Networking (20%)

| Task | Target Time |
|------|------------|
| Create ClusterIP, NodePort, LoadBalancer services | 4 min |
| Create Ingress with path routing | 5 min |
| Create TLS Ingress | 6 min |
| Create NetworkPolicy (deny all + allow specific) | 6 min |
| Debug DNS failure | 5 min |
| Debug service → pod routing | 5 min |

### Workloads & Scheduling (15%)

| Task | Target Time |
|------|------------|
| Create Deployment + rolling update + rollback | 5 min |
| Create DaemonSet on all nodes | 4 min |
| Create StatefulSet with PVC | 6 min |
| Create CronJob | 4 min |
| Configure node affinity + anti-affinity | 5 min |
| Taint node + create tolerating pod | 4 min |
| Mount ConfigMap and Secret in pod | 5 min |
| Configure HPA | 4 min |

### Storage (10%)

| Task | Target Time |
|------|------------|
| Create PV + PVC + pod using PVC | 6 min |
| Create StorageClass + dynamic PVC | 5 min |
| Expand PVC | 4 min |
| Debug stuck Pending PVC | 5 min |

---

## Self-Assessment Schedule

| Week | Activity | Goal |
|------|----------|------|
| Week 4 | Complete 10 practice tasks timed | Baseline assessment |
| Week 6 | KodeKloud mock exam 1 | Identify weak domains |
| Week 8 | KodeKloud mock exam 2 | Confirm improvement |
| Week 9 | Killer.sh session 1 | Full exam simulation |
| Week 10 | Review Killer.sh, re-do all failed tasks | Close gaps |
| Week 11 | Killer.sh session 2 | Final calibration |
| Week 12 | Light review only — no new content | Rest + confidence |

---

## Practice Tips

- **Always use a timer** — CKA is time-pressured
- **Practice with real resources:** use Kind cluster, not a browser simulator only
- **Simulate exam conditions:** close all docs tabs, set a 2-hour timer, no interruptions
- **Score yourself honestly:** partial completion counts but verify the task is fully done
- **Focus on troubleshooting first:** 30% weight means it appears most often
- **Learn keyboard shortcuts for vim:** saves 30+ seconds per task
