# CKA Study Lab -- Certified Kubernetes Administrator

Deep-dive study lab for the **Certified Kubernetes Administrator (CKA)** exam (Kubernetes v1.34/v1.35).
Covers all five exam domains with comprehensive reference docs, hands-on labs, cheatsheets, and a 12-week study plan.

> **Track:** CNCF / Linux Foundation | **Prerequisite:** Linux CLI proficiency + basic container knowledge recommended

---

## Certification Overview

| Item | Detail |
|------|--------|
| **Exam Name** | Certified Kubernetes Administrator (CKA) |
| **Issued by** | Linux Foundation + CNCF |
| **Kubernetes Version** | v1.34 (curriculum v1.35 published) |
| **Format** | Online, proctored, performance-based (command line tasks) |
| **Duration** | 2 hours |
| **Tasks** | ~17 performance-based scenarios |
| **Cost** | USD $445 (exam only) |
| **Validity** | 2 years |
| **Retakes** | 1 free retake included |
| **Simulator** | 2 Killer.sh sessions (36h each) |
| **Documentation allowed** | kubernetes.io only (during exam) |
| **Curriculum PDF** | https://github.com/cncf/curriculum/blob/master/CKA_Curriculum_v1.35.pdf |

---

## Exam Domains & Weights

| Domain | Weight | Key Topics |
|--------|--------|------------|
| **Troubleshooting** | **30%** | Cluster/node debug, component health, logs, metrics, services |
| **Cluster Architecture, Installation & Configuration** | **25%** | RBAC, kubeadm, HA, etcd, upgrades, Helm, Kustomize, CRDs |
| **Services & Networking** | **20%** | Services, NetworkPolicy, Ingress, Gateway API, CoreDNS |
| **Workloads & Scheduling** | **15%** | Deployments, ConfigMaps, Secrets, autoscaling, affinity, taints |
| **Storage** | **10%** | PV, PVC, StorageClass, volume types, access modes, reclaim |

### Weight Visualization

```
Troubleshooting                    ██████████████████████████████ 30%
Cluster Architecture               █████████████████████████ 25%
Services & Networking              ████████████████████ 20%
Workloads & Scheduling             ███████████████ 15%
Storage                            ██████████ 10%
```

**Study priority:** Start with Troubleshooting (30%) and Cluster Architecture (25%) -- together they account for 55% of the exam.

---

## Girus Interactive Labs

