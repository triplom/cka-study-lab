# Courses & Learning Resources

Curated courses and learning paths for CKA preparation, with focus on resources you already own.

---

## Your Existing Resources (Start Here)

### 1. LinuxTips — Descomplicando o Kubernetes

**URL:** <https://linuxtips.io/treinamento/descomplicando-o-kubernetes/>

The most comprehensive Portuguese-language Kubernetes course. Covers everything from basics to advanced
production topics. Your fork contains day-1 through day-19+.

**Your fork:** <https://github.com/triplom/DescomplicandoKubernetes/tree/main>

| Day | Topic | CKA Domain |
|-----|-------|-----------|
| day-1 | K8s architecture, kubectl, Kind/Minikube | Cluster Architecture |
| day-2 | Pods, EmptyDir, resource limits | Workloads |
| day-3 | Deployments, rolling updates, rollback | Workloads |
| day-4 | ReplicaSets, DaemonSets, Probes | Workloads |
| day-5 | kubeadm install, CNI | Cluster Architecture |
| day-6 | Storage: EmptyDir, StorageClass, PV, PVC | Storage |
| day-7 | StatefulSets, Services, Endpoints | Services & Networking |
| day-8 | Secrets, ConfigMaps | Workloads |
| day-9 | Ingress, Ingress Controllers | Services & Networking |
| day-10 | Ingress TLS, cert-manager, Labels | Services & Networking |
| day-11+ | RBAC, monitoring, advanced topics | Cluster Architecture / Troubleshooting |

**How to use:** Read each day's content before the corresponding week in the 12-week study plan.
Run all examples in your local Kind cluster.

---

### 2. LinuxTips — Expert Mode

**URL:** <https://school.linuxtips.io/path-player?courseid=descomplicando-o-kubernetes-expert-mode>

Advanced follow-up to the base course. Covers production patterns, eBPF, service mesh, GitOps, and
advanced troubleshooting scenarios highly relevant to the CKA.

---

### 3. LinkedIn Learning — CKA Cert Prep

**URL:** <https://www.linkedin.com/learning/certified-kubernetes-administrator-cka-cert-prep-25818035>

Focused exam prep course. Good for reviewing specific CKA domains and understanding the exam format.

**Best use:** Use this as a review/gap-fill resource in weeks 9-10 of the study plan.

---

### 4. Coursera — CKA Specialization (Pearson/Sander van Vugt)

**URL:** <https://www.coursera.org/specializations/certified-kubernetes-administrator>

6-course specialization by Sander van Vugt. Comprehensive, structured, intermediate level. Covers all
5 CKA domains with hands-on labs.

**Best use:** Follow the specialization structure in parallel with the study plan. Complete at least
3-4 courses before attempting mock exams.

---

## YouTube Resources

### CKA Full Course (2024/2025)

**Playlist:** <https://www.youtube.com/watch?v=6_gMoe7Ik8k&list=PLl4APkPHzsUUOkOv3i62UidrLmSB8DcGC>

Full-length free CKA course on YouTube. Good for visual learners and exam walk-throughs.

### Practice Questions 2026

**Playlist:** <https://www.youtube.com/watch?v=-6QTAhprvTo&list=PLkDZsCgo3Isr4NB5cmyqG7OZwYEx5XOjM>

2026 CKA practice questions with step-by-step solutions. Essential for exam simulation in weeks 10-12.

---

## Recommended Study Order

| Week | Primary Resource | Secondary |
|------|-----------------|-----------|
| 1-2 | DescomplicandoKubernetes day-1 to day-5 | Coursera courses 1-2 |
| 3-4 | DescomplicandoKubernetes day-6 to day-10 | Coursera courses 3-4 |
| 5-6 | DescomplicandoKubernetes day-11+ | LinkedIn Learning |
| 7-8 | LinuxTips Expert Mode | YouTube full course |
| 9-10 | Practice questions playlist | Killer.sh sessions |
| 11-12 | Mock exams + review | All resources as reference |
