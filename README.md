# SE359 — DevOps Manager

> **Hệ thống quản lý Task / Bug / Incident** tích hợp đầy đủ DevOps practices:
> CI/CD, Kubernetes, Monitoring, Logging, Security Scanning.

[![Test Backend](https://github.com/fastapi/full-stack-fastapi-template/workflows/Test%20Backend/badge.svg)](https://github.com/fastapi/full-stack-fastapi-template)
[![Test Docker Compose](https://github.com/fastapi/full-stack-fastapi-template/workflows/Test%20Docker%20Compose/badge.svg)](https://github.com/fastapi/full-stack-fastapi-template)
[![Security Scan](https://img.shields.io/badge/Trivy-Security%20Scan-blue)](https://github.com/aquasecurity/trivy)

---

## 🏗️ Kiến Trúc Hệ Thống

```
                          ┌─────────────────────────────────────────┐
                          │           GitHub Actions CI/CD          │
                          │  lint → test → build → scan → deploy   │
                          └──────────────────┬──────────────────────┘
                                             │
              ┌──────────────────────────────┼──────────────────────────────┐
              │                    Kubernetes (kind)                        │
              │                                                            │
              │   ┌──────────┐    ┌──────────┐    ┌──────────────────┐    │
              │   │ Frontend │    │ Backend  │    │   PostgreSQL     │    │
              │   │  Nginx   │───▶│ FastAPI  │───▶│   Database       │    │
              │   │ (2 pods) │    │ (2 pods) │    │   (1 pod + PVC)  │    │
              │   └──────────┘    └────┬─────┘    └──────────────────┘    │
              │                        │                                   │
              └────────────────────────┼───────────────────────────────────┘
                                       │ /metrics
              ┌────────────────────────┼───────────────────────────────────┐
              │               Monitoring Stack                             │
              │                        │                                   │
              │   ┌──────────┐    ┌────▼─────┐    ┌──────────────────┐    │
              │   │ Grafana  │◀───│Prometheus│    │   Loki           │    │
              │   │ :3001    │    │  :9090   │    │   :3100          │    │
              │   │          │◀───────────────────│                  │    │
              │   └──────────┘                    └────────▲─────────┘    │
              │                                            │              │
              │                                   ┌────────┴─────────┐    │
              │                                   │    Promtail      │    │
              │                                   │  (log collector) │    │
              │                                   └──────────────────┘    │
              └────────────────────────────────────────────────────────────┘
```

---

## ✨ Tính Năng Chính

### Ứng dụng
| Module | Mô tả |
|--------|-------|
| 🔐 **Authentication** | JWT login, password recovery, user registration |
| 📁 **Projects** | CRUD quản lý dự án |
| ✅ **Tasks** | Tạo, gán, cập nhật trạng thái task (todo → in_progress → done) |
| 🐛 **Bugs** | Theo dõi bug với severity (low → critical) |
| 🚨 **Incidents** | Quản lý sự cố, resolve tracking với timestamps |
| 📋 **Activity Log** | Audit trail ghi lại mọi thay đổi |
| 🚀 **Deployments** | Lịch sử deploy với version, commit SHA, status |

### DevOps
| Feature | Tool |
|---------|------|
| ⚡ **CI/CD** | 13 GitHub Actions workflows |
| ☸️ **Kubernetes** | kind cluster, rolling updates, rollback |
| 📈 **Monitoring** | Prometheus + Grafana (2 dashboards, 10 panels) |
| 📋 **Logging** | Loki + Promtail (centralized logs) |
| 🔒 **Security** | Trivy scan (image + repo + K8s configs) |
| 🏥 **Health Checks** | `/healthz`, `/readyz`, `/version`, `/metrics` |
| 📊 **DORA Metrics** | 4 metrics đo lường hiệu quả DevOps |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 19, TypeScript, Vite, TailwindCSS, shadcn/ui, TanStack Router |
| **Backend** | FastAPI, Python 3.10, SQLModel, Alembic, Pydantic v2 |
| **Database** | PostgreSQL 18 |
| **Containerization** | Docker, Docker Compose |
| **Orchestration** | Kubernetes (kind), kubectl |
| **CI/CD** | GitHub Actions (13 workflows) |
| **Monitoring** | Prometheus, Grafana |
| **Logging** | Loki, Promtail |
| **Security** | Trivy, JWT, bcrypt |
| **Testing** | Pytest (backend), Playwright (E2E) |

---

## 🚀 Cách Chạy

### Yêu cầu
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (đang chạy)
- [Git](https://git-scm.com/)

### Option 1: Docker Compose (Development)

```bash
# Clone repo
git clone <repo-url> && cd SE359

# Chạy toàn bộ app
docker compose up -d

# Truy cập
# Frontend: http://localhost:5173
# Backend API: http://localhost:8000/docs
# Adminer (DB): http://localhost:8080
```

**Tài khoản mặc định:** `admin@example.com` / `changethis`

### Option 2: Kubernetes (Production-like)

```bash
# Cài kind (nếu chưa có)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# Deploy 1-click
# Windows:
.\k8s\deploy.ps1

# Linux/Mac:
./k8s/deploy.sh

# Truy cập
# Frontend: http://localhost:30080
```

### Option 3: Monitoring Stack

```bash
# Bước 1: Chạy backend trước
docker compose up -d db backend

# Bước 2: Chạy monitoring
cd monitoring
docker compose -f compose.monitoring.yml up -d

# Truy cập
# Prometheus: http://localhost:9090
# Grafana:    http://localhost:3001 (admin / admin)
```

---

## 📁 Cấu Trúc Dự Án

```
SE359/
├── backend/                    # FastAPI backend
│   ├── app/
│   │   ├── api/routes/         # API endpoints (36 routes)
│   │   ├── models.py           # SQLModel entities
│   │   ├── crud.py             # Database operations
│   │   └── main.py             # App entry + Prometheus
│   ├── Dockerfile
│   └── pyproject.toml
│
├── frontend/                   # React frontend
│   ├── src/
│   │   ├── routes/             # TanStack Router pages
│   │   ├── components/         # UI components (shadcn/ui)
│   │   └── client/             # Auto-generated API client
│   ├── Dockerfile
│   └── package.json
│
├── k8s/                        # Kubernetes manifests
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── postgres/               # PVC + Deployment + Service
│   ├── backend/                # Deployment (2 replicas) + Service
│   ├── frontend/               # Deployment (2 replicas) + NodePort
│   ├── kind-config.yaml
│   ├── deploy.ps1              # 1-click deploy (Windows)
│   ├── deploy.sh               # 1-click deploy (Linux)
│   └── demo-rollback.ps1       # Rollback demo script
│
├── monitoring/                 # Monitoring stack
│   ├── compose.monitoring.yml  # Prometheus + Grafana + Loki + Promtail
│   ├── prometheus/
│   │   └── prometheus.yml      # Scrape config
│   ├── loki/
│   │   └── loki-config.yml
│   ├── promtail/
│   │   └── promtail-config.yml
│   └── grafana/
│       ├── provisioning/       # Auto-setup datasources + dashboards
│       └── dashboards/         # 2 pre-built dashboards (JSON)
│
├── .github/workflows/          # CI/CD (13 workflows)
│   ├── test-backend.yml
│   ├── pre-commit.yml
│   ├── trivy-scan.yml          # Security scanning
│   ├── deploy-staging.yml
│   ├── deploy-production.yml
│   └── ...
│
├── docs/
│   └── dora-metrics.md         # DORA 4 metrics documentation
│
├── compose.yml                 # Docker Compose (production)
├── compose.override.yml        # Docker Compose (development)
└── README.md                   # ← Bạn đang đọc file này
```

---

## 📈 Monitoring & Observability

### Grafana Dashboards

**Dashboard 1 — FastAPI Backend Overview** (6 panels):

| Panel | Mô tả | PromQL |
|-------|-------|--------|
| 📊 Request Rate | Requests/giây theo status | `rate(http_requests_total[5m])` |
| ⏱️ Response Time P95 | Latency percentile 95 | `histogram_quantile(0.95, ...)` |
| 🚨 Error Rate | Tỷ lệ lỗi 5xx | `rate(http_requests_total{status=~"5.."}[5m])` |
| 🔄 Active Requests | Requests đang xử lý | `http_requests_in_progress` |
| 📈 Status Codes | Phân bố HTTP status | `sum by(status) (rate(...))` |
| 🏆 Top Endpoints | API endpoints có traffic cao nhất | `topk(10, sum by(handler) (...))` |

**Dashboard 2 — Application Logs** (4 panels):
- All Service Logs, Backend Logs, Database Logs, Log Volume Chart

### Health Endpoints

| Endpoint | Mục đích | Response |
|----------|---------|----------|
| `GET /api/v1/devops/healthz` | Liveness probe | `{"status": "ok"}` |
| `GET /api/v1/devops/readyz` | Readiness probe (+ DB check) | `{"status": "ready", "db": "ok"}` |
| `GET /api/v1/devops/version` | Version + commit info | `{"version": "0.1.0", "commit": "abc123"}` |
| `GET /metrics` | Prometheus metrics | Prometheus format |

---

## ☸️ Kubernetes

### Cluster Info

| Resource | Config |
|----------|--------|
| Cluster | `kind` (se359) |
| Namespace | `se359` |
| Backend | 2 replicas, rolling update, init container (migration) |
| Frontend | 2 replicas, Nginx |
| PostgreSQL | 1 replica, PersistentVolumeClaim 1Gi |
| Access | Frontend → `http://localhost:30080` |

### Demo Rollback

```powershell
# Chạy script demo (cho thuyết trình)
.\k8s\demo-rollback.ps1

# Hoặc thủ công:
kubectl set image deployment/backend backend=se359-backend:v2 -n se359
kubectl rollout status deployment/backend -n se359
kubectl rollout undo deployment/backend -n se359
kubectl rollout history deployment/backend -n se359
```

---

## 🔐 CI/CD & Security

### GitHub Actions Workflows (13 workflows)

| Workflow | Trigger | Mục đích |
|----------|---------|---------|
| `test-backend.yml` | Push/PR | Chạy Pytest |
| `pre-commit.yml` | Push/PR | Lint + format |
| `test-docker-compose.yml` | Push/PR | Test Docker build |
| `trivy-scan.yml` | Push/PR/Weekly | Security scan (3 jobs) |
| `deploy-staging.yml` | Push to main | Deploy staging |
| `deploy-production.yml` | Release tag | Deploy production |
| `playwright.yml` | Push/PR | E2E testing |
| ... | | +6 workflows khác |

### Trivy Security Scan

```
trivy-scan.yml
├── 🐳 Docker Image Scan    → Quét CVE trong image
├── 📂 Repository Scan      → Quét secrets, misconfigs
└── ☸️ K8s Config Scan      → Quét Kubernetes manifests
    → Kết quả upload lên GitHub Security tab
```

---

## 📊 DORA Metrics

| Metric | Mô tả | SE359 | Mức |
|--------|-------|-------|-----|
| **Deployment Frequency** | Tần suất deploy | Mỗi push → auto deploy | ✅ Elite |
| **Lead Time for Changes** | Commit → production | ~10 phút | ✅ Elite |
| **MTTR** | Thời gian khôi phục | K8s rollback ~30s | ✅ Elite |
| **Change Failure Rate** | % deploy fail | CI tests + Trivy scan | ✅ Elite |

> Chi tiết: [docs/dora-metrics.md](./docs/dora-metrics.md)

---

## 🧩 CALMS Framework

| Pillar | Thể hiện trong SE359 |
|--------|---------------------|
| **Culture** | Incident management, activity log (audit trail), blameless tracking |
| **Automation** | 13 CI/CD workflows, auto-deploy, auto-scan, auto-provisioning Grafana |
| **Lean** | Feedback loop nhanh (~3 phút CI), small batch deployments, rolling updates |
| **Measurement** | DORA 4 metrics, Prometheus metrics, Grafana 10 panels, health endpoints |
| **Sharing** | Centralized logging (Loki), shared Grafana dashboards, comprehensive README |

---

## 👥 Nhóm Phát Triển

| Thành viên | Vai trò | Module phụ trách |
|-----------|---------|-----------------|
| (Tên 1) | Team Lead | Backend API, Database, CI/CD |
| (Tên 2) | Developer | Frontend UI, Components |
| (Tên 3) | DevOps | Kubernetes, Monitoring, Security |

---

## 📄 Tài Liệu Bổ Sung

- [Development Guide](./development.md) — Hướng dẫn phát triển
- [Deployment Guide](./deployment.md) — Hướng dẫn triển khai
- [DORA Metrics](./docs/dora-metrics.md) — Chi tiết 4 DORA metrics
- [Contributing](./CONTRIBUTING.md) — Hướng dẫn đóng góp

---

## 📜 License

MIT License — xem [LICENSE](./LICENSE) để biết chi tiết.
