# Project 01 — End-to-End CI/CD Pipeline
**Goal:** Test, build, publish and deploy a Node.js service using CI/CD and GitOps.

## Architecture
```text
Developer → GitHub → GitHub Actions → Tests → Docker Build → GHCR
GitOps Repository ← Image Update ← GHCR
       ↓
    Argo CD → Kubernetes/K3s → Pods → Service/Ingress
```
## Implementation
- Add application tests and a multi-stage or minimal Dockerfile.
- Run tests on pull requests.
- Build and publish immutable commit-SHA image tags on the main branch.
- Use least-privilege workflow permissions and protected secrets.
- Deploy through version-controlled Kubernetes manifests and Argo CD.
- Configure probes, resource requests/limits and non-root security context.
- Demonstrate a controlled rollback.

## Evidence
Link the repository, workflow run, image package, Argo CD app and deployment/rollback demonstration. Never claim production outcomes without evidence.