[Girus](https://girus.io) is an open-source local lab platform by LINUXtips that provides guided, interactive Kubernetes exercises with in-browser terminals and automatic validation. Use Girus **before** each CKA lab as a warm-up.

### Girus Quick Start

```bash
# Check if Girus cluster is running
girus list clusters

# If not running, create it
girus create cluster

# Open the web interface
xdg-open http://localhost:8000

# List available Kubernetes labs
girus lab list | grep kubernetes
```

### Girus Lab → CKA Lab Mapping

| Girus Lab ID | Command to Start | CKA Lab Covered |
|-------------|-----------------|-----------------|
| `kubernetes-fundamentos` | `girus lab start kubernetes-fundamentos` | Lab 1, Lab 2 (cluster basics) |
| `kubernetes-deployments` | `girus lab start kubernetes-deployments` | Lab 7 (rolling updates, rollback) |
| `kubernetes-deployment` | `girus lab start kubernetes-deployment` | Lab 7 (deployment challenge) |
| `kubernetes-servicos-redes` | `girus lab start kubernetes-servicos-redes` | Lab 10 (services, DNS) |
| `kubernetes-configmaps-secrets` | `girus lab start kubernetes-configmaps-secrets` | Lab 8 (ConfigMaps, Secrets) |
| `kubernetes-cronjobs` | `girus lab start kubernetes-cronjobs` | Lab 9 (scheduling) |
| `kubernetes-exploracao-recursos` | `girus lab start kubernetes-exploracao-recursos` | Lab 13 (troubleshooting speed) |

> **Step-by-step Girus guides:** See [labs/girus-warmups.md](./labs/girus-warmups.md) for detailed exercises with expected outputs, validation checklists, and troubleshooting tips for each Girus lab.

---

## Tools Required

| Tool | Purpose | Install on Kali Linux |
|------|---------|-----------------------|
| `girus` | Interactive lab platform (warm-ups) | `curl -sSL girus.linuxtips.io \| bash` |
| `kubectl` | K8s CLI | `sudo apt install kubectl` |
| `kubeadm` | Cluster bootstrap | `sudo apt install kubeadm` |
| `kubelet` | Node agent | `sudo apt install kubelet` |
| `kind` | K8s in Docker (local clusters) | `go install sigs.k8s.io/kind@latest` or binary |
| `helm` | Package manager | `sudo apt install helm` |
| `kustomize` | Configuration management | `sudo apt install kustomize` |
| `etcdctl` | etcd CLI (backup/restore) | `sudo apt install etcd-client` |
| `crictl` | Container runtime interface | Download from github.com/kubernetes-sigs/cri-tools |
| `docker` | Container engine for kind | `sudo apt install docker.io` |
| `vim` / `nano` | YAML editing (exam) | Pre-installed |
| `jq` | JSON processing | `sudo apt install jq` |

---

## Your Learning Resources

| Resource | Type | Link |
|----------|------|------|
| Descomplicando o Kubernetes (LINUXtips) | Video course | https://linuxtips.io/treinamento/descomplicando-o-kubernetes/ |
| Descomplicando K8s Expert Mode | Advanced video | https://school.linuxtips.io/path-player?courseid=descomplicando-o-kubernetes-expert-mode |
| Your DescomplicandoKubernetes fork | Notes & exercises | https://github.com/triplom/DescomplicandoKubernetes |
| LinkedIn Learning CKA Cert Prep | Video course | https://www.linkedin.com/learning/certified-kubernetes-administrator-cka-cert-prep-25818035 |
| Coursera CKA Specialization (Pearson/Sander van Vugt) | 6-course series | https://www.coursera.org/specializations/certified-kubernetes-administrator |
| CKA Full Course for Beginners (YouTube) | Playlist | https://www.youtube.com/watch?v=6_gMoe7Ik8k&list=PLl4APkPHzsUUOkOv3i62UidrLmSB8DcGC |
| Practice Questions CKA 2026 (YouTube) | Playlist | https://www.youtube.com/watch?v=-6QTAhprvTo&list=PLkDZsCgo3Isr4NB5cmyqG7OZwYEx5XOjM |

---

## Quick Start

```bash
# Clone this repo
git clone https://github.com/triplom/cka-study-lab.git
cd cka-study-lab

# Install kind (Kubernetes in Docker) for local labs
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# Create a multi-node cluster for labs
cat > /tmp/kind-cka.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
kind create cluster --name cka-lab --config /tmp/kind-cka.yaml

# Verify cluster
kubectl cluster-info --context kind-cka-lab
kubectl get nodes

# Start with the study plan
cat study-plan/README.md
```

---

## Repository Structure

```
cka-study-lab/
├── README.md                              <-- You are here
│
├── study-plan/
│   └── README.md                          12-week deep-dive plan (daily breakdown)
│
├── exam-objectives/                       One deep-dive file per CKA domain
│   ├── cluster-architecture.md            25% -- RBAC, kubeadm, etcd, HA, Helm, Kustomize, CRDs
│   ├── troubleshooting.md                 30% -- Debug clusters/nodes/apps/services/networking
│   ├── services-networking.md             20% -- Services, NetworkPolicy, Ingress, Gateway API, CoreDNS
│   ├── workloads-scheduling.md            15% -- Deployments, scheduling, autoscaling, probes
│   └── storage.md                         10% -- PV, PVC, StorageClass, volume types
│
├── cheatsheets/                           Quick-reference cards
│   ├── kubectl-commands.md                Complete kubectl reference
│   ├── kubeadm-commands.md                kubeadm init/join/upgrade + etcdctl backup/restore
│   ├── yaml-templates.md                  Copy-paste YAML for every resource type
│   ├── networking-reference.md            CNI, CoreDNS, NetworkPolicy, Ingress, Gateway API
│   └── exam-tips-cka.md                   Time management, allowed docs, imperative shortcuts, traps
│
├── resources/
│   ├── courses.md                         All courses and learning resources (including yours)
│   ├── official.md                        kubernetes.io docs mapped per domain
│   └── practice-tests.md                  35+ self-assessment questions + 40+ task checklist
│
├── labs/
│   └── README.md                          12 hands-on labs (all runnable on Kali with kind)
│
├── .github/
│   └── workflows/
│       └── markdown-lint.yml              CI: lints all *.md on push/PR
└── .markdownlint.json                     Markdown lint configuration
```

---

## Recommended Study Order

Study in weight order -- focus heaviest domains first:

1. **Troubleshooting (30%)** -- [exam-objectives/troubleshooting.md](./exam-objectives/troubleshooting.md) | Labs 10, 11, 12
2. **Cluster Architecture (25%)** -- [exam-objectives/cluster-architecture.md](./exam-objectives/cluster-architecture.md) | Labs 1, 2, 3, 4, 5
3. **Services & Networking (20%)** -- [exam-objectives/services-networking.md](./exam-objectives/services-networking.md) | Labs 8, 9
4. **Workloads & Scheduling (15%)** -- [exam-objectives/workloads-scheduling.md](./exam-objectives/workloads-scheduling.md) | Labs 6, 7
5. **Storage (10%)** -- [exam-objectives/storage.md](./exam-objectives/storage.md) | Lab 10

---

## Related Projects

| Project | Relationship |
|---------|-------------|
| [lpic3-study-lab](https://github.com/triplom/lpic3-study-lab) | **Strongest overlap** — LPIC-3 305 Virtualization & Containerization (Docker, KVM, LXC) and LPIC-OT 701 DevOps (Kubernetes, Helm, Prometheus) cover much of the same ground as CKA. Study 305/701 alongside or before CKA for double coverage. |
| [kali-hacking-lab](https://github.com/triplom/kali-hacking-lab) | **Security perspective** — CKA NetworkPolicy and RBAC are the defender side of attack surfaces explored in the hacking lab; understanding both gives a complete picture of cluster security |
| [LearningGamification](https://github.com/triplom/LearningGamification) | **Deployment target** — Canton (DAML's ledger runtime) and the Educhain platform can be deployed on Kubernetes; this lab provides the cluster skills to run it in production |
| [python_learning](https://github.com/triplom/python_learning) | **Scripting & automation** — Python is used for Kubernetes automation (`kubernetes` client library, custom controllers); Module 07 (Advanced Python) and Module 05 (OOP) are most relevant |

---

## DescomplicandoKubernetes Cross-Reference

Your LinuxTips course (github.com/triplom/DescomplicandoKubernetes) maps to CKA domains as follows:

| Day | Topic | CKA Domain |
|-----|-------|------------|
| day-1 | K8s architecture, kubectl, Kind/Minikube | Cluster Architecture |
| day-2 | Pods, volumes (EmptyDir), resource limits | Workloads |
| day-3 | Deployments, rolling updates, rollback | Workloads |
| day-4 | ReplicaSets, DaemonSets, Probes | Workloads |
| day-5 | Cluster installation with kubeadm, CNI | Cluster Architecture |
| day-6 | Storage: EmptyDir, StorageClass, PV, PVC | Storage |
| day-7 | StatefulSets, Services (all types), Endpoints | Services & Networking |
| day-8 | Secrets, ConfigMaps | Workloads |
| day-9 | Ingress, Ingress Controllers | Services & Networking |
| day-10 | Ingress TLS, cert-manager, Labels, Annotations | Services & Networking |
| day-11+ | Advanced topics, RBAC, monitoring | Cluster Architecture / Troubleshooting |
