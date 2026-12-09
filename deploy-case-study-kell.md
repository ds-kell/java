# Deploy thực tế — Case study hệ thống Kell

> **Mục tiêu:** đọc một hệ thống thật đang chạy để thấy các khái niệm trong `docker-container-guide.md` và `kubernetes-kubectl-infra-guide.md` được ghép lại với nhau như thế nào: từ `git push` tới khi request của người dùng chạm vào database. Có cả **những chỗ làm tốt**, **những chỗ còn nợ kỹ thuật** và **những sự cố đã xảy ra**.
>
> **Nguồn:** workspace `kell-wp` — chỉ dùng file Markdown và YAML (Dockerfile, `.gitlab-ci.yml`, `compose`, Kustomize, Argo CD, runbook). Thông tin cá nhân, token, IP nội bộ và mật khẩu mẫu đã được thay bằng placeholder như `<namespace>`, `<db-host>`.
>
> **Cách đọc:** mỗi chương có ba phần — **Thực tế** (Kell đang làm gì, trích file thật) → **Vì sao** (liên hệ giáo trình) → **Nên cải thiện** (nếu có). Đường dẫn file ghi dạng `kell-wp/<repo>/<file>`.
>
> **Tài liệu đi kèm:** `docker-container-guide.md`, `kubernetes-kubectl-infra-guide.md`, `database-postgresql-guide.md`, `frontend-react-guide.md`, `java-advanced-backend-guide.md`.

---

## Mục lục

