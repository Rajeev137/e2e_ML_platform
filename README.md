# Project A — ML Training & Serving Platform

End-to-end MLOps platform: LoRA fine-tuning → MLflow registry → FastAPI serving → Prometheus/Grafana → k3s Kubernetes → GitHub Actions CI/CD.

## Quick Start (local dev)
\`\`\`bash
docker compose -f docker-compose.dev.yml up -d
# MinIO console: http://localhost:9001 (minioadmin / minioadmin123)
# MLflow UI:     http://localhost:5000
\`\`\`


## Build Phases
- [x] Phase 0 — Scaffold
- [ ] Phase 1 — k3s Storage Foundation (MinIO)
- [ ] Phase 2 — MLflow Server on k3s
- [ ] Phase 3 — Training Pipeline
- [ ] Phase 4 — Inference API
- [ ] Phase 5 — Observability
- [ ] Phase 6 — CI/CD