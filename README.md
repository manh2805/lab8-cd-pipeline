# Lab 8 - Continuous Delivery: Docker & Jenkins CD Pipeline

Họ tên: Đặng Đức Mạnh - MSSV: DTC235180119

## Thành phần

- `Dockerfile`: multi-stage build (node:18-alpine, chạy bằng user non-root, có HEALTHCHECK)
- `Dockerfile.fat`: bản không multi-stage để so sánh kích thước
- `docker-compose.yml` + `nginx.conf`: app + redis + nginx reverse proxy
- `Jenkinsfile`: CD pipeline 6 stage: Checkout → Docker Build → Docker Scan → Push to Registry → Deploy Container → Verify Deploy
- `app/`: ứng dụng Express (`/` và `/health`)

## Các bước

1. Build image `devops-lab8-app:1.0` (multi-stage) và `devops-lab8-app:fat`, so sánh kích thước (ảnh 01, 02).
2. `docker compose up -d`: 3 container app, redis, nginx; truy cập qua Nginx `http://localhost/` (ảnh 03).
3. Tag và push lên Docker Hub `manh2805/devops-lab8-app:1.0`, `latest`, sau đó pull về chạy thử ở cổng 3001 (ảnh 04, 04b).
4. Jenkins job `DevOps-Lab8-CD-Pipeline` (Pipeline script from SCM, repo này). Build #4: 6 stage đều SUCCESS (ảnh 05, 05b, 05c). Container `lab8-cd-production` chạy ở cổng 3002, `/health` trả OK (ảnh 06).
5. Bảng so sánh CI và CD (ảnh 07, `ci-vs-cd-table.html`).
6. Dọn dẹp (ảnh 08).

## Ghi chú về stage Push to Registry

Jenkinsfile có tham số `PUSH_TARGET`:

- `private-registry` (mặc định): push lên Docker Registry riêng `localhost:5000` (container `registry:2`), sau đó stage Deploy pull image từ registry này về chạy. Đây là bài tập mở rộng "Docker Registry riêng".
- `dockerhub`: đăng nhập bằng credential `docker-hub-credentials_1` rồi push `manh2805/devops-lab8-app:<BUILD_NUMBER>` lên Docker Hub.

Build #1-#3 chọn Docker Hub và bị lỗi `unauthorized` ở bước `docker login`. Lý do là credential trong Jenkins đang lưu mật khẩu tài khoản, trong khi Docker Hub yêu cầu Personal Access Token khi đăng nhập bằng dòng lệnh. Build #4 dùng registry riêng. Việc push lên Docker Hub đã được làm thủ công ở bước 3. Khi cập nhật access token vào credential, chọn `Build with Parameters → dockerhub` để chạy lại với Docker Hub.

## Dọn dẹp

```bash
docker compose down
docker stop lab8-app lab8-cd-production
docker rm lab8-app lab8-cd-production
docker rm -f lab8-registry
docker rmi devops-lab8-app:1.0 devops-lab8-app:latest
```
