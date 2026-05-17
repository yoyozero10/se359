# 🎬 Kịch Bản Demo — SE359 DevOps Manager

> **Thời lượng:** 10 phút  
> **Chuẩn bị trước:** Docker Desktop đang chạy, backend + monitoring stack đã up

---

## ⚡ Checklist Chuẩn Bị (Trước khi demo 15 phút)

```powershell
# 1. Bật Docker Desktop

# 2. Chạy app
docker compose up -d db backend

# 3. Chạy monitoring
cd monitoring
docker compose -f compose.monitoring.yml up -d
cd ..

# 4. Chạy Kubernetes (nếu cần)
$env:PATH = "$env:USERPROFILE\.local\bin;$env:PATH"
.\k8s\deploy.ps1

# 5. Mở sẵn các tab browser:
#    Tab 1: http://localhost:5173        (Frontend)
#    Tab 2: http://localhost:8000/docs   (API Docs)
#    Tab 3: http://localhost:9090/targets (Prometheus)
#    Tab 4: http://localhost:3001        (Grafana)
#    Tab 5: GitHub repo → Actions tab
#    Tab 6: GitHub repo → Security tab

# 6. Mở sẵn terminal
```

---

## 🎬 Cảnh 1 — Giới Thiệu Kiến Trúc (1.5 phút)

### Nói:
> "Dự án SE359 DevOps Manager là hệ thống quản lý Task, Bug, Incident
> tích hợp đầy đủ quy trình DevOps. Hệ thống gồm 3 tầng chính..."

### Chiếu: Slide kiến trúc (hoặc mở README.md trên GitHub)

### Điểm nhấn:
- ☑️ Frontend (React) → Backend (FastAPI) → PostgreSQL
- ☑️ Kubernetes orchestration (5 pods, 2 replicas mỗi service)
- ☑️ Monitoring stack (Prometheus + Grafana + Loki)
- ☑️ CI/CD pipeline (13 GitHub Actions workflows)

### Chuyển cảnh:
> "Giờ mình sẽ demo trực tiếp trên hệ thống đang chạy."

---

## 🎬 Cảnh 2 — CRUD Demo (2 phút)

### Bước 2.1: Login
- Mở **Tab 1** (`http://localhost:5173`)
- Đăng nhập: `admin@example.com` / `changethis`
- **Nói:** "Hệ thống có xác thực JWT, phân quyền admin/user."

### Bước 2.2: Tạo Project
- Sidebar → **Projects** → **Add Project**
- Nhập: Name = `Sprint 5`, Description = `Release cuối kỳ`
- Click **Save**
- **Nói:** "Mỗi project là một đơn vị quản lý, chứa tasks, bugs, incidents."

### Bước 2.3: Tạo Task
- Sidebar → **Tasks** → **Add Task**
- Nhập: Title = `Deploy monitoring`, Project = chọn `Sprint 5`, Priority = `High`
- Click **Save**
- **Nói:** "Tasks theo dõi trạng thái: todo → in_progress → done."

### Bước 2.4: Tạo Bug
- Sidebar → **Bugs** → **Add Bug**
- Nhập: Title = `Login timeout error`, Severity = `Critical`, Project = `Sprint 5`
- Click **Save**

### Bước 2.5: Tạo Incident
- Sidebar → **Incidents** → **Add Incident**
- Nhập: Title = `Database connection spike`, Severity = `High`, Project = `Sprint 5`
- Click **Save**
- **Nói:** "Incidents ghi nhận opened_at tự động — dùng để tính MTTR."

### Chuyển cảnh:
> "Mọi thay đổi đều được ghi lại trong Activity Log. Giờ xem phần CI/CD."

---

## 🎬 Cảnh 3 — CI/CD Pipeline + Security (1.5 phút)

### Bước 3.1: GitHub Actions
- Mở **Tab 5** (GitHub → Actions)
- **Nói:** "Dự án có 13 workflows CI/CD. Mỗi push sẽ tự động chạy:"
- Chỉ vào danh sách workflows:
  - `Test Backend` — chạy Pytest
  - `Pre-commit` — lint + format
  - `Test Docker Compose` — kiểm tra build
  - `Security Scan (Trivy)` — quét lỗ hổng

### Bước 3.2: Trivy Security
- Mở **Tab 6** (GitHub → Security → Code scanning)
- **Nói:** "Trivy tự động scan 3 mục:"
  - Docker image → tìm CVE
  - Source code → tìm secrets, misconfigs
  - K8s manifests → kiểm tra cấu hình an toàn
- Chỉ vào kết quả scan (nếu có)

### Chuyển cảnh:
> "CI/CD đảm bảo code quality. Giờ xem Kubernetes deployment."

---

## 🎬 Cảnh 4 — Kubernetes + Rollback (2 phút)

### Bước 4.1: Xem cluster
- Mở **Terminal**
- Chạy:

```powershell
kubectl get pods -n se359
```

- **Nói:** "Hệ thống chạy trên Kubernetes local với kind. Gồm 5 pods:
  2 backend, 2 frontend, 1 postgres."

### Bước 4.2: Xem deployments

