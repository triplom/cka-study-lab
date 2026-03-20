# kubectl Commands Cheatsheet

Quick reference for all `kubectl` commands you need on the CKA exam.

> **Exam tip:** Set up aliases immediately when the exam starts:
> ```bash
> alias k=kubectl
> export do='--dry-run=client -o yaml'
> export now='--grace-period=0 --force'
> ```

---

## Table of Contents

1. [Cluster Info](#1-cluster-info)
2. [Pods](#2-pods)
3. [Deployments](#3-deployments)
4. [Services](#4-services)
5. [ConfigMaps and Secrets](#5-configmaps-and-secrets)
6. [Namespaces](#6-namespaces)
7. [Nodes](#7-nodes)
8. [Storage](#8-storage)
9. [RBAC](#9-rbac)
10. [Logs and Debugging](#10-logs-and-debugging)
11. [Resource Management](#11-resource-management)
12. [Output Formats](#12-output-formats)
13. [JSONPath and Labels](#13-jsonpath-and-labels)

---

## 1. Cluster Info

```bash
kubectl cluster-info
kubectl version --short
kubectl get nodes -o wide
kubectl get componentstatuses
kubectl api-resources                    # all resource types + short names
kubectl api-resources --namespaced=true
kubectl api-versions                     # all API versions
kubectl explain pod                      # resource field documentation
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy
kubectl config view                      # show kubeconfig
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <name>
kubectl config set-context --current --namespace=production
```

---

## 2. Pods

```bash
# Get / list
kubectl get pods
kubectl get pods -n <namespace>
kubectl get pods -A                       # all namespaces
kubectl get pods -o wide                  # show IP, node
kubectl get pods --show-labels
kubectl get pods -l app=web               # filter by label
kubectl get pods --field-selector=status.phase=Running
kubectl get pods -w                       # watch in real time

# Create
kubectl run nginx --image=nginx:1.27
kubectl run nginx --image=nginx:1.27 -n production
kubectl run nginx --image=nginx:1.27 --labels="app=web,env=prod"
kubectl run nginx --image=nginx:1.27 --port=80
kubectl run nginx --image=nginx:1.27 --env="ENV=prod" --env="LOG=info"
kubectl run nginx --image=nginx:1.27 --restart=Never          # bare pod, no deployment
kubectl run nginx --image=nginx:1.27 --restart=OnFailure      # Job-like

# Dry-run (generate YAML)
kubectl run nginx --image=nginx:1.27 --dry-run=client -o yaml
kubectl run nginx --image=nginx:1.27 $do                      # using alias

# Interactive / ephemeral
kubectl run tmp --image=busybox:1.35 --restart=Never -it --rm -- /bin/sh
kubectl run tmp --image=nicolaka/netshoot --restart=Never -it --rm -- bash

# Describe / inspect
kubectl describe pod <pod> -n <namespace>
kubectl get pod <pod> -o yaml
kubectl get pod <pod> -o json

# Execute
kubectl exec -it <pod> -- /bin/sh
kubectl exec -it <pod> -c <container> -- /bin/bash
kubectl exec <pod> -- env
kubectl exec <pod> -- cat /etc/nginx/nginx.conf

# Copy
kubectl cp <pod>:/etc/config ./config
kubectl cp ./file.txt <pod>:/tmp/file.txt

# Port-forward
kubectl port-forward pod/<pod> 8080:80
kubectl port-forward svc/<svc> 8080:80

# Delete
kubectl delete pod <pod>
kubectl delete pod <pod> --grace-period=0 --force   # immediate
kubectl delete pod <pod> $now                        # using alias

# Edit
kubectl edit pod <pod>

# Labels and annotations
kubectl label pod <pod> env=production
kubectl label pod <pod> env-                          # remove label
kubectl annotate pod <pod> description="my pod"
```

---

## 3. Deployments

```bash
# Create
kubectl create deployment web --image=nginx:1.27
kubectl create deployment web --image=nginx:1.27 --replicas=3
kubectl create deployment web --image=nginx:1.27 --replicas=3 -n production $do

# Scale
kubectl scale deployment web --replicas=5
kubectl scale deployment web --replicas=0 -n production    # stop all pods

# Update image (rolling update)
kubectl set image deployment/web web=nginx:1.28
kubectl set image deployment/web web=nginx:1.28 --record   # deprecated, use annotate

# Annotate for history
kubectl annotate deployment web kubernetes.io/change-cause="upgrade nginx"

# Rollout
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout undo deployment/web --to-revision=2
kubectl rollout pause deployment/web
kubectl rollout resume deployment/web
kubectl rollout restart deployment/web                      # triggers rolling update

# Resource on Deployment
kubectl set resources deployment web \
  --containers=web \
  --requests=cpu=100m,memory=128Mi \
  --limits=cpu=500m,memory=256Mi

# Autoscale
kubectl autoscale deployment web --min=2 --max=10 --cpu-percent=70

# Get / delete
kubectl get deployment -A
kubectl get deployment web -o yaml
kubectl delete deployment web
```

---

## 4. Services

```bash
# Create / expose
kubectl create service clusterip my-svc --tcp=80:8080
kubectl create service nodeport my-svc --tcp=80:8080 --node-port=30080
kubectl expose deployment web --port=80 --target-port=8080 --name=web-svc
kubectl expose deployment web --type=NodePort --port=80 --name=web-np
kubectl expose pod nginx --port=80 --target-port=80

# Get / describe
kubectl get svc -A
kubectl get svc web-svc -o yaml
kubectl describe svc web-svc
kubectl get endpoints web-svc         # check if pods are matched

# Delete
kubectl delete svc web-svc
```

---

## 5. ConfigMaps and Secrets

```bash
# ConfigMap
kubectl create configmap app-config --from-literal=key=value
kubectl create configmap app-config --from-literal=LOG=info --from-literal=ENV=prod
kubectl create configmap app-config --from-file=config.ini
kubectl create configmap app-config --from-env-file=.env
kubectl get configmap -n <namespace>
kubectl describe configmap app-config
kubectl edit configmap app-config
kubectl delete configmap app-config

# Secret (Opaque)
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=supersecret
kubectl create secret generic db-secret --from-file=./credentials/

# Secret (TLS)
kubectl create secret tls tls-secret --cert=tls.crt --key=tls.key

# Secret (Docker registry)
kubectl create secret docker-registry regcred \
  --docker-server=registry.io \
  --docker-username=user \
  --docker-password=pass

# View / decode
kubectl get secrets -n production
kubectl describe secret db-secret
kubectl get secret db-secret -o yaml
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
```

---

## 6. Namespaces

```bash
kubectl get namespaces
kubectl create namespace staging
kubectl delete namespace staging

# Set default namespace for session
kubectl config set-context --current --namespace=production

# Run command in specific namespace
kubectl get pods -n kube-system
kubectl get pods --all-namespaces        # or -A
```

---

## 7. Nodes

```bash
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node <node>
kubectl top nodes

# Labels
kubectl label node worker-1 disktype=ssd
kubectl label node worker-1 disktype-              # remove

# Taint
kubectl taint nodes worker-1 key=value:NoSchedule
kubectl taint nodes worker-1 key:NoSchedule-       # remove

# Cordon / drain / uncordon
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
```

---

## 8. Storage

```bash
# PV / PVC
kubectl get pv
kubectl get pvc -A
kubectl get pvc -n production
kubectl describe pv <pv-name>
kubectl describe pvc <pvc-name> -n production
kubectl delete pvc <pvc-name> -n production
kubectl patch pv <pv> -p '{"spec":{"claimRef": null}}'  # release PV

# StorageClass
kubectl get storageclass
kubectl get sc
kubectl describe sc fast-ssd

# PVC expansion
kubectl patch pvc <pvc> -n <ns> \
  -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'
```

---

## 9. RBAC

```bash
# Role / ClusterRole
kubectl create role pod-reader \
  --verb=get,list,watch --resource=pods -n production
kubectl create clusterrole node-viewer \
  --verb=get,list,watch --resource=nodes
kubectl get roles -n production
kubectl get clusterroles
kubectl describe role pod-reader -n production

# RoleBinding / ClusterRoleBinding
kubectl create rolebinding user-pod-reader \
  --role=pod-reader --user=jane -n production
kubectl create rolebinding sa-pod-reader \
  --role=pod-reader --serviceaccount=production:my-sa -n production
kubectl create clusterrolebinding user-node-viewer \
  --clusterrole=node-viewer --user=jane
kubectl get rolebindings -n production
kubectl get clusterrolebindings

# ServiceAccount
kubectl create serviceaccount my-sa -n production
kubectl get serviceaccounts -n production

# Check permissions
kubectl auth can-i list pods -n production --as=jane
kubectl auth can-i create deployments --as=system:serviceaccount:ci:cicd-sa -n ci
kubectl auth can-i --list -n production --as=jane
```

---

## 10. Logs and Debugging

```bash
# Logs
kubectl logs <pod>
kubectl logs <pod> -c <container>            # multi-container
kubectl logs <pod> --previous                # previous instance
kubectl logs <pod> -p                        # same as --previous
kubectl logs <pod> -f                        # follow (tail)
kubectl logs <pod> --tail=100
kubectl logs <pod> --since=1h
kubectl logs <pod> --timestamps
kubectl logs -l app=web -n production        # logs from all pods with label

# Events
kubectl get events -n production
kubectl get events -A --sort-by='.lastTimestamp'
kubectl get events --field-selector reason=BackOff -n production
kubectl get events --field-selector involvedObject.name=<pod>

# Debug
kubectl describe pod <pod>
kubectl get pod <pod> -o yaml
kubectl exec -it <pod> -- /bin/sh
kubectl exec -it <pod> -c <container> -- /bin/sh

# Ephemeral debug container (K8s 1.23+)
kubectl debug -it <pod> --image=busybox:1.35 --target=<container>

# Copy debug tool into running pod
kubectl cp /usr/bin/curl <pod>:/tmp/curl

# Port-forward for local testing
kubectl port-forward pod/<pod> 8080:80 -n production
kubectl port-forward svc/<svc> 8080:80 -n production
kubectl port-forward deployment/<dep> 8080:80 -n production

# Top
kubectl top nodes
kubectl top pods -A
kubectl top pods -A --sort-by=cpu
kubectl top pods -A --sort-by=memory
```

---

## 11. Resource Management

```bash
# Apply / create / delete
kubectl apply -f resource.yaml
kubectl apply -f ./directory/               # apply all files in dir
kubectl apply -k ./kustomize/overlay/       # apply kustomization
kubectl create -f resource.yaml
kubectl delete -f resource.yaml
kubectl replace -f resource.yaml            # fully replace (not patch)
kubectl patch <resource> <name> -p '<json-patch>'
kubectl edit <resource> <name>

# Get all resources in namespace
kubectl get all -n production
kubectl get all -A

# Delete all in namespace
kubectl delete all --all -n staging         # careful!

# Resource quota
kubectl describe resourcequota -n production
kubectl get limitrange -n production

# Jobs
kubectl get jobs -n production
kubectl create job test --from=cronjob/my-cronjob -n production
kubectl delete job test -n production

# StatefulSet
kubectl get sts -A
kubectl rollout status sts/mysql -n data
kubectl scale sts mysql --replicas=5 -n data

# DaemonSet
kubectl get ds -A
kubectl rollout status ds/log-agent -n monitoring

# HPA
kubectl get hpa -A
kubectl describe hpa web-hpa -n production

# PDB
kubectl get pdb -A
kubectl describe pdb web-pdb -n production

# NetworkPolicy
kubectl get netpol -A
kubectl describe netpol restrict-db -n data

# Ingress
kubectl get ingress -A
kubectl describe ingress web-ingress -n production
```

---

## 12. Output Formats

```bash
kubectl get pods -o wide           # extra columns (IP, node, etc.)
kubectl get pods -o yaml           # full YAML
kubectl get pods -o json           # full JSON
kubectl get pods -o name           # just resource/name
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
kubectl get pods --no-headers      # suppress header row

# Sort by field
kubectl get pods --sort-by='.metadata.name'
kubectl get pods --sort-by='.status.startTime'
kubectl get events --sort-by='.lastTimestamp'
```

---

## 13. JSONPath and Labels

```bash
# JSONPath — extract specific fields
kubectl get node <node> -o jsonpath='{.status.nodeInfo.osImage}'
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'
kubectl get pod <pod> -o jsonpath='{.status.podIP}'
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
kubectl get secret my-secret -o jsonpath='{.data.password}' | base64 -d

# Labels
kubectl get pods -l app=web                                # exact match
kubectl get pods -l 'app in (web, api)'                   # set-based
kubectl get pods -l 'env notin (dev, staging)'
kubectl get pods -l app=web,env=prod                      # AND
kubectl get pods -l '!env'                                 # does not have label
kubectl get pods --show-labels

# Selectors
kubectl get pods --selector=app=web,version=v2
kubectl delete pods -l env=staging                         # delete by label
```

---

## Exam Bash Setup (run at start of exam)

```bash
# Alias
alias k=kubectl

# Dry-run shortcut
export do='--dry-run=client -o yaml'

# Force delete shortcut
export now='--grace-period=0 --force'

# Autocomplete
source <(kubectl completion bash)
complete -F __start_kubectl k

# Verify context
kubectl config current-context
kubectl get nodes

# Set default namespace (if exam specifies)
kubectl config set-context --current --namespace=<namespace>

# ETCDCTL
export ETCDCTL_API=3
```
