# Project 03 — Kubernetes and GitOps
**Goal:** Deploy an application to Kubernetes and manage desired state with Argo CD.

## Architecture
```text
Git → Argo CD → Kubernetes API → Deployment → ReplicaSets → Pods
                                                   ↓
                                           Service → Ingress
```
## Commands
```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -n restaurant
kubectl describe deployment restaurant-app -n restaurant
kubectl rollout status deployment/restaurant-app -n restaurant
kubectl rollout history deployment/restaurant-app -n restaurant
kubectl rollout undo deployment/restaurant-app -n restaurant
```
Configure namespace isolation, probes, resource requests/limits, non-root security context, ingress, backup and rollback. Adapt names to your manifests.

## Evidence
Add manifests, Argo CD application, sync screenshots, rollout history and a tested recovery demonstration.
