# 📊 DORA Metrics — SE359 DevOps Manager

> **DORA (DevOps Research and Assessment)** định nghĩa 4 metrics đo lường hiệu quả DevOps.
> Tài liệu này mô tả cách dự án SE359 đo và triển khai từng metric.

---

## 1. Deployment Frequency (Tần suất triển khai)

> *"Nhóm triển khai lên production bao nhiêu lần?"*

### Cách đo trong SE359:

| Nguồn dữ liệu | Cách đo |
|---|---|
| GitHub Actions | Đếm số lần workflow `deploy-staging.yml` / `deploy-production.yml` chạy thành công |
| API `/api/v1/devops/deployments` | Đếm records trong `DeploymentInfo` table theo thời gian |
| Grafana | Dashboard hiển thị deployment events |

### Hiện trạng:
- **Target:** Nhiều lần/tuần (mức "High" theo DORA)
- **Thực tế:** Mỗi lần push code → CI build → deploy tự động
- **API endpoint:** `GET /api/v1/devops/deployments?limit=100`

### Minh chứng:
```bash
# Đếm deployments trong tuần qua
curl -s http://localhost:8000/api/v1/devops/deployments | python -m json.tool
```

---

## 2. Lead Time for Changes (Thời gian từ commit → production)

> *"Mất bao lâu từ khi commit code đến khi nó chạy trên production?"*

### Cách đo trong SE359:

| Bước | Tool | Thời gian ước tính |
|---|---|---|
| Developer push code | Git | 0s |
| CI chạy lint + test | GitHub Actions (`pre-commit.yml`, `test-backend.yml`) | ~2-3 phút |
| Build Docker image | GitHub Actions (`deploy-*.yml`) | ~3-5 phút |
| Deploy lên K8s | `kubectl apply` / Rolling Update | ~1-2 phút |
| **Tổng Lead Time** | | **~6-10 phút** |

### Hiện trạng:
- **Target:** Dưới 1 giờ (mức "Elite" theo DORA)
- **Thực tế:** ~10 phút end-to-end
- **Cách verify:** So sánh `git log --format="%ai"` với deployment timestamp

### Minh chứng:
```bash
# Thời gian commit gần nhất
git log -1 --format="%ai %s"

# Thời gian deploy gần nhất (từ API)
curl -s http://localhost:8000/api/v1/devops/deployments?limit=1 | python -m json.tool
```

---

## 3. Mean Time to Recovery — MTTR (Thời gian khôi phục trung bình)

> *"Khi xảy ra sự cố, mất bao lâu để khôi phục?"*

### Cách đo trong SE359:

**Đã tích hợp sẵn trong API!**

| Nguồn | Cách tính |
|---|---|
| `IncidentPublic.opened_at` | Thời điểm phát hiện incident |
| `IncidentPublic.resolved_at` | Thời điểm resolve |
| **MTTR** | `AVG(resolved_at - opened_at)` trên tất cả incidents |

### API Endpoints liên quan:
```
GET  /api/v1/incidents/           → Danh sách incidents (có opened_at, resolved_at)
POST /api/v1/incidents/{id}/resolve  → Resolve incident (tự set resolved_at)
```

### Hiện trạng:
- **Target:** Dưới 1 giờ (mức "Elite" theo DORA)
- **Kubernetes rollback:** `kubectl rollout undo` → recovery trong ~30 giây
- **Demo script:** `k8s/demo-rollback.ps1` minh họa rollback scenario

### Minh chứng:
```bash
# Lấy danh sách incidents đã resolve
curl -s http://localhost:8000/api/v1/incidents/?status=resolved

# Demo rollback K8s (recovery < 1 phút)
kubectl rollout undo deployment/backend -n se359
```

---

## 4. Change Failure Rate (Tỷ lệ thay đổi gây lỗi)

> *"Bao nhiêu % deployments gây ra sự cố?"*

### Cách đo trong SE359:

**Đã tích hợp sẵn trong API!**

| Nguồn | Cách tính |
|---|---|
| `DeploymentInfoPublic.status` | Giá trị: `success`, `failed`, `in_progress` |
| **Change Failure Rate** | `COUNT(status='failed') / COUNT(*)` × 100% |

### API Endpoint:
```
GET /api/v1/devops/deployments → Mỗi record có field "status"
```

### Hiện trạng:
- **Target:** Dưới 15% (mức "Elite" theo DORA)
- **Monitoring:** Grafana dashboard theo dõi error rate realtime
- **Prevention:** Trivy scan + CI tests chạy trước mỗi deploy

### Minh chứng:
```bash
# Xem deployment history
curl -s http://localhost:8000/api/v1/devops/deployments | python -m json.tool

# Error rate từ Prometheus
# PromQL: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
```

---

## 📈 Tổng Kết DORA Performance

| Metric | Target (Elite) | SE359 Thực Tế | Đánh Giá |
|--------|----------------|---------------|---------|
| **Deployment Frequency** | Nhiều lần/ngày | Mỗi push → auto deploy | ✅ Elite |
| **Lead Time for Changes** | < 1 giờ | ~10 phút | ✅ Elite |
| **MTTR** | < 1 giờ | K8s rollback ~30s | ✅ Elite |
| **Change Failure Rate** | < 15% | CI tests + Trivy scan | ✅ Elite |

---

## 🔗 Các Tool Hỗ Trợ DORA trong SE359

| Tool | Vai trò DORA |
|------|-------------|
| **GitHub Actions** (13 workflows) | Tự động hóa CI/CD → tăng Deployment Frequency, giảm Lead Time |
| **Trivy** | Security scan → giảm Change Failure Rate |
| **Kubernetes** (kind) | Rolling update + rollback → giảm MTTR |
| **Prometheus + Grafana** | Realtime monitoring → phát hiện lỗi nhanh → giảm MTTR |
| **Loki + Promtail** | Centralized logging → debug nhanh → giảm MTTR |
| **Incident API** | Tracking `opened_at` → `resolved_at` → đo MTTR chính xác |
| **Deployment API** | Tracking `status` → đo Change Failure Rate chính xác |

---

## 🎯 Liên Hệ CALMS Framework

| CALMS | Thể hiện trong SE359 |
|-------|---------------------|
| **Culture** | Incident management, blameless postmortem (activity log) |
| **Automation** | 13 CI/CD workflows, auto-deploy, auto-scan |
| **Lean** | Feedback loop nhanh (CI ~3 phút), small batch deployments |
| **Measurement** | DORA 4 metrics, Prometheus metrics, Grafana dashboards |
| **Sharing** | Centralized logging (Loki), shared dashboards, README docs |
