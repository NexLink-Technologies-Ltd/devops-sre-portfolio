# Project 04 — Infrastructure Observability
**Goal:** Collect metrics, visualise service health and deliver actionable alerts.

## Architecture
```text
Linux Hosts → Node Exporter ─┐
Application metrics ──────────┼→ Prometheus → Grafana
Kubernetes exporters ─────────┘       ↓
                                  Alert Rules
                                      ↓
                                  Alertmanager
                                      ↓
                              Operations / On-call
```
Track request rate, errors, latency, CPU, memory, disk and network. Define user-focused SLIs, realistic SLOs, a measurement window and alert ownership. Test alert delivery and tune noisy rules.

## Evidence
Attach dashboard screenshots, target status, alert tests, incident timeline and a sample blameless post-incident review. Report availability only when backed by actual telemetry.