```powershell
kubectl get deployments -n se359
```

- **Nói:** "Backend và Frontend mỗi cái có 2 replicas, đảm bảo high availability."

### Bước 4.3: Demo Rolling Update

```powershell
# Trigger rolling update (đổi label để tạo revision mới)
kubectl set env deployment/backend DEMO_VERSION=v2 -n se359

# Xem rolling update đang diễn ra
kubectl rollout status deployment/backend -n se359
```

- **Nói:** "Kubernetes thực hiện rolling update — pods mới lên trước, pods cũ mới tắt.
  Zero downtime deployment."

### Bước 4.4: Demo Rollback

```powershell
# Rollback về version trước
kubectl rollout undo deployment/backend -n se359

# Xem lịch sử
kubectl rollout history deployment/backend -n se359
```

- **Nói:** "Nếu deploy lỗi, rollback chỉ mất 30 giây. Đây là MTTR cực thấp."

### Chuyển cảnh:
> "Giờ xem hệ thống monitoring."

---

## 🎬 Cảnh 5 — Monitoring & Logging (2 phút)

### Bước 5.1: Prometheus Targets
- Mở **Tab 3** (`http://localhost:9090/targets`)
- **Nói:** "Prometheus đang scrape metrics từ backend mỗi 15 giây.
  Target `fastapi-backend` — trạng thái UP."

### Bước 5.2: Grafana Dashboard — Metrics
- Mở **Tab 4** → Dashboards → SE359 → **FastAPI Backend Overview**
- Chỉ vào từng panel:
  - **Request Rate:** "Đang có ~0.1 req/s từ health checks"
  - **Response Time P95:** "Latency ổn định ~50-100ms"
  - **Error Rate:** "0% errors — hệ thống ổn định"
  - **Status Codes:** "100% là 2xx — tất cả thành công"
- **Nói:** "Dashboard này giúp team theo dõi real-time, phát hiện vấn đề ngay lập tức."

### Bước 5.3: Tạo traffic rồi xem biến đổi
- Quay lại **Tab 2** (API Docs) → Gọi vài API (GET /api/v1/tasks/, GET /api/v1/bugs/)
- Quay lại Grafana → Refresh → Chỉ Request Rate tăng lên
- **Nói:** "Thấy ngay traffic tăng khi có requests mới."

### Bước 5.4: Grafana Dashboard — Logs
- Dashboards → SE359 → **Application Logs**
- **Nói:** "Loki thu thập logs từ tất cả containers. Có thể filter theo service:
  backend, frontend, database."
- Chỉ vào **Backend Logs** panel → thấy log entries
- Chỉ vào **Log Volume** panel → thấy biểu đồ log volume

### Chuyển cảnh:
> "Cuối cùng, tổng kết DORA metrics."

---

## 🎬 Cảnh 6 — DORA Metrics + Kết Luận (1 phút)

### Chiếu: Slide DORA Metrics

### Nói:
> "Dự án đạt mức Elite trên cả 4 DORA metrics:"

| Metric | Kết quả |
|--------|--------|
| **Deployment Frequency** | Mỗi push → auto deploy |
| **Lead Time** | ~10 phút end-to-end |
| **MTTR** | Rollback 30 giây |
| **Change Failure Rate** | CI tests + Trivy scan ngăn lỗi |

### Nói:
> "Tất cả đều áp dụng CALMS framework:
> - **Culture:** Incident tracking, audit trail
> - **Automation:** 13 workflows, auto-deploy
> - **Lean:** CI feedback 3 phút
> - **Measurement:** Prometheus + Grafana
> - **Sharing:** Centralized logging, shared dashboards"

### Kết:
> "Cảm ơn thầy/cô đã lắng nghe. Mọi source code có trên GitHub repo.
> Nhóm sẵn sàng trả lời câu hỏi."

---

## 🆘 Xử Lý Sự Cố Khi Demo

| Vấn đề | Giải pháp nhanh |
|--------|----------------|
| Docker không chạy | Mở Docker Desktop, đợi 1 phút |
| Backend 500 error | `docker compose restart backend` |
| K8s pods CrashLoop | `kubectl delete pods -l app=backend -n se359` (auto recreate) |
| Grafana không có data | Đợi 30s cho Prometheus scrape, click Refresh |
| Prometheus target DOWN | `docker compose restart` backend |
| Frontend trắng | Clear cache (`Ctrl+Shift+R`) |
| Kind cluster mất | `.\k8s\deploy.ps1` (tạo lại ~2 phút) |

---

## ⏱️ Timeline Tổng Kết

```
00:00 ─ 01:30  Cảnh 1: Giới thiệu kiến trúc (slide)
01:30 ─ 03:30  Cảnh 2: CRUD demo (browser)
03:30 ─ 05:00  Cảnh 3: CI/CD + Trivy (GitHub)
05:00 ─ 07:00  Cảnh 4: Kubernetes + Rollback (terminal)
07:00 ─ 09:00  Cảnh 5: Monitoring + Logging (Grafana)
09:00 ─ 10:00  Cảnh 6: DORA + Kết luận (slide)
```
