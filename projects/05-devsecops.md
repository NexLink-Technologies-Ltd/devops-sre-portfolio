# Project 05 — DevSecOps Pipeline
**Goal:** Integrate security checks into CI before deployment.

## Pipeline
```text
Commit → Secret Scan → Dependency Scan → Tests → Container Scan
       → IaC/Manifest Scan → Review Gate → Deployment
```
Use tools such as Trivy and supported dependency/secret scanners. Define severity thresholds, exception ownership and remediation SLAs. Generate an SBOM where practical. Use minimal maintained images, non-root containers, least-privilege permissions and protected deployment environments.

## Evidence
Publish workflow YAML, sanitised scan results, remediation pull requests and security checklist. Test only systems you own or are authorised to assess.
