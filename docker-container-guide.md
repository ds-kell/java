# Docker & Container — Giáo trình thực chiến cho Backend / Frontend

> **Mục tiêu:** tự đóng gói Backend (Spring Boot) và Frontend thành image nhỏ, an toàn, build nhanh; dựng cả hệ thống (BE + DB + FE) trên máy bằng một lệnh; hiểu đủ sâu để chuyển sang Kubernetes mà không bất ngờ.
>
> **Cách học:** mỗi chương gồm *mental model* → *Dockerfile/lệnh* → *bẫy production*. Lab ở [Chương 18](#18-lab).
>
> **Tài liệu đi kèm:** `java-advanced-backend-guide.md` (backend), `database-postgresql-guide.md` (Postgres), `frontend-react-guide.md` (FE), `kubernetes-kubectl-infra-guide.md` (bước tiếp theo sau Docker: Chương 14 *Java trong container*, Chương 22 *CI/CD*), `deploy-case-study-kell.md` (case study thực tế: Dockerfile, CI, Compose qua SSH, Kustomize, Argo CD của hệ thống Kell).

---

## Mục lục

0. [Nhập môn: container bằng hình ảnh](#0-nhập-môn-container-bằng-hình-ảnh)
1. [Mental model](#1-mental-model)
2. [Cài đặt và lệnh hằng ngày](#2-cài-đặt-và-lệnh-hằng-ngày)
3. [Image và layer cache](#3-image-và-layer-cache)
4. [Dockerfile cơ bản](#4-dockerfile-cơ-bản)
5. [Dockerfile cho Spring Boot](#5-dockerfile-cho-spring-boot)
6. [Dockerfile cho Frontend](#6-dockerfile-cho-frontend)
7. [BuildKit và buildx](#7-buildkit-và-buildx)
8. [Networking](#8-networking)
9. [Storage: volume và bind mount](#9-storage-volume-và-bind-mount)
10. [Docker Compose: dựng cả hệ thống](#10-docker-compose-dựng-cả-hệ-thống)
11. [Cấu hình và secret](#11-cấu-hình-và-secret)
12. [Tài nguyên, signal và Java](#12-tài-nguyên-signal-và-java)
13. [Security](#13-security)
14. [Tag, registry và phân phối image](#14-tag-registry-và-phân-phối-image)
15. [Docker trong CI](#15-docker-trong-ci)
16. [Debug container](#16-debug-container)
17. [Từ Compose sang Kubernetes](#17-từ-compose-sang-kubernetes)
18. [Lab](#18-lab)
19. [Troubleshooting playbook](#19-troubleshooting-playbook)
20. [Cheat sheet, checklist, roadmap](#20-cheat-sheet-checklist-roadmap)
21. [Từ điển thuật ngữ](#21-từ-điển-thuật-ngữ)

---

# 0. Nhập môn: container bằng hình ảnh

## 0.1 Container là gì, nói thật đơn giản

"Máy tôi chạy được mà!" — vì máy bạn có đúng Java 25, đúng biến môi trường, đúng thư viện hệ điều hành. Máy khác thì không.

**Container** đóng gói **app + mọi thứ app cần** (runtime, thư viện, file cấu hình) thành một khối, chạy giống nhau ở mọi nơi có container runtime.

```text
Không có container:  "Cài Java 25, set JAVA_HOME, cài libfreetype, mở port 8080, chạy java -jar..."
Có container:        "docker run -p 8080:8080 shop/order-service:1.4.2"
```

## 0.2 Ví dụ đời thường

| Khái niệm | Ví dụ đời thường |
|---|---|
| **Image** | Công thức + nguyên liệu đã sơ chế, đóng hộp, niêm phong. Không đổi được. |
| **Container** | Một suất ăn nấu từ hộp đó. Nấu bao nhiêu suất cũng được. |
| **Layer** | Từng tầng của hộp: tầng gạo, tầng thịt, tầng gia vị. Tầng nào giống nhau thì dùng chung. |
| **Dockerfile** | Bản hướng dẫn đóng hộp, từng bước. |
| **Registry** | Kho lạnh chứa hộp (Docker Hub, GHCR, ECR, Harbor). |
| **Tag** | Nhãn dán trên hộp: `1.4.2`, `latest`. Nhãn có thể bóc ra dán sang hộp khác. |
| **Digest** | Mã vạch in chết trên hộp: `sha256:ab12...`. Không đổi được. |
| **Volume** | Tủ lạnh riêng bên ngoài bếp: đổ suất ăn đi, đồ trong tủ vẫn còn. |
| **Network** | Đường nội bộ trong khu bếp; các container gọi nhau bằng tên. |
| **Compose** | Thực đơn cả bữa: món chính, canh, tráng miệng, nấu cùng lúc. |
| **Kubernetes** | Chuỗi nhà hàng: nhiều bếp, tự thay đầu bếp khi ốm, tự mở thêm bếp khi đông. |

## 0.3 Container không phải máy ảo

```text
        Máy ảo (VM)                         Container
+--------------------------+     +--------------------------+
| App A | App B            |     | App A | App B            |
| Libs  | Libs             |     | Libs  | Libs             |
| Guest OS | Guest OS      |     +--------------------------+
+--------------------------+     | Container runtime        |
| Hypervisor               |     | Host OS kernel (dùng chung)
| Host OS / phần cứng      |     | Phần cứng                |
+--------------------------+     +--------------------------+
 Khởi động: hàng chục giây          Khởi động: mili giây–giây
 Kích thước: GB                     Kích thước: MB–vài trăm MB
 Cách ly: mạnh (kernel riêng)       Cách ly: tốt (dùng chung kernel)
```

Container chỉ là **process bình thường** trên Linux, được kernel "che mắt" (namespace) và "giới hạn khẩu phần" (cgroup).

> **Trên macOS/Windows:** container Linux cần kernel Linux, nên Docker Desktop/OrbStack/Colima chạy một VM Linux nhỏ ở dưới. Đó là lý do bind mount trên Mac chậm hơn trên Linux, và `localhost` có những chỗ khác lạ ([Chương 8](#8-networking)).

---

# 1. Mental model

## 1.1 Hai thứ kernel Linux cung cấp

| Cơ chế | Làm gì | Ví dụ |
|---|---|---|
| **Namespace** | Cô lập *cái nhìn thấy* | PID (container thấy app là PID 1), NET (card mạng riêng), MNT (filesystem riêng), UTS (hostname riêng), USER, IPC |
| **cgroup** | Giới hạn *cái được dùng* | CPU, memory, số process, IO |

Thêm vào đó: **seccomp** (lọc syscall), **capabilities** (chia nhỏ quyền root), **AppArmor/SELinux**.

## 1.2 Các thành phần

```text
docker CLI  ──REST──>  dockerd  ──>  containerd  ──>  runc  ──>  process của bạn
                          │
                          └── BuildKit (build image)
```

| Thành phần | Vai trò |
|---|---|
| `docker` CLI | Công cụ bạn gõ |
| `dockerd` | Daemon quản lý image, network, volume |
| `containerd` | Runtime cấp cao: kéo image, quản lý vòng đời container (Kubernetes cũng dùng trực tiếp) |
| `runc` | Runtime cấp thấp: gọi kernel tạo namespace/cgroup |
| BuildKit | Engine build image (mặc định trong Docker hiện đại) |
| OCI | Chuẩn mở cho định dạng image và runtime — image build bằng Docker chạy được trên Podman, containerd, Kubernetes |

> **Kubernetes không cần Docker** (từ 1.24 bỏ dockershim). Nhưng image bạn build bằng Docker là image **OCI**, chạy bình thường trên K8s.

## 1.3 Image = các layer chỉ đọc + một lớp ghi mỏng

```text
Container đang chạy
+-------------------------------+
| Writable layer (mất khi xoá)  |  <- mọi file app ghi ra nằm đây
+-------------------------------+
| Layer 4: COPY app.jar         |  \
| Layer 3: RUN useradd app      |   |  image (chỉ đọc, dùng chung
| Layer 2: JRE 25               |   |  giữa mọi container)
| Layer 1: Ubuntu base          |  /
+-------------------------------+
```

Hệ quả:

- 100 container cùng image chỉ tốn dung lượng image **một lần**.
- Dữ liệu cần giữ (DB, upload) **phải** nằm ở volume, không nằm trong writable layer.
- Xoá file ở layer sau **không** làm image nhỏ đi (file vẫn nằm ở layer trước).

---

# 2. Cài đặt và lệnh hằng ngày

## 2.1 Chọn công cụ

| Công cụ | Nền tảng | Ghi chú |
|---|---|---|
| Docker Engine | Linux | Miễn phí, chuẩn trên server |
| Docker Desktop | macOS/Windows/Linux | Có GUI, Compose, Scout; **doanh nghiệp lớn cần license trả phí** |
| OrbStack | macOS | Nhẹ, nhanh, tương thích CLI docker |
| Colima | macOS/Linux | Miễn phí, CLI |
| Rancher Desktop | Đa nền tảng | Miễn phí, có kèm K8s |
| Podman | Đa nền tảng | Không daemon, rootless; `alias docker=podman` hầu hết dùng được |

```bash
docker version
docker info            # storage driver, số CPU/RAM của VM, kiến trúc (arm64/amd64)
docker compose version
```

## 2.2 Vòng đời container

```bash
docker run -d --name web -p 8080:80 nginx:stable-alpine   # tạo + chạy nền
docker ps                       # đang chạy
docker ps -a                    # cả đã dừng
docker logs -f --tail 100 web   # log
docker exec -it web sh          # vào bên trong
docker stop web                 # SIGTERM, chờ 10s, rồi SIGKILL
docker start web
docker rm -f web                # xoá (kể cả đang chạy)
```

Cờ `docker run` hay dùng:

| Cờ | Ý nghĩa |
|---|---|
| `-d` | Chạy nền |
| `-it` | Tương tác + terminal |
| `--rm` | Tự xoá khi dừng |
| `--name` | Đặt tên |
| `-p 8080:80` | Cổng máy host 8080 → cổng container 80 |
| `-e KEY=value` / `--env-file .env` | Biến môi trường |
| `-v vol:/path` / `-v $(pwd):/app` | Volume / bind mount |
| `--network shop` | Gắn vào network |
| `-m 512m --cpus 1.5` | Giới hạn tài nguyên |
| `--user 1000:1000` | Chạy bằng user khác |
| `--read-only` | Filesystem chỉ đọc |
| `--init` | Dùng init nhỏ làm PID 1 (chuyển signal, dọn zombie) |
| `--entrypoint sh` | Ghi đè entrypoint (debug) |

## 2.3 Image

```bash
docker pull postgres:18
docker images                   # hoặc: docker image ls
docker image inspect postgres:18
docker history --no-trunc shop/order-service:dev   # các layer và lệnh tạo ra chúng
docker rmi shop/order-service:old
docker tag shop/order-service:dev ghcr.io/acme/order-service:1.4.2
docker push ghcr.io/acme/order-service:1.4.2
```

## 2.4 Dọn dẹp

```bash
docker system df                # đang tốn bao nhiêu
docker container prune          # xoá container đã dừng
docker image prune              # xoá image "dangling" (không tag)
docker image prune -a           # xoá mọi image không có container dùng
docker builder prune            # xoá build cache
docker volume prune             # CẨN THẬN: xoá volume không gắn với container -> mất dữ liệu DB local
docker system prune             # gộp các lệnh trên (trừ volume)
```

> **Bẫy:** `docker system prune --volumes` xoá luôn volume Postgres local của bạn. Đọc kỹ trước khi gõ.

---

# 3. Image và layer cache

## 3.1 Cache hoạt động thế nào?

Mỗi lệnh trong Dockerfile tạo một layer. Khi build lại, Docker đi từ trên xuống:

- Lệnh giống + input giống → **dùng lại cache**.
- Gặp lệnh đầu tiên thay đổi → **mọi lệnh sau đó build lại**.

Với `COPY`/`ADD`, "input" là **nội dung file** được copy.

```dockerfile
# TỆ: sửa 1 dòng code -> tải lại toàn bộ dependency
COPY . .
RUN ./mvnw package

# TỐT: dependency chỉ tải lại khi pom.xml đổi
COPY pom.xml .
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package
```

> **Quy tắc:** sắp xếp từ **ít thay đổi** → **hay thay đổi**. Base image → cài OS package → dependency → source code.

## 3.2 Vì sao image to?

```bash
docker history shop/order-service:dev
# hoặc công cụ "dive" để xem từng layer chứa file gì
dive shop/order-service:dev
```

| Nguyên nhân | Sửa |
|---|---|
| Base image đầy đủ (JDK + Ubuntu + công cụ build) | Multi-stage: chỉ copy artifact sang image runtime nhỏ |
| Cache package manager còn lại | `apt-get install --no-install-recommends ... && rm -rf /var/lib/apt/lists/*` **trong cùng một RUN** |
| Copy cả `.git`, `node_modules`, `target/` | `.dockerignore` |
| JDK thay vì JRE | Dùng image `-jre` hoặc `jlink` |
| Xoá file ở layer sau | Xoá trong cùng `RUN` tạo ra nó, hoặc multi-stage |

## 3.3 Base image

| Loại | Ví dụ | Kích thước | Có shell | Ghi chú |
|---|---|---|---|---|
| Đầy đủ | `ubuntu`, `debian` | Lớn | Có | Debug dễ |
| Slim | `debian:*-slim` | Vừa | Có | Cân bằng |
| Alpine | `*-alpine` | Rất nhỏ | Có (`sh`) | musl libc — đôi khi khác hành vi glibc (DNS, native lib) |
| Distroless | `gcr.io/distroless/java*` | Nhỏ | **Không** | Ít bề mặt tấn công; debug khó hơn |
| Chainguard / Wolfi | `cgr.dev/chainguard/*` | Nhỏ | Tuỳ biến thể | Cập nhật CVE nhanh |
| `scratch` | — | 0 | Không | Chỉ cho binary tĩnh (Go, GraalVM native static) |

Java: `eclipse-temurin:25-jre` (Ubuntu), `eclipse-temurin:25-jre-alpine`, `amazoncorretto:25`, `bellsoft/liberica-runtime-container`, distroless Java theo từng bản LTS.

> **Quy tắc:** bắt đầu với `eclipse-temurin:<LTS>-jre`. Chuyển sang distroless/Chainguard khi team đã quen debug bằng ephemeral container ([Chương 16](#16-debug-container)).

---

# 4. Dockerfile cơ bản

## 4.1 Các lệnh

| Lệnh | Ý nghĩa |
|---|---|
| `FROM image AS name` | Base image; đặt tên stage |
| `WORKDIR /app` | Thư mục làm việc (tự tạo) |
| `COPY src dst` | Copy từ build context (hoặc `--from=stage`) |
| `ADD` | Như COPY nhưng tự giải nén tar, tải URL — **ưu tiên COPY** |
| `RUN cmd` | Chạy lệnh lúc **build**, tạo layer |
| `ENV KEY=value` | Biến môi trường (có cả lúc build và lúc chạy) |
| `ARG NAME=default` | Biến chỉ có lúc **build** |
| `EXPOSE 8080` | Tài liệu hoá cổng — **không** tự mở cổng |
| `USER app` | User chạy các lệnh sau và container |
| `ENTRYPOINT [...]` | Lệnh chính của container |
| `CMD [...]` | Tham số mặc định (hoặc lệnh mặc định nếu không có ENTRYPOINT) |
| `HEALTHCHECK` | Lệnh kiểm tra sức khoẻ (Docker/Compose dùng; **Kubernetes bỏ qua**, dùng probe) |
| `LABEL` | Metadata (`org.opencontainers.image.source`, …) |

## 4.2 ENTRYPOINT vs CMD, exec form vs shell form

```dockerfile
# Exec form (JSON array) - process là PID 1, nhận SIGTERM trực tiếp. NÊN DÙNG.
ENTRYPOINT ["java", "-jar", "app.jar"]

# Shell form - chạy qua /bin/sh -c; sh là PID 1, java là con -> SIGTERM có thể không tới java
ENTRYPOINT java -jar app.jar
```

| ENTRYPOINT | CMD | `docker run img` chạy | `docker run img --debug` chạy |
|---|---|---|---|
| `["java","-jar","app.jar"]` | — | `java -jar app.jar` | `java -jar app.jar --debug` |
| `["java","-jar","app.jar"]` | `["--server.port=8080"]` | `java -jar app.jar --server.port=8080` | `java -jar app.jar --debug` |
| — | `["java","-jar","app.jar"]` | `java -jar app.jar` | `--debug` (thay hoàn toàn → lỗi) |

Cần script khởi động? Dùng `exec` để java thay thế shell:

```sh
#!/bin/sh
set -eu
# ... chuẩn bị gì đó
exec java $JAVA_OPTS -jar /app/app.jar "$@"
```

## 4.3 .dockerignore

Build context là **toàn bộ thư mục** gửi cho BuildKit. Không có `.dockerignore` → gửi cả `.git`, `node_modules` (hàng trăm MB), lại còn làm hỏng cache.

```text
# .dockerignore
.git
.gitignore
.idea
.vscode
*.iml
target/
build/
!build/libs/*.jar
node_modules/
dist/
coverage/
.env
.env.*
**/*.log
Dockerfile*
compose*.yaml
```

> **Bẫy:** quên `.env` trong `.dockerignore` + `COPY . .` → **mật khẩu nằm trong image**, ai pull image đều đọc được.

---

# 5. Dockerfile cho Spring Boot

## 5.1 Ba cách đóng gói

| Cách | Cần Dockerfile | Ưu | Nhược |
|---|---|---|---|
| Dockerfile multi-stage | Có | Kiểm soát hoàn toàn | Tự bảo trì |
| Cloud Native Buildpacks (`./mvnw spring-boot:build-image`) | Không | Image tốt mặc định (layer, memory calculator, SBOM) | Ít tuỳ biến, build chậm hơn |
| Jib (`jib-maven-plugin`) | Không | Không cần Docker daemon, layer tối ưu | Không chạy được `RUN` tuỳ ý |

## 5.2 Multi-stage với Maven và layered jar

```dockerfile
# syntax=docker/dockerfile:1

############ Stage 1: build ############
FROM eclipse-temurin:25-jdk AS build
WORKDIR /src

# 1. Dependency trước để tận dụng cache
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q dependency:go-offline

# 2. Source sau
COPY src/ src/
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q -DskipTests package \
 && cp target/*.jar application.jar

# 3. Tách jar thành các layer (Spring Boot 3.3+)
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

############ Stage 2: runtime ############
FROM eclipse-temurin:25-jre AS runtime
WORKDIR /app

RUN groupadd --system --gid 1001 app \
 && useradd  --system --uid 1001 --gid app --no-create-home app

# Thứ tự: ít đổi -> hay đổi
COPY --from=build /src/extracted/dependencies/ ./
COPY --from=build /src/extracted/spring-boot-loader/ ./
COPY --from=build /src/extracted/snapshot-dependencies/ ./
COPY --from=build /src/extracted/application/ ./

USER 1001:1001
EXPOSE 8080

ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError -Duser.timezone=UTC -Dfile.encoding=UTF-8"

ENTRYPOINT ["java", "-jar", "application.jar"]
```

Vì sao tách layer? Sửa một dòng code → chỉ layer `application` (vài trăm KB) thay đổi; layer `dependencies` (~100MB) giữ nguyên → push/pull nhanh, registry tiết kiệm.

Gradle tương tự:

```dockerfile
COPY gradlew settings.gradle* build.gradle* ./
COPY gradle/ gradle/
RUN --mount=type=cache,target=/root/.gradle ./gradlew --no-daemon dependencies
COPY src/ src/
RUN --mount=type=cache,target=/root/.gradle ./gradlew --no-daemon bootJar -x test \
 && cp build/libs/app.jar application.jar
```

```kotlin
// build.gradle.kts: tên jar cố định, không sinh *-plain.jar
tasks.bootJar { archiveFileName.set("app.jar") }
tasks.jar { enabled = false }
```

> **Bẫy Gradle:** mặc định `build/libs/` có cả `*-plain.jar` (không chạy được) → `cp build/libs/*.jar` copy nhầm hoặc lỗi vì nhiều file. Cố định tên như trên.

> **Ví dụ thực tế từ Kell — một Dockerfile, hai image**
>
> `kell-wp/order-service/Dockerfile` đặt **stage `migration` ngay đầu file**: `FROM flyway/flyway:11-alpine AS migration` + `COPY db/migration /flyway/sql`. CI build thêm một lần với `--target migration` và tag `<sha>-migrations` → image migration và image app luôn đến từ cùng một commit, cùng bộ SQL.
>
> Hai điểm Kell chưa làm theo mục này: jar **chưa tách layer** (sửa một dòng code là layer ~100MB đổi theo) và stage build nhận token Maven qua `ARG` + `ENV` thay vì secret mount. Chi tiết: [case study 2.1](deploy-case-study-kell.md#21-spring-boot-service-một-dockerfile-hai-image).

## 5.3 Khởi động nhanh hơn: CDS / AOT cache

Thêm vào stage runtime, trước `ENTRYPOINT`:

```dockerfile
# Chạy app một lần tới khi context refresh xong rồi thoát, ghi lại class đã nạp
RUN java -XX:ArchiveClassesAtExit=app.jsa -Dspring.context.exit=onRefresh -jar application.jar
ENTRYPOINT ["java", "-XX:SharedArchiveFile=app.jsa", "-jar", "application.jar"]
```

JDK 25 có AOT cache (JEP 483/514/515) mạnh hơn CDS:

```dockerfile
RUN java -XX:AOTCacheOutput=app.aot -Dspring.context.exit=onRefresh -jar application.jar
ENTRYPOINT ["java", "-XX:AOTCache=app.aot", "-jar", "application.jar"]
```

> **Bẫy:** bước "chạy thử" lúc build sẽ khởi tạo Spring context — nếu app kết nối DB khi khởi động, build sẽ thất bại vì không có DB. Tắt các kết nối khởi động trong profile dùng lúc training, hoặc cấu hình datasource lazy. Archive phải tạo **cùng JDK, cùng classpath** với lúc chạy.

Xem thêm deep-dive guide Chương 8.4 (CDS, Leyden, CRaC, GraalVM native image).

## 5.4 Image nhỏ hơn với jlink

```dockerfile
FROM eclipse-temurin:25-jdk AS jre
RUN jlink --add-modules java.base,java.logging,java.naming,java.net.http,java.sql,java.management,java.instrument,jdk.unsupported,java.security.jgss,java.desktop \
          --strip-debug --no-man-pages --no-header-files --compress=zip-6 \
          --output /opt/jre

FROM debian:trixie-slim
COPY --from=jre /opt/jre /opt/jre
ENV PATH=/opt/jre/bin:$PATH
# ... copy layer như 5.2
```

Dùng `jdeps --print-module-deps --ignore-missing-deps -q --multi-release 25 --class-path 'extracted/dependencies/BOOT-INF/lib/*' application.jar` để tìm module cần thiết. Thiếu module → lỗi `ClassNotFoundException` lúc chạy, nên cần test kỹ.

## 5.5 Buildpacks — không cần Dockerfile

```bash
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=shop/order-service:dev
```

```xml
<plugin>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-maven-plugin</artifactId>
  <configuration>
    <image>
      <name>ghcr.io/acme/${project.artifactId}:${project.version}</name>
      <env>
        <BP_JVM_VERSION>25</BP_JVM_VERSION>
      </env>
    </image>
  </configuration>
</plugin>
```

Buildpacks tự tính `-Xmx`, metaspace, thread stack theo memory limit của container (memory calculator) và chạy bằng user không phải root.

## 5.6 Healthcheck cho Spring Boot

```yaml
# application.yaml
management:
  endpoints.web.exposure.include: health,info,prometheus
  endpoint.health.probes.enabled: true
  server.port: 8081        # tách cổng management khỏi cổng public
```

Image JRE thường không có `curl`. Trong Compose dùng `wget` (Alpine có) hoặc thêm `curl`, hoặc kiểm tra bằng chính Java. Trong Kubernetes dùng `httpGet` probe — không cần công cụ nào trong image.

> **Ví dụ thực tế từ Kell — healthcheck không cần cài thêm công cụ**
>
> Image Java của Kell là `eclipse-temurin:21-jre-alpine` nên có sẵn `wget`: `HEALTHCHECK ... CMD wget --no-verbose --tries=1 --spider http://localhost:8085/actuator/health`. Image Next.js (`web-next`) không cài `curl`/`wget` mà dùng chính Node: `node -e "fetch('http://localhost:3000/api/health').then(r => process.exit(r.ok ? 0 : 1))..."`. Healthcheck này chỉ có tác dụng với Compose; trên Kubernetes Kell dùng probe riêng.

---

# 6. Dockerfile cho Frontend

FE (React/Vite) sau khi build chỉ là **file tĩnh** (HTML, JS, CSS). Không cần Node lúc chạy.

```dockerfile
# syntax=docker/dockerfile:1

############ Stage 1: build ############
FROM node:24-alpine AS build
WORKDIR /app

# Bật pnpm qua corepack (hoặc dùng npm ci)
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
RUN --mount=type=cache,id=pnpm,target=/root/.local/share/pnpm/store pnpm install --frozen-lockfile

COPY . .
RUN pnpm build                    # ra /app/dist

############ Stage 2: serve ############
FROM nginxinc/nginx-unprivileged:stable-alpine AS runtime
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```

`nginx-unprivileged` chạy bằng user không phải root, nghe cổng **8080** (không phải 80).

`nginx.conf`:

```nginx
server {
  listen 8080;
  root /usr/share/nginx/html;

  # File có hash trong tên (index-3f9a1c.js): cache 1 năm
  location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    try_files $uri =404;
  }

  # index.html KHÔNG cache, để người dùng luôn nhận phiên bản mới
  location = /index.html {
    add_header Cache-Control "no-cache";
  }

  # SPA fallback: /orders/42 -> index.html, để React Router xử lý
  location / {
    try_files $uri $uri/ /index.html;
  }

  gzip on;
  gzip_types text/css application/javascript application/json image/svg+xml;
}
```

> **Bẫy:** thiếu `try_files ... /index.html` → refresh trang `/orders/42` trả **404**. Thiếu `no-cache` cho `index.html` → người dùng giữ `index.html` cũ trỏ tới file JS đã bị xoá → trang trắng sau deploy.

> **Bẫy:** biến `VITE_*` được **nhúng vào JS lúc build**. Một image không thể dùng cho nhiều môi trường nếu URL API nằm trong `VITE_API_URL`. Giải pháp: gọi API qua đường dẫn tương đối `/api` (cùng domain, Ingress định tuyến), hoặc cấu hình runtime — xem `frontend-react-guide.md` Chương 16.

> **Ví dụ thực tế từ Kell — hai frontend, hai kiểu image**
>
> - `web-react` (SPA admin): `node:22-alpine` build → `nginx:1.27-alpine` phục vụ `dist/`, nghe cổng 3000. Có `ENV HUSKY=0` để script `prepare` của husky không lỗi khi build trong container không có `.git`. Nên chuyển sang `nginx-unprivileged` vì nginx gốc chạy master bằng root.
> - `web-next` (Next.js BFF): runtime vẫn cần Node, nhưng chỉ copy `.next/standalone` + `.next/static` + `public` (không copy cả `node_modules`), chạy user thường, đặt `HOSTNAME=0.0.0.0` để server không chỉ nghe `localhost` trong container.
>
> Xem [case study 2.2](deploy-case-study-kell.md#22-web-react-spa-phục-vụ-bằng-nginx) và [2.3](deploy-case-study-kell.md#23-web-next-nextjs-standalone).

---

# 7. BuildKit và buildx

## 7.1 Tính năng BuildKit hay dùng

```dockerfile
# syntax=docker/dockerfile:1

# Cache mount: thư mục cache tồn tại giữa các lần build, KHÔNG nằm trong image
RUN --mount=type=cache,target=/root/.m2 ./mvnw package

# Secret mount: dùng token lúc build mà không để lại trong layer nào
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc pnpm install --frozen-lockfile

# Bind mount: dùng file từ context mà không COPY vào layer
RUN --mount=type=bind,source=scripts/gen.sh,target=/tmp/gen.sh sh /tmp/gen.sh
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t shop/web:dev .
```

> **Bẫy:** `ARG NPM_TOKEN` + `RUN echo $NPM_TOKEN > .npmrc` → token nằm trong lịch sử image (`docker history`). Luôn dùng `--mount=type=secret`.

Stage chạy song song: stage không phụ thuộc nhau được build cùng lúc; stage không cần cho target cuối sẽ bị bỏ qua.

```bash
docker build --target build -t shop/order-service:builder .   # chỉ build tới stage "build"
```

> **Ví dụ thực tế từ Kell — token build và công cụ build**
>
> Template `ci-base/templates/docker-build.gitlab-ci.yml` của Kell build bằng **Kaniko** (không cần Docker daemon) và truyền `CI_JOB_TOKEN` vào Dockerfile bằng `--build-arg GITLAB_MAVEN_TOKEN=...`. `CI_JOB_TOKEN` hết hạn cùng job nên rủi ro thấp, nhưng đây đúng là mẫu "token đi qua `ARG`" mà mục 7.1 khuyên tránh. Ngoài ra, dự án Kaniko gốc đã ngừng phát triển (repo archive năm 2025) → hướng nâng cấp là BuildKit rootless/Buildah + `--mount=type=secret`. Xem [case study 3.3](deploy-case-study-kell.md#33-build-image-bằng-kaniko).

## 7.2 Multi-platform — bẫy Mac M-series

```text
Máy dev:  MacBook Apple Silicon  -> build ra image linux/arm64
Cluster:  node x86               -> cần linux/amd64

Pod log:  exec /usr/bin/java: exec format error
```

```bash
# Build cho đúng một nền tảng
docker build --platform linux/amd64 -t shop/order-service:dev .

# Build multi-arch và push (cần builder hỗ trợ, ví dụ docker-container driver)
docker buildx create --use --name multi
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ghcr.io/acme/order-service:1.4.2 --push .

docker buildx imagetools inspect ghcr.io/acme/order-service:1.4.2   # xem có những arch nào
```

Build chéo kiến trúc dùng giả lập QEMU → chậm (đặc biệt bước Maven/npm). Ở CI nên build trên runner đúng kiến trúc hoặc dùng runner arm64 riêng rồi ghép manifest.

## 7.3 Cache trong CI

```bash
docker buildx build \
  --cache-from type=registry,ref=ghcr.io/acme/order-service:buildcache \
  --cache-to   type=registry,ref=ghcr.io/acme/order-service:buildcache,mode=max \
  -t ghcr.io/acme/order-service:$GIT_SHA --push .
```

GitHub Actions có `type=gha` — xem [Chương 15](#15-docker-trong-ci).

---

# 8. Networking

## 8.1 Các loại network

| Driver | Dùng khi |
|---|---|
| `bridge` (mặc định) | Container trên cùng một máy |
| user-defined bridge | **Nên dùng**: có DNS nội bộ theo tên container/service |
| `host` | Container dùng thẳng network của host (chỉ thực sự hoạt động trên Linux) |
| `none` | Không mạng |
| `overlay` | Nhiều máy (Swarm) |

```bash
docker network create shop
docker run -d --name postgres --network shop -e POSTGRES_PASSWORD=x postgres:18
docker run -d --name order-service --network shop \
  -e DB_HOST=postgres -p 8080:8080 shop/order-service:dev
```

`order-service` gọi `postgres:5432` — tên container là hostname. Bridge mặc định (không tạo network) **không** có DNS theo tên.

## 8.2 Bẫy `localhost`

```text
Trong container order-service, "localhost" = CHÍNH container đó, không phải máy bạn.

  jdbc:postgresql://localhost:5432/shop     -> Connection refused
  jdbc:postgresql://postgres:5432/shop      -> đúng (cùng network)
  jdbc:postgresql://host.docker.internal:5432/shop  -> gọi ra Postgres chạy trên máy host
```

`host.docker.internal` có sẵn trên Docker Desktop/OrbStack. Trên Linux thêm `--add-host=host.docker.internal:host-gateway`.

Chiều ngược lại — app trong container phải **nghe trên `0.0.0.0`**, không phải `127.0.0.1`, nếu không `-p` cũng không vào được. Spring Boot mặc định nghe mọi interface; Vite dev server thì cần `--host`.

## 8.3 Publish port

```bash
-p 8080:8080              # mọi interface của host -> có thể lộ ra mạng LAN/Internet
-p 127.0.0.1:5432:5432    # chỉ máy local
```

> **Bẫy bảo mật:** trên Linux, port publish của Docker **bỏ qua** luật `ufw` thông thường (Docker tự chèn rule iptables). Postgres với `-p 5432:5432` trên VM có IP public = mở ra Internet. Bind `127.0.0.1` hoặc không publish port DB.

`EXPOSE` không mở cổng; giữa các container trên cùng network, mọi cổng đều gọi được mà không cần `-p`. `-p` chỉ cần khi **máy host** muốn gọi vào.

> **Ví dụ thực tế từ Kell — chỉ publish đúng một cổng**
>
> Trong `kell-infra/compose/docker-compose.yml` **chỉ nginx có `ports:`**. Lý do: backend tin header `X-User-Id`/`X-User-Permissions` do gateway gắn; publish cổng `8085` của `order-service` là cho phép ai trong mạng gọi thẳng và tự xưng là user bất kỳ. Khi cần debug, Kell dùng file override riêng, **bind `127.0.0.1`**:
>
> ```yaml
> # compose/docker-compose.debug-ports.yml
> services:
>   gateway:       { ports: ["127.0.0.1:8080:8080"] }
>   order-service: { ports: ["127.0.0.1:8085:8085"] }
> ```
>
> Xem [case study 4.2](deploy-case-study-kell.md#42-chỉ-publish-nginx--một-quyết-định-bảo-mật).

---

# 9. Storage: volume và bind mount

| Loại | Cú pháp | Dữ liệu nằm ở | Dùng cho |
|---|---|---|---|
| Named volume | `-v pgdata:/var/lib/postgresql` | Docker quản lý | Dữ liệu DB, cần giữ |
| Bind mount | `-v $(pwd)/src:/app/src` | Thư mục trên host | Code khi dev (hot reload), file cấu hình |
| tmpfs | `--tmpfs /tmp` | RAM | File tạm, dữ liệu nhạy cảm không ghi disk |

```bash
docker volume ls
docker volume inspect pgdata
docker run --rm -v pgdata:/data -v $(pwd):/backup alpine \
  tar czf /backup/pgdata.tgz -C /data .                     # backup thô một volume
```

> **Bẫy quyền file:** container chạy UID 1001 ghi vào bind mount thuộc UID 501 của máy bạn → `Permission denied`. Chỉnh `--user`, `chown` thư mục, hoặc dùng named volume.

> **Bẫy Postgres:** mount volume sai đường dẫn (xem `database-postgresql-guide.md` 2.1) → dữ liệu nằm trong writable layer → `docker compose down` rồi `up` vẫn còn, nhưng `docker compose rm` là mất. Kiểm tra bằng `docker inspect <container> --format '{{json .Mounts}}'`.

> **Bẫy hiệu năng macOS:** bind mount thư mục có hàng chục nghìn file (`node_modules`) rất chậm. Để `node_modules` trong named volume, hoặc chạy `pnpm install` trên host và chạy dev server ngoài container.

---

# 10. Docker Compose: dựng cả hệ thống

## 10.1 Cấu trúc thư mục gợi ý

```text
shop/
├── compose.yaml
├── compose.override.yaml     # tự động nạp khi dev
├── .env                      # biến cho Compose (không commit nếu có secret)
├── order-service/            # Spring Boot
│   ├── Dockerfile
│   └── src/...
├── web/                      # React + Vite
│   ├── Dockerfile
│   ├── nginx.conf
│   └── src/...
└── infra/
    └── postgres/init/01-roles.sql
```

## 10.2 compose.yaml đầy đủ

```yaml
name: shop

services:
  postgres:
    image: postgres:18
    environment:
      POSTGRES_DB: shop
      POSTGRES_USER: shop
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
    volumes:
      - pgdata:/var/lib/postgresql
      - ./infra/postgres/init:/docker-entrypoint-initdb.d:ro   # chỉ chạy khi volume còn trống
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shop -d shop"]
      interval: 5s
      timeout: 3s
      retries: 20
    restart: unless-stopped

  redis:
    image: redis:8-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 20

  order-service:
    build:
      context: ./order-service
    image: shop/order-service:dev
    environment:
      SPRING_PROFILES_ACTIVE: docker
      DB_HOST: postgres
      DB_NAME: shop
      DB_USER: shop
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      SPRING_DATA_REDIS_HOST: redis
      JAVA_TOOL_OPTIONS: >-
        -XX:MaxRAMPercentage=70
        -XX:+ExitOnOutOfMemoryError
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8081/actuator/health/readiness || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 30
      start_period: 30s
    deploy:
      resources:
        limits:
          memory: 768m
          cpus: "1.5"

  web:
    build:
      context: ./web
    image: shop/web:dev
    depends_on:
      order-service:
        condition: service_healthy
    ports:
      - "3000:8080"

volumes:
  pgdata:
```

> `wget` có trong image Alpine; với `eclipse-temurin` (Ubuntu) hãy thêm `curl`/`wget` vào image hoặc bỏ healthcheck của service này. Trường `version:` ở đầu file đã lỗi thời — không cần nữa.

Để FE gọi được API **cùng origin** (không vướng CORS), thêm proxy vào `nginx.conf` của web:

```nginx
location /api/ {
  proxy_pass http://order-service:8080;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
}
```

Mở `http://localhost:3000` → nginx phục vụ React; `/api/*` → order-service.

## 10.3 Lệnh Compose

```bash
docker compose up -d                  # build nếu chưa có image, chạy nền
docker compose up -d --build          # luôn build lại
docker compose up -d --wait           # chờ tới khi mọi service healthy (hợp cho CI)
docker compose ps
docker compose logs -f order-service
docker compose exec postgres psql -U shop
docker compose restart order-service
docker compose build --no-cache web
docker compose config                 # xem file sau khi gộp override + thay biến
docker compose down                   # xoá container + network (giữ volume)
docker compose down -v                # xoá luôn volume -> mất dữ liệu
```

## 10.4 Override cho môi trường dev

`compose.override.yaml` tự được gộp vào khi chạy `docker compose up`:

```yaml
services:
  order-service:
    environment:
      JAVA_TOOL_OPTIONS: >-
        -XX:MaxRAMPercentage=70
        -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005
    ports:
      - "5005:5005"     # remote debug từ IntelliJ

  adminer:
    image: adminer
    ports: ["8090:8080"]
    profiles: ["tools"]  # chỉ chạy khi: docker compose --profile tools up
```

File cho môi trường khác: `docker compose -f compose.yaml -f compose.ci.yaml up`.

> **Ví dụ thực tế từ Kell — compose.yml của một hệ thống 13 service**
>
> ```yaml
> x-app: &app                        # cấu hình chung, gộp vào từng service bằng <<: *app
>   restart: unless-stopped
>   stop_grace_period: 40s           # đủ cho Spring Boot graceful shutdown
>   logging:
>     driver: json-file
>     options: { max-size: "20m", max-file: "5" }
>
> services:
>   postgres:
>     profiles: ["compose-db"]       # DB thật ở ngoài; chỉ chạy khi bật profile
>     ports: ["127.0.0.1:5432:5432"]
>   order-service:
>     <<: *app
>     image: ${ORDER_SERVICE_IMAGE}
>     environment:
>       DB_JDBC_URL: jdbc:postgresql://${DB_HOST}:${DB_PORT}/${ORDER_DB_NAME}
>       DB_USERNAME: ${ORDER_DB_USERNAME:-${DB_USERNAME}}   # role riêng, không có thì dùng chung
> ```
>
> Ba kỹ thuật đáng copy: YAML anchor để không lặp cấu hình, `profiles` cho thành phần tuỳ chọn, `${A:-${B}}` cho giá trị mặc định lồng nhau. Xem [case study 4.1](deploy-case-study-kell.md#41-composeyml-đáng-học).

## 10.5 Phát triển với hot reload

Hai cách phổ biến:

1. **Chỉ chạy hạ tầng trong Docker** (Postgres, Redis, Kafka), còn BE chạy trong IntelliJ và FE chạy `pnpm dev` trên máy. Nhanh nhất, debug dễ nhất. Spring Boot có module `spring-boot-docker-compose` tự đọc `compose.yaml` và khởi động/kết nối các service khi chạy app.
2. **`docker compose watch`** — đồng bộ file vào container hoặc rebuild khi file đổi:

```yaml
services:
  web-dev:
    build:
      context: ./web
      target: build
    command: ["pnpm", "dev", "--host", "0.0.0.0"]
    ports: ["5173:5173"]
    develop:
      watch:
        - action: sync
          path: ./web/src
          target: /app/src
        - action: rebuild
          path: ./web/package.json
```

## 10.6 Compose và Testcontainers

- **Testcontainers** dựng container cho từng bộ test → test độc lập, sạch sẽ (xem DB guide 10.4).
- **Compose** cho môi trường chạy thử thủ công và demo.
- Testcontainers có `ComposeContainer` nếu muốn test với đúng file Compose.

> **Production:** Compose phù hợp dev, demo, hoặc server đơn lẻ nhỏ. Khi cần nhiều máy, tự phục hồi, rolling update, autoscaling → Kubernetes ([Chương 17](#17-từ-compose-sang-kubernetes)).

---

# 11. Cấu hình và secret

## 11.1 Twelve-Factor: cấu hình qua môi trường

Cùng **một image** chạy ở dev, staging, prod; chỉ khác **cấu hình truyền vào lúc chạy**.

```text
Build một lần:  shop/order-service:1.4.2  (sha256:ab12...)
                       |
       +---------------+----------------+
       v               v                v
     dev            staging            prod
  DB_HOST=pg-dev  DB_HOST=pg-stg   DB_HOST=pg-prod
```

Spring Boot tự map biến môi trường sang property: `SPRING_DATASOURCE_URL` → `spring.datasource.url`, `MANAGEMENT_SERVER_PORT` → `management.server.port`.

> **Bẫy:** build image riêng cho từng môi trường (`--build-arg ENV=prod`) → thứ chạy trên prod **không phải** thứ đã test trên staging. Build một lần, promote cùng digest.

## 11.2 Thứ tự ưu tiên biến trong Compose

1. `docker compose run -e KEY=...`
2. `environment:` trong file compose (có thể tham chiếu `${VAR}` từ shell hoặc `.env`)
3. `env_file:`
4. `ENV` trong Dockerfile

File `.env` cạnh `compose.yaml` cung cấp giá trị cho `${VAR}` **trong file compose**, không tự động vào container (trừ khi khai báo `env_file: .env`).

## 11.3 Secret

| Cách | Mức độ an toàn |
|---|---|
| Hard-code trong Dockerfile / image | **Không bao giờ** |
| `ARG` lúc build | Lộ trong `docker history` |
| Biến môi trường | Chấp nhận được cho dev; lộ qua `docker inspect`, crash dump, log `/actuator/env` |
| File mount (Compose `secrets:`, K8s Secret volume) | Tốt hơn |
| Secret manager (Vault, AWS Secrets Manager) + External Secrets | Tốt nhất cho production |

```yaml
services:
  order-service:
    secrets:
      - db_password
    environment:
      SPRING_DATASOURCE_PASSWORD_FILE: /run/secrets/db_password   # app tự đọc file
secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Spring Boot đọc được secret dạng file qua `spring.config.import: optional:configtree:/run/secrets/`.

> **Ví dụ thực tế từ Kell — deploy Compose qua SSH từ CI**
>
> Job `deploy-compose` trong `kell-infra/.gitlab-ci.yml` sinh file `.env` từ biến CI rồi `scp` lên server:
>
> - `: "${DB_PASSWORD:?Missing required CI variable: DB_PASSWORD}"` — thiếu biến thì fail ngay, không deploy nửa vời.
> - SSH private key lưu dạng **base64 một dòng** (`SSH_PRIVATE_KEY_B64`) vì biến Masked của GitLab không nhận chuỗi nhiều dòng; `known_hosts` cũng lấy từ biến.
> - `printf '%s' "$REGISTRY_PASSWORD" | ssh ... "docker login ... --password-stdin"` — mật khẩu không xuất hiện trên command line.
> - Biến không bí mật (`DB_HOST`, `*_DB_NAME`, `DEPLOY_USER`) **không** bật Masked; chỉ secret thật mới Masked/Protected.
>
> Xem [case study 4.3](deploy-case-study-kell.md#43-job-deploy).

---

# 12. Tài nguyên, signal và Java

## 12.1 Giới hạn tài nguyên

```bash
docker run -m 1g --cpus 2 shop/order-service:dev
docker stats                        # CPU, RAM, network, IO theo container
```

Vượt memory limit → kernel OOM killer giết process → exit code **137**, `docker inspect` có `"OOMKilled": true`.

## 12.2 JVM trong container

JVM hiện đại đọc giới hạn cgroup. Nhưng:

```text
Memory limit 1GB
 ├─ Heap (MaxRAMPercentage=70)  ~700MB
 └─ Non-heap: metaspace, thread stack, code cache, direct buffer, GC  ~200-300MB
```

| Cài đặt | Gợi ý |
|---|---|
| `-XX:MaxRAMPercentage` | 60–75 |
| `-Xmx` = memory limit | **Sai** — chắc chắn OOMKilled |
| `-XX:+ExitOnOutOfMemoryError` | Có — chết hẳn để runtime khởi động lại, đừng chạy "nửa sống" |
| `-XX:ActiveProcessorCount` | Đặt khi CPU limit nhỏ làm JVM chọn quá ít thread GC |

Chi tiết: `kubernetes-kubectl-infra-guide.md` Chương 14.

> **Ví dụ thực tế từ Kell — thiếu giới hạn heap**
>
> Dockerfile và manifest của Kell **chưa** đặt `MaxRAMPercentage`. Với memory limit `1Gi` trên Kubernetes, JVM mặc định chỉ dùng 25% → heap khoảng 256MB, phần còn lại bỏ phí. Sửa bằng `JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"`. Xem [case study 5.4](deploy-case-study-kell.md#54-probe-tài-nguyên-và-cấu-hình).

## 12.3 PID 1 và graceful shutdown

```text
docker stop  -> gửi SIGTERM tới PID 1 -> chờ 10s (--time) -> SIGKILL
```

- Exec form `ENTRYPOINT ["java", ...]` → java là PID 1, nhận SIGTERM, Spring Boot tắt êm (`server.shutdown=graceful`).
- Shell form hoặc script không có `exec` → `sh` là PID 1, **không chuyển SIGTERM** → app bị SIGKILL sau 10s, request đang xử lý bị cắt.
- PID 1 trong Linux không có handler mặc định cho signal và phải dọn process zombie → nếu app sinh process con, dùng `docker run --init` (tini) hoặc `init: true` trong Compose.

```yaml
# application.yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

## 12.4 Log

- Ghi log ra **stdout/stderr**, không ghi file trong container. Docker/K8s thu thập stdout.
- JSON log cho production (Spring Boot 3.4+: `logging.structured.format.console=ecs` hoặc `logstash`).
- Log driver mặc định `json-file` **không xoay vòng** trên Docker Engine thuần → server đầy disk. Cấu hình `max-size`/`max-file`:

```json
// /etc/docker/daemon.json
{ "log-driver": "json-file", "log-opts": { "max-size": "50m", "max-file": "5" } }
```

> **Ví dụ thực tế từ Kell — xoay vòng log và dọn image**
>
> Compose của Kell đặt `max-size: 20m`, `max-file: 5` cho mọi service (≈100MB log/service tối đa). Sau mỗi lần deploy, job chạy `docker container prune -f` và `docker image prune -a -f --filter until=168h`: xoá image cũ **hơn 7 ngày** chứ không xoá hết, để vẫn còn image cũ trên máy khi cần rollback nhanh — và **không bao giờ** `volume prune`.

---

# 13. Security

## 13.1 Checklist image

| Việc | Vì sao |
|---|---|
| Chạy bằng **user không phải root** (`USER 1001`) | App bị chiếm quyền vẫn không là root trong container |
| Base image tối thiểu (JRE, slim, distroless) | Ít package → ít CVE, ít công cụ cho kẻ tấn công |
| Ghim phiên bản base image (`25-jre`, tốt hơn nữa là digest) | Build tái lập được |
| Cập nhật base image định kỳ (Renovate/Dependabot) | Vá CVE |
| Không có secret trong image | `docker history`, layer đều đọc được |
| `.dockerignore` đầy đủ | Không lọt `.git`, `.env` |
| Quét lỗ hổng (Trivy, Grype, Docker Scout) | Phát hiện CVE |
| SBOM + ký image (cosign) | Biết image chứa gì, chứng minh nguồn gốc |

## 13.2 Lúc chạy

```bash
docker run \
  --user 1001:1001 \
  --read-only --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --pids-limit 512 \
  -m 768m --cpus 1.5 \
  shop/order-service:1.4.2
```

| Cờ | Ý nghĩa |
|---|---|
| `--read-only` | Filesystem gốc chỉ đọc; chỉ `/tmp` ghi được |
| `--cap-drop ALL` | Bỏ hết Linux capabilities (app Java nghe cổng > 1024 không cần cap nào) |
| `no-new-privileges` | Chặn leo thang quyền qua setuid binary |
| `--pids-limit` | Chống fork bomb |

**Không bao giờ:**

- `--privileged` (gần như root trên host).
- Mount `/var/run/docker.sock` vào container (= quyền root trên host).
- Chạy container từ image không rõ nguồn gốc.

## 13.3 Quét image

```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed shop/order-service:dev
docker scout cves shop/order-service:dev
docker scout quickview shop/order-service:dev     # gợi ý base image ít CVE hơn

# SBOM
docker buildx build --sbom=true --provenance=true -t ghcr.io/acme/order-service:1.4.2 --push .
syft ghcr.io/acme/order-service:1.4.2 -o spdx-json > sbom.json

# Ký image (keyless với OIDC trong CI)
cosign sign ghcr.io/acme/order-service@sha256:...
cosign verify ghcr.io/acme/order-service@sha256:... --certificate-identity-regexp '...' --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

> **Quy tắc:** CI chặn merge khi có CVE CRITICAL **có bản vá**. CVE chưa có bản vá: ghi nhận, đánh giá ảnh hưởng, theo dõi — đừng để pipeline đỏ vĩnh viễn vì thứ không sửa được.

---

# 14. Tag, registry và phân phối image

## 14.1 Đặt tag

| Tag | Dùng cho | Ghi chú |
|---|---|---|
| `latest` | Không dùng cho deploy | Không biết đang chạy bản nào; K8s mặc định `imagePullPolicy: Always` với `latest` |
| `1.4.2` | Bản phát hành | Theo semver |
| `sha-3f9a1c2` | Mỗi commit | Truy ngược về code |
| `main`, `pr-123` | Môi trường thử | Tag "trôi" |
| `@sha256:...` (digest) | Deploy production | Bất biến tuyệt đối |

Nên gắn nhiều tag cho cùng một image: `1.4.2`, `1.4`, `sha-3f9a1c2`. Bật **immutable tags** trên registry để `1.4.2` không bị ghi đè.

> **Bẫy:** deploy bằng tag `1.4.2`, sau đó ai đó push lại `1.4.2` với nội dung khác → các pod mới khởi động lên chạy code khác pod cũ. Deploy production bằng digest (GitOps tool như Argo CD Image Updater/Kustomize `images:` hỗ trợ).

> **Ví dụ thực tế từ Kell — tag SHA và tag trôi `main`**
>
> CI của Kell push mỗi image với hai tag: `$CI_COMMIT_SHA` và `main`. Đường Kubernetes ghi SHA vào Kustomize (tốt), nhưng đường Compose lấy `:main` làm **mặc định** cho mọi service không được deploy lần đó → deploy service A có thể kéo luôn bản mới chưa kiểm tra của service B. Trong overlay K8s, `wallet-service` cũng còn sót `newTag: main`. Bài học: chỉ deploy bằng tag bất biến (SHA) hoặc digest. Xem [case study 4.4](deploy-case-study-kell.md#44-rollback-và-tag-trôi).

## 14.2 Registry

| Registry | Ghi chú |
|---|---|
| Docker Hub | Có giới hạn pull cho tài khoản miễn phí/ẩn danh — CI pull nhiều dễ bị chặn |
| GHCR (`ghcr.io`) | Gắn với GitHub, quyền theo repo |
| ECR / Artifact Registry / ACR | Cloud, tích hợp IAM với cluster |
| Harbor | Tự host, có quét CVE, replication, proxy cache |

```bash
echo "$GITHUB_TOKEN" | docker login ghcr.io -u USERNAME --password-stdin
docker push ghcr.io/acme/order-service:1.4.2
```

Proxy cache (pull-through cache) cho Docker Hub giúp tránh rate limit và tăng tốc CI.

## 14.3 Đưa image vào cluster local

```bash
kind load docker-image shop/order-service:dev --name shop      # kind
minikube image load shop/order-service:dev                      # minikube
k3d image import shop/order-service:dev -c shop                 # k3d
```

Sau đó dùng `imagePullPolicy: IfNotPresent` (hoặc `Never`) trong manifest — xem K8s guide Chương 25.

---

# 15. Docker trong CI

## 15.1 GitHub Actions: build, quét, push

```yaml
# .github/workflows/order-service.yml
name: order-service
on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

permissions:
  contents: read
  packages: write
  id-token: write          # cho cosign keyless

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: "25", cache: maven }

      - name: Test (Testcontainers dùng Docker có sẵn trên runner)
        run: ./mvnw -B verify
        working-directory: order-service

      - uses: docker/setup-buildx-action@v3

      - uses: docker/login-action@v3
        if: github.event_name != 'pull_request'
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository_owner }}/order-service
          tags: |
            type=sha,prefix=sha-
            type=semver,pattern={{version}}
            type=ref,event=branch

      - id: build
        uses: docker/build-push-action@v6
        with:
          context: order-service
          platforms: linux/amd64
          push: ${{ github.event_name != 'pull_request' }}
          load: ${{ github.event_name == 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=order-service
          cache-to: type=gha,scope=order-service,mode=max
          sbom: true
          provenance: true

      - name: Scan
        uses: aquasecurity/trivy-action@<commit-sha>   # ghim theo commit SHA, xem ghi chú bên dưới
        with:
          image-ref: ghcr.io/${{ github.repository_owner }}/order-service:sha-${{ github.sha }}
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: "1"
```

> **Production:** ghim mọi action bên thứ ba theo **commit SHA** (không theo tag `@master`) — tag có thể bị ghi đè, đây là một đường tấn công chuỗi cung ứng đã xảy ra trong thực tế.

## 15.2 Pipeline tổng thể

```text
commit -> unit test -> build image (1 lần) -> quét CVE -> push sha-xxxx
       -> integration test (Testcontainers / compose up --wait)
       -> deploy staging bằng digest -> smoke test
       -> promote CÙNG digest lên prod (GitOps: sửa manifest, Argo CD sync)
```

Xem K8s guide Chương 22 cho phần GitOps.

> **Ví dụ thực tế từ Kell — pipeline GitLab dùng template chung**
>
> Mỗi repo service của Kell chỉ có ~10 dòng `.gitlab-ci.yml` — `include` ba template từ repo `ci-base` (verify, docker-build, deploy) và đặt `SERVICE_NAME`. Hai chi tiết đáng chú ý:
>
> - Job `verify` chạy Testcontainers trên service `docker:27-dind` nên phải đặt `TESTCONTAINERS_HOST_OVERRIDE: docker` — container DB nằm trên host `docker`, không phải `localhost` của job.
> - Bước "deploy" của app **không** chạy `docker` hay `kubectl` trên server: nó commit tag image mới vào repo `kell-infra` (có retry + `pull --rebase` khi nhiều service merge cùng lúc), rồi Argo CD lo phần còn lại.
>
> Xem [case study chương 3](deploy-case-study-kell.md#3-ci-template-dùng-chung).

---

# 16. Debug container

## 16.1 Container không chạy / chết ngay

```bash
docker ps -a                                   # STATUS: Exited (1) 3 seconds ago
docker logs order-service                      # log lần chạy gần nhất
docker inspect order-service --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}'
docker events --since 10m                      # sự kiện: die, oom, kill
```

| Exit code | Nghĩa thường gặp |
|---|---|
| 0 | Thoát bình thường (app chạy xong — ví dụ quên giữ process foreground) |
| 1 | Lỗi ứng dụng (xem log) |
| 125 | Lỗi của chính `docker run` (cờ sai) |
| 126 | Lệnh không thực thi được (quyền) |
| 127 | Không tìm thấy lệnh (sai đường dẫn, thiếu shell trong distroless) |
| 137 | SIGKILL — OOMKilled hoặc bị `docker stop` hết thời gian chờ |
| 139 | Segfault (native lib, sai kiến trúc) |
| 143 | SIGTERM — tắt bình thường khi được yêu cầu |

## 16.2 Vào bên trong

```bash
docker exec -it order-service sh               # có shell
docker exec order-service env | sort
docker exec order-service cat /proc/1/cmdline | tr '\0' ' '
docker exec order-service jcmd 1 VM.flags      # nếu image có JDK tools

# Chạy image với shell thay vì app
docker run --rm -it --entrypoint sh shop/order-service:dev

# Copy file ra/vào
docker cp order-service:/tmp/heap.hprof .
```

Image distroless không có shell → dùng:

```bash
# Docker Desktop: gắn toolbox vào container đang chạy
docker debug order-service

# Container phụ dùng chung namespace mạng + PID
docker run --rm -it --network container:order-service --pid container:order-service nicolaka/netshoot
```

Trên Kubernetes tương đương là `kubectl debug` với ephemeral container (K8s guide Chương 26).

## 16.3 Debug network

```bash
docker network inspect shop                            # container nào trong network nào
docker run --rm -it --network shop nicolaka/netshoot   # dig, curl, nc, tcpdump
  dig postgres
  nc -zv postgres 5432
  curl -v http://order-service:8080/actuator/health
```

## 16.4 Debug build

```bash
docker build --progress=plain --no-cache -t x .        # xem đầy đủ output từng bước
docker build --target build -t x:build . && docker run --rm -it x:build sh   # vào stage trung gian
docker buildx du                                        # dung lượng build cache
```

---

# 17. Từ Compose sang Kubernetes

| Compose | Kubernetes | Ghi chú |
|---|---|---|
| `services.order-service` | `Deployment` + `Service` | Deployment chạy Pod, Service cho tên DNS ổn định |
| `image:` | `spec.containers[].image` | Dùng tag bất biến/digest |
| `build:` | (không có) | K8s chỉ chạy image có sẵn; build ở CI |
| `environment:` | `env:` / `ConfigMap` | |
| `secrets:` / `.env` | `Secret` (+ External Secrets) | |
| `ports: "8080:8080"` | `Service` (+ `Ingress`/Gateway để ra ngoài) | |
| `depends_on` + `healthcheck` | **Không có thứ tự khởi động**; dùng `readinessProbe`, `startupProbe`, retry trong app | App phải chịu được DB chưa sẵn sàng |
| `healthcheck:` | `livenessProbe` / `readinessProbe` / `startupProbe` | `HEALTHCHECK` trong Dockerfile bị K8s bỏ qua |
| `volumes: pgdata` | `PersistentVolumeClaim` (StatefulSet / operator) | Xem DB guide Chương 16 |
| `deploy.resources.limits` | `resources.requests` + `limits` | K8s cần thêm **requests** để lập lịch |
| `restart: unless-stopped` | Mặc định Pod tự khởi động lại | |
| `networks:` | Mọi Pod gọi nhau được; giới hạn bằng `NetworkPolicy` | |
| `profiles:` | Namespace / Kustomize overlay | |
| `compose.override.yaml` | Kustomize overlay / Helm values | |

Công cụ `kompose convert` sinh manifest từ Compose — chỉ dùng làm điểm xuất phát, phải chỉnh tay (probe, resources, security context).

> **Bẫy lớn nhất khi chuyển:** dựa vào `depends_on` để app "khởi động sau DB". Trong K8s, Pod khởi động song song và DB có thể restart bất cứ lúc nào → app phải tự retry kết nối, và readiness probe phản ánh đúng trạng thái.

> **Ví dụ thực tế từ Kell — cùng một hệ thống, hai runtime**
>
> `kell-infra` giữ cả `compose/` lẫn `kustomize/` cho cùng hệ thống, chọn bằng biến `DEPLOY_TARGET=compose|k8s`. So sánh cách cùng một nguyên tắc được hiện thực ở hai nơi:
>
> | Nguyên tắc | Compose | Kubernetes |
> |---|---|---|
> | Không ai gọi thẳng backend | Chỉ nginx có `ports:` | NetworkPolicy default-deny + mở từng đường |
> | Config theo môi trường | `.env` sinh từ biến CI | ConfigMap/Secret tạo bằng `bootstrap-runtime.sh` |
> | Tắt êm | `stop_grace_period: 40s` | `preStop sleep 10` + `terminationGracePeriodSeconds: 45` |
> | Chọn version chạy | Biến `*_IMAGE` | `images:` trong `kustomization.yaml` |
> | Rollback | Chạy lại pipeline với tag cũ | `git revert` commit deploy |
>
> Xem [case study chương 4](deploy-case-study-kell.md#4-đường-deploy-1-docker-compose-qua-ssh) và [chương 5](deploy-case-study-kell.md#5-đường-deploy-2-kubernetes--kustomize).

---

# 18. Lab

## Lab 1 — Container đầu tiên

1. `docker run -d --name web -p 8080:80 nginx:stable-alpine`, mở `http://localhost:8080`.
2. `docker exec -it web sh`, sửa `/usr/share/nginx/html/index.html`, refresh trình duyệt.
3. `docker rm -f web` rồi chạy lại — thay đổi còn không? Vì sao?
4. Làm lại với bind mount `-v $(pwd)/html:/usr/share/nginx/html:ro`.

## Lab 2 — Layer cache

1. Viết Dockerfile **một stage, `COPY . .` trước** cho một project Spring Boot. Build, ghi thời gian.
2. Sửa một dòng trong controller, build lại, ghi thời gian.
3. Viết lại theo [5.2](#52-multi-stage-với-maven-và-layered-jar). Lặp lại bước 1–2. So sánh thời gian và kích thước (`docker images`).
4. Dùng `dive` xem layer nào thay đổi sau khi sửa code.

## Lab 3 — Hệ thống đầy đủ bằng Compose

1. Dựng `compose.yaml` ở [10.2](#102-composeyaml-đầy-đủ) với một Spring Boot app có endpoint `GET /api/orders` đọc từ Postgres và một app Vite hiển thị danh sách.
2. `docker compose up -d --wait`, mở `http://localhost:3000`.
3. `docker compose stop postgres` → API trả gì? FE hiển thị gì? `docker compose start postgres` → app có tự hồi phục không (Hikari)?
4. `docker compose down` rồi `up` — dữ liệu còn không? `down -v` thì sao?

## Lab 4 — Signal và graceful shutdown

1. Thêm endpoint `GET /slow` ngủ 15 giây.
2. Gọi `/slow`, trong lúc đó `docker stop order-service`. Request có hoàn thành không?
3. Đổi `ENTRYPOINT` sang shell form `ENTRYPOINT java -jar application.jar` và lặp lại. Thời gian `docker stop` là bao lâu? Exit code là gì?
4. Bật `server.shutdown=graceful` và `docker stop -t 30`.

## Lab 5 — OOMKilled

1. Chạy app với `-m 256m` và `JAVA_TOOL_OPTIONS=-Xmx256m`. Tạo endpoint cấp phát nhiều bộ nhớ. Quan sát exit code 137 và `OOMKilled`.
2. Đổi sang `-XX:MaxRAMPercentage=70`. Lỗi bây giờ là gì? (`OutOfMemoryError` của JVM thay vì bị kernel giết.)

## Lab 6 — Bảo mật

1. `trivy image` image của bạn trước/sau khi chuyển từ `eclipse-temurin:25-jdk` sang `-jre` và sang distroless. So số CVE và kích thước.
2. Chạy container với `--read-only --cap-drop ALL --user 1001`. App lỗi ở đâu? (Thường: ghi vào `/tmp` → thêm `--tmpfs /tmp`.)
3. Cố tình `COPY .env` vào image, sau đó tìm lại nội dung bằng `docker history` / `docker save | tar`. Rút ra bài học.

## Lab 7 — Multi-arch

1. Trên Mac Apple Silicon: build image mặc định, `docker image inspect --format '{{.Architecture}}'`.
2. Build `--platform linux/amd64`, chạy thử (chậm hơn do giả lập).
3. Build multi-arch bằng `buildx` và push lên registry cá nhân; `docker buildx imagetools inspect`.

---

# 19. Troubleshooting playbook

| Triệu chứng | Nguyên nhân thường gặp | Kiểm tra | Xử lý |
|---|---|---|---|
| `Connection refused` tới DB từ app | Dùng `localhost` trong container; DB chưa sẵn sàng | `docker exec app getent hosts postgres` | Dùng tên service; `depends_on: condition: service_healthy`; retry |
| `exec format error` | Sai kiến trúc (arm64 vs amd64) | `docker image inspect -f '{{.Architecture}}'` | `--platform linux/amd64` / multi-arch |
| Exit 137 | OOMKilled hoặc stop timeout | `docker inspect -f '{{.State.OOMKilled}}'` | Tăng limit, giảm heap %, xem non-heap |
| Exit 127 | Không có lệnh/shell (distroless), sai đường dẫn | `docker run --entrypoint` | Exec form, đường dẫn tuyệt đối |
| Port mở nhưng trình duyệt không vào được | App nghe `127.0.0.1` trong container; quên `-p` | `docker port`, `ss -lntp` trong container | Nghe `0.0.0.0`; publish port |
| `port is already allocated` | Port host đã bị dùng | `lsof -i :8080` | Đổi port host |
| Build luôn tải lại dependency | `COPY . .` trước bước cài dependency; thiếu `.dockerignore` | `--progress=plain` | Sắp xếp lại Dockerfile, cache mount |
| Build context hàng GB | Thiếu `.dockerignore` | Dòng `transferring context` | Thêm `.dockerignore` |
| `permission denied` ghi file | Container chạy non-root, thư mục thuộc root | `ls -ln` | `chown` trong Dockerfile, volume, `--user` |
| `no space left on device` | Image/cache/volume/log tích tụ | `docker system df` | `prune`, xoay vòng log |
| Pull bị `toomanyrequests` | Rate limit Docker Hub | | Đăng nhập, proxy cache, mirror sang registry riêng |
| FE trắng trang sau deploy | `index.html` bị cache, trỏ tới JS cũ | DevTools → Network | `Cache-Control: no-cache` cho `index.html` |
| FE refresh trang con ra 404 | Thiếu SPA fallback | | `try_files $uri /index.html` |
| Container thấy giờ lệch | Timezone khác nhau | `date` trong container | Lưu UTC; set `TZ` chỉ khi thật sự cần |
| Bind mount trên Mac rất chậm | Nhiều file nhỏ qua VM | | Named volume cho `node_modules`/`.m2`, hoặc chạy ngoài container |
| `docker stop` mất đúng 10 giây | App không nhận SIGTERM (shell form) | `docker exec x ps` — PID 1 là `sh`? | Exec form / `exec` trong script / `--init` |

---

# 20. Cheat sheet, checklist, roadmap

## 20.1 Cheat sheet

```bash
# Chạy
docker run -d --name x -p 8080:8080 -e K=V --network n -v vol:/data image:tag
docker run --rm -it --entrypoint sh image:tag
docker exec -it x sh
docker logs -f --tail 200 x
docker stop x && docker rm x

# Xem
docker ps -a
docker inspect x | less
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}}' x
docker stats
docker port x
docker top x
docker events --since 10m

# Image
docker build -t name:tag .
docker build --target build --progress=plain --no-cache -t name:build .
docker buildx build --platform linux/amd64,linux/arm64 -t reg/name:tag --push .
docker history name:tag
docker image inspect -f '{{.Architecture}} {{.Size}}' name:tag
docker tag name:tag reg/name:tag && docker push reg/name:tag

# Compose
docker compose up -d --build --wait
docker compose ps
docker compose logs -f svc
docker compose exec svc sh
docker compose config
docker compose down        # -v để xoá volume

# Dọn
docker system df
docker system prune
docker builder prune

# Network / volume
docker network ls && docker network inspect n
docker volume ls && docker volume inspect v
docker run --rm -it --network n nicolaka/netshoot

# Bảo mật
trivy image --severity HIGH,CRITICAL image:tag
docker scout cves image:tag
```

## 20.2 Checklist Dockerfile

- [ ] Multi-stage: build stage có JDK/Node, runtime stage chỉ có JRE/nginx.
- [ ] Dependency được cache trước khi copy source; dùng `--mount=type=cache`.
- [ ] `.dockerignore` có `.git`, `target/`, `node_modules/`, `.env`.
- [ ] Base image ghim phiên bản, được cập nhật tự động.
- [ ] `USER` không phải root.
- [ ] `ENTRYPOINT` dạng exec form.
- [ ] Spring Boot: layered jar; `MaxRAMPercentage`; `ExitOnOutOfMemoryError`; `server.shutdown=graceful`.
- [ ] FE: SPA fallback, `index.html` no-cache, asset có hash cache dài.
- [ ] Không secret trong image; secret lúc build dùng `--mount=type=secret`.
- [ ] Log ra stdout.
- [ ] Quét CVE trong CI; có SBOM.
- [ ] Image build đúng kiến trúc của nơi chạy.
- [ ] Một image cho mọi môi trường; cấu hình qua env/file lúc chạy.

## 20.3 Roadmap

| Giai đoạn | Mục tiêu | Chương |
|---|---|---|
| Tuần 1 | Lệnh cơ bản, image/layer, Dockerfile đầu tiên | 0–4, Lab 1–2 |
| Tuần 2 | Dockerfile tốt cho Spring Boot và FE | 5–7 |
| Tuần 3 | Network, volume, Compose cả hệ thống | 8–10, Lab 3 |
| Tuần 4 | Config/secret, signal, Java memory, security | 11–13, Lab 4–6 |
| Tuần 5 | Registry, CI, debug | 14–16, Lab 7 |
| Tiếp theo | Kubernetes | 17 + `kubernetes-kubectl-infra-guide.md` |

---

# 21. Từ điển thuật ngữ

| Thuật ngữ | Giải thích |
|---|---|
| BuildKit | Engine build image hiện đại: song song, cache mount, secret. |
| Build context | Thư mục gửi cho builder khi `docker build`. |
| buildx | Plugin CLI cho BuildKit: multi-platform, cache từ xa. |
| Buildpacks | Cách build image từ source không cần Dockerfile. |
| Capabilities | Quyền root được chia nhỏ (NET_BIND_SERVICE, SYS_ADMIN…). |
| cgroup | Cơ chế kernel giới hạn CPU/RAM/IO cho nhóm process. |
| Compose | Công cụ khai báo và chạy nhiều container bằng một file YAML. |
| containerd | Runtime container cấp cao, dùng bởi Docker và Kubernetes. |
| Digest | Mã băm SHA-256 định danh bất biến một image. |
| Distroless | Image chỉ chứa runtime cần thiết, không shell/package manager. |
| Dockerfile | Tập lệnh mô tả cách build image. |
| `.dockerignore` | Danh sách file loại khỏi build context. |
| Entrypoint | Lệnh chính khi container khởi động. |
| Exec form | Viết lệnh dạng mảng JSON, không qua shell. |
| Healthcheck | Lệnh kiểm tra container còn khoẻ (Docker/Compose). |
| Image | Gói chỉ đọc gồm các layer và metadata. |
| Jib | Plugin build image cho Java không cần Docker daemon. |
| jlink | Công cụ JDK tạo runtime Java tối giản. |
| Layer | Một lớp thay đổi filesystem trong image. |
| Layered jar | Spring Boot jar tách thành các lớp theo tần suất thay đổi. |
| Manifest list | Một tag trỏ tới nhiều image cho nhiều kiến trúc. |
| Multi-stage build | Dockerfile nhiều `FROM`, chỉ giữ kết quả cuối. |
| Namespace | Cơ chế kernel cô lập cái process nhìn thấy. |
| OCI | Open Container Initiative — chuẩn image và runtime. |
| OOMKilled | Bị kernel giết vì vượt memory limit (exit 137). |
| PID 1 | Process đầu tiên trong container; nhận signal từ runtime. |
| Registry | Nơi lưu và phân phối image. |
| runc | Runtime cấp thấp tạo container theo chuẩn OCI. |
| SBOM | Danh sách thành phần phần mềm trong image. |
| Tag | Nhãn có thể thay đổi trỏ tới một image. |
| tini / `--init` | Init process nhỏ chuyển signal và dọn zombie. |
| Volume | Vùng lưu trữ do Docker quản lý, tồn tại độc lập với container. |
| Writable layer | Lớp ghi mỏng của container, mất khi xoá container. |
