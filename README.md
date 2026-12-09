# Bộ giáo trình Backend / Infra / Frontend / Mobile

Tài liệu tiếng Việt, thực chiến, xoay quanh một hệ thống mẫu: `order-service` (Spring Boot) + PostgreSQL + giao diện React, đóng gói bằng Docker và chạy trên Kubernetes.

| Tài liệu | Nội dung | Đọc khi |
|---|---|---|
| [java-advanced-backend-guide.md](java-advanced-backend-guide.md) | Java, Spring, distributed system, Kafka, system design, testing, security | Nền tảng backend |
| [java-advanced-backend-guide-detailed.md](java-advanced-backend-guide-detailed.md) | Cơ chế bên trong: JVM, GC, Spring proxy, Hibernate, HikariCP, Kafka, Redis | Muốn hiểu "tại sao" |
| [database-postgresql-guide.md](database-postgresql-guide.md) | SQL, schema, index, EXPLAIN, MVCC/lock, VACUUM, migration không downtime, backup/PITR, replication, Postgres trên K8s | Làm việc với database |
| [docker-container-guide.md](docker-container-guide.md) | Image/layer, Dockerfile cho Spring Boot và FE, BuildKit, Compose cả hệ thống, security, CI | Đóng gói và chạy local |
| [frontend-react-guide.md](frontend-react-guide.md) | TypeScript cho dev Java, React, TanStack Query, OpenAPI client, CORS, auth/CSRF, test, deploy | Dựng giao diện cho service |
| [mobile-flutter-react-native-guide.md](mobile-flutter-react-native-guide.md) | Flutter và React Native (Expo): cấu trúc project từng thư mục, android/ios, gọi API Spring Boot, token, offline, push, build/ký/phát hành, CI | Làm app mobile cho service |
| [kubernetes-kubectl-infra-guide.md](kubernetes-kubectl-infra-guide.md) | kubectl, workload, networking, probes, security, autoscaling, Helm, GitOps | Deploy và vận hành |
| [deploy-case-study-kell.md](deploy-case-study-kell.md) | Case study hệ thống Kell: Dockerfile, GitLab CI, Compose qua SSH, Kustomize, Argo CD, Cloudflare Tunnel, sự cố thực tế, review nợ kỹ thuật | Sau Docker + Kubernetes, để thấy mọi thứ ghép lại |

## Lộ trình gợi ý

```text
Backend handbook ─┬─> Database ──┐
                  │              ├─> Docker ──> Kubernetes ──> Case study Kell
                  ├─> Frontend ──┘
                  └─> Mobile (Flutter / React Native) — chọn React Native thì đọc Frontend trước
Deep-dive: đọc song song khi cần trả lời "tại sao".
```

Mỗi tài liệu có chương Nhập môn, Lab, Troubleshooting playbook, Cheat sheet và Từ điển thuật ngữ.
