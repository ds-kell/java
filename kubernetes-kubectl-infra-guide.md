# Kubernetes & kubectl — Giáo trình thực chiến cho Backend / Infra

> **Mục tiêu:** Backend Developer tự deploy được service, đọc hiểu manifest, debug production và tiến dần sang Infra/DevOps mà không cần "đẩy code cho DevOps".
>
> **Cách học:** mỗi chương gồm *mental model* → *YAML/lệnh* → *lỗi thường gặp*. Các lab ở [Chương 25](#25-lab) nên làm trên cluster local (kind/minikube/k3d) trước khi lên cloud.
>
> **Tài liệu đi kèm:** `java-advanced-backend-guide.md` (backend handbook), `java-advanced-backend-guide-detailed.md` (internals), `docker-container-guide.md` (build image trước khi deploy), `database-postgresql-guide.md` (Postgres, CloudNativePG) `frontend-react-guide.md` (deploy SPA cùng Ingress với API) và `deploy-case-study-kell.md` (case study thực tế: Kustomize base/overlay, Argo CD, NetworkPolicy, Cloudflare Tunnel, nhật ký sự cố của hệ thống Kell).

---

## Mục lục

0. [Nhập môn: Kubernetes bằng hình ảnh](#0-nhập-môn-kubernetes-bằng-hình-ảnh)
1. [Mental model](#1-mental-model)
2. [Kiến trúc cluster](#2-kiến-trúc-cluster)
3. [kubectl](#3-kubectl)
4. [kubeconfig, context, namespace](#4-kubeconfig-context-namespace)
5. [Pod](#5-pod)
6. [Pod lifecycle và trạng thái](#6-pod-lifecycle-và-trạng-thái)
7. [Workload controllers](#7-workload-controllers)
8. [Labels, selectors, annotations](#8-labels-selectors-annotations)
9. [Service và EndpointSlice](#9-service-và-endpointslice)
10. [Networking, DNS, CNI](#10-networking-dns-cni)
11. [Ingress và Gateway API](#11-ingress-và-gateway-api)
12. [ConfigMap và Secret](#12-configmap-và-secret)
13. [Requests, limits, QoS](#13-requests-limits-qos)
14. [Java trong container](#14-java-trong-container)
15. [Probes](#15-probes)
16. [Scheduling](#16-scheduling)
17. [Storage](#17-storage)
18. [Security](#18-security)
19. [Autoscaling](#19-autoscaling)
20. [Availability và graceful shutdown](#20-availability-và-graceful-shutdown)
21. [Helm và Kustomize](#21-helm-và-kustomize)
22. [CI/CD và GitOps](#22-cicd-và-gitops)
23. [Observability](#23-observability)
24. [Terraform và IaC](#24-terraform-và-iac)
25. [Lab](#25-lab)
26. [Troubleshooting playbook](#26-troubleshooting-playbook)
27. [Cheat sheet, checklist, roadmap](#27-cheat-sheet-checklist-roadmap)
28. [Từ điển thuật ngữ Kubernetes](#28-từ-điển-thuật-ngữ-kubernetes)

---

# 0. Nhập môn: Kubernetes bằng hình ảnh

> Chương này không có lệnh phức tạp. Mục tiêu là để bạn đọc một manifest và hiểu **nó đang mô tả cái gì**.

## 0.1 Kubernetes là gì, nói thật đơn giản

Bạn có 5 máy chủ. Bạn cần chạy 20 container, tự restart khi chết, tự chia traffic, tự cập nhật phiên bản mới. Làm tay rất mệt.

**Kubernetes (K8s)** là một "người quản lý tòa nhà" tự động:

```text
Bạn nói: "Tôi cần 3 phòng giống nhau cho order-service"
K8s:     "Ok, tôi tạo 3 phòng. Phòng nào chết tôi tạo lại.
          Khi có khách, tôi chỉ họ tới phòng còn mở."
```

## 0.2 Ví dụ đời thường

| Khái niệm K8s | Ví dụ đời thường |
|---|---|
| **Cluster** | Cả tòa nhà văn phòng. |
| **Node** | Một tầng (một máy chủ vật lý/VM). |
| **Pod** | Một phòng làm việc. Trong phòng có thể có 1 hoặc vài người. |
| **Container** | Một người làm việc, mang theo dụng cụ riêng. |
| **Image** | Bộ dụng cụ đóng gói sẵn (code + thư viện). |
| **Registry** | Kho chứa image (Docker Hub, ECR, Harbor...). |
| **Deployment** | Bản mô tả: "cần 3 phòng giống nhau, có người quản lý". |
| **ReplicaSet** | Người kiểm tra: "luôn phải đủ 3 phòng". |
| **Service** | Lễ tân có số điện thoại cố định, biết phòng nào đang mở. |
| **Ingress** | Cổng tòa nhà, chỉ đường theo phòng ban. |
| **Namespace** | Một tầng/khu vực riêng (dev, staging, prod). |
| **ConfigMap** | Bảng thông báo dán ngoài phòng. |
| **Secret** | Két sắt đựng mật khẩu. |
| **Volume** | Tủ hồ sơ dùng chung, không mất khi đổi người. |
| **Probe** | Bảo vệ kiểm tra phòng còn hoạt động không. |
| **Request** | "Phòng cần ít nhất 2 cái bàn". |
| **Limit** | "Không được dùng quá 4 cái bàn". |
| **HPA** | Khi đông khách thì thuê thêm phòng. |
| **PDB** | Khi sửa chữa, vẫn phải giữ ít nhất 2 phòng mở. |
| **RBAC** | Ai được vào phòng nào, được làm gì. |
| **NetworkPolicy** | Quy định ai được đi lại giữa các phòng. |
| **CRD / Operator** | Tự định nghĩa loại phòng mới + người quản lý nó. |
| **QoS** | Mức ưu tiên khi tòa nhà thiếu chỗ. |

## 0.3 YAML 101

Manifest Kubernetes là một "tờ đơn" YAML:

```yaml
apiVersion: apps/v1          # dùng phiên bản API nào
kind: Deployment             # loại đơn: Pod, Service, Deployment...
metadata:                    # tên, nhãn
  name: order-service
spec:                        # điều mình MUỐN
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:                  # khuôn để tạo Pod
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: app
          image: registry/order-service:1.4.27
          ports:
            - containerPort: 8080
```

Quy tắc YAML:

1. Thụt lề bằng **space**, không dùng tab.
2. Mỗi cấp thêm 2 space.
3. Dấu `-` là một phần tử trong danh sách.
4. `#` là comment.
5. `kubectl apply -f file.yaml` = nộp đơn; K8s tự so desired/actual.

## 0.4 Đọc một manifest theo 4 câu hỏi

```text
1. kind là gì?           -> đây là Pod, Service, Deployment...?
2. metadata.name là gì?  -> object tên gì, namespace nào?
3. spec muốn gì?         -> replicas, image, port, env, resources...
4. status thực tế ra sao? -> kubectl get <kind> <name> -o yaml
```

Phần `status` do K8s ghi, bạn không viết. Nó cho biết K8s đang thấy gì.

## 0.5 Một Pod được tạo ra thế nào?

```text
1. Bạn apply Deployment (desired: 3 replicas)
2. Deployment tạo ReplicaSet
3. ReplicaSet tạo 3 Pod
4. Scheduler chọn node cho từng Pod
5. kubelet trên node gọi container runtime
6. Runtime pull image, start container
7. Probe kiểm tra, Service thêm Pod vào endpoint
```

Khi Pod chết, ReplicaSet thấy thiếu → tạo Pod mới. Đó là **self-healing**.

## 0.6 Container thực chất là gì?

> **Nói cách khác:** container **không phải** máy ảo nhỏ. Nó chỉ là một **tiến trình Linux bình thường** bị "bịt mắt" (chỉ thấy một phần hệ thống) và "đeo vòng giới hạn" (chỉ dùng được bấy nhiêu CPU/RAM). Hiểu điều này thì OOMKilled, CPU throttling, "sao trong container không có `curl`" đều trở nên dễ hiểu.

```text
Máy ảo (VM)                               Container
┌───────────────────────┐                ┌───────────────────────┐
│ App                   │                │ App (một process)     │
│ Thư viện              │                │ Thư viện (trong image)│
│ HĐH khách (kernel riêng)                └───────────┬───────────┘
├───────────────────────┤                            │ dùng CHUNG kernel
│ Hypervisor            │                ┌───────────┴───────────┐
│ HĐH máy chủ           │                │ Kernel Linux của node │
└───────────────────────┘                └───────────────────────┘
khởi động: phút, nặng GB                  khởi động: giây, nặng MB
```

Ba mảnh ghép của Linux tạo nên container:

| Mảnh ghép | Làm gì | Hệ quả bạn gặp trong Kubernetes |
|---|---|---|
| **Namespace** (của Linux, khác namespace K8s) | "bịt mắt": process chỉ thấy cây thư mục, process, mạng, hostname của riêng nó | `ps` trong container chỉ thấy vài process; mỗi Pod có IP riêng (network namespace dùng chung giữa các container trong Pod) |
| **cgroup** | "vòng giới hạn": tối đa bao nhiêu CPU, RAM | vượt RAM limit → kernel giết process (**OOMKilled**, exit code 137); hết quota CPU → bị **throttle** (chương 13) |
| **Image nhiều lớp (layer)** + overlay filesystem | mỗi lệnh Dockerfile tạo một lớp chỉ-đọc, xếp chồng lên nhau; container có thêm một lớp ghi tạm trên cùng | ghi file vào container rồi restart → **mất**; layer dùng chung giữa các image nên pull nhanh |

Vài hệ quả quan trọng:

- **Container là process** → khi process chính (PID 1) thoát, container dừng. App cần nhận `SIGTERM` ở PID 1 để tắt êm (chương 20.3) — đó là lý do dùng `exec java ...` hoặc `ENTRYPOINT ["java", ...]` thay vì bọc trong shell script.
- **Image ≠ container**: image là "khuôn bánh" chỉ-đọc, container là "cái bánh" đang chạy từ khuôn đó. Một image chạy được hàng trăm container.
- **Tag có thể bị ghi đè** (`myapp:latest` hôm nay khác hôm qua); **digest** (`myapp@sha256:...`) thì không — production nên ghim theo digest hoặc tag bất biến (chương 22.3).
- **Kubernetes không chạy Docker** trực tiếp: kubelet nói chuyện với container runtime qua chuẩn **CRI** (containerd, CRI-O). Image build bằng Docker vẫn chạy bình thường vì cùng theo chuẩn **OCI**.

Tự kiểm chứng trên máy có Docker:

```bash
docker run -d --name demo --memory=256m nginx:1.27
docker top demo                      # chỉ là process nginx trên máy host
docker exec demo cat /sys/fs/cgroup/memory.max    # 268435456 = giới hạn cgroup (cgroup v2)
docker exec demo ps aux 2>/dev/null || echo "image tối giản: không có cả lệnh ps"
docker rm -f demo
```

## 0.7 Cách đọc tài liệu này

- Chưa rõ container là gì? Đọc [0.6](#06-container-thực-chất-là-gì) trước.
- Đọc chương 1 → 6 để hiểu vật thể cơ bản.
- Chương 7 → 12 để hiểu cách chạy và kết nối.
- Chương 13 → 20 để chạy production.
- Chương 21 → 24 để làm Infra.
- Chương 26 là playbook khi có sự cố.
- Gặp từ lạ, tra [chương 28](#28-từ-điển-thuật-ngữ-kubernetes).

> **Mẹo:** đừng học thuộc YAML. Học **quan hệ** giữa các object: Deployment → ReplicaSet → Pod → Service → Ingress.

---

# 1. Mental model

Kubernetes là **hệ điều hành của cluster**: nhận *desired state*, liên tục đưa *actual state* về đúng.

```text
Bạn khai báo: "order-service cần 3 replicas"
        |
        v
   Desired State (etcd)
        |
        v
   Controllers (reconciliation loop)
        |
        v
   Actual State (Pods đang chạy)
```

Nếu chỉ có Docker, bạn phải tự lo:

```text
container chết      -> ai restart?
cần 5 instance      -> ai tạo?
instance nào nhận traffic?
node chết           -> workload đi đâu?
deploy version mới  -> rollout/rollback thế nào?
scale theo CPU      -> ai scale?
config/secret       -> quản lý ở đâu?
```

Kubernetes trả lời bằng **declarative API + controller**:

| Khái niệm | Ý nghĩa |
|---|---|
| Declarative | mô tả trạng thái mong muốn, không ra lệnh từng bước |
| Reconciliation | controller so sánh desired/actual và sửa |
| Controller | vòng lặp điều khiển cho một loại resource |
| Resource | object trong API (Pod, Service, Deployment...) |
| Manifest | file YAML/JSON mô tả resource |
| Admission | bước kiểm tra/biến đổi trước khi ghi vào etcd |

> **Tư duy:** bạn không "start container". Bạn **tuyên bố** muốn có Pod; controller tạo Pod; kubelet chạy container; nếu chết, controller tạo lại.

---

# 2. Kiến trúc cluster

```text
                    +---------------------------+
                    |       CONTROL PLANE       |
                    |---------------------------|
                    | kube-apiserver            |
                    | etcd                      |
                    | kube-scheduler            |
                    | controller-manager        |
                    | cloud-controller-manager  |
                    +-------------+-------------+
                                  |
              +-------------------+-------------------+
              |                                       |
              v                                       v
    +-------------------+                   +-------------------+
    |   Worker Node 1   |                   |   Worker Node 2   |
    |-------------------|                   |-------------------|
    | kubelet           |                   | kubelet           |
    | container runtime |                   | container runtime |
    | kube-proxy / CNI  |                   | kube-proxy / CNI  |
    | Pods              |                   | Pods              |
    +-------------------+                   +-------------------+
```

| Thành phần | Vai trò |
|---|---|
| `kube-apiserver` | cửa ngõ duy nhất vào cluster, REST API, authn/authz/admission |
| `etcd` | key-value store lưu toàn bộ state; backup là sống còn |
| `kube-scheduler` | chọn node cho Pod dựa trên resource/affinity/taint |
| `controller-manager` | chạy các controller (Deployment, Node, Job...) |
| `cloud-controller-manager` | tích hợp cloud (LB, node, route) |
| `kubelet` | agent trên node, đảm bảo container chạy đúng spec |
| container runtime | containerd/CRI-O chạy container |
| `kube-proxy` / CNI | networking, service VIP, policy |
| CoreDNS | DNS nội bộ cluster |

`kubectl get pods` **không** SSH vào node — nó gọi API server, API server đọc etcd.

> **Production:** etcd là single source of truth. Phải backup định kỳ, biết cách restore, và không chạy workload nặng trên control plane node.

---

# 3. kubectl

## 3.1 Mental model

```text
kubectl get       -> xem tổng quan
kubectl describe  -> chi tiết + events
kubectl logs      -> log ứng dụng
kubectl exec      -> chạy lệnh trong container
kubectl events    -> cluster đã làm gì
kubectl explain   -> schema của resource
kubectl diff      -> xem thay đổi trước khi apply
```

## 3.2 Lệnh phải thuộc

```bash
kubectl get pods
kubectl get pods -o wide
kubectl get pods -A
kubectl get pods -l app=order-service
kubectl describe pod <pod>
kubectl logs <pod> --tail=200 -f
kubectl logs <pod> --previous
kubectl exec -it <pod> -- sh
kubectl apply -f manifest.yaml
kubectl diff -f manifest.yaml
kubectl delete -f manifest.yaml
kubectl rollout status deployment/order-service
kubectl rollout history deployment/order-service
kubectl rollout undo deployment/order-service
kubectl scale deployment/order-service --replicas=5
kubectl top pods
kubectl events
kubectl explain deployment.spec.strategy
```

## 3.3 Cờ hay dùng

| Cờ | Ý nghĩa |
|---|---|
| `-n <ns>` | namespace |
| `-A` | tất cả namespace |
| `-o wide/yaml/json/name` | định dạng output |
| `-l k=v` | lọc theo label |
| `--field-selector` | lọc theo field (status.phase, spec.nodeName) |
| `-w` | watch |
| `--show-labels` | hiện label |
| `--sort-by=.metadata.creationTimestamp` | sắp xếp |
| `--dry-run=client -o yaml` | sinh YAML mẫu, không apply |
| `--grace-period=0 --force` | xoá ngay (cẩn thận) |

```bash
kubectl run nginx --image=nginx:1.27 --dry-run=client -o yaml > pod.yaml
kubectl create deployment demo --image=nginx --dry-run=client -o yaml
kubectl get pods --field-selector status.phase=Running
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP
```

## 3.4 API resources, CRD và Operator

Mọi thứ trong K8s là resource có `apiVersion` + `kind`:

```bash
kubectl api-resources                 # loại resource nào có trong cluster
kubectl api-versions                  # nhóm API/version
kubectl explain deployment.spec       # schema
kubectl get --raw /healthz            # gọi thẳng API server
```

**CRD** (CustomResourceDefinition) cho phép mở rộng API:

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.example.com
spec:
  group: example.com
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                engine:
                  type: string
```

**Operator** = CRD + controller biết reconcile resource đó (ví dụ: tạo Postgres khi có `Database` CR). Dùng cho hệ thống phức tạp (Prometheus Operator, Strimzi Kafka, CloudNativePG).

**Admission webhook** chạy trước khi object được ghi vào etcd: validate (chặn image `latest`, chặn thiếu resource limit) hoặc mutate (inject sidecar, default label). Đây là nền tảng của Kyverno/OPA Gatekeeper.

## 3.5 Plugin nên có

| Plugin/tool | Dùng để |
|---|---|
| `k9s` | TUI quản lý cluster |
| `stern` | log nhiều pod cùng lúc |
| `kubectx` / `kubens` | đổi context/namespace nhanh |
| `kubectl-neat` | làm sạch YAML khi export |
| `kubectl-tree` | xem quan hệ owner/child |
| `kubectl-df-pv` | dung lượng PV |
| `popeye` | audit cấu hình cluster |

---

# 4. kubeconfig, context, namespace

## 4.1 Context

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context production
kubectl config view --minify
kubectl config set-context --current --namespace=production
```

Trước lệnh nguy hiểm (`delete`, `scale`, `rollout restart`, `drain`), **luôn kiểm tra context**:

```bash
kubectl config current-context
kubectl config view --minify -o jsonpath='{.contexts[0].context.namespace}'
```

> **Bẫy:** làm việc với 5 cluster mà không để prompt hiển thị context. Rất nhiều sự cố "xoá nhầm production" bắt nguồn từ đây.

## 4.2 Namespace

```bash
kubectl get namespaces
kubectl get pods -n production
kubectl get pods -A
kubectl create namespace staging
```

Namespace dùng để:

- tách môi trường/team;
- giới hạn quota (`ResourceQuota`, `LimitRange`);
- phân quyền RBAC theo namespace;
- NetworkPolicy mặc định theo namespace.

Không phải mọi resource đều thuộc namespace: `Node`, `PersistentVolume`, `ClusterRole`, `StorageClass`, `CustomResourceDefinition` là cluster-scoped.

---

# 5. Pod

## 5.1 Pod là gì?

Pod = 1 hoặc nhiều container chia sẻ:

- network namespace (cùng IP, cùng port space);
- volume;
- lifecycle.

Container trong cùng Pod giao tiếp qua `localhost`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
  labels:
    app: demo
spec:
  containers:
    - name: app
      image: nginx:1.27
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f pod.yaml
kubectl get pods -o wide
kubectl describe pod demo
```

## 5.2 Vì sao không tạo Pod trực tiếp ở production?

Pod trần không có controller tự heal. Nếu node chết hoặc Pod bị xoá, không ai tạo lại. Dùng:

| Workload | Dùng cho |
|---|---|
| Deployment | stateless, rolling update |
| StatefulSet | stable identity + storage |
| DaemonSet | một Pod mỗi node |
| Job | one-time task |
| CronJob | task định kỳ |

## 5.3 Multi-container patterns

| Pattern | Vai trò |
|---|---|
| Sidecar | bổ trợ (proxy, log shipper) |
| Init container | chạy trước, phải xong mới chạy container chính |
| Ambassador | proxy ra ngoài |
| Adapter | chuẩn hoá output/metrics |

```yaml
spec:
  initContainers:
    - name: wait-db
      image: busybox:1.36
      command: ['sh', '-c', 'until nc -z postgres 5432; do sleep 2; done']
  containers:
    - name: app
      image: registry/order-service:1.4.27
```

Init container rất hữu ích để:

- chờ dependency sẵn sàng;
- migrate schema;
- set permission cho volume;
- tải config/cert.

> **Bẫy:** init container chạy mãi không xong → Pod `Init:0/1` → `PodInitializing`. Luôn có timeout/giới hạn.

## 5.4 Native sidecar container (Kubernetes 1.29+, GA từ 1.33)

> **Nói cách khác:** trước đây sidecar chỉ là "container thứ hai" chạy song song, Kubernetes không biết nó là phụ. Hệ quả: sidecar có thể khởi động *sau* app (app gọi proxy chưa sẵn sàng → lỗi), và Job không bao giờ kết thúc vì sidecar log/proxy cứ chạy mãi. Native sidecar sửa cả hai.

Cách khai báo: đặt sidecar trong `initContainers` với `restartPolicy: Always`.

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: fluent/fluent-bit:3.1
      restartPolicy: Always          # ← biến init container thành native sidecar
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  containers:
    - name: app
      image: registry/order-service:1.4.27
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  volumes:
    - name: logs
      emptyDir: {}
```

| Hành vi | Sidecar kiểu cũ | Native sidecar |
|---|---|---|
| Thứ tự khởi động | chạy song song với app | chạy **trước** app (có thể kèm `startupProbe`) |
| Khi app kết thúc (Job) | sidecar vẫn chạy → Job treo | sidecar tự dừng → Job `Complete` |
| Khi Pod bị xoá | dừng cùng lúc với app | dừng **sau** app → app vẫn gửi được log/request cuối |
| Nếu sidecar crash | tuỳ `restartPolicy` của Pod | luôn được restart |

> **Production:** service mesh (Istio), log shipper, proxy Cloud SQL… nên chuyển sang native sidecar để tránh lỗi "connection refused" lúc khởi động và lỗi mất log lúc tắt.

---

# 6. Pod lifecycle và trạng thái

## 6.1 Phase

```text
Pending -> Running -> Succeeded
                   \-> Failed
Unknown (mất liên lạc với node)
```

## 6.2 Container state

```text
Waiting    -> đang pull image / chờ config
Running    -> đang chạy
Terminated -> thoát (exit code, reason)
```

## 6.3 Trạng thái hay gặp

| Trạng thái | Nghĩa | Điều tra |
|---|---|---|
| `Pending` | chưa schedule được | `describe` → Events |
| `ContainerCreating` | đang tạo container | events, volume, image |
| `Running` | đang chạy | logs |
| `CrashLoopBackOff` | crash liên tục, backoff | logs, `--previous` |
| `ImagePullBackOff` | không pull được image | image tag, secret, registry |
| `OOMKilled` | vượt memory limit | `describe`, `lastState` |
| `Evicted` | bị đuổi do node pressure | `describe node` |
| `Terminating` mãi | finalizer hoặc graceful shutdown treo | `describe`, finalizers |
| `Completed` | Job xong | - |
| `Error` | container thoát lỗi | exit code, logs |

```bash
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].lastState}'
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].restartCount}'
```

---

# 7. Workload controllers

## 7.1 Deployment

```text
Deployment -> ReplicaSet -> Pods
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: order-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: registry.example.com/order-service:1.4.27
          ports:
            - containerPort: 8080
```

```bash
kubectl get deployments
kubectl get rs
kubectl describe deployment order-service
kubectl rollout status deployment/order-service
```

`selector` **bất biến** sau khi tạo — đổi selector phải tạo Deployment mới.

> **Ví dụ thực tế từ Kell — Deployment không có `spec.replicas`**
>
> Mọi Deployment của Kell **không khai báo `replicas`** vì số pod do HPA quản lý. Nếu có, mỗi lần Argo CD sync sẽ đặt lại về con số trong Git và "đánh nhau" với HPA. Overlay còn thêm `revisionHistoryLimit: 2` để cluster đơn node không giữ quá nhiều ReplicaSet cũ. Xem [case study 5.1](deploy-case-study-kell.md#51-một-service--deployment--service--hpa).

## 7.2 StatefulSet

Dùng khi cần:

- identity ổn định (`mysql-0`, `mysql-1`);
- storage ổn định (PVC template);
- thứ tự start/stop;
- network identity (`mysql-0.mysql-headless`).

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql-headless
  replicas: 3
  podManagementPolicy: OrderedReady
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.4
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 20Gi
```

Java API stateless → **không** dùng StatefulSet.

## 7.3 DaemonSet

Một Pod trên mỗi node (hoặc node khớp selector):

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true
      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.8.2
```

Use case: log agent, monitoring agent, security agent, CNI.

## 7.4 Job và CronJob

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: stock-backfill
spec:
  backoffLimit: 3
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: job
          image: registry/backfill:1.0.0
```

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
spec:
  schedule: "0 1 * * *"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: report
              image: registry/report:1.0.0
```

Câu hỏi phải trả lời với CronJob:

```text
job có idempotent không?
nếu job trước chưa xong thì sao? (concurrencyPolicy)
timezone? (spec.timeZone)
missed schedule thì sao? (startingDeadlineSeconds)
```

> **Bẫy:** nhiều instance app tự chạy `@Scheduled` → job trùng lặp. Dùng CronJob, ShedLock, hoặc distributed lock.

## 7.5 Bảng chọn workload

| Nhu cầu | Chọn |
|---|---|
| Web API stateless | Deployment |
| Worker consume queue | Deployment (không cần Service) |
| Database/queue có state | StatefulSet |
| Agent trên mọi node | DaemonSet |
| Batch một lần | Job |
| Batch định kỳ | CronJob |

---

# 8. Labels, selectors, annotations

## 8.1 Labels

```yaml
metadata:
  labels:
    app: order-service
    version: v1
    environment: production
    team: commerce
```

```bash
kubectl get pods -l app=order-service
kubectl get pods -l 'environment in (production,staging)'
kubectl get pods -l app=order-service,version=v1
```

Label là **identity** để Service/Deployment tìm Pod. Sai label → Pod chạy nhưng không có traffic.

> **Ví dụ thực tế từ Kell — một label dùng cho mọi thứ**
>
> Kell chỉ dùng một label chuẩn `app.kubernetes.io/name: <service>`, và chính label đó được dùng cho Deployment selector, Service selector, PodDisruptionBudget, NetworkPolicy, label `app` của Promtail/Loki và script troubleshoot (`kubectl get pods -l app.kubernetes.io/name=web-next`). Đặt label nhất quán ngay từ đầu giúp mọi công cụ sau này "tự khớp".

## 8.2 Selector

| Loại | Dùng ở đâu |
|---|---|
| `matchLabels` | Deployment, Service, PDB |
| `matchExpressions` | Deployment, NetworkPolicy, affinity |

```yaml
selector:
  matchExpressions:
    - key: app
      operator: In
      values: [order-service]
```

## 8.3 Annotations

Annotation là metadata **không dùng để select**:

```yaml
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"
    deployment.kubernetes.io/revision: "12"
```

Dùng cho: ingress controller config, cert-manager, prometheus, GitOps tooling, description.

> **Quy ước label tốt:** `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/version`, `app.kubernetes.io/component`, `app.kubernetes.io/part-of`, `app.kubernetes.io/managed-by`.

---

# 9. Service và EndpointSlice

## 9.1 Vì sao cần Service?

Pod IP thay đổi khi Pod bị tạo lại. Service cung cấp **virtual IP + DNS ổn định** cho một tập Pod.

```text
Client Pod
    |
    v
order-service (ClusterIP)
    |
    +--> Pod 1
    +--> Pod 2
    +--> Pod 3
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

```text
Service port 80 -> targetPort 8080 của Pod
```

Trong cùng namespace:

```text
http://order-service
```

Full DNS:

```text
order-service.production.svc.cluster.local
```

## 9.2 Service types

| Type | Dùng khi | Ghi chú |
|---|---|---|
| `ClusterIP` | nội bộ cluster (mặc định) | ổn định, không expose ngoài |
| `NodePort` | expose qua port node | 30000–32767 mặc định |
| `LoadBalancer` | cloud LB | tốn tiền, mỗi service một LB |
| `ExternalName` | alias DNS ra ngoài | không có proxy |
| Headless (`clusterIP: None`) | cần DNS trực tiếp tới Pod | StatefulSet, gRPC client-side LB |

## 9.3 EndpointSlice

Service không tự route; nó dựa trên **EndpointSlice** chứa IP của Pod ready.

```bash
kubectl get endpointslices
kubectl get endpointslices -l kubernetes.io/service-name=order-service -o yaml
```

Nếu Service không gọi được:

```bash
kubectl get svc order-service -o yaml
kubectl get pods --show-labels
kubectl get endpointslices
```

Checklist:

```text
1. selector của Service khớp label Pod?
2. Pod readiness pass?
3. targetPort đúng?
4. app listen 0.0.0.0 (không phải 127.0.0.1)?
5. NetworkPolicy cho phép?
6. DNS phân giải đúng?
```

> **Bẫy kinh điển:** app Java bind `127.0.0.1:8080` → Pod running, endpoint có, nhưng traffic từ ngoài không vào được. Phải bind `0.0.0.0`.

---

# 10. Networking, DNS, CNI

## 10.1 Mô hình

```text
Mỗi Pod có IP riêng trong cluster network
Pod -> Pod: giao tiếp trực tiếp, không NAT
Service: VIP ảo, iptables/IPVS/eBPF chuyển tới Pod
```

Yêu cầu của K8s networking model:

1. Mọi Pod giao tiếp với mọi Pod **không NAT**.
2. Mọi node giao tiếp với mọi Pod.
3. IP Pod là duy nhất trong cluster.

CNI (Calico, Cilium, Flannel, AWS VPC CNI) hiện thực hoá điều này.

## 10.2 Đường đi của request

```text
User
 |
 v
DNS
 |
 v
Cloud Load Balancer
 |
 v
Ingress / Gateway
 |
 v
Service (ClusterIP)
 |
 v
Pod IP : 8080
```

## 10.3 DNS

```text
<service>.<namespace>.svc.cluster.local
<pod-ip-dashed>.<namespace>.pod.cluster.local
```

Ví dụ:

```text
order-service.production.svc.cluster.local
10-0-1-23.production.pod.cluster.local
```

`ndots:5` trong `/etc/resolv.conf` khiến tên không có dấu chấm bị thử nhiều search domain → có thể chậm. Với tên ngoài cluster, dùng FQDN có dấu chấm cuối (`api.example.com.`) nếu cần.

## 10.4 Debug DNS

```bash
kubectl run dns-test --rm -it --image=busybox:1.36 -- nslookup order-service
kubectl run dns-test --rm -it --image=busybox:1.36 -- nslookup order-service.production.svc.cluster.local
kubectl exec <pod> -- cat /etc/resolv.conf
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Nếu fail:

```text
Service tồn tại?
namespace đúng?
CoreDNS khỏe?
NetworkPolicy chặn UDP/TCP 53?
ndots/search domain?
```

## 10.5 kube-proxy và eBPF

| Mode | Cơ chế |
|---|---|
| iptables | rule NAT cho mỗi Service/Endpoint |
| IPVS | hash table, scale tốt hơn |
| eBPF (Cilium) | bỏ kube-proxy, xử lý ở kernel |

Cluster lớn (hàng nghìn Service) nên dùng IPVS/eBPF để tránh iptables chậm.

---

# 11. Ingress và Gateway API

## 11.1 Ingress

Ingress route HTTP/HTTPS từ ngoài vào Service.

```text
Internet
   |
   v
Ingress Controller (nginx, traefik, ALB...)
   |
   +--> /order -> order-service
   +--> /user  -> user-service
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
spec:
  ingressClassName: nginx
  tls:
    - hosts: [api.example.com]
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /order
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 80
```

Quan trọng:

```text
Ingress resource != Ingress Controller
```

Tạo YAML Ingress mà chưa cài controller → không có gì xảy ra.

> **Lưu ý 2026:** ingress-nginx của cộng đồng Kubernetes đã ngừng bảo trì — xem ghi chú cuối [mục 11.4](#114-https-tự-động-với-cert-manager) trước khi chọn controller cho cluster mới.

> **Ví dụ thực tế từ Kell — Ingress theo host cho ba loại client**
>
> ```yaml
> # kell-infra/kustomize/overlay/ingress.yaml (rút gọn)
> - host: auction.<domain>   # người dùng: / và /api đều vào web-next (BFF)
> - host: admin.<domain>     # admin SPA: /api -> gateway, / -> web-react (cùng origin, không cần CORS)
> - host: api.<domain>       # API public: / -> gateway
> - host: dev.local          # giữ lại làm đường local và phương án rollback
> ```
>
> Origin của các host public là `ingress-nginx-controller` trong cluster, được gọi tới qua **Cloudflare Tunnel** chạy trong pod `cloudflared` (2 replica) — không mở cổng nào trên router. Xem [case study 8.1](deploy-case-study-kell.md#81-ingress-theo-host) và [8.2](deploy-case-study-kell.md#82-cloudflare-tunnel-public-mà-không-mở-cổng).

## 11.2 Gateway API

Ingress API đã **frozen**; Gateway API là hướng đi cho thiết kế mới.

```text
GatewayClass
      |
      v
Gateway
      |
      v
HTTPRoute
      |
      v
Service
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: order-route
spec:
  parentRefs:
    - name: public-gateway
  hostnames: ["api.example.com"]
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /order
      backendRefs:
        - name: order-service
          port: 80
```

Ưu điểm: tách vai trò — platform team quản lý `Gateway`, app team quản lý `HTTPRoute`.

## 11.3 Ingress 404 / 502 / 503 / 504

| Mã | Nghĩa | Kiểm tra |
|---|---|---|
| 404 | không match host/path | rule, pathType, host |
| 502 | gateway không nhận được response hợp lệ | Pod chết, port sai, app crash |
| 503 | không có endpoint | readiness fail, selector sai |
| 504 | timeout | app chậm, upstream timeout |

Debug theo hop:

```text
Ingress/Gateway -> Service -> EndpointSlice -> Pod -> Application
```

## 11.4 HTTPS tự động với cert-manager

> **Nói cách khác:** chứng chỉ TLS giống hộ chiếu — có hạn dùng (Let's Encrypt: 90 ngày, và đang rút ngắn dần). Gia hạn bằng tay thì sớm muộn sẽ quên và cả trang chết vì lỗi chứng chỉ. **cert-manager** là "nhân viên lãnh sự" chạy trong cluster: tự xin, tự gia hạn, tự lưu chứng chỉ vào Secret cho Ingress/Gateway dùng.

```text
Ingress/Gateway (cần secret api-tls)
        │  annotation / Certificate
        ▼
cert-manager ──(ACME HTTP-01 hoặc DNS-01)──▶ Let's Encrypt
        │                                        │ xác minh bạn sở hữu domain
        ▼                                        ▼
Secret api-tls (tls.crt, tls.key)  ◀──── cấp chứng chỉ, tự gia hạn trước hạn ~30 ngày
```

Cài đặt (Helm):

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace --set crds.enabled=true
```

Khai báo "nơi xin chứng chỉ" — dùng **staging** trước để không dính giới hạn số lần xin của Let's Encrypt:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: ops@example.com
    privateKeySecretRef:
      name: letsencrypt-staging-account
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

Cách 1 — gắn annotation vào Ingress, cert-manager tự tạo chứng chỉ cho mục `tls`:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-staging   # chạy ổn thì đổi sang issuer production
spec:
  tls:
    - hosts: [api.example.com]
      secretName: api-tls
```

Cách 2 — khai báo `Certificate` tường minh (dùng được cho cả Gateway API):

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-tls
  namespace: shop
spec:
  secretName: api-tls
  dnsNames: [api.example.com]
  issuerRef:
    kind: ClusterIssuer
    name: letsencrypt-prod
```

| HTTP-01 | DNS-01 |
|---|---|
| Let's Encrypt gọi `http://<domain>/.well-known/acme-challenge/...` | cert-manager tạo bản ghi TXT trong DNS |
| cần domain trỏ vào cluster và mở port 80 | cần quyền API của nhà cung cấp DNS (Route 53, Cloudflare...) |
| không cấp được wildcard | cấp được `*.example.com` |

Debug khi chứng chỉ không ra — đi theo chuỗi object cert-manager tạo:

```bash
kubectl get certificate,certificaterequest,order,challenge -n shop
kubectl describe certificate api-tls -n shop      # READY=False → đọc Events
kubectl describe challenge -n shop                # lỗi xác minh domain nằm ở đây
```

> **Bẫy:** NetworkPolicy chặn ingress controller gọi tới Pod giải challenge của cert-manager, hoặc HTTP bị ép chuyển sang HTTPS trước khi có chứng chỉ → HTTP-01 không bao giờ qua. Đọc `describe challenge` trước khi đoán.

> **Lưu ý về ingress-nginx:** dự án **ingress-nginx** của cộng đồng Kubernetes đã thông báo ngừng bảo trì (chỉ sửa lỗi tối thiểu đến tháng 3/2026, sau đó không còn bản vá bảo mật). Cluster mới nên chọn **Gateway API** (mục 11.2) với một implementation đang được duy trì (Envoy Gateway, Cilium, Istio, NGINX Gateway Fabric, Traefik...) hoặc ingress controller của nhà cung cấp cloud. Các ví dụ `ingressClassName: nginx` trong tài liệu vẫn đúng về khái niệm; khi triển khai thật, hãy kiểm tra controller bạn dùng còn được hỗ trợ.

---

# 12. ConfigMap và Secret

## 12.1 ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config
data:
  SPRING_PROFILES_ACTIVE: production
  PAYMENT_TIMEOUT: "3000"
  application.yaml: |
    server:
      port: 8080
```

Inject toàn bộ:

```yaml
envFrom:
  - configMapRef:
      name: order-config
```

Inject từng key:

```yaml
env:
  - name: PAYMENT_TIMEOUT
    valueFrom:
      configMapKeyRef:
        name: order-config
        key: PAYMENT_TIMEOUT
```

Mount file:

```yaml
volumes:
  - name: config
    configMap:
      name: order-config
containers:
  - name: app
    volumeMounts:
      - name: config
        mountPath: /etc/app
```

> **Bẫy:** ConfigMap mount dạng volume được cập nhật (có độ trễ), nhưng biến môi trường **không** cập nhật → phải restart Pod. Nếu config thay đổi thường xuyên, dùng volume + reload hoặc feature flag.

## 12.2 Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: order-secret
type: Opaque
stringData:
  DB_USERNAME: order
  DB_PASSWORD: change-me
```

```yaml
envFrom:
  - secretRef:
      name: order-secret
```

Sự thật cần biết:

- Secret **không được mã hoá mặc định**, chỉ base64.
- Ai có quyền đọc Secret trong namespace là đọc được plaintext.
- Cần bật **encryption at rest** cho etcd.
- Không commit secret thật vào Git.
- Production nên dùng External Secrets Operator + Vault/AWS Secrets Manager, hoặc Sealed Secrets/SOPS.

Kiểm tra:

```bash
kubectl get secret order-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

> **Bẫy:** `kubectl describe secret` không hiện value, nhưng `get -o yaml` thì có. Đừng log/inspect secret ở nơi không an toàn.

> **Ví dụ thực tế từ Kell — ghi đè credential theo thứ tự `envFrom`**
>
> ```yaml
> envFrom:
>   - configMapRef: { name: kell-runtime-config }
>   - secretRef:    { name: kell-runtime-secrets }
>   - secretRef:    { name: kell-db-order-service, optional: true }   # đặt CUỐI để ghi đè DB_USERNAME/PASSWORD chung
> env:
>   - { name: DB_JDBC_URL, value: "jdbc:postgresql://$(DB_HOST):$(DB_PORT)/$(ORDER_DB_NAME)" }
> ```
>
> - Nguồn sau trong `envFrom` ghi đè nguồn trước → mỗi service có role DB riêng mà không cần sửa manifest chung.
> - `optional: true` → pod vẫn chạy khi secret riêng chưa được tạo.
> - `$(VAR)` trong `env` được Kubernetes thay bằng biến đã có (kể cả từ `envFrom`).
> - `kell-runtime-config` **cố ý không** nằm trong Kustomize mà Argo CD sync (nếu không Argo sẽ đè giá trị thật bằng placeholder); nó được tạo bằng `./scripts/bootstrap-runtime.sh up` từ file `.env` không commit, theo mẫu idempotent `kubectl create ... --dry-run=client -o yaml | kubectl apply -f -`.
>
> Xem [case study chương 7](deploy-case-study-kell.md#7-config-và-secret-ngoài-git).

## 12.3 Cấu hình tốt

```text
ConfigMap  -> cấu hình không nhạy cảm, versioned trong Git
Secret     -> thông tin nhạy cảm, quản lý bởi external store
Immutable  -> ConfigMap/Secret bất biến để tránh update ngầm
Reloader   -> tự restart khi config đổi (nếu cần)
```

---

# 13. Requests, limits, QoS

## 13.1 Khái niệm

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

| | Requests | Limits |
|---|---|---|
| Scheduler dùng | ✅ chọn node | ❌ |
| Runtime enforce | ❌ | ✅ (cgroup) |
| Ý nghĩa | "cần ít nhất" | "tối đa được dùng" |
| CPU vượt | - | throttling |
| Memory vượt | - | OOMKilled |

`500m` = 0.5 core. `1` = 1 core.

## 13.2 QoS class

| QoS | Điều kiện | Khi node pressure |
|---|---|---|
| `Guaranteed` | mọi container có requests = limits (CPU + memory) | evict sau cùng |
| `Burstable` | có requests, không bằng limits | evict trước Guaranteed |
| `BestEffort` | không có requests/limits | evict đầu tiên |

```bash
kubectl get pod <pod> -o jsonpath='{.status.qosClass}'
```

Production service quan trọng nên `Guaranteed` hoặc `Burstable` với request đủ.

## 13.3 CPU throttling

Kubernetes dùng CFS quota theo chu kỳ 100ms. Nếu container dùng hết quota trong 100ms đầu, bị throttle đến hết chu kỳ.

```text
limit = 200m
=> quota 20ms mỗi 100ms
=> nếu burst 50ms CPU -> bị throttle 50ms còn lại
```

Dấu hiệu:

```text
container_cpu_cfs_throttled_seconds_total
container_cpu_cfs_throttled_periods_total
```

Hệ quả: latency tăng dù CPU trung bình thấp.

> **Lời khuyên:** với Java service, tránh đặt CPU limit quá thấp. Có thể chỉ đặt request, hoặc limit cao hơn request 2–4 lần để cho phép burst.

> **Ví dụ thực tế từ Kell — CPU limit cho JVM**
>
> Service Spring Boot của Kell đặt `requests: { cpu: 200m, memory: 512Mi }`, `limits: { cpu: "1", memory: 1Gi }`. Có CPU request là đúng (HPA theo CPU **cần** request). Nhưng CPU limit 1 core làm JVM bị throttle lúc khởi động (JIT + GC + Spring context) → startup chậm, dễ chạm `startupProbe`. Nhiều team bỏ CPU limit cho JVM và chỉ giữ request.

## 13.4 Memory và OOMKilled

```text
container memory limit = 1Gi
JVM heap + metaspace + thread stack + direct + native > 1Gi
=> kernel OOM killer giết container
=> reason: OOMKilled
```

```bash
kubectl describe pod <pod> | grep -A 5 "Last State"
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}'
```

Phân biệt:

| Hiện tượng | Nguyên nhân |
|---|---|
| `OOMKilled` | vượt memory limit container |
| `OutOfMemoryError: Java heap space` | heap JVM đầy |
| `OutOfMemoryError: Metaspace` | class metadata |
| Node `MemoryPressure` + Evicted | node hết memory |

## 13.5 ResourceQuota và LimitRange

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: commerce
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.cpu: "40"
    limits.memory: 80Gi
    pods: "100"
```

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: commerce
spec:
  limits:
    - default:
        cpu: "1"
        memory: 1Gi
      defaultRequest:
        cpu: 250m
        memory: 512Mi
      type: Container
```

`LimitRange` giúp tránh Pod không có request/limit (BestEffort) trong namespace production.

## 13.6 Thay đổi resources không cần restart Pod (in-place resize)

Từ Kubernetes 1.33 (beta, bật mặc định), có thể đổi CPU/memory của container đang chạy mà không tạo Pod mới:

```yaml
spec:
  containers:
    - name: app
      resizePolicy:
        - resourceName: cpu
          restartPolicy: NotRequired        # đổi CPU tại chỗ
        - resourceName: memory
          restartPolicy: RestartContainer   # đổi memory thì restart container
```

```bash
# kubectl 1.32+
kubectl patch pod order-service-abc --subresource resize --patch \
  '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"1"},"limits":{"cpu":"2"}}}]}}'

kubectl get pod order-service-abc -o jsonpath='{.status.containerStatuses[0].resources}'
```

> **Bẫy với Java:** JVM quyết định kích thước heap (`MaxRAMPercentage`) và số GC thread **lúc khởi động**. Tăng memory tại chỗ không làm heap lớn lên → vẫn `OutOfMemoryError`. Với Java, đổi memory nên đi kèm restart container (`RestartContainer`), còn đổi CPU tại chỗ mới có ích rõ ràng (ví dụ: cho nhiều CPU lúc khởi động, giảm xuống sau khi warm-up).

---

# 14. Java trong container

## 14.1 JVM nhìn thấy gì?

Từ Java 10+, JVM container-aware: đọc cgroup CPU/memory limit.

```bash
kubectl exec -it <pod> -- java -XshowSettings:vm -version
kubectl exec -it <pod> -- jcmd 1 VM.flags
kubectl exec -it <pod> -- nproc
```

## 14.2 Heap và non-heap

```text
Container limit 1Gi
  |
  +-- Heap (Xmx)              ~ 65-75%
  +-- Metaspace               ~ 100-200MB
  +-- Thread stacks           ~ 1MB x threads
  +-- Direct buffers          tùy app
  +-- Code cache              ~ 50-100MB
  +-- GC/native structures    ~ 50-150MB
```

Đặt `-Xmx` = limit là sai. Nên:

```yaml
env:
  - name: JAVA_TOOL_OPTIONS
    value: >-
      -XX:MaxRAMPercentage=70
      -XX:+UseG1GC
      -XX:+HeapDumpOnOutOfMemoryError
      -XX:HeapDumpPath=/dumps
      -XX:+ExitOnOutOfMemoryError
```

Hoặc cố định:

```text
limit 1Gi  -> -Xmx700m
limit 2Gi  -> -Xmx1400m
```

> **Ví dụ thực tế từ Kell — quên `MaxRAMPercentage`**
>
> Image và manifest của Kell chưa đặt `MaxRAMPercentage`/`-Xmx`. Với limit `1Gi`, JVM mặc định lấy 25% → heap ~256MB. Không OOMKilled, nhưng heap nhỏ hơn dự tính nhiều → GC dày hoặc `OutOfMemoryError` sớm. Kiểm tra nhanh: `kubectl -n dev exec deploy/order-service -- java -XX:+PrintFlagsFinal -version | grep MaxHeapSize`.

## 14.3 CPU limit và JVM

- JVM đọc CPU limit để chọn số GC thread, JIT compiler thread, ForkJoinPool size.
- CPU limit thấp (ví dụ 500m) → JVM có thể thấy 1 CPU → ít GC thread, có thể chậm.
- Có thể override: `-XX:ActiveProcessorCount=4`.
- CPU throttling ảnh hưởng trực tiếp latency.

## 14.4 Heap dump trong container

```bash
kubectl exec -it <pod> -- jcmd 1 GC.heap_dump /dumps/heap.hprof
kubectl cp <ns>/<pod>:/dumps/heap.hprof ./heap.hprof
```

Cần volume `/dumps` đủ lớn (heap dump ~ kích thước heap).

## 14.5 JFR trong container

```bash
kubectl exec -it <pod> -- jcmd 1 JFR.start duration=60s filename=/tmp/app.jfr
kubectl cp <ns>/<pod>:/tmp/app.jfr ./app.jfr
```

## 14.6 Checklist Java trong K8s

- [ ] `MaxRAMPercentage` hợp lý, không `-Xmx` = limit.
- [ ] Biết tổng non-heap memory.
- [ ] `-XX:+ExitOnOutOfMemoryError`.
- [ ] Heap dump path có volume.
- [ ] CPU request đủ cho GC/JIT.
- [ ] Có `ActiveProcessorCount` nếu cần ổn định.
- [ ] Readiness/liveness dùng actuator.
- [ ] Graceful shutdown bật.
- [ ] Log ra stdout, không ghi file trong container.
- [ ] Timezone/encoding rõ ràng (`-Duser.timezone=UTC`, `-Dfile.encoding=UTF-8`).

---

# 15. Probes

## 15.1 Ba loại

| Probe | Câu hỏi | Fail thì sao |
|---|---|---|
| `readinessProbe` | sẵn sàng nhận traffic? | bị remove khỏi Service endpoint |
| `livenessProbe` | còn sống hay cần restart? | kubelet restart container |
| `startupProbe` | đã khởi động xong? | chưa cho liveness/readiness chạy |

## 15.2 Cấu hình

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3

livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3

startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  periodSeconds: 10
  failureThreshold: 30
```

Spring Boot:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

> **Ví dụ thực tế từ Kell — cấu hình probe của một service Spring Boot**
>
> ```yaml
> startupProbe:   { httpGet: { path: /actuator/health/liveness,  port: http }, failureThreshold: 18, periodSeconds: 10 }  # tối đa 180s để khởi động
> readinessProbe: { httpGet: { path: /actuator/health/readiness, port: http }, periodSeconds: 10, timeoutSeconds: 3 }
> livenessProbe:  { httpGet: { path: /actuator/health/liveness,  port: http }, periodSeconds: 20, timeoutSeconds: 3 }
> ```
>
> Endpoint được bật bằng `MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED=true` trong ConfigMap chung. Probe tham chiếu cổng **theo tên** (`http`) nên đổi số cổng chỉ sửa một chỗ.

## 15.3 Nguyên tắc thiết kế

1. **Liveness không phụ thuộc downstream.** Nếu DB chết mà liveness fail → toàn bộ Pod restart → cascade failure.
2. **Readiness phản ánh khả năng phục vụ.** Có thể bao gồm DB, cache, nhưng phải nhanh.
3. **Startup cho app chậm** (Spring Boot + migration) để tránh liveness giết app giữa lúc khởi động.
4. Timeout phải nhỏ hơn period.
5. Không dùng liveness để "tự chữa" lỗi business.

> **Bẫy:** `initialDelaySeconds` quá ngắn + app khởi động 60s → CrashLoopBackOff. Dùng `startupProbe` thay vì tăng `initialDelaySeconds` vô hạn.

---

# 16. Scheduling

## 16.1 nodeSelector

```yaml
spec:
  nodeSelector:
    workload: backend
```

Đơn giản, chỉ match label chính xác.

## 16.2 Node affinity

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values: [zone-a, zone-b]
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
            - key: node-type
              operator: In
              values: [memory-optimized]
```

| Loại | Hành vi |
|---|---|
| `required...` | bắt buộc, không match → Pending |
| `preferred...` | ưu tiên, không match vẫn chạy |

## 16.3 Taints và tolerations

Taint trên node:

```bash
kubectl taint nodes node1 workload=gpu:NoSchedule
kubectl taint nodes node1 workload=gpu:NoSchedule-   # bỏ taint
```

| Effect | Ý nghĩa |
|---|---|
| `NoSchedule` | không schedule Pod mới nếu không tolerate |
| `PreferNoSchedule` | cố tránh |
| `NoExecute` | đuổi cả Pod đang chạy nếu không tolerate |

```yaml
tolerations:
  - key: workload
    operator: Equal
    value: gpu
    effect: NoSchedule
```

Taint = node từ chối Pod; nodeSelector/affinity = Pod chọn node. Cần cả hai để "chỉ Pod X được chạy trên node Y".

## 16.4 Pod anti-affinity

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: order-service
        topologyKey: kubernetes.io/hostname
```

Mục tiêu: 3 replica không nằm cùng node → node chết không mất cả service.

## 16.5 Topology spread

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: order-service
```

Trải Pod đều qua zone/node. Linh hoạt hơn anti-affinity, là cách hiện đại để đạt HA.

## 16.6 PriorityClass

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: critical
value: 1000000
globalDefault: false
description: "Critical workloads"
```

Pod ưu tiên cao có thể preempt Pod thấp khi node đầy. Dùng cẩn thận.

---

# 17. Storage

## 17.1 Các loại volume

| Volume | Dùng cho |
|---|---|
| `emptyDir` | scratch, cache tạm, chia sẻ giữa container |
| `hostPath` | agent cần truy cập node (cẩn thận bảo mật) |
| `configMap` / `secret` | file cấu hình |
| `persistentVolumeClaim` | dữ liệu bền |
| `projected` | gộp config/secret/serviceaccount |

## 17.2 PV, PVC, StorageClass

```text
Pod -> PVC -> PV -> Storage backend (EBS, GCE PD, NFS, Ceph)
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  storageClassName: fast-ssd
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 10Gi
```

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data
containers:
  - name: app
    volumeMounts:
      - name: data
        mountPath: /data
```

## 17.3 Access modes

| Mode | Nghĩa |
|---|---|
| `ReadWriteOnce` (RWO) | một node mount read-write |
| `ReadOnlyMany` (ROX) | nhiều node read-only |
| `ReadWriteMany` (RWX) | nhiều node read-write (NFS/CephFS) |
| `ReadWriteOncePod` (RWOP) | một Pod duy nhất |

RWO **không** có nghĩa "một Pod"; nó là một node. Nhiều Pod cùng node vẫn mount được.

## 17.4 StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Retain
```

`WaitForFirstConsumer` giúp volume được tạo ở đúng zone với Pod.

## 17.5 Câu hỏi thực tế

- Ai backup volume? (Velero, snapshot)
- Ai restore? Đã test chưa?
- Volume có zone-bound không? Pod reschedule sang zone khác sẽ Pending.
- Dung lượng tăng được không? (`allowVolumeExpansion`)
- `reclaimPolicy=Delete` có làm mất dữ liệu khi xoá PVC?

---

# 18. Security

## 18.1 securityContext

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: registry/order-service:1.4.27
      securityContext:
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

Yêu cầu tối thiểu cho production:

- không chạy root;
- root filesystem read-only (trừ volume cần ghi);
- drop capability;
- seccomp RuntimeDefault;
- không privilege escalation.

> **Bẫy:** Java app ghi log/tmp vào root filesystem → crash khi `readOnlyRootFilesystem: true`. Mount `emptyDir` cho `/tmp` và log ra stdout.

## 18.2 Pod Security Standards

| Level | Ý nghĩa |
|---|---|
| `privileged` | không giới hạn |
| `baseline` | chặn leo thang đặc quyền cơ bản |
| `restricted` | hardening mạnh (non-root, seccomp, drop caps) |

Gán theo namespace:

```yaml
metadata:
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

## 18.3 RBAC

```text
User/Group/ServiceAccount
        |
        v
RoleBinding / ClusterRoleBinding
        |
        v
Role / ClusterRole
        |
        v
verbs + resources
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: production
subjects:
  - kind: ServiceAccount
    name: order-service
    namespace: production
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl auth can-i get pods
kubectl auth can-i delete deployments -n production
kubectl auth can-i --list
kubectl auth can-i get pods --as=system:serviceaccount:production:order-service
```

Nguyên tắc: **least privilege**. Không cấp `cluster-admin` để "cho chạy được".

## 18.4 ServiceAccount

```yaml
spec:
  serviceAccountName: order-service
  automountServiceAccountToken: false
```

Nếu app không gọi API K8s, tắt automount token.

## 18.5 NetworkPolicy

Mặc định K8s **không chặn** traffic giữa Pod. NetworkPolicy cần CNI hỗ trợ.

Default deny:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: production
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
```

Cho phép cụ thể:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-service-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: order-service
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api-gateway
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
```

> **Bẫy:** bật default-deny mà quên cho phép DNS (UDP/TCP 53) → mọi service "không hiểu vì sao" không gọi được nhau.

> **Ví dụ thực tế từ Kell — NetworkPolicy theo mô hình tin cậy**
>
> `kell-infra/kustomize/base/network-policies.yaml`: chặn mọi ingress trong namespace, rồi chỉ mở
>
> ```text
> ingress-nginx (ns), cloudflared  -> web-next, web-react, gateway
> web-next (BFF)                   -> gateway
> gateway, backend                 -> backend   (Feign, /api/internal/**)
> namespace observability          -> mọi pod   (Prometheus scrape)
> ```
>
> Selector dùng label tự có `kubernetes.io/metadata.name` cho namespace, port dùng tên `http`. Egress để mở vì DB ở ngoài cluster — nên bổ sung egress policy sau. Lưu ý chính file đó ghi: policy **chỉ có hiệu lực khi CNI hỗ trợ** — trên Docker Desktop/kind mặc định có thể không chặn gì; phải thử bằng Lab 8 chứ không chỉ đọc manifest. Xem [case study 5.5](deploy-case-study-kell.md#55-networkpolicy-hiện-thực-hoá-mô-hình-tin-cậy).

## 18.6 Secrets nâng cao

- Encryption at rest cho etcd (`EncryptionConfiguration`).
- External Secrets Operator + Vault/AWS Secrets Manager.
- Sealed Secrets / SOPS cho GitOps.
- Không mount secret vào image.
- Rotate định kỳ; app phải đọc lại được.
- Audit log ai đọc secret.

## 18.7 Supply chain

```text
Source -> Build -> Scan -> Sign -> Push -> Deploy
```

- Scan image (Trivy, Grype).
- SBOM (Syft).
- Ký image (cosign).
- Policy (Kyverno, OPA Gatekeeper) chặn image không ký/không tag cố định.
- Pin base image digest.

## 18.8 Service mesh: khi nào cần?

> **Nói cách khác:** service mesh gắn một proxy cạnh mỗi service (hoặc một proxy chung cho mỗi node). Mọi traffic giữa các service đi qua proxy này, nên có thể bật mTLS, retry, timeout, chia traffic, đo metrics… **mà không sửa code**.

```text
order-service ──► [proxy] ══ mTLS ══► [proxy] ──► payment-service
                     │                    │
                     └──── control plane (cấp cert, đẩy cấu hình) ────┘
```

| Tính năng | Không có mesh | Có mesh |
|---|---|---|
| mTLS giữa service | tự cấu hình cert từng app | tự động, xoay cert định kỳ |
| Retry/timeout | code từng service (Resilience4j…) | khai báo tập trung |
| Canary theo % traffic | khó, chỉ theo số Pod | chính xác đến 1% |
| Metrics service-to-service | mỗi app tự xuất | đồng nhất cho mọi service |
| Phân quyền service A được gọi B | NetworkPolicy (chỉ theo IP/port) | theo danh tính service (L7) |

| Mesh | Đặc điểm |
|---|---|
| **Istio** | đầy đủ tính năng nhất; có chế độ *ambient* (không sidecar, proxy theo node + waypoint) giảm tài nguyên |
| **Linkerd** | nhẹ, đơn giản, proxy viết bằng Rust |
| **Cilium Service Mesh** | dựa trên eBPF, tận dụng nếu đã dùng Cilium làm CNI |

**Khi nào nên dùng:** nhiều service (từ ~15–20 trở lên), yêu cầu mTLS/zero-trust bắt buộc, cần canary theo % traffic chính xác.
**Khi nào chưa nên:** vài service, team chưa vững Kubernetes cơ bản — mesh thêm một lớp phức tạp lớn khi debug.

> **Bẫy:** cấu hình retry ở cả mesh *và* trong code → một request lỗi thành 3 × 3 = 9 lần gọi (retry storm). Chọn **một** nơi quyết định retry. Thêm nữa: timeout của mesh phải lớn hơn tổng timeout của chuỗi phía sau, không thì mesh cắt request trước khi app kịp trả lỗi đúng.

---

# 19. Autoscaling

## 19.1 HPA

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60
```

Cần `metrics-server`. CPU utilization tính theo **requests**, không theo limits.

> **Ví dụ thực tế từ Kell — HPA sở hữu số replica, overlay chỉnh theo cluster**
>
> Base đặt HPA `minReplicas: 2`, `maxReplicas: 6`, CPU 70%. Overlay cho cluster một node hạ tất cả xuống 1, **trừ** đường request chính:
>
> ```yaml
> patches:
>   - target: { kind: HorizontalPodAutoscaler }
>     patch: '[{"op":"replace","path":"/spec/minReplicas","value":1}]'
>   - target: { kind: HorizontalPodAutoscaler, name: "^(gateway|user-service|web-next)$" }   # lọc theo regex tên
>     patch: '[{"op":"replace","path":"/spec/minReplicas","value":2}]'
> ```
>
> Xem [case study 5.3](deploy-case-study-kell.md#53-overlay-môi-trường-cụ-thể).

## 19.2 Vì sao HPA không scale?

| Nguyên nhân | Kiểm tra |
|---|---|
| Thiếu metrics-server | `kubectl top pods` |
| Không có CPU request | HPA không tính được % |
| Traffic không tăng CPU (I/O-bound) | dùng custom metrics |
| Đã đạt maxReplicas | `kubectl describe hpa` |
| Metrics lag | chờ 1–2 phút |

## 19.3 Custom metrics và KEDA

- Prometheus Adapter: expose custom metric (queue depth, Kafka lag, request rate).
- KEDA: scale theo event source (Kafka lag, RabbitMQ queue, SQS, cron).

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: order-consumer
spec:
  scaleTargetRef:
    name: order-consumer
  minReplicaCount: 1
  maxReplicaCount: 20
  triggers:
    - type: kafka
      metadata:
        bootstrapServers: kafka:9092
        consumerGroup: order-service
        topic: order-events
        lagThreshold: "1000"
```

## 19.4 VPA và cluster autoscaler

| Thành phần | Scale gì |
|---|---|
| HPA | số Pod (horizontal) |
| VPA | request/limit của Pod (vertical) |
| Cluster Autoscaler | số node |
| Karpenter | node provisioning hiện đại (AWS) |

> **Bẫy:** HPA scale app lên 20 Pod × Hikari 30 = 600 DB connection → DB sập. Luôn kiểm tra capacity downstream trước khi bật HPA.

## 19.5 Tối ưu chi phí: right-sizing, spot node, scale về 0

> **Nói cách khác:** cloud tính tiền theo **node**, còn node được "đặt chỗ" theo **requests** của Pod — không phải theo mức Pod thực sự dùng. Pod xin 2 CPU nhưng chỉ dùng 0,2 CPU thì bạn vẫn trả tiền cho 2 CPU. Phần lớn tiền Kubernetes bị lãng phí nằm ở khoảng chênh này.

Đo khoảng chênh giữa xin và dùng:

```bash
kubectl top pod -n shop --containers           # đang dùng
kubectl get pod -n shop -o custom-columns=\
NAME:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu,MEM_REQ:.spec.containers[*].resources.requests.memory
```

```promql
# CPU request bỏ phí theo namespace (cần kube-state-metrics + cAdvisor)
sum by (namespace) (kube_pod_container_resource_requests{resource="cpu"})
  - sum by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[1h]))
```

Các đòn bẩy theo thứ tự nên làm:

| Bước | Làm gì | Tiết kiệm | Rủi ro |
|---|---|---|---|
| 1. **Right-size requests** | đặt request ≈ p90–p95 mức dùng thật trong 1–2 tuần (VPA ở chế độ *recommendation* gợi ý giúp) | thường lớn nhất | request quá thấp → bị chen chúc, OOM (memory) |
| 2. **Bin packing** | node lớn hơn, ít loại node; Karpenter/Cluster Autoscaler gom Pod rồi bỏ node rảnh (consolidation) | trung bình | Pod bị dời đi thường xuyên hơn → cần PDB, graceful shutdown |
| 3. **Spot / preemptible node** | máy rẻ hơn 60–90% nhưng cloud có thể thu hồi với cảnh báo ngắn (AWS: 2 phút) | lớn | Pod bị kill đột ngột |
| 4. **Scale về 0 ngoài giờ** | môi trường dev/staging tắt ban đêm, cuối tuần; KEDA `minReplicaCount: 0` cho worker đọc queue | lớn với non-prod | khởi động lại chậm buổi sáng |
| 5. **Giảm chi phí ngầm** | log/metric quá nhiều (tính theo GB), traffic qua NAT gateway, chuyển dữ liệu giữa các zone, PV/LoadBalancer bị bỏ quên | thường bị bỏ sót | — |

Đưa workload chịu được gián đoạn (worker queue, batch, môi trường dev) lên spot, giữ phần quan trọng trên on-demand:

```yaml
# Pod chấp nhận chạy trên node spot (node pool spot thường có taint riêng)
spec:
  tolerations:
    - key: "spot"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 80
          preference:
            matchExpressions:
              - key: karpenter.sh/capacity-type     # nhãn thay đổi theo cloud/công cụ
                operator: In
                values: ["spot"]
```

Điều kiện để chạy an toàn trên spot:

- Nhiều replica, trải trên nhiều zone/loại máy (topology spread, mục 16.5).
- **PodDisruptionBudget** (mục 20.2) và graceful shutdown ngắn hơn thời gian cảnh báo thu hồi.
- Cài trình xử lý sự kiện thu hồi (Karpenter tự xử lý; hoặc AWS Node Termination Handler) để node được drain trước khi biến mất.
- Không đặt database, Kafka broker, hay job không thể chạy lại trên spot.

> **Bẫy:** đặt request CPU quá thấp để "tiết kiệm" cho app Java → lúc khởi động JIT cần nhiều CPU, Pod bị throttle, startup probe fail, restart liên tục — tốn hơn cả tiết kiệm được. Với Java, giữ request CPU đủ cho giai đoạn khởi động hoặc dùng in-place resize (mục 13.6).

> **Công cụ:** OpenCost/Kubecost để xem chi phí theo namespace/team; gắn label `team`, `env`, `cost-center` thống nhất cho mọi workload ngay từ đầu — không có label thì không thể chia hoá đơn.

---

# 20. Availability và graceful shutdown

## 20.1 Rolling update

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

```text
v1 v1 v1
v1 v1 v1 v2
v1 v1 v2 v2
v2 v2 v2
```

- `maxUnavailable: 0` → không giảm số Pod available.
- `maxSurge: 1` → cho phép thêm 1 Pod tạm thời.
- Cần readiness probe đúng, nếu không traffic vào Pod chưa sẵn sàng.

## 20.2 PodDisruptionBudget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: order-service
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: order-service
```

PDB chỉ bảo vệ **voluntary disruption** (drain, eviction do update). Không bảo vệ node crash.

> **Ví dụ thực tế từ Kell — PDB đi kèm số replica**
>
> Kell có PDB `minAvailable: 1` cho `gateway`, `user-service`, `web-next` (mọi request đã đăng nhập đều đi qua ba service này). Chú thích trong file nói rõ: PDB này **cần ≥ 2 replica**, nếu không `kubectl drain` sẽ treo. Vì vậy overlay giữ `minReplicas: 2` cho đúng ba service đó. PDB ở base, HPA ở overlay — hai file phụ thuộc nhau, sửa bên này phải nhớ bên kia. Xem [case study 5.6](deploy-case-study-kell.md#56-poddisruptionbudget-và-số-replica).

## 20.3 Graceful shutdown

```text
kubectl delete pod / rollout
        |
        v
Pod -> Terminating
        |
        +-- preStop hook (nếu có)
        |
        +-- SIGTERM tới container
        |
        +-- chờ terminationGracePeriodSeconds
        |
        +-- SIGKILL
```

```yaml
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: app
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 5"]
```

Với image **distroless** (không có `sh`), lệnh trên sẽ fail. Từ Kubernetes 1.30 (feature `PodLifecycleSleepAction`, bật mặc định) có action `sleep` gốc, không cần shell:

```yaml
      lifecycle:
        preStop:
          sleep:
            seconds: 5
```

> **Lưu ý:** thời gian chạy `preStop` **được tính vào** `terminationGracePeriodSeconds`. Nếu grace period = 30s và preStop sleep 5s thì app chỉ còn ~25s để shutdown sau SIGTERM. Quy tắc: `terminationGracePeriodSeconds` > preStop + `timeout-per-shutdown-phase` + vài giây dự phòng.

Spring Boot:

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

Thứ tự đúng:

1. Pod bị đánh dấu Terminating.
2. Endpoint được remove (có độ trễ propagation).
3. preStop sleep để LB kịp cập nhật.
4. SIGTERM → app ngừng nhận request mới, hoàn thành request đang chạy.
5. Đóng DB pool, Kafka consumer, executor.
6. Thoát.

> **Bẫy:** app tắt ngay khi nhận SIGTERM trong khi LB vẫn đang gửi request → 502. `preStop` + graceful shutdown giải quyết.

> **Ví dụ thực tế từ Kell — một patch zero-downtime cho mọi Deployment**
>
> ```yaml
> # kell-infra/kustomize/base/kustomization.yaml
> patches:
>   - target: { kind: Deployment }
>     patch: |-
>       - op: add
>         path: /spec/strategy
>         value: { type: RollingUpdate, rollingUpdate: { maxSurge: 1, maxUnavailable: 0 } }
>       - op: add
>         path: /spec/template/spec/terminationGracePeriodSeconds
>         value: 45
>       - op: add
>         path: /spec/template/spec/containers/0/lifecycle
>         value: { preStop: { exec: { command: ["sleep", "10"] } } }
> ```
>
> `10s preStop + 30s graceful shutdown của Spring Boot < 45s` → không bị SIGKILL giữa chừng. Hai bẫy thực tế: `preStop` gọi binary `sleep` **trong image** (distroless không có; dùng `lifecycle.preStop.sleep` thay thế), và trên node đơn ít RAM, `maxSurge: 1` có thể gây `Insufficient memory` khi rollout. Xem [case study 5.2](deploy-case-study-kell.md#52-patch-rollout-chung-cho-mọi-deployment).

## 20.4 Zero-downtime checklist

- [ ] Ít nhất 2 replica.
- [ ] Readiness probe đúng.
- [ ] `maxUnavailable: 0`.
- [ ] `preStop` + graceful shutdown.
- [ ] `terminationGracePeriodSeconds` đủ lớn.
- [ ] PDB cho node maintenance.
- [ ] Không chạy migration phá vỡ backward compatibility.
- [ ] HPA không scale xuống quá thấp.
- [ ] Rolling update có `minReadySeconds` nếu cần.

## 20.5 Canary và blue-green với Argo Rollouts

Rolling update thay Pod dần dần nhưng **không tự kiểm tra** bản mới có tốt không: nếu bản mới lỗi 5% request, rolling update vẫn đi tiếp đến 100%. Canary sửa điều đó: cho một phần nhỏ traffic vào bản mới, đo metrics, chỉ đi tiếp khi ổn.

| Chiến lược | Cách làm | Ưu | Nhược |
|---|---|---|---|
| Rolling update | thay Pod dần | có sẵn, đơn giản | không tự kiểm tra, rollback chậm |
| Blue-green | dựng đủ bản mới song song, chuyển traffic một lần | rollback tức thì | tốn gấp đôi tài nguyên lúc deploy |
| Canary | 5% → 25% → 50% → 100%, kiểm tra metrics từng bước | phát hiện lỗi sớm, ảnh hưởng ít user | cần metrics tốt, phức tạp hơn |

**Argo Rollouts** thay `Deployment` bằng resource `Rollout` (phần `template` giữ nguyên):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: order-service
spec:
  replicas: 10
  selector:
    matchLabels:
      app: order-service
  template:
    # ... giống hệt template của Deployment ...
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: error-rate
        - setWeight: 50
        - pause: { duration: 10m }
        # hết steps → 100%
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: error-rate
spec:
  metrics:
    - name: error-rate
      interval: 1m
      count: 5
      failureLimit: 1                     # quá 1 lần đo xấu → tự động rollback
      successCondition: result[0] < 0.01  # lỗi 5xx dưới 1%
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_server_requests_seconds_count{app="order-service",status=~"5.."}[2m]))
            /
            sum(rate(http_server_requests_seconds_count{app="order-service"}[2m]))
```

```bash
kubectl argo rollouts get rollout order-service --watch   # xem tiến trình
kubectl argo rollouts promote order-service               # bỏ qua pause, đi tiếp
kubectl argo rollouts abort order-service                 # dừng, quay về bản cũ
```

> **Lưu ý:** không có ingress controller/mesh hỗ trợ chia traffic, `setWeight: 10` chỉ được xấp xỉ bằng số Pod (10 replica → 1 Pod bản mới). Muốn chia chính xác theo %, cấu hình `trafficRouting` với NGINX Ingress, Gateway API, Istio…

> **Bẫy:** canary với bản mới thay đổi schema DB không tương thích ngược → bản cũ đang chạy song song bị lỗi. Migration phải theo kiểu **expand → migrate → contract**: thêm cột mới trước (cả hai bản đều chạy được), chuyển code, rồi mới xoá cột cũ ở lần deploy sau.

## 20.6 Nâng cấp cluster và backup

### Nâng cấp phiên bản Kubernetes

Kubernetes ra bản minor khoảng 3 lần/năm, mỗi bản được hỗ trợ ~14 tháng. Không nâng cấp = sớm muộn chạy bản hết hỗ trợ.

Quy tắc:

1. **Mỗi lần chỉ lên một minor** (1.31 → 1.32 → 1.33), không nhảy cóc.
2. **Control plane trước, node sau.** kubelet được phép cũ hơn API server tối đa 3 minor, không bao giờ được mới hơn.
3. **Kiểm tra API bị gỡ trước khi nâng** — manifest/Helm chart dùng API cũ sẽ apply lỗi sau nâng cấp:

```bash
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis   # API cũ đang bị gọi
# hoặc dùng công cụ quét manifest: pluto, kubent
```

4. Nâng cấp addon (CNI, ingress controller, CSI driver, cert-manager) theo bảng tương thích của từng addon.
5. Node: tạo node pool mới bản mới → `cordon` + `drain` node cũ → xoá node cũ. PDB (xem [20.2](#202-poddisruptionbudget)) đảm bảo không drain quá nhiều cùng lúc.
6. Luôn thử trên cluster staging trước.

### Backup

| Cần backup | Công cụ | Ghi chú |
|---|---|---|
| Manifest, cấu hình | **Git** (GitOps) | nguồn sự thật; cluster mới chỉ cần trỏ Argo CD vào repo |
| etcd (cluster tự quản lý) | `etcdctl snapshot save` | managed cluster (EKS/GKE/AKS) do nhà cung cấp lo |
| Resource + dữ liệu PV | **Velero** | backup theo namespace, khôi phục sang cluster khác |
| Database | công cụ của DB / dịch vụ managed | đừng chỉ dựa vào snapshot volume của DB đang ghi |

```bash
# etcd (kubeadm), chạy trên node control plane
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Velero: backup namespace "shop" mỗi ngày, giữ 7 ngày
velero schedule create shop-daily --schedule="0 2 * * *" --include-namespaces shop --ttl 168h
velero restore create --from-backup shop-daily-20261105020000
```

> **Bẫy:** có backup nhưng chưa bao giờ thử restore. Backup chưa từng restore thành công coi như không có. Diễn tập restore định kỳ (mỗi quý) sang một cluster trống.

---

# 21. Helm và Kustomize

## 21.1 Helm

```text
chart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── hpa.yaml
└── charts/            # dependency (tuỳ chọn)
```

```yaml
# Chart.yaml
apiVersion: v2
name: order-service
version: 1.4.0
appVersion: "1.4.27"
```

```yaml
# values.yaml
replicaCount: 3
image:
  repository: registry.example.com/order-service
  tag: "1.4.27"
resources:
  requests:
    cpu: 500m
    memory: 512Mi
```

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "order-service.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

```bash
helm lint ./chart
helm template order-service ./chart -f values-prod.yaml
helm install order-service ./chart -n production
helm upgrade --install order-service ./chart -n production --atomic --wait
helm history order-service -n production
helm rollback order-service 2 -n production
```

`--atomic` tự rollback nếu fail; `--wait` chờ resource ready.

## 21.2 Kustomize

```text
base/
├── deployment.yaml
├── service.yaml
└── kustomization.yaml

overlays/
├── dev/
│   └── kustomization.yaml
├── staging/
└── prod/
```

```yaml
# overlays/prod/kustomization.yaml
resources:
  - ../../base
namespace: production
images:
  - name: registry.example.com/order-service
    newTag: "1.4.27"
replicas:
  - name: order-service
    count: 5
patches:
  - path: resources-patch.yaml
```

```bash
kubectl kustomize overlays/prod
kubectl diff -k overlays/prod
kubectl apply -k overlays/prod
```

> **Ví dụ thực tế từ Kell — base/overlay của hệ thống 12 service**
>
> ```text
> kustomize/base/      Deployment+Service+HPA cho từng service, NetworkPolicy, PDB, patch rollout chung
>                      image placeholder: registry.example.invalid/kell/<service>:replace-me
> kustomize/overlay/   namespace dev, Ingress, cloudflared, image thật + tag SHA, patch HPA/imagePullSecrets
> ```
>
> Transformer `images:` thay placeholder bằng `registry.gitlab.com/<namespace>/<service>:<sha>`; CI của từng service chỉ sửa đúng mục của nó. Job `validate-k8s` chạy `kubectl kustomize kustomize/overlay` để render lỗi thì không merge được. Xem [case study chương 5](deploy-case-study-kell.md#5-đường-deploy-2-kubernetes--kustomize).

## 21.3 So sánh

| | Helm | Kustomize |
|---|---|---|
| Cách tiếp cận | template + package | base + overlay + patch |
| Logic | Go template, function | patch thuần YAML |
| Release lifecycle | có (install/upgrade/rollback) | không |
| Độ phức tạp | cao hơn | thấp hơn |
| Phù hợp | chart dùng chung, nhiều biến | overlay môi trường |

Nhiều tổ chức dùng **cả hai**: Helm cho third-party chart, Kustomize cho app nội bộ.

## 21.4 Best practices

- Không hardcode image tag; dùng `values` hoặc `images` trong Kustomize.
- Không commit secret vào values.
- Dùng `helm-secrets`/SOPS hoặc External Secrets.
- Version chart rõ ràng, có `appVersion`.
- Test `helm template` trong CI.
- Tránh template logic phức tạp; giữ chart dễ đọc.

---

# 22. CI/CD và GitOps

## 22.1 Pipeline chuẩn

```text
Developer push
      |
      v
CI: test -> build jar -> build image -> scan -> sign -> push
      |
      v
Update manifest/values (image digest)
      |
      v
GitOps (Argo CD/Flux) hoặc kubectl/Helm
      |
      v
Kubernetes rollout
```

## 22.2 Dockerfile multi-stage

```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN ./gradlew bootJar --no-daemon

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
RUN useradd -r -u 10001 app
USER 10001
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Tốt hơn: distroless hoặc buildpack/Jib để giảm CVE và kích thước image.

```dockerfile
FROM gcr.io/distroless/java21-debian12:nonroot
COPY app.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

## 22.3 Image strategy

Không dùng `latest` ở production:

```text
order-service:1.4.27
order-service@sha256:...
```

Lợi ích: traceability, rollback chính xác, reproducibility.

> **Ví dụ thực tế từ Kell — tag image và chờ registry**
>
> Kell ghi **SHA commit** làm tag trong Kustomize (bất biến, truy ngược được code). Nhưng job deploy có `sleep 90` để "chờ registry ổn định" trước khi commit tag — workaround cho sự cố mirror trả blob thiếu. Cách chắc chắn hơn: kiểm tra manifest đã tồn tại rồi ghi **digest** (`@sha256:...`). Xem [case study 3.4](deploy-case-study-kell.md#34-deploy--commit-vào-repo-hạ-tầng).

## 22.4 GitOps với Argo CD

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-service
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://git.example.com/platform/deploy.git
    targetRevision: main
    path: apps/order-service/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Lợi ích:

- Git là source of truth.
- Audit, review, rollback bằng revert commit.
- Drift detection: cluster lệch Git → báo/correct.
- Không cần cấp quyền cluster cho CI.

> **Bẫy:** `kubectl edit` trên production khi đã dùng GitOps → bị `selfHeal` revert hoặc tạo drift. Sửa trong Git.

> **Ví dụ thực tế từ Kell — app CI không bao giờ chạy kubectl**
>
> ```text
> service CI: build image -> push -> clone kell-infra -> update-image-tag.sh -> commit "Deploy order-service <sha>" -> push
> Argo CD   : Application kell-dev, path kustomize/overlay, automated { prune: true, selfHeal: true }
> ```
>
> - Token CI của một service bị lộ cũng không sửa được cluster.
> - Lịch sử deploy = `git log` của `kell-infra`; rollback = `git revert`.
> - `selfHeal` hoạt động đúng như thiết kế: một lần sửa Ingress bằng `kubectl apply` tay đã **bị Argo trả về** trạng thái trong Git sau ít phút. Muốn đổi thì commit vào Git.
> - `ignoreDifferences` cho `/data/DB_HOST`, `/data/DB_PORT` của ConfigMap runtime để Argo không đè giá trị thật.
>
> Xem [case study chương 6](deploy-case-study-kell.md#6-gitops-với-argo-cd).

## 22.5 Secret trong CI/CD

Không commit:

```text
DB password
AWS access key
private key
prod kubeconfig
```

Dùng:

```text
CI variables (masked)
Vault / AWS Secrets Manager
OIDC / Workload Identity (không static key)
External Secrets Operator
SOPS / Sealed Secrets
```

## 22.6 Supply chain

```text
Trivy scan image
Syft SBOM
cosign sign
Kyverno/OPA policy: chỉ deploy image đã ký, tag cố định
```

---

# 23. Observability

## 23.1 Ba trụ cột

| Trụ cột | Công cụ | Trả lời |
|---|---|---|
| Metrics | Prometheus, Grafana | hệ thống đang thế nào |
| Logs | Loki, ELK | chuyện gì đã xảy ra |
| Traces | Tempo, Jaeger, OTel | request đi đâu, chậm ở đâu |

## 23.2 Metrics nên có

**Cluster/node:**

```text
node_cpu_seconds_total
node_memory_MemAvailable_bytes
node_filesystem_avail_bytes
kube_node_status_condition
```

**Pod/workload:**

```text
kube_deployment_status_replicas_available
kube_pod_container_status_restarts_total
kube_pod_container_status_last_terminated_reason
container_cpu_cfs_throttled_seconds_total
container_memory_working_set_bytes
```

**Java:**

```text
jvm_memory_used_bytes
jvm_gc_pause_seconds
jvm_threads_live_threads
http_server_requests_seconds
hikaricp_connections_pending
```

**Messaging:**

```text
kafka_consumergroup_lag
rabbitmq_queue_messages_ready
```

## 23.3 Prometheus scrape

```yaml
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/path: /actuator/prometheus
    prometheus.io/port: "8080"
```

Hoặc dùng `ServiceMonitor` (Prometheus Operator):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: order-service
spec:
  selector:
    matchLabels:
      app: order-service
  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 15s
```

## 23.4 Logging

- Log ra **stdout/stderr**, không ghi file trong container.
- JSON structured, có `traceId`, `spanId`, `service`, `env`.
- Không log PII/secret.
- Log level cấu hình qua env.
- Dùng Loki/ELK với label `namespace`, `pod`, `container`, `app`.

> **Ví dụ thực tế từ Kell — không đưa request id vào label**
>
> Kell log JSON, Promtail chỉ gắn label `namespace`, `pod`, `container`, `app`. `requestId` **cố ý không** là label (mỗi request một giá trị → cardinality bùng nổ); khi cần thì parse lúc query:
>
> ```logql
> {namespace="dev"} | json | requestId = "<id>"
> ```
>
> `X-Request-Id` được giữ nguyên từ trình duyệt qua edge, BFF, gateway tới MDC của từng service. Xem [case study 10.2](deploy-case-study-kell.md#102-log-tập-trung-với-loki) và [8.4](deploy-case-study-kell.md#84-x-request-id-trace-id-kiêm-idempotency-key).

## 23.5 Tracing

```text
Gateway -> Order -> Inventory -> DB
              \--> Payment
```

OpenTelemetry tự động instrument Spring Boot, JDBC, Kafka, HTTP client. Cần propagate `traceparent` qua HTTP header và Kafka header.

## 23.6 Alert nên đặt

| Alert | Điều kiện |
|---|---|
| High error rate | 5xx > 1% trong 5 phút |
| High latency | p99 > SLO trong 10 phút |
| Pod crash loop | restart > 3 trong 15 phút |
| OOMKilled | có trong 10 phút |
| CPU throttle | > 25% period |
| Kafka lag | > ngưỡng trong 10 phút |
| DB pool pending | > 0 trong 5 phút |
| Certificate expiry | < 30 ngày |
| Disk | > 85% |

Alert theo **triệu chứng**, không theo nguyên nhân nội bộ.

---

# 24. Terraform và IaC

## 24.1 Phân vai

```text
Terraform  -> hạ tầng: VPC, subnet, cluster, node group, IAM, DB, DNS
Kubernetes manifests/Helm/Kustomize -> workload trong cluster
```

Không nên dùng Terraform quản lý toàn bộ Deployment/Service nếu đã có GitOps — sẽ tranh chấp source of truth.

## 24.2 Cấu trúc

```text
infra/
├── modules/
│   ├── network/
│   ├── eks/
│   └── rds/
├── envs/
│   ├── dev/
│   ├── staging/
│   └── prod/
└── backend.tf
```

```hcl
terraform {
  backend "s3" {
    bucket         = "company-tf-state"
    key            = "prod/eks/terraform.tfstate"
    region         = "ap-southeast-1"
    dynamodb_table = "tf-lock"
    encrypt        = true
  }
}
```

## 24.3 Nguyên tắc

- State ở remote, có lock, có versioning.
- `terraform plan` trong CI, review trước apply.
- Không commit state/secret.
- Module hoá phần dùng lại.
- Workspace hoặc thư mục riêng cho từng môi trường.
- Drift detection định kỳ.

## 24.4 Networking cần học

```text
IP, subnet, CIDR
Routing, NAT, Internet Gateway
DNS
TCP/UDP, HTTP/HTTPS, TLS
Load balancer, reverse proxy
Firewall/security group
```

Networking yếu → debug K8s rất khó.

---

# 25. Lab

## Lab 0 — Dựng cluster thử nghiệm trên máy cá nhân

Mọi lab bên dưới chạy được trên **kind** (Kubernetes chạy trong Docker). Cần Docker Desktop (hoặc OrbStack/Colima), `kubectl` và `kind`.

```bash
# macOS
brew install kind kubectl helm

# cluster 1 control plane + 2 worker, mở cổng 80/443 cho Ingress
cat > kind.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
      - containerPort: 443
        hostPort: 443
  - role: worker
  - role: worker
EOF
kind create cluster --name lab --config kind.yaml
kubectl get nodes

# Ingress controller cho kind
kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml

# metrics-server (cần cho Lab 6 — HPA); kind cần cờ bỏ kiểm tra TLS của kubelet
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm install metrics-server metrics-server/metrics-server -n kube-system \
  --set 'args={--kubelet-insecure-tls}'

# Nạp image build ở máy vào cluster, không cần registry
docker build -t order-service:dev .
kind load docker-image order-service:dev --name lab

# Xoá khi xong
kind delete cluster --name lab
```

> **Lưu ý:** CNI mặc định của kind (kindnet) **không thực thi NetworkPolicy**. Với Lab 8, tạo cluster với `networking.disableDefaultCNI: true` rồi cài Calico hoặc Cilium.


## Lab 1 — Deploy Spring Boot hoàn chỉnh

Mục tiêu:

```text
Docker image -> Deployment x3 -> Service -> Ingress
```

Yêu cầu:

- [ ] ConfigMap + Secret.
- [ ] requests/limits.
- [ ] readiness/liveness/startup probe.
- [ ] Service ClusterIP.
- [ ] Ingress route `/order`.
- [ ] `kubectl rollout status` thành công.

```bash
kubectl apply -f k8s/
kubectl get deploy,pods,svc,ingress
kubectl rollout status deployment/order-service
```

## Lab 2 — CrashLoopBackOff

Cố tình cho app exit ngay khi start:

```bash
kubectl get pods -w
kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous
```

Mục tiêu: tìm nguyên nhân từ log/event, không restart mò.

## Lab 3 — Service selector sai

Deployment label `app: order-service`, Service selector `app: orders-service`.

```bash
kubectl get endpointslices
```

Sửa selector → endpoint xuất hiện.

## Lab 4 — OOMKilled

Đặt memory limit 128Mi cho Java app:

```yaml
limits:
  memory: 128Mi
```

Quan sát:

```text
restartCount tăng
reason: OOMKilled
CrashLoopBackOff
```

## Lab 5 — Rolling update và rollback

```bash
kubectl set image deployment/order-service app=registry/order-service:2.0.0
kubectl rollout status deployment/order-service
kubectl rollout history deployment/order-service
kubectl rollout undo deployment/order-service
```

## Lab 6 — HPA

```bash
kubectl autoscale deployment/order-service --cpu-percent=70 --min=2 --max=10
kubectl get hpa -w
```

Generate load bằng `hey`/`k6`, quan sát replica tăng.

## Lab 7 — Node maintenance

```bash
kubectl cordon node1
kubectl drain node1 --ignore-daemonsets --delete-emptydir-data
kubectl get pods -o wide
kubectl uncordon node1
```

Quan sát Pod reschedule và PDB.

## Lab 8 — NetworkPolicy

**Mục tiêu:** chặn toàn bộ traffic vào namespace `shop`, sau đó chỉ mở đúng đường `order-service → postgres` và DNS.

```yaml
# 1. Chặn hết (ingress + egress) cho mọi Pod trong namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: shop }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# 2. Cho phép mọi Pod gọi DNS (thiếu cái này, mọi thứ "chết" vì không resolve được tên)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-dns, namespace: shop }
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: kube-system }
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
# 3. order-service được gọi ra postgres
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: order-egress-postgres, namespace: shop }
spec:
  podSelector:
    matchLabels: { app: order-service }
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector: { matchLabels: { app: postgres } }
      ports:
        - { protocol: TCP, port: 5432 }
---
# 4. postgres chỉ nhận từ order-service
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: postgres-ingress, namespace: shop }
spec:
  podSelector:
    matchLabels: { app: postgres }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: { matchLabels: { app: order-service } }
      ports:
        - { protocol: TCP, port: 5432 }
```

Kiểm tra:

```bash
# từ order-service: phải THÀNH CÔNG
kubectl -n shop exec deploy/order-service -- sh -c 'nc -zv postgres 5432'
# từ một Pod khác: phải BỊ CHẶN (timeout)
kubectl -n shop run probe --rm -it --image=busybox:1.36 -- nc -zv -w 3 postgres 5432
# DNS vẫn chạy
kubectl -n shop run dns --rm -it --image=busybox:1.36 -- nslookup postgres
```

Câu hỏi tự kiểm tra: sau bước 1, vì sao readiness probe của Pod **không** bị ảnh hưởng? (Gợi ý: probe do kubelet trên node gọi, phần lớn CNI luôn cho phép traffic từ node tới Pod.) Ingress controller có còn gọi được order-service không? Cần thêm policy gì?

## Lab 9 — Debug DNS

**Mục tiêu:** hiểu cách tên được resolve và tự tạo lỗi DNS để luyện debug.

```bash
# 1. Tên ngắn, tên đầy đủ, tên khác namespace
kubectl -n shop run dns --rm -it --image=busybox:1.36 -- sh
  nslookup order-service                              # cùng namespace
  nslookup order-service.shop.svc.cluster.local       # FQDN
  nslookup kube-dns.kube-system                       # khác namespace
  cat /etc/resolv.conf                                # xem search domain và ndots:5

# 2. Kiểm tra CoreDNS
kubectl -n kube-system get pods -l k8s-app=kube-dns
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=50

# 3. Tạo lỗi: scale CoreDNS về 0, quan sát app, rồi khôi phục
kubectl -n kube-system scale deploy coredns --replicas=0
kubectl -n shop logs deploy/order-service --tail=20     # UnknownHostException
kubectl -n kube-system scale deploy coredns --replicas=2
```

Câu hỏi tự kiểm tra: vì sao gọi `api.stripe.com` từ trong Pod lại sinh ra tới 5 truy vấn DNS? (Gợi ý: `ndots:5` và search domain. Cách giảm: dùng tên kết thúc bằng dấu chấm `api.stripe.com.` hoặc đặt `dnsConfig.options ndots: 2`.) Xem lại [10.4](#104-debug-dns) và [26.7](#267-dns-fail).

## Lab 10 — GitOps

**Mục tiêu:** deploy bằng cách sửa Git, không chạy `kubectl apply` tay.

```bash
# 1. Cài Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8080:443     # mở https://localhost:8080
```

```yaml
# 2. Application trỏ tới repo chứa manifest (Kustomize overlay)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-service
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<you>/shop-deploy.git
    targetRevision: main
    path: overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: shop
  syncPolicy:
    automated:
      prune: true        # xoá resource đã bị xoá khỏi Git
      selfHeal: true     # ai sửa tay trên cluster sẽ bị đưa về trạng thái trong Git
    syncOptions:
      - CreateNamespace=true
```

3. Sửa image tag trong `overlays/dev/kustomization.yaml`, commit, push → quan sát Argo CD tự sync.
4. Thử "phá": `kubectl -n shop scale deploy order-service --replicas=0` → sau vài giây Argo CD đưa về số replica trong Git (`selfHeal`).
5. Rollback: `git revert` commit vừa rồi, push. Đây là cách rollback chuẩn trong GitOps — không dùng `kubectl rollout undo` vì Argo CD sẽ ghi đè lại.

---

# 26. Troubleshooting playbook

## 26.1 Quy trình tổng quát

```text
1. Đúng cluster? đúng namespace?
2. Deployment có đủ replicas?
3. Pod status? restart count?
4. Events nói gì?
5. Logs hiện tại và previous?
6. CPU/RAM/OOM/throttle?
7. Service có endpoint?
8. Ingress/Gateway route đúng?
9. DNS?
10. NetworkPolicy?
11. Downstream (DB/Kafka/Rabbit)?
12. Có rollout gần đây?
```

> **Ví dụ thực tế từ Kell — debug theo từng chặng**
>
> Luồng đăng nhập của Kell đi `web-next → gateway → user-service`. Khi đăng nhập lỗi 503, thay vì đoán, kiểm tra từng chặng **từ bên trong pod của chặng trước**:
>
> ```bash
> kubectl -n dev exec deploy/web-next -- sh -c 'wget -S -O- --timeout=5 http://gateway:8080/actuator/health 2>&1 | head -20'
> kubectl -n dev exec deploy/gateway  -- sh -c 'wget -S -O- --timeout=5 http://user-service:8081/actuator/health 2>&1 | head -20'
> kubectl -n dev exec deploy/gateway  -- sh -c 'env | grep -E "SPRING|USER_SERVICE" | sort'
> ```
>
> Nguyên nhân thật lúc đó: gateway vẫn giữ route `lb://user-service` (Eureka) trong khi Eureka đã bị tắt — restart để nạp profile `k8s` là hết. Xem [case study chương 11](deploy-case-study-kell.md#11-nhật-ký-sự-cố-thực-tế).

## 26.2 Pending

```bash
kubectl describe pod <pod>
```

Events thường gặp:

| Event | Nguyên nhân |
|---|---|
| `Insufficient cpu/memory` | node không đủ request |
| `node(s) had untolerated taint` | thiếu toleration |
| `node selector mismatch` | nodeSelector/affinity sai |
| `unbound PersistentVolumeClaims` | PVC chưa bind, StorageClass sai |
| `pod has unbound immediate PVCs` | volumeBindingMode |
| `exceeded quota` | ResourceQuota |

## 26.3 CrashLoopBackOff

```bash
kubectl logs <pod> --previous
kubectl describe pod <pod>
```

Nguyên nhân phổ biến:

- config/secret thiếu (`CreateContainerConfigError`);
- lỗi kết nối DB lúc startup;
- migration fail;
- OOMKilled;
- liveness probe giết app quá sớm;
- port đã bị chiếm;
- thiếu quyền ghi file.

## 26.4 ImagePullBackOff / ErrImagePull

```text
image/tag sai
registry private, thiếu imagePullSecret
secret sai namespace
network/DNS tới registry
image không tồn tại
rate limit (Docker Hub)
```

```bash
kubectl describe pod <pod>
kubectl get secret <pull-secret> -o yaml
```

> **Ví dụ thực tế từ Kell — `unexpected EOF` và image drift**
>
> Hai tình huống Kell đã gặp:
>
> 1. `ImagePullBackOff` với `short read ... unexpected EOF` dù credential đúng: mirror registry mặc định của Docker Desktop trả blob thiếu. Phân biệt lỗi **xác thực** (`unauthorized`) với lỗi **truyền tải** (`EOF`); xử lý bằng cách bỏ qua mirror cho registry đó rồi xoá pod lỗi để pull lại.
> 2. "Build rồi mà cluster vẫn chạy bản cũ" — kiểm tra lần lượt 5 tầng: registry có image? → Git render đúng tag? → Argo đã sync commit đó? → Deployment có image mới? → `imageID` của pod có digest mới?
>
> ```bash
> kubectl -n dev get pods -l app.kubernetes.io/name=web-next \
>   -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.containers[0].image}{" "}{.status.containerStatuses[0].imageID}{"\n"}{end}'
> ```
>
> Xem [case study 6.3](deploy-case-study-kell.md#63-image-drift-build-rồi-mà-cluster-vẫn-chạy-bản-cũ).

## 26.5 Service không gọi được

```bash
kubectl get svc <svc> -o yaml
kubectl get pods --show-labels
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
kubectl exec <pod> -- wget -qO- http://<svc>:<port>/health
```

Checklist:

```text
selector khớp?
Pod ready?
targetPort đúng?
app listen 0.0.0.0?
NetworkPolicy?
DNS?
```

## 26.6 Ingress 502/503/504

| Mã | Kiểm tra |
|---|---|
| 502 | Pod có nhận connection không? app crash? port sai? |
| 503 | EndpointSlice rỗng? readiness fail? |
| 504 | Timeout upstream? app chậm? proxy timeout? |

```bash
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=200
kubectl describe ingress <ingress>
```

> **Ví dụ thực tế từ Kell — 502 vì connector nằm sai chỗ**
>
> Sau khi trỏ domain qua Cloudflare Tunnel, cả ba host trả 502 dù tunnel báo healthy. Nguyên nhân: connector đang chạy là bản cũ cài trên máy Windows **ngoài** cluster, không phân giải được `ingress-nginx-controller.ingress-nginx.svc.cluster.local`. Sửa: chạy `cloudflared` trong Kubernetes (pod báo `CreateContainerConfigError` cho tới khi tạo Secret token), rồi tắt connector cũ — để cả hai cùng chạy sẽ ra 502 chập chờn.
>
> Mẹo tách lỗi DNS/hosts khỏi lỗi Ingress: `curl --noproxy '*' -I -H 'Host: dev.local' http://127.0.0.1/` chạy được mà `curl http://dev.local/` lỗi → vấn đề ở hosts/DNS/proxy, không phải Ingress.

## 26.7 DNS fail

```bash
kubectl run dns-test --rm -it --image=busybox:1.36 -- nslookup <svc>
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=100
kubectl exec <pod> -- cat /etc/resolv.conf
```

## 26.8 Node NotReady

```bash
kubectl get nodes
kubectl describe node <node>
kubectl top node <node>
```

Điều kiện:

```text
Ready
MemoryPressure
DiskPressure
PIDPressure
NetworkUnavailable
```

Nguyên nhân: kubelet chết, disk đầy, network partition, container runtime lỗi.

## 26.9 Evicted

```bash
kubectl describe node <node> | grep -A 10 "Conditions"
kubectl get pods -A --field-selector status.phase=Failed
```

Nguyên nhân: MemoryPressure, DiskPressure, ephemeral-storage. Xử lý: đặt request/limit, dọn disk, thêm node.

## 26.10 CPU throttling

```promql
rate(container_cpu_cfs_throttled_periods_total[5m])
/
rate(container_cpu_cfs_periods_total[5m])
```

Nếu > 0.2–0.3 → limit quá thấp hoặc app cần CPU hơn.

## 26.11 Stuck Terminating

```bash
kubectl get pod <pod> -o yaml | grep finalizers
kubectl patch pod <pod> -p '{"metadata":{"finalizers":null}}'
```

Cẩn thận: finalizer có thể đang bảo vệ tài nguyên. Tìm nguyên nhân trước khi xoá.

## 26.12 Debug container không có shell

```bash
kubectl debug -it <pod> --image=busybox:1.36 --target=app -- sh
kubectl debug -it <pod> --image=nicolaka/netshoot --target=app
```

Ephemeral container cho phép thêm tool mà không rebuild image.

## 26.13 Bảng triệu chứng → lệnh

| Triệu chứng | Lệnh đầu tiên |
|---|---|
| Pod không start | `describe` + `logs --previous` |
| API 500 | `logs`, tracing, metrics |
| API chậm | `top`, tracing, `explain` DB |
| Không có traffic | `endpointslices` |
| 502/504 | ingress log + pod log |
| DNS fail | `nslookup` từ Pod |
| Disk đầy | `df -h` trong pod, node |
| OOM | `describe` + `lastState` |
| Restart nhiều | `restartCount`, `--previous` |
| Rollout treo | `rollout status`, `describe rs` |

## 26.14 Đồ nghề debug mạng

> **Nói cách khác:** khi "service A không gọi được service B", lỗi có thể nằm ở 6 tầng: tên (DNS) → địa chỉ (Service/Endpoint) → đường đi (NetworkPolicy, CNI) → cổng (container có nghe đúng port?) → TLS → ứng dụng. Mỗi tầng có một công cụ riêng. Đi **từ dưới lên**, đừng đoán.

Mở "hộp đồ nghề" ngay cạnh Pod đang lỗi (dùng chung network namespace nên thấy y hệt những gì app thấy):

```bash
kubectl debug -it order-7d9f -n shop --image=nicolaka/netshoot --target=app -- bash
# hoặc một Pod tạm trong cùng namespace để thử từ "bên ngoài" app
kubectl run netshoot -n shop --rm -it --image=nicolaka/netshoot -- bash
```

Từng tầng một:

```bash
# 1. DNS: tên có ra IP không?
dig +short payment.shop.svc.cluster.local
dig +search payment            # dùng search domain trong /etc/resolv.conf như app
cat /etc/resolv.conf           # ndots:5 → tên ngắn bị thử nhiều đuôi trước (chương 10.3)

# 2. TCP: có mở được kết nối tới cổng không?
nc -vz -w 3 payment 8080       # "succeeded" = tới được; "timed out" = bị chặn/drop; "refused" = không ai nghe
nc -vz -w 3 10.244.1.23 8080   # thử thẳng IP Pod, bỏ qua Service → khoanh vùng Service vs Pod

# 3. HTTP: tầng ứng dụng trả gì, mất bao lâu ở từng bước?
curl -sv -o /dev/null -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' \
     http://payment:8080/actuator/health

# 4. TLS: chứng chỉ có đúng tên, còn hạn, đủ chuỗi không?
openssl s_client -connect api.example.com:443 -servername api.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# 5. Container có thật sự nghe cổng đó không (và nghe trên 0.0.0.0, không phải 127.0.0.1)?
ss -ltnp

# 6. Gói tin có đến/đi không (khi mọi thứ trên đều "có vẻ đúng")
tcpdump -i any -nn port 8080 -c 50
```

Đọc kết quả `nc`/`curl`:

| Kết quả | Nghĩa | Nghi ngờ |
|---|---|---|
| `Could not resolve host` | DNS | sai tên/namespace, CoreDNS lỗi, egress DNS bị NetworkPolicy chặn |
| `Connection refused` | tới được máy nhưng không ai nghe cổng | sai `targetPort`, app chưa khởi động xong, app nghe `127.0.0.1` |
| `timed out` | gói tin bị bỏ, không có phản hồi | **NetworkPolicy**, security group, Pod không tồn tại ở IP đó |
| `connection reset` | kết nối bị cắt ngang | app crash, proxy/sidecar đóng, keep-alive lệch (deep-dive 21.3) |
| HTTP `503` từ Service mesh/Ingress | không có endpoint khỏe | readiness fail, selector sai (`kubectl get endpointslices`) |
| `time_connect` nhỏ, `ttfb` lớn | mạng ổn, **app chậm** | chuyển sang trace/metric của app |

> **Mẹo:** gọi qua IP Pod thành công nhưng qua tên Service thất bại → lỗi ở Service/selector/EndpointSlice. Qua IP Pod cũng thất bại với `timed out` → gần như chắc chắn là NetworkPolicy (thử từ Pod trong cùng namespace và khác namespace để so sánh).

---

# 27. Cheat sheet, checklist, roadmap

## 27.1 Cheat sheet

```bash
# context
kubectl config current-context
kubectl config get-contexts
kubectl config use-context prod

# xem
kubectl get pods -A -o wide
kubectl get deploy,rs,svc,ingress
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod>
kubectl top pods
kubectl top nodes

# log
kubectl logs <pod> --tail=200 -f
kubectl logs <pod> --previous
kubectl logs -l app=order-service --tail=100
kubectl logs <pod> --all-containers=true --since=10m
kubectl logs -l app=order-service --prefix --tail=50

# exec/debug
kubectl exec -it <pod> -- sh
kubectl debug -it <pod> --image=busybox:1.36 --target=app

# apply
kubectl diff -f manifest.yaml
kubectl apply -f manifest.yaml
kubectl apply -k overlays/prod

# rollout
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout restart deployment/<name>

# scale
kubectl scale deployment/<name> --replicas=5

# network
kubectl get svc
kubectl get ingress
kubectl get endpointslices
kubectl port-forward svc/<name> 8080:80

# node
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>

# quyền
kubectl auth can-i --list
kubectl auth can-i get pods -n prod

# tạo nhanh
kubectl run tmp --rm -it --image=busybox:1.36 -- sh
kubectl create deployment demo --image=nginx --dry-run=client -o yaml
kubectl create secret generic db --from-literal=password=xxx

# chờ & kiểm tra
kubectl wait --for=condition=available deployment/order-service --timeout=120s
kubectl wait --for=condition=Ready pod -l app=order-service --timeout=120s
kubectl get pods --field-selector=status.phase!=Running
kubectl get events --field-selector type=Warning

# copy file
kubectl cp <pod>:/tmp/heap.hprof ./heap.hprof
kubectl cp ./config.yaml <pod>:/tmp/config.yaml

# debug node
kubectl debug node/<node> -it --image=busybox:1.36

# server-side apply (tránh giới hạn annotation)
kubectl apply --server-side -f manifest.yaml
```

## 27.2 Production readiness checklist

```text
[ ] Image tag cố định / digest
[ ] replicas >= 2 cho service quan trọng
[ ] requests + limits hợp lý
[ ] Java heap không chiếm hết container
[ ] readiness / liveness / startup probe
[ ] graceful shutdown + preStop
[ ] terminationGracePeriodSeconds đủ
[ ] Service selector + targetPort đúng
[ ] Ingress/Gateway + TLS
[ ] ConfigMap/Secret tách khỏi image
[ ] Secret không commit Git
[ ] securityContext non-root, read-only FS
[ ] NetworkPolicy
[ ] RBAC least privilege
[ ] PDB
[ ] HPA/KEDA nếu cần (kiểm tra DB capacity)
[ ] logs + metrics + traces + alert
[ ] backup + restore đã test
[ ] rollback plan
[ ] migration backward-compatible
```

## 27.3 Incident checklist

```text
1. Đúng cluster?
2. Đúng namespace?
3. Deployment replicas?
4. Pod status + restart count?
5. Events?
6. Current logs?
7. Previous logs?
8. CPU/RAM/throttle/OOM?
9. Service endpoints?
10. Ingress/Gateway?
11. DNS?
12. NetworkPolicy?
13. Downstream DB/Kafka/Rabbit?
14. Rollout gần đây?
15. Certificate/secret hết hạn?
```

## 27.4 Roadmap học

| Phase | Nội dung |
|---|---|
| 1 | Docker, Pod, Deployment, Service, kubectl |
| 2 | ConfigMap, Secret, Namespace, DNS, Ingress/Gateway |
| 3 | requests/limits, probes, HPA, PDB, graceful shutdown |
| 4 | Node, scheduler, taint/affinity, storage |
| 5 | RBAC, NetworkPolicy, securityContext, Pod Security |
| 6 | Helm, Kustomize, GitLab CI, Argo CD |
| 7 | Terraform, cloud networking, managed K8s, observability, DR |

## 27.5 Câu hỏi phỏng vấn

**Pod**

1. Pod khác container thế nào?
2. Vì sao không tạo Pod trực tiếp ở production?
3. Pod chết thì ai tạo lại?
4. Init container dùng khi nào?

**Deployment**

5. Deployment khác ReplicaSet?
6. Rolling update hoạt động thế nào?
7. `maxUnavailable` và `maxSurge`?
8. Rollback làm gì?

**Service**

9. Vì sao không gọi Pod IP trực tiếp?
10. Service tìm Pod bằng gì?
11. ClusterIP khác NodePort/LoadBalancer?
12. Headless Service dùng khi nào?
13. EndpointSlice là gì?

**Networking**

14. Ingress khác Ingress Controller?
15. Gateway API là gì?
16. NetworkPolicy có cần CNI hỗ trợ không?
17. DNS trong K8s hoạt động thế nào?

**Resources**

18. requests khác limits?
19. OOMKilled là gì?
20. CPU throttling là gì?
21. QoS class ảnh hưởng gì?

**Scheduling**

22. taint khác nodeSelector?
23. affinity/anti-affinity dùng khi nào?
24. topology spread giải quyết gì?

**Security**

25. Secret đã đủ an toàn chưa?
26. RBAC là gì?
27. ServiceAccount dùng làm gì?
28. Pod Security Standards là gì?

**Vận hành**

29. HPA cần gì để hoạt động?
30. Vì sao HPA scale làm DB sập?
31. Graceful shutdown trong K8s diễn ra thế nào?
32. PDB bảo vệ gì?
33. Làm sao debug Pod không có shell?

## 27.6 Mental model cuối

```text
Git
 |
 v
CI: test -> build -> image -> scan -> sign -> push
 |
 v
GitOps (Argo CD)
 |
 v
Kubernetes API
 |
 v
Deployment -> ReplicaSet -> Pod
 |
 v
Service -> Ingress/Gateway -> LoadBalancer -> Internet
```

Khi debug, đừng chỉ hỏi:

```text
"code có lỗi không?"
```

Hãy hỏi:

```text
Pod chạy không?
readiness pass không?
Service có endpoint không?
route đúng không?
CPU/RAM/throttle sao?
DNS sao?
Node sao?
DB/downstream sao?
rollout vừa xảy ra gì?
```

Đó là tư duy chuyển từ **Backend Developer** sang **Backend + Infrastructure Engineer**.

---

# 28. Từ điển thuật ngữ Kubernetes

> Tra khi đọc manifest hoặc debug. Mỗi dòng là một câu, không phải định nghĩa SGK.

## 28.1 Vật thể cơ bản

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Cluster** | Cả cụm máy chạy Kubernetes. |
| **Node** | Một máy chủ (vật lý hoặc VM) trong cluster. |
| **Control plane** | Bộ não quản lý cluster. |
| **kube-apiserver** | Cửa ngõ duy nhất vào cluster; `kubectl` gọi nó. |
| **etcd** | Database lưu toàn bộ state của cluster. |
| **Scheduler** | Người chọn Pod chạy trên node nào. |
| **controller-manager** | Chạy các vòng lặp điều khiển (Deployment, Node...). |
| **kubelet** | Agent trên node, đảm bảo container chạy đúng. |
| **Container runtime** | Phần mềm chạy container (containerd, CRI-O). |
| **kube-proxy** | Thành phần định tuyến traffic cho Service. |
| **CNI** | Plugin mạng cho Pod (Calico, Cilium, Flannel). |
| **CoreDNS** | DNS nội bộ của cluster. |
| **Namespace** | Khu vực tách biệt trong cluster (dev/prod/team). |
| **Pod** | Đơn vị nhỏ nhất: 1 hoặc nhiều container chia sẻ network/volume. |
| **Container** | Gói code + thư viện chạy được. |
| **Image** | Bản đóng gói của container. |
| **Registry** | Kho chứa image. |

## 28.2 Workload

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Deployment** | Quản lý Pod stateless + rolling update. |
| **ReplicaSet** | Đảm bảo luôn đủ số Pod. |
| **StatefulSet** | Pod có identity và storage ổn định. |
| **DaemonSet** | Một Pod trên mỗi node. |
| **Job** | Task chạy một lần đến xong. |
| **CronJob** | Job chạy theo lịch. |
| **Init container** | Container chạy trước container chính. |
| **Sidecar** | Container phụ chạy cùng Pod (proxy, log shipper). |
| **Label** | Nhãn để chọn/nhóm object. |
| **Selector** | Điều kiện chọn object theo label. |
| **Annotation** | Metadata không dùng để chọn. |
| **Rollout** | Quá trình cập nhật phiên bản. |
| **Rollback** | Quay lại phiên bản trước. |

## 28.3 Mạng

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Service** | Địa chỉ/DNS ổn định cho một nhóm Pod. |
| **ClusterIP** | IP ảo chỉ dùng trong cluster. |
| **NodePort** | Mở port trên node để vào Service. |
| **LoadBalancer** | Nhờ cloud tạo LB bên ngoài. |
| **Headless Service** | Service không có IP ảo, trả DNS thẳng tới Pod. |
| **Endpoint** | IP:port của Pod sẵn sàng nhận traffic. |
| **EndpointSlice** | Cách chia nhỏ danh sách endpoint. |
| **Ingress** | Rule route HTTP/HTTPS vào Service. |
| **Ingress Controller** | Phần mềm thực thi Ingress (nginx, traefik...). |
| **Gateway API** | API mới thay Ingress, tách Gateway và Route. |
| **NetworkPolicy** | Rule cho phép/chặn traffic giữa Pod. |
| **DNS** | Cách phân giải tên service thành IP. |
| **ndots** | Số dấu chấm trước khi thử tên tuyệt đối; ảnh hưởng tốc độ DNS. |

## 28.4 Cấu hình và lưu trữ

| Thuật ngữ | Nói đơn giản |
|---|---|
| **ConfigMap** | Cấu hình không nhạy cảm. |
| **Secret** | Dữ liệu nhạy cảm (base64, không mã hoá mặc định). |
| **Volume** | Thư mục dữ liệu gắn vào container. |
| **emptyDir** | Volume tạm, mất khi Pod chết. |
| **PV** | PersistentVolume: ổ đĩa thật. |
| **PVC** | PersistentVolumeClaim: yêu cầu dùng ổ đĩa. |
| **StorageClass** | "Loại ổ đĩa" và cách cấp phát. |
| **Access mode** | RWO/ROX/RWX/RWOP — cách mount. |
| **CSI** | Chuẩn plugin storage. |

## 28.5 Tài nguyên và vận hành

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Request** | Tài nguyên tối thiểu Pod cần; scheduler dùng để xếp chỗ. |
| **Limit** | Tài nguyên tối đa Pod được dùng. |
| **QoS** | Mức ưu tiên khi node thiếu tài nguyên. |
| **OOMKilled** | Container bị giết vì vượt memory limit. |
| **Evicted** | Pod bị đuổi vì node pressure. |
| **Pending** | Pod chưa được xếp chỗ. |
| **CrashLoopBackOff** | Container crash liên tục, bị backoff. |
| **ImagePullBackOff** | Không pull được image. |
| **Probe** | Bài kiểm tra sức khoẻ container. |
| **Readiness** | Đã sẵn sàng nhận traffic chưa. |
| **Liveness** | Còn sống không, có cần restart không. |
| **Startup** | Đã khởi động xong chưa. |
| **HPA** | Tự tăng/giảm số Pod theo metric. |
| **VPA** | Tự chỉnh request/limit của Pod. |
| **KEDA** | Autoscale theo event (Kafka lag, queue depth). |
| **PDB** | Giữ số Pod tối thiểu khi bảo trì. |
| **Taint** | Node "từ chối" Pod không tolerate. |
| **Toleration** | Pod "chấp nhận" taint của node. |
| **nodeSelector** | Chọn node theo label đơn giản. |
| **Affinity** | Chọn node/Pod theo rule phức tạp. |
| **Topology spread** | Trải Pod đều qua node/zone. |
| **PriorityClass** | Mức ưu tiên của Pod. |
| **ResourceQuota** | Giới hạn tổng tài nguyên một namespace. |
| **LimitRange** | Giá trị request/limit mặc định. |

## 28.6 Bảo mật và hệ sinh thái

| Thuật ngữ | Nói đơn giản |
|---|---|
| **RBAC** | Phân quyền theo role. |
| **Role / ClusterRole** | Tập quyền trong namespace / toàn cluster. |
| **RoleBinding** | Gán Role cho user/group/serviceaccount. |
| **ServiceAccount** | "Tài khoản" cho Pod khi gọi API K8s. |
| **securityContext** | Cấu hình bảo mật của Pod/container (user, capability...). |
| **Pod Security Standards** | Chuẩn bảo mật: privileged/baseline/restricted. |
| **CRD** | CustomResourceDefinition: tự định nghĩa loại resource mới. |
| **Operator** | CRD + controller biết quản lý resource đó. |
| **Admission webhook** | Hook kiểm tra/biến đổi object trước khi ghi etcd. |
| **Helm** | Trình đóng gói/template manifest. |
| **Kustomize** | Ghép base + overlay để tạo manifest theo môi trường. |
| **GitOps** | Git là source of truth, tool tự sync cluster. |
| **Argo CD / Flux** | Công cụ GitOps. |
| **Terraform** | Quản lý hạ tầng bằng code. |
| **Observability** | Hiểu hệ thống qua log/metric/trace. |
| **Prometheus / Grafana** | Thu thập metric / vẽ dashboard. |
| **Loki / ELK** | Kho log. |
| **OpenTelemetry** | Chuẩn thu thập trace/metric/log. |

## 28.7 Container, TLS, chi phí và debug mạng

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Linux namespace** | Cơ chế "bịt mắt" process để nó chỉ thấy tài nguyên của mình (khác namespace của K8s). |
| **cgroup** | Cơ chế giới hạn CPU/RAM cho một nhóm process. |
| **Image layer** | Một lớp chỉ-đọc của image, xếp chồng lên nhau. |
| **Digest** | Mã băm `sha256:...` định danh bất biến của một image. |
| **OCI** | Chuẩn chung cho định dạng image và cách chạy container. |
| **CRI** | Giao diện kubelet dùng để nói chuyện với container runtime. |
| **cert-manager** | Controller tự xin và gia hạn chứng chỉ TLS. |
| **ACME** | Giao thức tự động xin chứng chỉ (Let's Encrypt dùng). |
| **ClusterIssuer / Issuer** | Khai báo nơi cert-manager xin chứng chỉ. |
| **HTTP-01 / DNS-01** | Hai cách chứng minh bạn sở hữu domain. |
| **Right-sizing** | Chỉnh requests sát với mức dùng thật. |
| **Bin packing** | Xếp Pod khít vào ít node nhất. |
| **Spot / preemptible node** | Máy rẻ nhưng cloud có thể thu hồi bất cứ lúc nào. |
| **Consolidation** | Autoscaler gom Pod để bỏ bớt node rảnh. |
| **netshoot** | Image chứa sẵn công cụ debug mạng (dig, curl, tcpdump...). |