0. [Bức tranh tổng thể](#0-bức-tranh-tổng-thể)
1. [Tổ chức repository](#1-tổ-chức-repository)
2. [Dockerfile thực tế](#2-dockerfile-thực-tế)
3. [CI: template dùng chung](#3-ci-template-dùng-chung)
4. [Đường deploy 1: Docker Compose qua SSH](#4-đường-deploy-1-docker-compose-qua-ssh)
5. [Đường deploy 2: Kubernetes + Kustomize](#5-đường-deploy-2-kubernetes--kustomize)
6. [GitOps với Argo CD](#6-gitops-với-argo-cd)
7. [Config và secret ngoài Git](#7-config-và-secret-ngoài-git)
8. [Edge: Ingress, Cloudflare Tunnel, CORS, Request-Id](#8-edge-ingress-cloudflare-tunnel-cors-request-id)
9. [Database và migration](#9-database-và-migration)
10. [Observability](#10-observability)
11. [Nhật ký sự cố thực tế](#11-nhật-ký-sự-cố-thực-tế)
12. [Review: điểm mạnh và nợ kỹ thuật](#12-review-điểm-mạnh-và-nợ-kỹ-thuật)
13. [Runbook: đưa một service mới lên Kell](#13-runbook-đưa-một-service-mới-lên-kell)
14. [Bài tập](#14-bài-tập)

---

# 0. Bức tranh tổng thể

## 0.1 Kell là gì (ở góc nhìn deploy)

Một nền tảng đấu giá/thương mại gồm:

| Thành phần | Công nghệ | Cổng | Ghi chú |
|---|---|---|---|
| `gateway` | Spring Cloud Gateway | 8080 | Cửa duy nhất vào backend; xác thực JWT, gắn header danh tính |
| `user-service` | Spring Boot | 8081 | Đăng ký, đăng nhập, refresh token |
| `business-service` | Spring Boot | 8082 | |
| `product-service` | Spring Boot | 8083 | |
| `inventory-service` | Spring Boot | 8084 | |
| `order-service` | Spring Boot | 8085 | |
| `payment-service` | Spring Boot | 8086 | |
| `notification-service` | Spring Boot | 8087 | |
| `upload-service` | Spring Boot | 8088 | |
| `wallet-service` | Spring Boot | 8090 | |
| `web-next` | Next.js (BFF) | 3000 | Trang người dùng; cookie HttpOnly, tự gọi gateway |
| `web-react` | React SPA + nginx | 3000 | Trang admin; gọi `/api` cùng domain |
| PostgreSQL | — | — | **Nằm ngoài** Docker/K8s; mỗi service một database |

Hai service cũ `config-server` (Spring Cloud Config) và `discovery-server` (Eureka) **đã bị tắt**: service gọi nhau bằng DNS của Docker/K8s (`http://user-service:8081`), cấu hình lấy từ `application.yml` + biến môi trường. Đây là một quyết định đáng học — xem [12.1](#121-điểm-mạnh).

## 0.2 Đường đi của một request

```text
Trình duyệt (HTTPS)
  -> Cloudflare edge (TLS, DNS proxied)
  -> Cloudflare Tunnel  (KHÔNG mở cổng nào trên router)
  -> Pod cloudflared (namespace dev, 2 replica)
  -> ingress-nginx
       auction.<domain>  -> web-next (BFF) -> gateway
       admin.<domain>    -> web-react  (riêng /api -> gateway)
       api.<domain>      -> gateway
  -> gateway: xác thực JWT, xoá header danh tính giả, gắn X-User-Id/X-User-Permissions
  -> order-service (ClusterIP) -> PostgreSQL bên ngoài cluster
```

## 0.3 Đường đi của một commit

```text
git push (repo order-service)
  -> GitLab CI: verify (mvn verify + Testcontainers)
  -> merge main: build image bằng Kaniko, tag $CI_COMMIT_SHA (+ tag "main")
  -> push GitLab Container Registry
  -> job deploy: commit tag mới vào kell-infra/kustomize/overlay/kustomization.yaml
  -> Argo CD thấy commit mới -> sync -> Deployment đổi image -> rolling update
```

Song song còn một đường **Docker Compose qua SSH** (lên một VM/máy chủ đơn) được điều khiển bởi biến `DEPLOY_TARGET`. [Chương 4](#4-đường-deploy-1-docker-compose-qua-ssh) và [5](#5-đường-deploy-2-kubernetes--kustomize) đi qua từng đường.

---

# 1. Tổ chức repository

## 1.1 Thực tế: multi-repo + một repo hạ tầng

Kell tách từ monorepo `kell-be` thành nhiều repo Git độc lập:

| Repo | Vai trò |
|---|---|
| `common` | Thư viện Maven dùng chung, publish lên GitLab Maven Registry |
| `<service>` (mỗi service một repo) | Code + `Dockerfile` + `db/migration` + `.gitlab-ci.yml` của riêng nó |
| `gateway` | Ngoài code, chứa **toàn bộ route API public** (`src/main/resources/gateway/routes/<service>.yml`) đóng gói trong image |
| `ci-base` | Template GitLab CI dùng chung + `service-template/` để sinh service mới |
| `kell-infra` | Compose, Kustomize, Argo CD, Helm values, script vận hành, runbook. **Không chứa code app** |
| `docs` | Spec, hướng dẫn deploy, kế hoạch migration |

## 1.2 Vì sao

- **Tách "ứng dụng" khỏi "trạng thái mong muốn của môi trường"**: repo app sinh ra image; repo `kell-infra` nói môi trường đang chạy image nào. Đây là nền tảng của GitOps (K8s guide Chương 22).
- Mỗi service tự build image từ repo của mình → không còn `COPY ../common` trong Dockerfile (build context không vượt ra ngoài repo).
- `common` là **artifact có version**, không phải source copy → thay đổi `common` đi qua publish, có kiểm soát.

## 1.3 Route gateway nằm trong image gateway

```yaml
# kell-wp/gateway/src/main/resources/gateway/routes/order-service.yml
service:
  name: order-service
  uri: http://order-service:8085        # trước đây: lb://order-service (Eureka)
  circuit-breaker: order-service
  connect-timeout: 5000
  response-timeout: 5000

endpoints:
  - path: /api/orders/**
    authentication-required: true
    required-permissions: []
```

Hệ quả vận hành: thêm API public = sửa repo `gateway` → build image gateway mới. Rollback route = rollback image gateway (`kell-infra/docs/rollback.md`). Một nguồn sự thật cho mọi môi trường (Compose, K8s, local).

> **Bài học về tài liệu lệch nhau:** `docs/DEPLOYMENT.md` vẫn mô tả route được mount từ ConfigMap trong `kell-infra`, còn `README.md` và `kell-infra/README.md` nói route nằm trong image. Tương tự, tên biến trigger CI khác nhau giữa các tài liệu (`GITOPS_STAGING_TRIGGER_*`, `GITOPS_TRIGGER_*`) trong khi template thật dùng `GITOPS_USERNAME`/`GITOPS_TOKEN`. Khi hệ thống đổi kiến trúc, **cập nhật hoặc xoá tài liệu cũ cùng PR** — tài liệu sai nguy hiểm hơn không có tài liệu.

---

# 2. Dockerfile thực tế

## 2.1 Spring Boot service: một Dockerfile, hai image

```dockerfile
# kell-wp/order-service/Dockerfile (rút gọn chú thích)

# Stage riêng cho migration: CI build bằng --target migration, tag <sha>-migrations.
# Chỉ chứa các file SQL đã review; credential được truyền lúc chạy.
FROM flyway/flyway:11-alpine AS migration
COPY db/migration /flyway/sql

FROM maven:3.9-eclipse-temurin-21-alpine AS build
WORKDIR /app
ARG COMMON_MAVEN_REPOSITORY_URL
ARG GITLAB_MAVEN_USERNAME
ARG GITLAB_MAVEN_TOKEN
ENV COMMON_MAVEN_REPOSITORY_URL=${COMMON_MAVEN_REPOSITORY_URL} \
    GITLAB_MAVEN_USERNAME=${GITLAB_MAVEN_USERNAME} \
    GITLAB_MAVEN_TOKEN=${GITLAB_MAVEN_TOKEN}
COPY pom.xml .
COPY .mvn/settings.xml .mvn/settings.xml
RUN mvn -s .mvn/settings.xml dependency:go-offline -B
COPY src ./src
COPY db ./db
RUN mvn -s .mvn/settings.xml clean package -DskipTests -B

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=build /app/target/order-service-*.jar app.jar
RUN chown -R appuser:appgroup /app
USER appuser
EXPOSE 8085
HEALTHCHECK --interval=15s --timeout=10s --retries=5 --start-period=45s \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8085/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Làm tốt**

| Điểm | Liên hệ |
|---|---|
| Multi-stage: build bằng JDK + Maven, chạy bằng JRE Alpine | Docker guide 5.2 |
| `pom.xml` + `dependency:go-offline` trước `COPY src` → cache dependency | Docker guide 3.1 |
| Chạy bằng user không phải root | Docker guide 13.1 |
| `ENTRYPOINT` dạng exec form → java là PID 1, nhận SIGTERM | Docker guide 12.3 |
| **Stage `migration` trong cùng Dockerfile**: migration image và app image build từ cùng commit, cùng bộ SQL | DB guide 9.2 |

**Nên cải thiện**

1. **Token Maven đi qua `ARG` + `ENV`**: ở stage `build`, `GITLAB_MAVEN_TOKEN` nằm trong metadata của layer. Image cuối không chứa stage này (multi-stage), nhưng nếu bật cache layer từ xa hoặc ai đó push stage `build`, token lộ. Dùng BuildKit secret mount:

   ```dockerfile
   RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \
       mvn -B dependency:go-offline
   ```

   Với `CI_JOB_TOKEN` (hết hạn khi job kết thúc) rủi ro thấp, nhưng thói quen đúng quan trọng khi đổi sang token dài hạn.
2. **Không có giới hạn heap**: không có `-XX:MaxRAMPercentage` → JVM mặc định dùng 25% memory limit (`1Gi` → heap ~256MB). Hoặc app thiếu heap, hoặc phải đoán. Thêm `JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"` (K8s guide Chương 14).
3. **Jar không tách layer**: mỗi lần đổi một dòng code, layer ~80–100MB đổi theo. Dùng `java -Djarmode=tools ... extract --layers` (Docker guide 5.2) → push/pull nhanh hơn — quan trọng với sự cố pull `unexpected EOF` ở [11](#11-nhật-ký-sự-cố-thực-tế).
4. `HEALTHCHECK` gọi `/actuator/health` tổng (gồm cả DB). Trong Compose chấp nhận được; Kubernetes bỏ qua `HEALTHCHECK` và đã dùng probe riêng ([5.4](#54-probe-tài-nguyên-và-cấu-hình)).
5. Ghim `flyway/flyway:11-alpine` theo major là hợp lý; với base image runtime nên để Renovate/Dependabot nâng định kỳ.

## 2.2 web-react: SPA phục vụ bằng nginx

```dockerfile
# kell-wp/web-react/Dockerfile
FROM node:22-alpine AS build
WORKDIR /app
ENV HUSKY=0                    # tắt git hook khi build trong container
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 3000
HEALTHCHECK --interval=15s --timeout=5s --retries=5 --start-period=10s \
  CMD wget -q -O /dev/null http://localhost:3000/ || exit 1
```

- Đúng mẫu ở Docker guide Chương 6: Node chỉ dùng để build, runtime là nginx.
- `ENV HUSKY=0` — chi tiết thực tế hay gặp: script `prepare` của husky sẽ lỗi trong container không có `.git`.
- **Nên cải thiện:** `nginx:1.27-alpine` mặc định chạy master process bằng root. Dùng `nginxinc/nginx-unprivileged` (nghe cổng ≥ 1024 — vốn đã là 3000) và bật `readOnlyRootFilesystem` trong K8s (FE guide 17.2).

## 2.3 web-next: Next.js standalone

```dockerfile
# kell-wp/web-next/Dockerfile (rút gọn)
FROM node:22-alpine AS dependencies
COPY package.json package-lock.json ./
RUN npm ci

FROM node:22-alpine AS build
COPY --from=dependencies /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:22-alpine AS runtime
ENV NODE_ENV=production HOSTNAME=0.0.0.0 PORT=3000
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=build --chown=appuser:appgroup /app/public ./public
COPY --from=build --chown=appuser:appgroup /app/.next/standalone ./
COPY --from=build --chown=appuser:appgroup /app/.next/static ./.next/static
USER appuser
HEALTHCHECK ... CMD node -e "fetch('http://localhost:3000/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
CMD ["node", "server.js"]
```

Ba điểm đáng học:

- `output: 'standalone'` của Next.js → runtime chỉ cần thư mục `standalone` (đã tự cắt `node_modules`), image nhỏ hơn nhiều so với copy cả `node_modules`.
- `HOSTNAME=0.0.0.0` — nếu không, server nghe `localhost` trong container và probe/Service không vào được (Docker guide 8.2).
- Healthcheck viết bằng chính `node` (không cần cài `curl`/`wget`).

Khác với `web-react`, đây là **SPA + BFF có server**: trình duyệt chỉ có cookie HttpOnly, `web-next` giữ token và gọi `gateway` (FE guide 9.1–9.2). Hai frontend trong cùng hệ thống minh hoạ đúng hai mô hình auth của FE guide.

---

# 3. CI: template dùng chung

## 3.1 Repo service chỉ có vài dòng

```yaml
# kell-wp/order-service/.gitlab-ci.yml
include:
  - project: '<namespace>/ci-base'
    ref: main
    file: '/templates/java-spring.gitlab-ci.yml'
  - project: '<namespace>/ci-base'
    ref: main
    file: '/templates/docker-build.gitlab-ci.yml'
  - project: '<namespace>/ci-base'
    ref: main
    file: '/templates/deploy.gitlab-ci.yml'
  - local: '/.gitlab/migration-image.gitlab-ci.yml'

variables:
  SERVICE_NAME: order-service
```

Mọi service có **cùng** các stage `verify → publish → docker → deploy`. Sửa quy trình một chỗ (`ci-base`) là áp dụng cho tất cả.

> **Lưu ý:** `ref: main` nghĩa là mọi pipeline luôn dùng template mới nhất — tiện nhưng một commit lỗi ở `ci-base` làm đỏ pipeline của **mọi** repo cùng lúc. Khi số repo lớn, cân nhắc ghim `ref` theo tag (`v3`) và nâng có chủ đích.

## 3.2 Verify: Testcontainers cần Docker trong CI

```yaml
# kell-wp/ci-base/templates/java-spring.gitlab-ci.yml (trích)
verify:
  image: maven:3.9-eclipse-temurin-21
  services:
    - name: docker:27-dind
      alias: docker
      command: ["--tls=false"]
  variables:
    DOCKER_HOST: "tcp://docker:2375"
    DOCKER_TLS_CERTDIR: ""
    TESTCONTAINERS_HOST_OVERRIDE: "docker"
  script:
    - # chặn merge nếu repo dùng common mà không có ArchitectureTest (ArchUnit)
    - mvn -B verify
  artifacts:
    reports:
      junit: [target/surefire-reports/TEST-*.xml, target/failsafe-reports/TEST-*.xml]
```

- Test chạy **PostgreSQL thật** bằng Testcontainers và áp chính bộ `db/migration` của repo → migration hỏng là CI đỏ (DB guide 10.4, 9.5).
- `TESTCONTAINERS_HOST_OVERRIDE: docker` — container được tạo trên service `dind`, nên test phải kết nối tới host `docker` chứ không phải `localhost` (cùng bẫy `localhost` ở Docker guide 8.2, trong bối cảnh CI).
- Có **luật kiến trúc** chạy trong CI (ArchUnit `TrustedContextRules`): service phụ thuộc `common` bắt buộc có test này; ngoại lệ phải ghi lý do. Đây là cách biến quy ước thành thứ máy kiểm tra được.
- JUnit report hiển thị trong tab Tests của merge request.

> **Đánh đổi:** `docker:dind` với `--tls=false` chạy container privileged trên runner. Chấp nhận được với runner riêng của team; với runner dùng chung nhiều dự án thì nên cân nhắc runner có Docker socket riêng hoặc Testcontainers Cloud.

## 3.3 Build image bằng Kaniko

```yaml
# kell-wp/ci-base/templates/docker-build.gitlab-ci.yml (trích)
docker-build:
  image: { name: gcr.io/kaniko-project/executor:debug, entrypoint: [""] }
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
  script:
    - >-
      /kaniko/executor
      --context "$CI_PROJECT_DIR"
      --dockerfile "$CI_PROJECT_DIR/Dockerfile"
      --destination "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"
      --destination "$CI_REGISTRY_IMAGE:main"
      --build-arg GITLAB_MAVEN_TOKEN="$CI_JOB_TOKEN"
```

- Kaniko build image **không cần Docker daemon** → không cần privileged cho bước build.
- Mỗi image có **hai tag**: `$CI_COMMIT_SHA` (bất biến, truy ngược được commit) và `main` (tag trôi).
- Image migration build riêng với `--target migration`, tag `<sha>-migrations`.

**Nên cải thiện**

- Dự án Kaniko gốc của Google đã ngừng phát triển (repo được archive năm 2025). Phương án thay: BuildKit rootless (`moby/buildkit` + `buildctl`), Buildah, hoặc bản fork được duy trì. Đồng thời có được `--mount=type=secret`/`type=cache` (Docker guide 7.1).
- Chưa có bước **quét CVE** và **SBOM** sau build (Docker guide 13.3).
- Tag `main` vẫn được đường Compose dùng làm mặc định → xem [4.4](#44-rollback-và-tag-trôi).

## 3.4 Deploy = commit vào repo hạ tầng

```yaml
# kell-wp/ci-base/templates/deploy.gitlab-ci.yml (trích, đã rút gọn)
# Job của app KHÔNG BAO GIỜ chạy kubectl. Nó ghi tag image mong muốn vào kell-infra,
# Argo CD sẽ sync cluster từ Git.
deploy:
  image: { name: alpine/git:2.47.2, entrypoint: [""] }
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
  variables:
    REGISTRY_SETTLE_SECONDS: "90"
  script:
    - |
      image="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"
      sleep "$REGISTRY_SETTLE_SECONDS"
      for attempt in 1 2 3; do
        git clone --branch main "$auth_repo_url" kell-infra && cd kell-infra
        ./scripts/update-image-tag.sh "$SERVICE_NAME" "$image"
        git diff --quiet -- kustomize/overlay/kustomization.yaml && exit 0   # đã đúng rồi
        git add kustomize/overlay/kustomization.yaml
        git commit -m "Deploy $SERVICE_NAME $CI_COMMIT_SHORT_SHA"
        git pull --rebase origin main || { cd ..; sleep $((attempt*2)); continue; }
        git push origin HEAD:main && exit 0
        cd ..; sleep $((attempt*2))
      done
      exit 1
```

Các điểm thiết kế đáng chú ý:

| Điểm | Vì sao |
|---|---|
| App CI không có quyền `kubectl` | Thu hẹp quyền: lộ token CI của một service không cho phép sửa cluster |
| Mỗi deploy = một commit có thông điệp `Deploy <service> <sha>` | Lịch sử deploy chính là `git log`; rollback = `git revert` |
| **Idempotent**: nếu file đã trỏ đúng image thì thoát 0 | Chạy lại job không tạo commit rỗng |
| `pull --rebase` + retry 3 lần | Nhiều service merge cùng lúc cùng sửa một file → tránh xung đột push |
| Commit bằng tài khoản bot (`kell-gitops-bot`) | Phân biệt thay đổi tự động với thay đổi của người |

**Nên cải thiện:** `sleep 90` ("chờ registry ổn định") là workaround cho sự cố mirror ở [11](#11-nhật-ký-sự-cố-thực-tế). Cách chắc chắn hơn: kiểm tra manifest đã tồn tại (`crane manifest` / `docker manifest inspect`) và ghi **digest** (`@sha256:...`) thay vì tag vào Kustomize — node không thể kéo nhầm nội dung, và không cần đoán thời gian chờ.

---

# 4. Đường deploy 1: Docker Compose qua SSH

Dùng khi môi trường là **một VM/máy chủ đơn** có Docker. Tài liệu: `kell-wp/kell-infra/docs/compose-cicd.md`.

## 4.1 compose.yml đáng học

```yaml
# kell-wp/kell-infra/compose/docker-compose.yml (trích)
x-app: &app                       # YAML anchor: cấu hình chung cho mọi app
  restart: unless-stopped
  stop_grace_period: 40s          # đủ cho Spring Boot graceful shutdown
  logging:
    driver: json-file
    options: { max-size: "20m", max-file: "5" }   # xoay vòng log, chống đầy disk

services:
  nginx:
    <<: *app
    image: ${NGINX_IMAGE}
    ports: ["${NGINX_HTTP_PORT}:80"]              # DUY NHẤT nginx được publish
    volumes: ["./nginx/nginx.conf:/etc/nginx/nginx.conf:ro"]

  postgres:
    image: ${POSTGRES_IMAGE}
    profiles: ["compose-db"]                      # chỉ chạy khi bật profile; deploy không bật
    ports: ["127.0.0.1:5432:5432"]                # nếu chạy thì chỉ bind localhost
    volumes: [postgres_data:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USERNAME} -d ${USER_DB_NAME}"]

  order-service:
    <<: *app
    image: ${ORDER_SERVICE_IMAGE}
    environment:
      DB_JDBC_URL: jdbc:postgresql://${DB_HOST}:${DB_PORT}/${ORDER_DB_NAME}
      DB_USERNAME: ${ORDER_DB_USERNAME:-${DB_USERNAME}}   # role riêng, fallback role chung
      DB_PASSWORD: ${ORDER_DB_PASSWORD:-${DB_PASSWORD}}
```

| Kỹ thuật | Liên hệ |
|---|---|
| Anchor `x-app` + merge key `<<:` để không lặp cấu hình | Compose extension field |
| Xoay vòng log `json-file` | Docker guide 12.4 — không có là đầy disk |
| `stop_grace_period: 40s` | Docker guide 12.3 |
| Postgres sau `profiles` | DB nằm ngoài; profile cho người muốn chạy DB local |
| `${X:-${Y}}` | Role DB riêng cho từng service, chưa có thì dùng chung |

## 4.2 Chỉ publish nginx — một quyết định bảo mật

Backend **tin** header `X-User-Id`, `X-User-Permissions` do gateway gắn. Nếu publish cổng `8085` của `order-service` ra host, ai trong mạng cũng gọi thẳng và tự đặt `X-User-Id: 1` → mạo danh admin.

Vì vậy: chỉ nginx có `ports:`. Khi cần debug, có file override riêng, **chỉ bind `127.0.0.1`**:

```yaml
# kell-wp/kell-infra/compose/docker-compose.debug-ports.yml (trích)
# Không dùng trên host dùng chung/đã deploy: cổng service đi vòng qua gateway.
services:
  gateway:       { ports: ["127.0.0.1:8080:8080"] }
  order-service: { ports: ["127.0.0.1:8085:8085"] }
```

```bash
docker compose --env-file .env -f compose/docker-compose.yml \
  -f compose/docker-compose.debug-ports.yml up -d
```

Trên Kubernetes, cùng nguyên tắc này được thực thi bằng NetworkPolicy ([5.5](#55-networkpolicy-hiện-thực-hoá-mô-hình-tin-cậy)).

## 4.3 Job deploy

```text
kell-infra/.gitlab-ci.yml — job deploy-compose (tóm tắt)

1. Kiểm tra đủ biến bắt buộc:  : "${DEPLOY_HOST:?Missing ...}"
2. Giải mã SSH key từ biến base64 (biến Masked của GitLab không nhận chuỗi nhiều dòng)
3. known_hosts lấy từ biến SSH_KNOWN_HOSTS (fallback ssh-keyscan)
4. Sinh .env.deploy từ biến CI: image của từng service, DB_HOST, *_DB_NAME, secret
   - nếu pipeline được trigger cho COMPONENT=order-service thì ORDER_SERVICE_IMAGE=$IMAGE (tag SHA)
5. scp compose + nginx.conf + .env lên /opt/kell
6. ssh: docker login (mật khẩu qua stdin) -> compose pull -> compose up -d --remove-orphans -> compose ps
7. Dọn: container prune + image prune -a --filter until=168h  (KHÔNG prune volume)
```

Một số chi tiết tốt:

- `: "${VAR:?message}"` — fail sớm với thông báo rõ khi thiếu biến, thay vì deploy nửa vời.
- `docker login --password-stdin` — mật khẩu không nằm trong command line (`ps`, log).
- `validate-compose` chạy `docker compose config -q` với `.env.example` ở mọi pipeline → file compose sai cú pháp bị chặn trước khi deploy.
- Dọn image cũ **hơn 7 ngày** chứ không dọn hết → vẫn còn image cũ trên máy để rollback nhanh.

## 4.4 Rollback và tag trôi

Rollback Compose: chạy lại pipeline với biến image trỏ về tag cũ.

> **Bẫy đang tồn tại:** khi pipeline không được trigger bởi một service cụ thể (chạy tay, hoặc service khác deploy), các service còn lại lấy mặc định `...:main`. Tag `main` luôn là bản mới nhất đã build → deploy service A có thể **vô tình kéo bản mới của service B** chưa ai kiểm tra. Đường Kubernetes không bị vì Kustomize ghi SHA cho từng service.
>
> **Sửa:** lưu tag đang chạy của từng service trong Git (giống `kustomization.yaml`) và để Compose đọc từ đó, hoặc ghi lại `.env` đang chạy trên server làm "trạng thái hiện tại" và chỉ thay đúng service được deploy.

---

# 5. Đường deploy 2: Kubernetes + Kustomize

Cấu trúc:

```text
kell-wp/kell-infra/kustomize/
├── base/                      # mô tả chung, image placeholder
│   ├── kustomization.yaml     # danh sách resource + patch rollout chung
│   ├── namespace.yaml
│   ├── network-policies.yaml
│   ├── pod-disruption-budgets.yaml
│   ├── runtime-config.yaml    # KHÔNG nằm trong resources — xem chương 7
│   ├── gateway.yaml, user-service.yaml, order-service.yaml, ...
│   └── web-next.yaml, web-react.yaml
└── overlay/                   # môi trường dev (cluster đơn node)
    ├── kustomization.yaml     # namespace, image thật + tag SHA, patch HPA
    ├── ingress.yaml
    └── cloudflared.yaml
```

## 5.1 Một service = Deployment + Service + HPA

```yaml
# kell-wp/kell-infra/kustomize/base/order-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: order-service }
spec:
  # KHÔNG có spec.replicas: HPA sở hữu số replica
  selector: { matchLabels: { app.kubernetes.io/name: order-service } }
  template:
    metadata: { labels: { app.kubernetes.io/name: order-service } }
    spec:
      containers:
        - name: order-service
          image: registry.example.invalid/kell/order-service:replace-me   # overlay thay
          ports: [{ containerPort: 8085, name: http }]
          envFrom:
            - configMapRef: { name: kell-runtime-config }
            - secretRef:    { name: kell-runtime-secrets }
            # Role DB riêng; đặt CUỐI để ghi đè DB_USERNAME/DB_PASSWORD chung
            - secretRef:    { name: kell-db-order-service, optional: true }
          env:
            - { name: DB_JDBC_URL, value: "jdbc:postgresql://$(DB_HOST):$(DB_PORT)/$(ORDER_DB_NAME)" }
          resources:
            requests: { cpu: 200m, memory: 512Mi }
            limits:   { cpu: "1", memory: 1Gi }
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            failureThreshold: 18
            periodSeconds: 10
          readinessProbe: { httpGet: { path: /actuator/health/readiness, port: http }, periodSeconds: 10, timeoutSeconds: 3 }
          livenessProbe:  { httpGet: { path: /actuator/health/liveness,  port: http }, periodSeconds: 20, timeoutSeconds: 3 }
---
apiVersion: v1
kind: Service
metadata: { name: order-service }
spec:
  type: ClusterIP
  selector: { app.kubernetes.io/name: order-service }
  ports: [{ name: http, port: 8085, targetPort: http }]
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: order-service }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: order-service }
  minReplicas: 2
  maxReplicas: 6
  metrics: [{ type: Resource, resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } } }]
```

Đọc kỹ từng chi tiết:

| Chi tiết | Ý nghĩa | K8s guide |
|---|---|---|
| Không có `spec.replicas` | Nếu có, mỗi lần Argo CD sync sẽ đặt lại về con số trong Git, "đánh nhau" với HPA | 19 |
| Label chuẩn `app.kubernetes.io/name` | Selector, NetworkPolicy, PDB, Promtail, script troubleshoot dùng chung một label | 8 |
| Port có tên `http`, probe/Service tham chiếu theo tên | Đổi số cổng chỉ sửa một chỗ | 9 |
| `envFrom` nhiều nguồn, nguồn sau ghi đè nguồn trước | Cơ chế ghi đè credential theo service | 12 |
| `$(DB_HOST)` trong `env` | Kubernetes tự thay bằng biến đã định nghĩa trước (kể cả từ `envFrom`) | 12 |
| `secretRef ... optional: true` | Pod vẫn chạy khi secret riêng chưa được tạo | 12 |
| `startupProbe` 18 × 10s = tối đa 180s | Spring Boot khởi động chậm không bị liveness giết sớm | 15 |
| Readiness và liveness dùng **hai** endpoint khác nhau | Readiness có thể phụ thuộc DB; liveness thì không | 15 |

## 5.2 Patch rollout chung cho mọi Deployment

```yaml
# kell-wp/kell-infra/kustomize/base/kustomization.yaml (trích)
patches:
  - target: { kind: Deployment }        # áp cho TẤT CẢ Deployment trong base
    patch: |-
      - op: add
        path: /spec/strategy
        value:
          type: RollingUpdate
          rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
      - op: add
        path: /spec/template/spec/terminationGracePeriodSeconds
        value: 45
      - op: add
        path: /spec/template/spec/containers/0/lifecycle
        value:
          preStop:
            exec: { command: ["sleep", "10"] }
```

Đây chính là công thức zero-downtime ở K8s guide Chương 20, viết **một lần** cho mọi service:

```text
maxUnavailable: 0       -> pod mới Ready rồi mới bỏ pod cũ
preStop sleep 10        -> trong 10s đầu, pod cũ vẫn phục vụ trong khi endpoint/ingress gỡ nó ra
graceful shutdown (30s) -> Spring Boot xử lý nốt request đang chạy
terminationGrace 45s    -> 10 + 30 + dư  < 45, không bị SIGKILL giữa chừng
```

> **Bẫy ẩn:** `preStop` gọi binary `sleep` **trong image**. Image Alpine có sẵn; nếu chuyển sang distroless sẽ không có `sleep` → hook lỗi. Kubernetes có action `lifecycle.preStop.sleep: { seconds: 10 }` (bật mặc định từ 1.30) không cần binary nào trong image.

## 5.3 Overlay: môi trường cụ thể

```yaml
# kell-wp/kell-infra/kustomize/overlay/kustomization.yaml (trích)
namespace: dev
resources: [../base, ingress.yaml, cloudflared.yaml]
images:
  - name: registry.example.invalid/kell/order-service       # placeholder trong base
    newName: registry.gitlab.com/<namespace>/order-service
    newTag: d0056f63a3bdece736c7c73e6ba060eecfc4373c          # CI ghi SHA vào đây
  - name: registry.example.invalid/kell/wallet-service
    newName: registry.gitlab.com/<namespace>/wallet-service
    newTag: main                                              # <- còn sót tag trôi
patches:
  # Cluster đơn node: mọi HPA min 1, riêng đường request chính giữ 2
  - target: { kind: HorizontalPodAutoscaler }
    patch: |-
      - op: replace
        path: /spec/minReplicas
        value: 1
  - target: { kind: HorizontalPodAutoscaler, name: "^(gateway|user-service|web-next)$" }
    patch: |-
      - op: replace
        path: /spec/minReplicas
        value: 2
  - target: { kind: Deployment }
    patch: |-
      - op: add
        path: /spec/revisionHistoryLimit
        value: 2
      - op: add
        path: /spec/template/spec/imagePullSecrets
        value: [{ name: gitlab-registry }]
```

- Transformer `images:` thay placeholder trong base → base không gắn với registry nào.
- `target` có thể lọc theo **regex tên** (`^(gateway|user-service|web-next)$`).
- `revisionHistoryLimit: 2` giảm số ReplicaSet cũ trên cluster nhỏ.
- **`wallet-service` vẫn trỏ `:main`** — service đó chưa đi qua job deploy mới. Với `imagePullPolicy` mặc định (`IfNotPresent` khi tag không phải `latest`), node đã có image `main` cũ sẽ **không kéo lại** → "build rồi mà cluster vẫn chạy bản cũ". Xem quy trình kiểm tra image drift ở [6.3](#63-image-drift-build-rồi-mà-cluster-vẫn-chạy-bản-cũ).

Kiểm tra output trước khi commit:

```bash
kubectl kustomize kustomize/overlay | less
kubectl kustomize kustomize/overlay | grep 'image: '
kubectl diff -k kustomize/overlay           # so với cluster đang chạy
```

Pipeline `kell-infra` có job `validate-k8s` chạy `kubectl kustomize` để render được mới cho merge.

## 5.4 Probe, tài nguyên và cấu hình

Cấu hình liên quan nằm trong `kell-runtime-config`:

```yaml
MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED: "true"   # bật /actuator/health/liveness & /readiness
SPRING_PROFILES_ACTIVE: k8s
```

Nhận xét về tài nguyên `requests 200m/512Mi`, `limits 1 CPU/1Gi`:

- Có `requests` → scheduler biết đặt pod ở đâu, HPA tính được % CPU (HPA theo CPU **bắt buộc** có CPU request).
- **CPU limit = 1** với JVM: lúc khởi động JIT/GC cần nhiều CPU → bị throttle → startup chậm, dễ chạm `startupProbe`. Nhiều team bỏ CPU limit, chỉ giữ request (K8s guide 13).
- Memory limit 1Gi nhưng image không đặt `MaxRAMPercentage` ([2.1](#21-spring-boot-service-một-dockerfile-hai-image)).

## 5.5 NetworkPolicy hiện thực hoá mô hình tin cậy

```yaml
# kell-wp/kell-infra/kustomize/base/network-policies.yaml (rút gọn)
# 1. Chặn mọi ingress trong namespace
kind: NetworkPolicy
metadata: { name: default-deny-ingress }
spec: { podSelector: {}, policyTypes: [Ingress] }
---
# 2. Edge (ingress-nginx, cloudflared) chỉ vào được web-next, web-react, gateway
metadata: { name: allow-edge-to-public }
spec:
  podSelector:
    matchExpressions: [{ key: app.kubernetes.io/name, operator: In, values: [web-next, web-react, gateway] }]
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: ingress-nginx } }
        - podSelector: { matchLabels: { app.kubernetes.io/name: cloudflared } }
      ports: [{ port: http }]
---
# 3. web-next (BFF) -> gateway
# 4. gateway + các backend -> backend   (Feign, /api/internal/**)
# 5. namespace observability -> mọi pod (Prometheus scrape)
```

```text
Internet ──> cloudflared / ingress-nginx ──> web-next, web-react, gateway
                                     web-next ──> gateway
                                      gateway ──> *-service
                                    *-service ──> *-service
                        observability (ns) ──> mọi pod
Egress: mở (DB ở ngoài cluster)
```

- Đúng mẫu "default deny + mở từng đường" ở K8s guide 18 / Lab 25.
- Policy dùng **tên cổng** (`port: http`) → tự khớp với mọi service dù số cổng khác nhau.
- `kubernetes.io/metadata.name` là label Kubernetes tự gắn cho mọi namespace → không cần tự đánh label.
- File ghi rõ: *chỉ có hiệu lực khi CNI hỗ trợ NetworkPolicy*. Docker Desktop/kind mặc định có thể **không thực thi** — policy nằm đó nhưng không chặn gì. Kiểm tra bằng thử nghiệm thật (K8s guide Lab NetworkPolicy), đừng chỉ nhìn manifest.
- **Nên bổ sung:** egress policy (ít nhất chặn backend gọi ra Internet tuỳ ý, chỉ cho DNS + IP database).

## 5.6 PodDisruptionBudget và số replica

```yaml
# kell-wp/kell-infra/kustomize/base/pod-disruption-budgets.yaml (trích)
# Mọi request đã đăng nhập đi web-next -> gateway -> user-service (kiểm token).
# Giữ ít nhất 1 pod mỗi loại khi drain node. Cần >= 2 replica, nếu không drain sẽ bị chặn.
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: gateway }
spec:
  minAvailable: 1
  selector: { matchLabels: { app.kubernetes.io/name: gateway } }
```

Chú thích trong file nói đúng cái bẫy kinh điển: PDB `minAvailable: 1` + chỉ 1 replica → `kubectl drain` **treo mãi**. Vì vậy overlay giữ `minReplicas: 2` đúng cho ba service có PDB. Hai file (PDB ở base, HPA ở overlay) phụ thuộc nhau — nếu sửa một bên phải nhớ bên kia; nên có test render kiểm tra điều kiện này.

---

# 6. GitOps với Argo CD

## 6.1 Application

```yaml
# kell-wp/kell-infra/observability/argocd/kell-dev-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: kell-dev, namespace: argocd }
spec:
  project: default
  source:
    repoURL: https://gitlab.com/<namespace>/kell-infra.git
    targetRevision: main
    path: kustomize/overlay
  destination: { server: https://kubernetes.default.svc, namespace: dev }
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions: [CreateNamespace=true, RespectIgnoreDifferences=true]
  ignoreDifferences:
    - group: ""
      kind: ConfigMap
      name: kell-runtime-config
      namespace: dev
      jsonPointers: [/data/DB_HOST, /data/DB_PORT]
```

| Tuỳ chọn | Hệ quả |
|---|---|
| `automated` | Commit vào `main` của `kell-infra` = deploy |
| `prune: true` | Xoá resource khỏi Git → xoá khỏi cluster |
| `selfHeal: true` | Ai `kubectl edit/apply` tay → Argo đưa về đúng Git (xem sự cố 17 ở [11](#11-nhật-ký-sự-cố-thực-tế)) |
| `ignoreDifferences` + `RespectIgnoreDifferences` | Hai field do runtime quản lý không bị Argo ghi đè về placeholder |

> **Nguyên tắc của Kell:** *chỉ một thứ được apply vào cluster*. GitLab CI không `kubectl apply` trong đường chính; job `deploy-k8s` chỉ là **fallback thủ công**. Hai hệ thống cùng apply một bộ manifest sẽ ghi đè lẫn nhau.

## 6.2 Lệnh vận hành Argo

```bash
# Trạng thái sync/health và revision đang chạy
kubectl -n argocd get application kell-dev \
  -o jsonpath='sync={.status.sync.status} health={.status.health.status} revision={.status.sync.revision}{"\n"}'

# Có commit mới mà Argo chưa thấy -> hard refresh
kubectl -n argocd annotate application kell-dev argocd.argoproj.io/refresh=hard --overwrite

# So với commit mới nhất của repo hạ tầng
git -C kell-infra log -1 --oneline
```

## 6.3 Image drift: "build rồi mà cluster vẫn chạy bản cũ"

Runbook `kell-infra/docs/runbooks/operation-command-log.md` chia vấn đề thành **5 tầng** — một cách debug đáng copy cho mọi hệ thống GitOps:

| Tầng | Câu hỏi | Kiểm tra | Dấu hiệu tốt |
|---|---|---|---|
| Registry | Image đã được push? | `docker manifest inspect <image>:<sha>` | Thành công |
| Repo GitOps | CI đã ghi tag vào `kell-infra`? | `kubectl kustomize kustomize/overlay \| grep image:` | Ra đúng `<sha>` |
| Argo CD | Argo đã sync commit đó? | revision của Application | Bằng commit mới nhất |
| Deployment | K8s đã nhận image mới? | `kubectl get deploy x -o jsonpath='{..image}'` | Bằng image render |
| Pod | Rollout/pull xong chưa? | `image` + `imageID` của pod | `imageID` có digest mới |

```bash
kubectl -n dev get pods -l app.kubernetes.io/name=web-next \
  -o jsonpath='{range .items[*]}{.metadata.name}{" image="}{.spec.containers[0].image}{" imageID="}{.status.containerStatuses[0].imageID}{" ready="}{.status.containerStatuses[0].ready}{"\n"}{end}'
```

Đọc kết quả:

- Registry không có image → job build lỗi.
- Render vẫn là `:main` hoặc SHA cũ → job deploy của app không commit được (sai `GITOPS_TOKEN`...).
- Argo revision cũ → chưa poll, hard refresh.
- Deployment cũ dù Argo `Synced` → đọc lỗi sync của Argo.
- Pod `imageID` cũ/rỗng → rollout kẹt hoặc pull lỗi.

Kell gói tất cả vào một lệnh: `./scripts/troubleshoot.sh image-sync <service> [image]`. Đây là bài học vận hành quan trọng: **biến kinh nghiệm debug thành script**.

---

# 7. Config và secret ngoài Git

## 7.1 Ba lớp cấu hình

| Lớp | Ở đâu | Ví dụ | Ai đổi |
|---|---|---|---|
| Mặc định của app | `application.yml` trong image | `server.port: 8085`, `datasource.url: ${DB_JDBC_URL:...}` | Dev, qua code |
| Cấu hình không bí mật theo môi trường | ConfigMap `kell-runtime-config` | `SPRING_PROFILES_ACTIVE=k8s`, URL nội bộ, tên DB, CORS origins | Ops |
| Bí mật | Secret `kell-runtime-secrets`, `kell-db-<service>`, `gitlab-registry`, `cloudflared-token` | DB password, `JWT_SECRET`, `INTERNAL_SERVICE_KEY` | Ops, không qua Git |

```yaml
# kell-wp/order-service/src/main/resources/application.yml (trích)
server:
  port: 8085
spring:
  datasource:
    url: ${DB_JDBC_URL:jdbc:postgresql://localhost:5432/order_db}
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:postgres}
logging:
  pattern:
    console: "[%X{X-Request-Id}] %d{ISO8601} %level %logger{36} - %msg%n"
```

Mẫu `${ENV:default}`: chạy local không cần gì, môi trường thật ghi đè bằng biến. Đúng nguyên tắc "một image, nhiều môi trường" (Docker guide 11.1).

> **Nên cải thiện:** mặc định `postgres/postgres` trong `application.yml` nghĩa là nếu môi trường thật **quên** đặt biến, app vẫn thử kết nối bằng credential mặc định thay vì fail ngay. Với credential, nên không có default trong profile production (hoặc dùng `spring.config.activate.on-profile` cho default local).

## 7.2 Bootstrap runtime: tạo ConfigMap/Secret từ `.env` không commit

```bash
cp .env.example .env          # .env nằm trong .gitignore
# sửa DB_HOST, DB_PASSWORD, JWT_SECRET, ...
./scripts/bootstrap-runtime.sh up      # tạo/cập nhật kell-runtime-config, kell-runtime-secrets, gitlab-registry
./scripts/bootstrap-runtime.sh status
```

Điểm thiết kế quan trọng (`kell-infra/docs/runtime-bootstrap.md`): `runtime-config.yaml` **cố ý không nằm** trong `resources` của Kustomize mà Argo sync. Nếu có, mỗi lần sync Argo sẽ đè giá trị thật bằng `replace-me`.

Mẫu tạo/cập nhật secret an toàn, idempotent, không in giá trị:

```bash
kubectl -n dev create secret generic cloudflared-token \
  --from-literal=token="$CLOUDFLARE_TUNNEL_TOKEN" \
  --dry-run=client -o yaml | kubectl apply -f -
```

`--dry-run=client -o yaml | kubectl apply -f -` là thủ thuật chuẩn để "create or update" — `kubectl create` thuần sẽ lỗi nếu đã tồn tại.

## 7.3 Lộ trình nâng cấp quản lý secret

```text
Hiện tại:   .env local + script  ->  K8s Secret
            GitLab CI variables (Masked/Protected) -> .env trên server (Compose)
Tiếp theo:  SOPS / Sealed Secrets  -> secret mã hoá nằm trong Git, Argo sync được
Sau đó:     External Secrets Operator + Vault / cloud secret manager (xoay vòng, audit)
```

Tài liệu Kell chủ động ghi rằng secret manager trả phí chỉ dùng khi threat model production cần — một quyết định chi phí hợp lý cho môi trường dev.

## 7.4 Bẫy `127.0.0.1` trong CI

Job `deploy-k8s` (fallback) có đoạn:

```text
Nếu kubeconfig trỏ tới https://127.0.0.1:<port>
  -> đổi server thành https://host.docker.internal:<port>
  -> đặt --tls-server-name=localhost để chứng chỉ vẫn hợp lệ
```

Vì job chạy **trong container** của GitLab Runner, `127.0.0.1` là chính container đó, không phải máy có Kubernetes. Cùng bẫy `localhost` ở Docker guide 8.2, xuất hiện ở chỗ ít ai ngờ — và `tls-server-name` là cách đúng để không phải tắt kiểm tra TLS.

---

# 8. Edge: Ingress, Cloudflare Tunnel, CORS, Request-Id

## 8.1 Ingress theo host

```yaml
# kell-wp/kell-infra/kustomize/overlay/ingress.yaml (rút gọn)
- host: auction.<domain>          # người dùng: mọi thứ qua BFF
  paths:
    - { path: /api, backend: web-next }
    - { path: /,    backend: web-next }
- host: admin.<domain>            # admin SPA: /api đi thẳng gateway, cùng origin
  paths:
    - { path: /api, backend: gateway }
    - { path: /,    backend: web-react }
- host: api.<domain>              # API public cho client khác
  paths:
    - { path: /,    backend: gateway }
- host: dev.local / admin.dev.local   # đường local, giữ làm phương án rollback
```

Hai frontend minh hoạ hai mô hình trong FE guide:

| Host | Mô hình | `/api` đi đâu | Token ở đâu |
|---|---|---|---|
| `auction` | BFF (Next.js) | `web-next` (route handler của Next gọi gateway) | Server BFF; trình duyệt chỉ có cookie HttpOnly |
| `admin` | SPA cùng origin | Thẳng `gateway` qua Ingress | Theo cơ chế auth của gateway |

Cả hai đều **cùng origin** với API của chúng → không cần CORS cho luồng chính (FE guide 8.2).

## 8.2 Cloudflare Tunnel: public mà không mở cổng

```yaml
# kell-wp/kell-infra/kustomize/overlay/cloudflared.yaml (trích)
spec:
  replicas: 2                     # hai connector: tunnel không rớt khi một pod restart
  template:
    spec:
      containers:
        - name: cloudflared
          image: cloudflare/cloudflared:<version>   # ghim version
          args: [tunnel, --no-autoupdate, --metrics, 0.0.0.0:2000, run]
          env:
            - name: TUNNEL_TOKEN
              valueFrom: { secretKeyRef: { name: cloudflared-token, key: token } }
          readinessProbe: { httpGet: { path: /ready, port: metrics } }
          livenessProbe:  { httpGet: { path: /ready, port: metrics } }
```

```text
Trình duyệt -> Cloudflare (TLS, WAF) -> tunnel (kết nối RA từ cluster) -> cloudflared pod
            -> http://ingress-nginx-controller.ingress-nginx.svc.cluster.local:80 -> Ingress
```

| Lợi ích | Ghi chú |
|---|---|
| Không lộ IP nhà/máy chủ, không mở port router | Kết nối là outbound từ cluster |
| TLS do Cloudflare lo | Không cần cert-manager cho các host public này |
| `--no-autoupdate` + image ghim version | Container không tự đổi binary; nâng cấp qua Git |
| Probe dùng endpoint `/ready` của metrics server | Pod chỉ Ready khi tunnel kết nối được |

Công cụ nội bộ (`grafana.<domain>`, `argocd.<domain>`) đi thẳng từ tunnel tới Service của chúng và **bắt buộc** đặt sau **Cloudflare Access** (đăng nhập bằng danh tính, mặc định từ chối). Ngược lại, **không** đặt Access trước `api.<domain>` vì client API không làm được redirect đăng nhập tương tác.

Database cho dev truy cập từ xa cũng đi qua Cloudflare One (WARP client + route `/32` đúng một IP + Access app theo cổng 5433 + allowlist danh tính) — không DNS public, không mở cổng 5432/5433. Access chỉ là lớp ngoài; vẫn cần user/password Postgres (DB guide 17.1).

## 8.3 CORS chỉ định rõ origin

```yaml
# kell-runtime-config
GATEWAY_CORS_ALLOWED_ORIGINS: https://auction.<domain>,https://admin.<domain>
```

Tài liệu Kell ghi rõ: **cấm wildcard** khi dùng request có credential (FE guide 8.3).

## 8.4 `X-Request-Id`: trace id kiêm idempotency key

Quy ước của Kell (`kell-infra/README.md`):

```text
Client  : sinh X-Request-Id cho MỖI THAO TÁC, retry thì gửi lại ĐÚNG id đó
Edge    : nginx/ingress-nginx KHÔNG tự sinh (generate-request-id=false), chuyển nguyên
BFF     : chuyển nguyên id của trình duyệt (chỉ sinh khi thiếu)
Gateway : - chấp nhận id hợp lệ (8–128 ký tự [A-Za-z0-9._:-])
          - TỪ CHỐI POST/PUT/PATCH/DELETE thiếu id (400)
          - chỉ tự sinh UUID cho request đọc
          - XOÁ X-User-Id, X-User-Permissions, X-Org-Id, X-Internal-Service-Key do client gửi,
            rồi mới gắn giá trị đã xác thực
Service : đưa X-Request-Id, X-User-Id, X-Org-Id vào MDC (log); Feign chuyển tiếp sang service kế
```

Hai bài học:

1. **Một id xuyên suốt** từ trình duyệt tới log của service cuối — tra Loki bằng `requestId` ([10.2](#102-log-tập-trung-với-loki)).
2. **Gateway xoá header danh tính do client tự gửi** trước khi gắn giá trị thật. Thiếu bước này, mô hình "backend tin header của gateway" sụp đổ ngay cả khi NetworkPolicy đúng.

> **Lưu ý thiết kế:** dùng cùng một header cho cả trace và idempotency giúp client đơn giản, nhưng hai khái niệm có vòng đời khác nhau (trace id thường mới cho mỗi lần gửi, idempotency key giữ nguyên qua retry). Nhiều hệ thống tách `Idempotency-Key` riêng (FE guide 6.4) và để tracing dùng `traceparent` (W3C).

---

# 9. Database và migration

## 9.1 Database nằm ngoài cluster

- Mỗi service một database (`order_db`, `user_db`, ...) trên cùng một máy chủ PostgreSQL.
- `kell-infra` **không** chạy database: chỉ truyền host/port/tên/credential.
- Tài liệu ghi rõ lập luận: *không chạy Postgres production trong Docker/Kubernetes khi chưa có vận hành stateful bài bản* — khớp DB guide 1.3 và 16.1.

## 9.2 Role riêng cho từng service

```bash
# .env: ORDER_DB_USERNAME / ORDER_DB_PASSWORD ...
./scripts/db-roles.sh all          # tạo role, grant DML + default privileges
./scripts/bootstrap-runtime.sh up  # tạo secret kell-db-<service>
```

- `DB_USERNAME` (owner) **chỉ dùng cho migration**.
- Mỗi service runtime dùng role chỉ có DML trên database của nó.
- Secret `kell-db-<service>` được liệt kê **cuối** trong `envFrom` nên ghi đè credential chung ([5.1](#51-một-service--deployment--service--hpa)).

Đây chính là mô hình ở DB guide 17.2 (owner / app / readonly), áp dụng thực tế, kể cả phần `default privileges` hay bị quên.

## 9.3 Migration chạy tách khỏi app

```bash
./scripts/db-migrate.sh order-service            # áp migration còn thiếu
./scripts/db-migrate.sh order-service info       # đang ở version nào
./scripts/db-migrate.sh order-service validate   # lỗi nếu file đã chạy bị sửa
./scripts/db-migrate.sh all
./scripts/db-migrate.sh order-service reset --yes   # chỉ chạy được khi .env có ALLOW_DB_RESET=true
```

| Quyết định | Vì sao |
|---|---|
| App khởi động **không** tự migrate | Nhiều pod khởi động cùng lúc không tranh nhau; migration lâu không làm fail `startupProbe` |
| Flyway CLI chạy trong Docker, đọc `../<service>/db/migration` | Không cần cài Flyway; dùng đúng file trong repo service |
| `validate` | Phát hiện ai đó sửa migration đã chạy (DB guide 9.1, quy tắc 1) |
| `reset` cần **hai** khoá: cờ `--yes` và `ALLOW_DB_RESET=true` | Lệnh phá huỷ không thể chạy nhầm trên môi trường thật |
| Image `<sha>-migrations` | Sẵn sàng chạy migration như K8s Job trước rollout, cùng commit với app |

Quy tắc rollback (`docs/DEPLOYMENT.md`, `kell-infra/docs/rollback.md`):

- Không tự động chạy down migration.
- Rollback app **chỉ an toàn** khi migration theo expand/contract (DB guide 9.3).
- Thay đổi schema không tương thích cần runbook riêng.

> **Nợ kỹ thuật đã được ghi nhận:** image migration đã được build nhưng pipeline deploy chưa có bước tự chạy nó. Bước tiếp theo hợp lý: Argo CD **PreSync hook** — một `Job` chạy image `<sha>-migrations` với credential owner, sync chỉ tiếp tục khi Job thành công:
>
> ```yaml
> apiVersion: batch/v1
> kind: Job
> metadata:
>   generateName: order-service-migrate-
>   annotations:
>     argocd.argoproj.io/hook: PreSync
>     argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
> spec:
>   backoffLimit: 0
>   template:
>     spec:
>       restartPolicy: Never
>       containers:
>         - name: flyway
>           image: registry.gitlab.com/<namespace>/order-service:<sha>-migrations
>           args: ["-url=jdbc:postgresql://$(DB_HOST):$(DB_PORT)/$(ORDER_DB_NAME)", "-user=$(DB_USERNAME)", "-password=$(DB_PASSWORD)", "-connectRetries=10", "migrate"]
>           envFrom:
>             - configMapRef: { name: kell-runtime-config }
>             - secretRef: { name: kell-runtime-secrets }      # credential owner
> ```
>
> Khi đó tag `<sha>-migrations` cũng phải được CI ghi vào Kustomize cùng lúc với tag app.

---

# 10. Observability

## 10.1 Bộ công cụ

```text
Argo CD      -> Git có khớp cluster không, workload có healthy không
Grafana      -> dashboard CPU, memory, restart, request
Prometheus   -> nguồn metric, alert (kube-prometheus-stack)
Loki         -> lưu/tìm log
Promtail     -> đọc stdout của pod, đẩy vào Loki
```

Cài bằng Helm với values nằm trong `kell-infra/observability/helm/`, qua script:

```bash
OBSERVABILITY_TARGET=all ./scripts/observability.sh install
./scripts/observability.sh status
./scripts/observability.sh grafana     # port-forward
./scripts/observability.sh argocd
```

> Tài liệu Kell nhấn mạnh: **Argo CD không phải công cụ xem log**. Argo trả lời "đã deploy đúng chưa"; log xem ở Loki hoặc `kubectl logs`.

## 10.2 Log tập trung với Loki

App log JSON (logstash-logback-encoder trong `common`). Promtail gắn label `namespace`, `pod`, `container`, `app`.

```logql
{namespace="dev", app="order-service"}
{namespace="dev", app="gateway"} |= "Unable to validate token"
{namespace="dev"} | json | level = "ERROR"
{namespace="dev"} | json | requestId = "<id>"
```

`requestId` **cố ý không** là label Loki: mỗi request một giá trị → cardinality bùng nổ, Loki chậm và tốn bộ nhớ. Thay vào đó parse JSON lúc query. Đây là quy tắc chung cho mọi hệ log/metric dựa trên label (Prometheus cũng vậy).

## 10.3 Metric ứng dụng — đang thiếu

`order-service` chỉ expose `health,info`. Muốn Prometheus thu metric JVM/HTTP/HikariCP:

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints.web.exposure.include: health,info,prometheus
```

Kèm `ServiceMonitor`/`PodMonitor` cho kube-prometheus-stack. Không có metric này thì không có `hikaricp_connections_pending`, `http_server_requests_seconds` — hai chỉ số quan trọng nhất khi debug "API chậm" (DB guide 21.1).

---

# 11. Nhật ký sự cố thực tế

Tổng hợp từ `docs/guides/cloudflare-domain-deployment-troubleshooting.md` và `kell-infra/docs/runbooks/operation-command-log.md`. Môi trường: Docker Desktop Kubernetes (một node) trên máy Windows + WSL, PostgreSQL chạy như Windows service.

| # | Triệu chứng | Nguyên nhân | Cách xử lý | Bài học |
|---|---|---|---|---|
| 1 | Sau mất điện, Grafana/Argo CD không truy cập được, một số web vẫn mở | Truy cập dựa vào `kubectl port-forward` chạy tay — không tự khởi động lại | Thay bằng Ingress + Cloudflare Tunnel khai báo trong Git | Port-forward là công cụ debug, không phải hạ tầng |
| 2 | Backend không healthy dù file DB còn nguyên | Service PostgreSQL của Windows đang **dừng** | Khởi động service, kiểm tra trạng thái trước khi động vào app | Kiểm tra từ dưới lên: DB process → mạng → app. Đừng tạo lại DB khi chỉ là service dừng |
| 3 | Kubernetes chạy nhưng trống trơn (không namespace, secret, ingress) | Docker Desktop khởi tạo **cluster mới** | Tạo lại namespace, bootstrap runtime, apply overlay, cài lại ingress/Argo/Grafana | Coi cluster local là **dùng-xong-bỏ**: mọi thứ không bí mật phải ở Git, secret phải có đường khôi phục |
| 4 | Cluster "mất", ổ C: gần đầy | Docker Desktop bị reset thư mục dữ liệu WSL về C:; cluster cũ (VHDX trên ổ D:) vẫn còn nhưng không được dùng | Trỏ lại thư mục dữ liệu về D:, cluster cũ quay lại đầy đủ | Trước khi kết luận dữ liệu đã mất, kiểm tra cấu hình vị trí disk image sau mỗi lần nâng cấp/reset |
| 5 | `wsl kubectl` báo `command not found` | `kubectl` + kubeconfig chỉ có ở Windows, không có trong WSL | Dùng đúng shell, hoặc cài có chủ đích trong WSL | Ghi rõ "shell nào sở hữu công cụ nào"; kiểm tra `kubectl version` + context trước khi nghĩ cluster sập |
| 6 | Secret `gitlab-registry` không xác thực được | Biểu thức nội suy biến trong PowerShell viết sai | Dùng subexpression `$($map['KEY'])`; thử `docker login` bằng cùng credential (không in ra) | Kiểm chứng secret bằng **hành vi** (đăng nhập được) chứ không bằng cách in giá trị |
| 7 | `ImagePullBackOff` với `unexpected EOF` / `short read` | Mirror registry mặc định của Docker Desktop trả blob rỗng/thiếu khi tải image lớn | Script `docker-desktop-registry.sh bypass-gitlab` bỏ qua mirror cho GitLab Registry; xoá pod lỗi để pull lại | Phân biệt lỗi **xác thực** với lỗi **truyền tải**. Image nhỏ + layered jar giảm rủi ro |
| 8 | Ingress apply được nhưng không có tác dụng | Cluster mới chưa có ingress controller | Cài ingress-nginx bằng Helm, chờ controller Ready | Ingress object không làm gì nếu không có controller; đưa controller vào bootstrap |
| 9 | `Application` của Argo không apply được | CRD của Argo chưa sẵn sàng | Cài Argo → chờ CRD/pod → mới apply Application | Thứ tự bootstrap: CRD/controller trước, custom resource sau |
| 10 | Grafana `ContainerCreating` lâu | Cluster mới phải kéo image, tạo volume | Chờ và kiểm tra từng pod | `helm install` thành công ≠ hệ thống đã Ready |
| 11 | `cloudflared` báo `CreateContainerConfigError` | Secret `cloudflared-token` chưa tồn tại | Tạo secret từ file token (không in), restart deployment | `CreateContainerConfigError` hầu như luôn là thiếu ConfigMap/Secret/key được tham chiếu |
| 17 | Sửa Ingress bằng `kubectl apply` xong một lúc thì bị **trả về cũ** | Argo CD `selfHeal` đưa cluster về đúng commit cũ trong Git | Commit + push thay đổi vào `kell-infra`, đợi Argo `Synced` đúng commit | Với GitOps, **Git là nơi sửa**; `kubectl apply` tay chỉ là tạm thời |
| 18 | Argo `ComparisonError`, timeout DNS tới `argocd-repo-server` | CoreDNS/endpoint chưa ổn định ngay sau khi cluster khởi động | Kiểm tra CoreDNS, endpoint; restart controller; hard refresh | Sau khi cluster khởi động lại, kiểm tra DNS trước khi debug app |
| 19 | Domain public trả 502 dù tunnel "healthy" | Connector đang chạy là bản cũ **ngoài** cluster (Windows service) — không phân giải được `*.svc.cluster.local` | Chạy connector trong K8s, rồi tắt connector cũ | Nhiều connector cùng một tunnel → Cloudflare chia tải ngẫu nhiên → 502 chập chờn |
| — | Đăng nhập lỗi 503 | Gateway còn dùng route `lb://user-service` (Eureka) trong khi Eureka đã tắt | Restart gateway để nạp profile `k8s` và route mới; kiểm tra env trong pod | Debug theo **từng chặng**: web-next → gateway → user-service, dùng `kubectl exec ... wget` ở mỗi chặng |
| — | `CreateContainerConfigError: configmap "kell-runtime-config" not found` | Chưa bootstrap runtime | `./scripts/bootstrap-runtime.sh up` | |
| — | `Insufficient memory` khi rollout trên node đơn | `maxSurge: 1` cần chỗ cho pod thứ hai | Tránh restart thừa; với node đơn cân nhắc `maxSurge: 0` (chấp nhận gián đoạn ngắn) | Zero-downtime cần **dư tài nguyên** — trên một node nhỏ là đánh đổi |

Debug theo từng chặng (ví dụ luồng đăng nhập):

```bash
# Chặng 1: web-next có tới được gateway không?
kubectl -n dev exec deploy/web-next -- \
  sh -c 'wget -S -O- --timeout=5 http://gateway:8080/actuator/health 2>&1 | head -20'

# Chặng 2: gateway có tới được user-service không?
kubectl -n dev exec deploy/gateway -- \
  sh -c 'wget -S -O- --timeout=5 http://user-service:8081/actuator/health 2>&1 | head -20'

# Gateway đang chạy với cấu hình gì?
kubectl -n dev exec deploy/gateway -- sh -c 'env | grep -E "SPRING|USER_SERVICE|GATEWAY" | sort'
```

Phân biệt DNS/hosts với Ingress:

```bash
curl --noproxy '*' -I -H 'Host: dev.local' http://127.0.0.1/   # chạy được -> Ingress ổn
curl -I http://dev.local/                                      # lỗi -> vấn đề ở hosts/DNS (hoặc proxy)
```

---

# 12. Review: điểm mạnh và nợ kỹ thuật

## 12.1 Điểm mạnh

1. **Bỏ bớt thành phần**: tắt Eureka và Config Server, dùng DNS + ConfigMap/env sẵn có của Docker/K8s. Ít thành phần = ít thứ hỏng. (Code cũ được comment kèm tag `[disabled: eureka]` để grep — tiện, nhưng nên xoá hẳn sau một thời gian.)
2. **GitOps rõ ràng**: app CI không có quyền cluster; một nơi apply (Argo); lịch sử deploy là `git log`; rollback là `git revert`.
3. **Mô hình tin cậy nhất quán ở mọi tầng**: chỉ nginx publish (Compose), NetworkPolicy default-deny (K8s), gateway xoá header danh tính giả.
4. **Zero-downtime chuẩn**, viết một lần cho mọi Deployment ([5.2](#52-patch-rollout-chung-cho-mọi-deployment)); HPA sở hữu replica; PDB cho đường request chính.
5. **Database có kỷ luật**: DB ngoài cluster, role riêng từng service, migration tách khỏi app, `validate`, lệnh phá huỷ có hai khoá.
6. **CI kiểm tra thật**: Testcontainers với Postgres thật + migration thật; luật kiến trúc bằng ArchUnit; render Kustomize/Compose trước khi merge.
7. **Không lộ cổng ra Internet**: Cloudflare Tunnel; công cụ admin sau Cloudflare Access; DB truy cập từ xa qua Zero Trust theo đúng một IP/cổng.
8. **Vận hành được ghi lại**: runbook, nhật ký sự cố có nguyên nhân + phòng ngừa, script `troubleshoot.sh` cho các tình huống lặp lại.

## 12.2 Nợ kỹ thuật — xếp theo ưu tiên

| Ưu tiên | Vấn đề | Rủi ro | Đề xuất |
|---|---|---|---|
| Cao | Đường Compose mặc định dùng tag `:main` cho service không được deploy; `wallet-service` trong Kustomize vẫn `:main` | Deploy nhầm bản chưa kiểm tra; cluster không kéo bản mới | Chỉ dùng tag SHA/digest; lưu "đang chạy gì" trong Git cho cả hai đường |
| Cao | Migration image chưa được chạy tự động trước rollout | Quên migrate → app mới lỗi, hoặc migrate sau khi app đã chạy | Argo PreSync Job ([9.3](#93-migration-chạy-tách-khỏi-app)) |
| Cao | Không đặt `MaxRAMPercentage`; CPU limit 1 cho JVM | Heap nhỏ bất ngờ; khởi động chậm vì throttle | `JAVA_TOOL_OPTIONS`; cân nhắc bỏ CPU limit |
| Trung bình | Không quét CVE, không SBOM, không ký image | Không biết image có lỗ hổng gì | Trivy/Grype trong `docker-build`, SBOM, cosign |
| Trung bình | Kaniko đã ngừng phát triển; token build qua `ARG/ENV` | Công cụ không còn vá; thói quen lộ secret | BuildKit rootless/Buildah + `--mount=type=secret` |
| Trung bình | `sleep 90` chờ registry | Chậm pipeline mà vẫn không đảm bảo | Kiểm tra manifest + pin digest |
| Trung bình | Thiếu metric Prometheus từ app | Không đo được latency, pool DB | Micrometer Prometheus + ServiceMonitor |
| Trung bình | Không có egress NetworkPolicy | Pod bị chiếm có thể gọi ra ngoài tuỳ ý | Chỉ cho DNS + DB + dịch vụ cần thiết |
| Thấp | Tài liệu lệch nhau (route ConfigMap vs trong image, tên biến trigger) | Người mới làm theo tài liệu sai | Gom về một nguồn, xoá phần lỗi thời |
| Thấp | `ref: main` cho template CI | Một lỗi ở `ci-base` làm đỏ mọi repo | Ghim tag template |
| Thấp | Jar không tách layer | Push/pull chậm, dễ dính lỗi truyền tải | Layered jar |
| Thấp | nginx của `web-react` chạy root | Bề mặt tấn công lớn hơn cần thiết | `nginx-unprivileged`, `readOnlyRootFilesystem` |
| Thấp | Credential mặc định `postgres/postgres` trong `application.yml` | Quên biến vẫn chạy với credential sai thay vì fail | Bỏ default cho môi trường thật |
| Theo dõi | ingress-nginx cộng đồng đã ngừng phát triển | Không còn bản vá | Lên kế hoạch chuyển Gateway API / controller khác (K8s guide 11) |

---

# 13. Runbook: đưa một service mới lên Kell

Tổng hợp từ `ci-base/README.md`, `kell-infra/README.md` và các chương trên.

```text
1. Sinh service từ template
   ci-base/scripts/new-service.sh <name> <port>
   -> có sẵn: Dockerfile (target migration), .gitlab-ci.yml, ArchitectureTest, MigrationsTest,
      ApplicationStartsTest, route mẫu cho gateway

2. Database
   - thêm <NAME>_DB_NAME vào .env / CI variables / kell-runtime-config
   - tạo database; ./scripts/db-roles.sh <name>; ./scripts/bootstrap-runtime.sh up
   - viết migration V1 trong db/migration; ./scripts/db-migrate.sh <name>

3. Route public
   - repo gateway: src/main/resources/gateway/routes/<name>.yml (uri http://<name>:<port>)
   - review authentication-required / required-permissions
   - mvn test, merge -> image gateway mới

4. Manifest Kubernetes (repo kell-infra)
   - kustomize/base/<name>.yaml: Deployment + Service + HPA theo mẫu order-service
     (label app.kubernetes.io/name, port tên http, probes, requests/limits, envFrom)
   - thêm vào kustomize/base/kustomization.yaml
   - thêm vào danh sách backend trong network-policies.yaml (cả hai chỗ)
   - thêm mục images: trong kustomize/overlay/kustomization.yaml
   - kubectl kustomize kustomize/overlay | less

5. Compose (nếu dùng đường Compose)
   - service mới trong compose/docker-compose.yml với <<: *app, KHÔNG publish port
   - biến <NAME>_SERVICE_IMAGE trong kell-infra/.gitlab-ci.yml và .env.example
   - debug port 127.0.0.1 trong docker-compose.debug-ports.yml
   - thêm tên service vào regex rule của job deploy-compose

6. CI variables của repo service mới
   GITOPS_USERNAME, GITOPS_TOKEN (quyền ghi kell-infra), COMMON_MAVEN_PROJECT_ID nếu dùng common

7. Merge -> kiểm tra theo 5 tầng image drift (6.3) -> smoke test qua gateway
```

Checklist nhanh trước khi merge manifest:

- [ ] Không có `spec.replicas` trong Deployment (HPA quản lý).
- [ ] Probe dùng `/actuator/health/liveness` và `/readiness`; có `startupProbe`.
- [ ] Có `requests`; memory limit phù hợp với `MaxRAMPercentage`.
- [ ] Service đã nằm trong NetworkPolicy đúng nhóm.
- [ ] Nếu là đường request chính: `minReplicas ≥ 2` + PDB.
- [ ] Image trong overlay là SHA, không phải `main`.
- [ ] Route gateway yêu cầu xác thực đúng mức; endpoint `/api/internal/**` không public.
- [ ] Migration theo expand/contract nếu đổi schema đang dùng.

---

# 14. Bài tập

1. **Đọc render.** Chạy `kubectl kustomize kustomize/overlay` và trả lời: Deployment `order-service` cuối cùng có `strategy`, `terminationGracePeriodSeconds`, `lifecycle`, `imagePullSecrets`, `revisionHistoryLimit` là gì? Mỗi giá trị đến từ file/patch nào?
2. **HPA và PDB.** Nếu đổi overlay để `gateway` có `minReplicas: 1`, chuyện gì xảy ra khi `kubectl drain` node? Viết một kiểm tra (script/CI) phát hiện cấu hình PDB + HPA mâu thuẫn.
3. **NetworkPolicy có thực sự chặn không?** Trên cluster local của bạn, từ một pod `netshoot` trong namespace `dev`, gọi `http://order-service:8085/actuator/health`. Nếu thành công, CNI có thực thi NetworkPolicy không? Thử lại trên kind với Calico/Cilium.
4. **Tag trôi.** Tái hiện vấn đề `wallet-service:main`: build một image mới cùng tag `main`, push, rồi quan sát pod có chạy bản mới không (xem `imageID`). Sửa bằng cách chuyển sang SHA, rồi sang digest.
5. **Migration PreSync.** Viết `Job` PreSync cho `order-service` như [9.3](#93-migration-chạy-tách-khỏi-app), thêm vào overlay, và sửa `scripts/update-image-tag.sh` để ghi cả tag `-migrations`. Thử một migration lỗi — Argo có dừng rollout không?
6. **JVM memory.** Đặt `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=70` cho `order-service`, so sánh `jcmd 1 VM.flags` trước/sau. Bỏ CPU limit và đo thời gian tới khi pod Ready.
7. **Supply chain.** Thêm Trivy + SBOM vào `ci-base/templates/docker-build.gitlab-ci.yml` (chặn CRITICAL có bản vá). Chuyển bước build sang BuildKit rootless với secret mount cho Maven settings.
8. **Image drift drill.** Cố ý làm hỏng từng tầng (không push image, CI không commit được, Argo chưa refresh, pull lỗi) và dùng bảng [6.3](#63-image-drift-build-rồi-mà-cluster-vẫn-chạy-bản-cũ) để chẩn đoán trong dưới 5 phút.
9. **Khôi phục cluster.** Giả sử cluster local bị tạo mới hoàn toàn. Viết thứ tự bootstrap đầy đủ (namespace → secret runtime → registry secret → ingress controller → Argo CD + CRD → Application → observability → cloudflared token) và đo thời gian khôi phục.
10. **Viết lại tài liệu.** Gom `docs/DEPLOYMENT.md`, `README.md`, `kell-infra/README.md`, `kell-infra/docs/compose-cicd.md` thành một nguồn sự thật không mâu thuẫn ([1.3](#13-route-gateway-nằm-trong-image-gateway)).
