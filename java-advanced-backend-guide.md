# Java Backend Handbook — Từ Mid đến Senior

> **Mục tiêu:** đi từ *"biết dùng Java/Spring"* sang *"hiểu cơ chế, ra quyết định kỹ thuật và debug được production"*.
>
> **Cách dùng tài liệu**
>
> 1. Đọc theo thứ tự ở lần đầu; các lần sau dùng như sổ tay tra cứu.
> 2. Mỗi mục đều có 3 lớp: **khái niệm ngắn** → **bảng so sánh / code** → **bẫy production**.
> 3. Các khối `> **Bẫy**`, `> **Production**`, `> **Phỏng vấn**` là phần đáng đọc lại nhất.
> 4. Bài tập thực hành nằm ở [Chương 14](#14-lộ-trình-học-và-bài-tập).
>
> **Tài liệu đi kèm:** `java-advanced-backend-guide-detailed.md` (deep-dive cơ chế bên trong: JVM, Spring proxy, Hibernate, Kafka, consensus, mạng/HTTP server, Redis) `kubernetes-kubectl-infra-guide.md` (deploy/debug trên Kubernetes), `database-postgresql-guide.md` (PostgreSQL chuyên sâu: index, EXPLAIN, migration, backup, HA), `docker-container-guide.md` (Dockerfile, Compose, image an toàn) và `frontend-react-guide.md` (React + TypeScript, hợp đồng API với FE).

---

## Mục lục

0. [Nhập môn: hiểu đúng các khái niệm gốc](#0-nhập-môn-hiểu-đúng-các-khái-niệm-gốc)
1. [Bản đồ kiến thức](#1-bản-đồ-kiến-thức)
2. [Java Core nâng cao](#2-java-core-nâng-cao)
3. [Collection Framework](#3-collection-framework)
4. [Concurrency và Multithreading](#4-concurrency-và-multithreading)
5. [JVM và Performance](#5-jvm-và-performance)
6. [Spring Framework](#6-spring-framework)
7. [Database từ góc nhìn Backend](#7-database-từ-góc-nhìn-backend)
8. [Distributed System](#8-distributed-system)
9. [Kafka và RabbitMQ](#9-kafka-và-rabbitmq)
10. [System Design](#10-system-design)
11. [Debugging và Production Troubleshooting](#11-debugging-và-production-troubleshooting)
12. [Testing](#12-testing)
13. [Security cho Backend](#13-security-cho-backend)
14. [Lộ trình học và bài tập](#14-lộ-trình-học-và-bài-tập)
15. [Ngân hàng câu hỏi phỏng vấn](#15-ngân-hàng-câu-hỏi-phỏng-vấn)
16. [Phụ lục](#16-phụ-lục)

---

# 0. Nhập môn: hiểu đúng các khái niệm gốc

> **Chương này không có code.** Mục tiêu là biến những từ khóa khô khan thành hình ảnh trong đầu.
>
> Nếu bạn đã quen, bỏ qua và đọc từ chương 1. Nếu đọc chương nào thấy khó, quay lại đây tra.
>
> **Quy ước:** từ nào in đậm ở lần đầu xuất hiện đều được giải thích ngay bên cạnh. Cuối tài liệu có [từ điển thuật ngữ](#166-từ-điển-thuật-ngữ) đầy đủ hơn.

## 0.1 Backend làm gì?

Hãy tưởng tượng một app đặt hàng:

```text
Bạn bấm "Mua"
    |
    v
Điện thoại gửi request qua Internet
    |
    v
Server kiểm tra: bạn là ai? hàng còn không? tiền đủ không?
    |
    v
Server ghi order vào database
    |
    v
Server trả response về điện thoại
```

**Backend** là phần server làm những việc trên. **Frontend** là phần bạn nhìn thấy trên màn hình.

Từ vựng tối thiểu:

| Từ | Nói đơn giản |
|---|---|
| **API** | "quầy giao dịch" giữa frontend và backend. Ví dụ: `POST /orders`. |
| **HTTP** | Ngôn ngữ giao tiếp của web. Request có method (`GET`, `POST`...), URL, header, body. |
| **JSON** | Định dạng dữ liệu dạng chữ: `{"id": 1, "status": "NEW"}`. |
| **Database** | Nơi lưu dữ liệu lâu dài (PostgreSQL, MySQL...). |
| **Server** | Máy chạy code backend. |
| **Request / Response** | Yêu cầu gửi đi / Kết quả trả về. |

## 0.2 Một request đi qua những đâu?

```text
1. Điện thoại
2. Internet / DNS        (tìm địa chỉ server)
3. Load balancer         (chia việc cho nhiều server)
4. Server / thread       (một "nhân viên" xử lý request)
5. Code Spring           (kiểm tra, tính toán)
6. Database              (đọc/ghi dữ liệu)
7. Message queue         (báo cho service khác, nếu cần)
8. Response trả về
```

Mỗi bước đều có thể **chậm, lỗi, hoặc chạy hai lần**. Toàn bộ tài liệu này xoay quanh việc xử lý ba chuyện đó.

## 0.3 Các khái niệm gốc

### 1. Process và Thread

- **Process** = một chương trình đang chạy, có vùng nhớ riêng. Ví dụ: cả quán cà phê.
- **Thread** = một luồng làm việc bên trong process, **dùng chung bộ nhớ**. Ví dụ: từng nhân viên trong quán.

Vì dùng chung bộ nhớ, hai nhân viên cùng sửa một tờ giấy sẽ gây lỗi. Lỗi đó gọi là **race condition**.

### 2. Stack và Heap

- **Stack** = bàn làm việc của từng nhân viên: đặt giấy tờ tạm, xong việc thì dọn. Mỗi thread có stack riêng.
- **Heap** = kho chứa đồ của cả quán: object sống lâu hơn, dùng chung, được **GC** (người dọn rác) thu hồi khi không ai dùng nữa.

### 3. Concurrency và Parallelism

- **Concurrency** (đồng thời) = một người luân phiên làm nhiều việc: nấu cơm, trong lúc chờ cơm chín thì rửa rau.
- **Parallelism** (song song) = nhiều người cùng làm nhiều việc một lúc.

Máy 8 core có thể chạy song song 8 việc thật sự. Nhưng 1000 thread không có nghĩa là 1000 việc chạy cùng lúc — chúng chỉ luân phiên.

### 4. Race condition

Hai người cùng đọc "còn 10 cái", cùng bán 1 cái, cùng ghi "còn 9". Kết quả: bán 2 cái nhưng kho chỉ trừ 1. Đây là **lost update** (mất một lần cập nhật).

Cách chữa: **lock** (khóa) hoặc **atomic** (làm như một thao tác không thể chen ngang).

### 5. Lock

**Lock** giống chìa khóa phòng vệ sinh: ai cầm chìa thì người khác phải chờ.

- `synchronized` = khóa tự động, ra khỏi phòng tự nhả.
- `ReentrantLock` = khóa xịn hơn: có thể thử mở (`tryLock`), chờ có giới hạn, hoặc ngắt khi đang chờ.

### 6. Transaction

**Transaction** = một nhóm việc phải **cùng thành công hoặc cùng thất bại**.

Ví dụ chuyển tiền: trừ 100k ở tài khoản A và cộng 100k ở tài khoản B. Nếu trừ xong mà cộng lỗi thì phải **rollback** (hoàn tác) để không mất tiền.

### 7. Index

**Index** = mục lục của cuốn sách. Không có mục lục, muốn tìm một từ phải lật từng trang (**seq scan**). Có mục lục thì nhảy thẳng tới trang cần tìm (**index scan**).

Nhưng mục lục cũng tốn giấy và phải cập nhật khi thêm trang — đó là lý do không nên tạo index tràn lan.

### 8. Connection pool

Kết nối tới database giống như mở cửa hàng: mở ra rồi đóng liên tục rất tốn thời gian. **Connection pool** là một bãi giữ sẵn vài kết nối, ai cần thì mượn, xong trả lại.

Nếu bãi chỉ có 20 chỗ mà 200 người cần → 180 người phải chờ. Đó là lý do API chậm dù database không bận.

### 9. Cache

**Cache** = tủ lạnh để đồ hay dùng. Lấy từ tủ nhanh hơn ra chợ mua.

Nhưng tủ lạnh có hạn và đồ có thể hết hạn → cần **TTL** (thời gian sống) và cách **invalidate** (xoá khi dữ liệu gốc đổi).

### 10. Message queue

**Message queue** = băng chuyền hoặc hộp thư.

- Service A bỏ một **message** (tin nhắn) vào hàng đợi rồi đi làm việc khác.
- Service B lấy message ra xử lý sau.

Lợi ích: A không phải chờ B. Rủi ro: message có thể bị xử lý **hai lần** hoặc **mất** → cần idempotency và DLQ.

### 11. Idempotency

**Idempotent** = làm nhiều lần vẫn cho cùng một kết quả.

Ví dụ: bấm nút thang máy 5 lần thì thang vẫn chỉ đến một lần. Ngược lại, bấm "chuyển 100k" 5 lần mà không chặn thì mất 500k.

Trong backend: mỗi request quan trọng nên có **idempotency key** — một mã duy nhất để server biết "request này tôi đã xử lý rồi".

### 12. Timeout, Retry, Circuit Breaker

- **Timeout** = "tao chờ mày 5 giây thôi, quá thì tao đi". Không có timeout, thread sẽ treo mãi.
- **Retry** = gọi lại khi lỗi tạm thời. Nhưng retry vô hạn sẽ đánh sập service đang chết.
- **Circuit breaker** = cầu dao điện: khi lỗi quá nhiều, tự ngắt để bảo vệ cả hai bên, một lúc sau thử lại.

### 13. Eventual consistency

**Eventual consistency** = "sẽ nhất quán sau một lúc".

Ví dụ chuyển khoản: tài khoản A trừ tiền ngay, tài khoản B nhận sau vài giây. Trong vài giây đó, hai nơi chưa giống nhau — điều này bình thường trong hệ thống phân tán.

### 14. Container và Kubernetes

- **Container** = một gói gồm code + thư viện, chạy được ở mọi máy có Docker/containerd.
- **Kubernetes (K8s)** = hệ điều hành của cả cụm máy: tự tạo, tự restart, tự chia traffic cho container.

Chi tiết ở file `kubernetes-kubectl-infra-guide.md`.

## 0.4 Cách đọc tài liệu này

1. **Đừng cố hiểu hết lần đầu.** Lần 1 đọc để biết "có những khái niệm gì". Lần 2 đọc khi gặp bug thật.
2. **Gặp từ lạ → tra từ điển** ở cuối tài liệu, hoặc hỏi AI kèm ngữ cảnh: *"giải thích X trong đoạn này bằng ví dụ đời thường"*.
3. **Học theo vòng:** đọc khái niệm → viết 10 dòng code tái hiện lỗi → sửa → ghi lại.
4. **Ưu tiên 20% quan trọng:** transaction, index, thread pool, idempotency, timeout, retry, outbox. Đây là những thứ gây sự cố production nhiều nhất.
5. **Không học thuộc API.** Hiểu cơ chế rồi tra Google/AI sau.

> **Mẹo:** nếu một đoạn có quá nhiều từ lạ, hãy đọc phần "Nói cách khác" ngay dưới đoạn đó. Tôi đã thêm các hộp này ở những chỗ khó nhất.

### Muốn đọc sâu hơn? Bảng đối chiếu với tài liệu đi kèm

Handbook trả lời "dùng thế nào cho đúng"; bản Deep-dive (`java-advanced-backend-guide-detailed.md`) trả lời "bên trong chạy ra sao"; tài liệu Kubernetes trả lời "đưa lên production thế nào". Khi đọc xong một chương ở đây, mở chương tương ứng bên kia:

| Handbook | Deep-dive | Kubernetes |
|---|---|---|
| 2. Java Core (String, object) | 1. Object model · 6. String internals | — |
| 3. Collection | 5. Collection internals | — |
| 4. Concurrency | 3. Java Memory Model · 4. Concurrency internals | — |
| 5. JVM và Performance | 2. Class loading · 7. GC · 8. JIT & khởi động nhanh · 9. Profiling | 13. Requests/limits · 14. Java trong container |
| 6. Spring | 10. Spring container · 11. AOP · 12. Transaction · 15. Jackson · 21.4 Tomcat | 15. Probes · 20. Graceful shutdown · 7.4 CronJob |
| 7. Database | 13. Hibernate · 14. HikariCP · 20. Storage | 17. Storage |
| 8. Distributed System | 16. Timeout/retry/circuit breaker · 17. Consensus | 18.8 Service mesh |
| 9. Kafka và RabbitMQ | 18. Kafka internals · 19. RabbitMQ internals | 19.3 KEDA |
| 10. System Design (Redis, cache) | 22. Redis internals | — |
| 11. Troubleshooting | 21. Network & HTTP server · 23. Performance · 24. Incident · 25. Debug recipes | 26. Troubleshooting playbook · 26.14 Đồ nghề debug mạng |
| 15. Câu hỏi phỏng vấn | 26. Câu hỏi "tại sao" nâng cao | 27.5 Câu hỏi phỏng vấn |

## 0.5 Cách dùng AI để hiểu tài liệu này

Bạn không cần hiểu một mình. Dùng AI như một người gia sư, nhưng hỏi đúng cách:

**1. Khi gặp một khái niệm:**

```text
Giải thích [khái niệm] cho người mới, bằng ví dụ đời thường.
Đừng dùng thuật ngữ khác để giải thích thuật ngữ.
Sau đó chỉ ra 1 lỗi thường gặp và cách tránh.
```

**2. Khi gặp một đoạn khó:**

```text
Đoạn này giả định người đọc đã biết những gì?
Liệt kê các khái niệm cần biết trước, rồi giải thích từng cái từ dễ đến khó.
```

**3. Khi muốn kiểm tra mình hiểu chưa:**

```text
Đặt cho tôi 3 câu hỏi tình huống về [chủ đề], từ dễ đến khó.
Đợi tôi trả lời rồi mới giải thích đáp án.
```

**4. Khi muốn thấy bug thật:**

```text
Viết cho tôi một đoạn Java tái hiện lỗi [race condition/N+1/self-invocation].
Sau đó sửa từng bước và giải thích vì sao.
```

> **Cảnh báo:** AI có thể nói sai tự tin. Luôn kiểm chứng bằng code chạy được, test, hoặc tài liệu chính thức. Học để **hiểu cơ chế**, không phải để tin câu trả lời.

---

# 1. Bản đồ kiến thức

Một request backend đi qua rất nhiều tầng. Senior không phải người biết nhiều API hơn, mà là người **định vị được vấn đề đang nằm ở tầng nào**.

```text
Client
  |
  v
DNS / TLS / Load Balancer / API Gateway      <- network, timeout, retry
  |
  v
HTTP worker thread (Tomcat / Netty)          <- thread pool, backpressure
  |
  v
Filter -> Interceptor -> AOP -> Controller   <- security, validation, logging
  |
  v
Service (business logic)                     <- transaction boundary, idempotency
  |
  v
Repository / ORM / SQL                       <- N+1, index, lock, isolation
  |
  v
Connection pool -> PostgreSQL                <- pool sizing, slow query, deadlock
  |
  v
Outbox / Kafka / RabbitMQ                    <- dual write, duplicate, ordering
  |
  v
Consumer -> service khác -> DB khác          <- eventual consistency, DLQ, lag
```

Bảng năng lực cần có:

| Tầng | Mid cần biết | Senior cần thêm |
|---|---|---|
| Ngôn ngữ | OOP, Generics, Collection, Exception | JMM, immutability, design trade-off |
| Concurrency | thread, synchronized, pool | visibility, CAS, lock contention, virtual thread |
| JVM | heap/stack, GC là gì | GC tuning, heap dump, JFR, allocation profile |
| Spring | DI, `@Transactional` cơ bản | proxy, propagation, transaction boundary design |
| DB | CRUD, index cơ bản | isolation anomaly, lock, execution plan, pool math |
| Messaging | gửi/nhận message | ordering, duplicate, rebalance, DLQ vận hành |
| Distributed | timeout, retry | idempotency, outbox, saga, fencing token |
| Vận hành | đọc log | metrics, tracing, SLO, incident playbook |

> **Tư duy gốc:** mọi thứ có thể **fail, chậm, block, retry, duplicate, race, leak**. Câu hỏi trung tâm của backend là: *"nếu bước này fail hoặc chạy hai lần thì điều gì xảy ra?"*

---

# 2. Java Core nâng cao

## 2.1 JDK, JRE, JVM

| Thành phần | Vai trò | Có gì |
|---|---|---|
| **JVM** | Máy ảo thực thi bytecode | interpreter, JIT, GC, thread manager |
| **JRE** | Môi trường chạy | JVM + thư viện chuẩn |
| **JDK** | Bộ phát triển | JRE + `javac`, `jcmd`, `jstack`, `jmap`, `jfr`, debugger |

```text
Main.java --javac--> Main.class (bytecode) --JVM--> machine code
```

Điểm cốt lõi: **compile một lần, chạy trên mọi OS/CPU có JVM phù hợp**. Nhưng "write once, run anywhere" không có nghĩa là "hành vi giống nhau tuyệt đối" — GC, scheduler, filesystem, encoding, timezone vẫn khác nhau.

Các lệnh nên thuộc:

```bash
java -version
javac -version
java -XshowSettings:vm -version     # xem heap/CPU JVM nhìn thấy
jcmd <pid> VM.flags                 # flag thực tế đang chạy
jcmd <pid> VM.system_properties
```

> **Bẫy:** trong container, JVM đời cũ không đọc đúng CPU/RAM limit → tự cấu hình heap quá lớn và bị `OOMKilled`. Từ Java 10+ đã container-aware, nhưng vẫn phải đặt `-XX:MaxRAMPercentage` và limit hợp lý. Xem [§5.6](#56-java-trong-container).

## 2.2 Stack, Heap và vòng đời object

```text
Thread Stack (private)                Heap (shared)
+---------------------+               +---------------------------+
| add() frame         |               | 0x100: User{name="An"}    |
|  a = 10             |  reference    |                           |
|  b = 20             | ------------> | 0x200: Order{...}         |
|  result = 30        |               |                           |
+---------------------+               +---------------------------+
```

| Vùng | Chứa gì | Lỗi điển hình |
|---|---|---|
| Stack | local variable, tham số, return address | `StackOverflowError` (đệ quy sâu) |
| Heap | object, array | `OutOfMemoryError: Java heap space` |
| Metaspace | metadata class | `OutOfMemoryError: Metaspace` |
| Code cache | code JIT đã compile | hiếm gặp, thường do sinh code động |
| Direct memory | `ByteBuffer.allocateDirect` | `OutOfMemoryError: Direct buffer memory` |
| Thread stack | mỗi thread một vùng | nhiều thread → tốn native memory |

Điều quan trọng hơn "object nằm ở đâu" là **object sống bao lâu**:

- Phần lớn object trong request (DTO, list trung gian, JSON string) chết rất trẻ → GC young generation dọn nhanh.
- Object được giữ trong cache/static/ThreadLocal/session → sống lâu → bị promote lên old generation → nguy cơ leak.

**Escape analysis**: JIT có thể thấy object không "thoát" khỏi method và loại bỏ allocation (scalar replacement). Vì vậy đừng suy diễn hiệu năng chỉ từ việc "có `new`".

## 2.3 String và String Pool

```java
String a = "hello";              // pool
String b = "hello";              // cùng object trong pool
String c = new String("hello");  // object mới trên heap
String d = c.intern();           // trả về bản canonical trong pool

a == b        // true
a == c        // false
a.equals(c)   // true
```

Vì sao String immutable:

- an toàn khi dùng làm key trong `HashMap` (hash không đổi);
- thread-safe tự nhiên;
- an toàn bảo mật (connection string, class name, path không bị sửa sau khi kiểm tra);
- cho phép cache `hashCode`;
- cho phép String Pool.

Từ Java 9, String lưu bằng `byte[]` + cờ `coder` (Latin-1 hoặc UTF-16) — gọi là **Compact Strings**, giúp giảm ~50% bộ nhớ cho text ASCII.

```java
// Java 9+: phép + được compile thành invokedynamic + StringConcatFactory
String s = "a" + b + "c";

// Trong vòng lặp lớn thì dùng StringBuilder
StringBuilder sb = new StringBuilder();
for (Order o : orders) sb.append(o.getId()).append(',');
```

| Thao tác | Nên dùng |
|---|---|
| Nối vài chuỗi cố định | `+` (dễ đọc, compiler tối ưu) |
| Nối trong vòng lặp | `StringBuilder` |
| Nối có delimiter | `String.join`, `Collectors.joining` |
| Format có placeholder | `String.formatted` / `String.format` |
| Chuỗi nhiều dòng (SQL, JSON) | text block `"""` |

```java
String sql = """
        SELECT id, name
        FROM orders
        WHERE buyer_id = ?
        """;
```

> **Bẫy 1:** so sánh chuỗi bằng `==`. Luôn dùng `equals`, và đặt hằng số bên trái: `"SUCCESS".equals(status)`.
> **Bẫy 2:** `switch` trên String vẫn có thể `NullPointerException` nếu biến là `null`.
> **Bẫy 3:** `String.intern()` trên dữ liệu động (user input, ID) có thể làm phình Metaspace/heap pool. Chỉ intern khi tập giá trị nhỏ và lặp lại nhiều.

## 2.4 equals() và hashCode()

`Object.equals()` mặc định là so sánh reference. Khi object đại diện cho một **giá trị nghiệp vụ**, phải override theo *logical equality*.

Hợp đồng:

| Quy tắc | Ý nghĩa |
|---|---|
| Reflexive | `x.equals(x)` luôn true |
| Symmetric | `x.equals(y)` ⇔ `y.equals(x)` |
| Transitive | `x=y`, `y=z` ⇒ `x=z` |
| Consistent | gọi nhiều lần cùng kết quả (nếu state không đổi) |
| Null-safe | `x.equals(null)` = false |
| hashCode | `x.equals(y)` ⇒ `x.hashCode() == y.hashCode()` |

Điều **không** bắt buộc: cùng `hashCode` thì `equals` phải true (collision là bình thường).

```java
public final class Product {

    private final Long id;

    public Product(Long id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Product other)) return false;
        return Objects.equals(id, other.id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

Các bẫy hay gặp:

| Bẫy | Hậu quả |
|---|---|
| Mutate field tham gia `hashCode` khi object đang là key | Không tìm lại được entry trong `HashMap` |
| `@Data`/`@EqualsAndHashCode` trên JPA entity | Kéo theo quan hệ lazy → N+1, `LazyInitializationException`, hash đổi khi collection thay đổi |
| Dùng `BigDecimal.equals` để so tiền | `1.0` và `1.00` khác nhau → dùng `compareTo` |
| `equals` không nhất quán với kế thừa | Vi phạm symmetry; ưu tiên composition hoặc `final` class |
| `hashCode` dùng field mutable | Key "biến mất" khỏi map |

Với JPA entity, lựa chọn an toàn:

- dùng **business key** immutable (ví dụ `code`, `uuid`) nếu có;
- hoặc dùng `id` nhưng chỉ so sánh khi `id != null`, và cẩn thận với entity chưa persist;
- tránh đưa collection quan hệ vào `equals/hashCode`.

## 2.5 Immutable object và record

Quy tắc immutable:

1. `final class` (hoặc record).
2. Tất cả field `private final`.
3. Không setter.
4. Field mutable (List, Date, array) phải **defensive copy** cả lúc nhận và lúc trả ra.
5. Method "thay đổi" trả về object mới.

```java
public record Order(List<String> items) {

    public Order {
        items = List.copyOf(items);   // copy + unmodifiable
    }
}
```

```java
public final class Money {

    private final BigDecimal amount;
    private final String currency;

    public Money(BigDecimal amount, String currency) {
        this.amount = amount.setScale(2, RoundingMode.HALF_UP);
        this.currency = Objects.requireNonNull(currency);
    }

    public Money plus(Money other) {
        requireSameCurrency(other);
        return new Money(amount.add(other.amount), currency);
    }

    // getter trả về BigDecimal immutable nên không cần copy
}
```

Lợi ích: thread-safe, dễ test, dễ cache, dễ reasoning, an toàn khi publish giữa các thread.

**Safe publication** — một object immutable chỉ thực sự an toàn khi thread khác *nhìn thấy* nó đúng cách:

```java
// An toàn
private static final Config CONFIG = load();        // static initializer
private final List<String> items;                   // final field
private volatile Cache cache;                       // volatile
// hoặc đưa vào ConcurrentHashMap / BlockingQueue
```

Nếu object được gán vào field thường rồi thread khác đọc mà không có `volatile`/lock, thread đó có thể thấy **reference mới nhưng field còn giá trị mặc định** (do reordering).

## 2.6 record

```java
public record CreateOrderCommand(
        Long buyerId,
        Long warehouseId,
        List<OrderLine> lines
) {
    public CreateOrderCommand {
        Objects.requireNonNull(buyerId);
        if (lines == null || lines.isEmpty()) {
            throw new IllegalArgumentException("lines must not be empty");
        }
        lines = List.copyOf(lines);
    }
}
```

Record tự sinh: canonical constructor, accessor (`buyerId()`), `equals`, `hashCode`, `toString`.

| Phù hợp | Không phù hợp |
|---|---|
| DTO, Command, Query, Event | JPA entity (cần proxy, mutable state, no-arg constructor) |
| Value object (Money, Range, Coordinate) | Object cần kế thừa |
| Kết quả trả về nhiều giá trị | Object cần thay đổi tăng dần (builder pattern) |
| Key trong map | Entity có identity do DB sinh |

Record **không** tự immutable nếu chứa `List`, `Map`, `Date`, array — phải copy trong compact constructor.

## 2.7 Sealed class và pattern matching

```java
public sealed interface PaymentResult
        permits PaymentSuccess, PaymentRejected, PaymentTimeout {
}

public record PaymentSuccess(String transactionId) implements PaymentResult {
}

public record PaymentRejected(String reason) implements PaymentResult {
}

public record PaymentTimeout(String requestId) implements PaymentResult {
}

public String describe(PaymentResult result) {
    return switch (result) {                       // exhaustive, không cần default
        case PaymentSuccess s -> "OK: " + s.transactionId();
        case PaymentRejected r -> "FAIL: " + r.reason();
        case PaymentTimeout t -> "TIMEOUT: " + t.requestId();
    };
}
```

Giá trị thực tế: khi thêm subtype mới, **compiler bắt mọi chỗ switch phải xử lý** → domain state không bị bỏ sót. Đây là cách mô hình hoá state machine an toàn hơn enum + field rời.

Subtype của sealed phải `final`, `sealed`, hoặc `non-sealed`.

## 2.8 Generics

```java
public record ApiResponse<T>(T data, String message) {
}

ApiResponse<User> one = new ApiResponse<>(user, "ok");
ApiResponse<List<User>> many = new ApiResponse<>(users, "ok");
```

**Type erasure**: `List<String>` và `List<Integer>` cùng là `List` ở runtime. Hệ quả:

```java
new T()                    // không được
new List<String>[10]       // không được
x instanceof List<String>  // không được
```

**PECS** — Producer Extends, Consumer Super:

```java
public static void copy(
        List<? extends Number> source,   // chỉ đọc ra Number
        List<? super Number> target      // chỉ ghi vào Number
) {
    for (Number n : source) target.add(n);
}
```

| Khai báo | Đọc | Ghi |
|---|---|---|
| `List<Number>` | OK | OK |
| `List<? extends Number>` | OK (ra `Number`) | Không (trừ `null`) |
| `List<? super Number>` | Chỉ ra `Object` | OK |
| `List<?>` | Chỉ ra `Object` | Không |

> **Bẫy:** `List<Integer>` **không phải** subtype của `List<Number>`. Đó là lý do cần wildcard.

## 2.9 Reflection và Annotation

```java
Class<?> clazz = OrderService.class;
for (Method m : clazz.getDeclaredMethods()) {
    if (m.isAnnotationPresent(Audit.class)) {
        Audit audit = m.getAnnotation(Audit.class);
        System.out.println(m.getName() + " -> " + audit.action());
    }
}
```

Reflection là nền tảng của Spring (scan bean, inject), Jackson (map JSON), Hibernate (map entity), validation, test framework.

| Ưu | Nhược |
|---|---|
| Linh hoạt, framework-driven | chậm hơn direct call (khó inline) |
| Giảm boilerplate | lỗi chuyển từ compile-time sang runtime |
| Cho phép plugin/extension | khó refactor, khó đọc |

Annotation chỉ là **metadata**, không tự có hành vi:

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)   // SOURCE | CLASS | RUNTIME
@Documented
public @interface Audit {
    String action();
    boolean logArgs() default false;
}
```

Ai đó phải đọc annotation: AOP aspect, `BeanPostProcessor`, hoặc code scan thủ công.

Từ Java 9+, nếu cần gọi động hiệu năng cao, cân nhắc `MethodHandle`/`VarHandle` thay vì `Method.invoke`.

## 2.10 Exception design

| Loại | Kiểm tra | Ví dụ | Khi nào dùng |
|---|---|---|---|
| Checked | compile-time | `IOException`, `SQLException` | lỗi caller có thể xử lý/phục hồi |
| Unchecked | runtime | `IllegalArgumentException`, `NullPointerException` | lỗi lập trình / business rule |
| Error | runtime | `OutOfMemoryError` | không nên catch |

Trong Spring backend, business exception nên là **unchecked** để rollback tự nhiên và không làm bẩn signature.

```java
public class InsufficientStockException extends RuntimeException {

    private final Long variantId;

    public InsufficientStockException(Long variantId, int available, int required) {
        super("Insufficient stock: variantId=%d, available=%d, required=%d"
                .formatted(variantId, available, required));
        this.variantId = variantId;
    }

    public Long getVariantId() {
        return variantId;
    }
}
```

Nguyên tắc:

1. **Không nuốt exception** — `catch (Exception e) {}` làm mất stack trace, mất metric, transaction có thể tiếp tục sai.
2. **Log một lần ở boundary** (filter/`@ControllerAdvice`), không log rồi ném tiếp ở mọi tầng.
3. **Giữ context** trong message: id, trạng thái, giá trị kỳ vọng.
4. **Không dùng exception cho luồng bình thường** — chi phí tạo stack trace không nhỏ.
5. Dùng `try-with-resources` cho mọi resource.
6. Khi wrap, giữ nguyên cause: `throw new PaymentException("...", e)`.
7. Có **error code** ổn định cho client, không để client parse message.

```java
try (var in = Files.newInputStream(path)) {
    // ...
} catch (IOException e) {
    throw new StorageException("Cannot read " + path, e);
}
```

## 2.11 Java 8 → 25: cheat sheet

| Tính năng | Version | Ghi chú |
|---|---|---|
| Lambda, Stream, `Optional`, default method | 8 | nền tảng style hiện đại |
| `var` (local type inference) | 10 | chỉ dùng khi type hiển nhiên |
| `List.of`, `Map.of`, `Set.of` | 9 | immutable, không chứa `null` |
| Text block `"""` | 15 | SQL/JSON dễ đọc |
| `instanceof` pattern | 16 | `if (o instanceof User u)` |
| Record | 16 | DTO/value object |
| Sealed class/interface | 17 | domain state đóng |
| Pattern matching cho `switch` | 21 | exhaustive với sealed |
| `switch` expression `->` | 14 | không fall-through |
| `Stream.toList()` | 16 | trả list immutable |
| `Optional.isEmpty()` | 11 | đọc dễ hơn `!isPresent()` |
| `String.isBlank/strip/repeat/lines` | 11 | thay cho thư viện ngoài |
| Virtual thread | 21 | I/O-bound, không phải CPU-bound |
| Sequenced Collections | 21 | `getFirst/getLast/reversed` |
| `HttpClient` | 11 | thay `HttpURLConnection` |
| Biến/pattern không tên `_` | 22 | `catch (Exception _)`, `case Point(var x, _)` |
| Foreign Function & Memory API | 22 | gọi native code, thay dần JNI |
| Stream Gatherers (`stream.gather(...)`) | 24 | toán tử trung gian tự định nghĩa: window, fold, giới hạn concurrency |
| `synchronized` không còn pin virtual thread (JEP 491) | 24 | dùng virtual thread an toàn hơn với code cũ |
| Security Manager bị vô hiệu hoá vĩnh viễn | 24 | thư viện cũ gọi `System.setSecurityManager` sẽ lỗi |
| `ScopedValue` | 25 | thay `ThreadLocal` cho context bất biến |
| Thân constructor linh hoạt (lệnh trước `super(...)`) | 25 | validate tham số trước khi gọi constructor cha |
| `import module java.base;` | 25 | import cả module, tiện cho script/prototype |
| File nguồn gọn + `void main()` không cần class | 25 | viết script Java, dạy học |
| Compact object headers (`-XX:+UseCompactObjectHeaders`) | 25 | header object 12 → 8 byte, giảm heap ~10–20% với nhiều object nhỏ |

> **LTS cần biết:** 8, 11, 17, 21, **25** (tháng 9/2025). Dự án mới nên chọn 21 hoặc 25. `StructuredTaskScope` ở JDK 25 vẫn là **preview** — chưa nên dùng cho production.

```java
// Java 21 style
record Point(int x, int y) {}

String kind = switch (shape) {
    case Circle c -> "circle:" + c.radius();
    case Square s -> "square:" + s.side();
};

List<String> names = users.stream()
        .filter(User::active)
        .map(User::name)
        .toList();                 // immutable
```

```java
// Java 22–25 style
try {
    Integer.parseInt(input);
} catch (NumberFormatException _) {       // không cần đặt tên biến không dùng
    return Optional.empty();
}

// Stream Gatherers (JDK 24): gom thành từng lô 100 phần tử
List<List<Order>> batches = orders.stream()
        .gather(Gatherers.windowFixed(100))
        .toList();

// Flexible constructor bodies (JDK 25): validate trước super(...)
class PositiveAmount extends Amount {
    PositiveAmount(BigDecimal value) {
        if (value.signum() <= 0) throw new IllegalArgumentException("amount must be > 0");
        super(value);
    }
}
```

## 2.12 BigDecimal và tiền

```java
BigDecimal a = new BigDecimal("0.1");
BigDecimal b = new BigDecimal("0.2");
a.add(b);                          // 0.3 chính xác

0.1 + 0.2                          // 0.30000000000000004 (double)
```

Quy tắc:

1. **Không dùng `double`/`float` cho tiền.**
2. Tạo từ `String` hoặc `BigDecimal.valueOf(...)`, không `new BigDecimal(0.1)`.
3. `equals` so cả scale → dùng `compareTo` để so giá trị.
4. Phép chia phải có scale + `RoundingMode`, nếu không sẽ `ArithmeticException` với số vô hạn tuần hoàn.
5. Thống nhất một `RoundingMode` toàn hệ thống (thường `HALF_UP` cho VND, `HALF_EVEN` cho tài chính quốc tế).
6. Lưu DB bằng `NUMERIC(19,4)` hoặc số nguyên minor unit (`long` cents) — tùy domain.

```java
BigDecimal total = price.multiply(BigDecimal.valueOf(qty))
        .setScale(2, RoundingMode.HALF_UP);

BigDecimal unit = total.divide(BigDecimal.valueOf(3), 2, RoundingMode.HALF_UP);

boolean same = a.compareTo(b) == 0;
```

> **Production:** sai số làm tròn tích lũy qua nhiều bước (thuế, chiết khấu, chia đơn) là nguồn lệch sổ rất khó tìm. Hãy chốt **thời điểm làm tròn** và ghi rõ trong domain.

## 2.13 Date/Time API

| Type | Dùng cho | Ví dụ |
|---|---|---|
| `Instant` | thời điểm tuyệt đối (UTC) | `created_at`, log, event time |
| `LocalDate` | ngày nghiệp vụ | ngày giao hàng, sinh nhật |
| `LocalTime` | giờ trong ngày | giờ mở cửa |
| `LocalDateTime` | ngày + giờ **không có timezone** | giờ hẹn theo địa phương |
| `ZonedDateTime` | ngày giờ + zone | hiển thị cho user |
| `OffsetDateTime` | ngày giờ + offset | trao đổi với hệ thống khác |
| `Duration` | khoảng thời gian theo giây | timeout, TTL |
| `Period` | khoảng theo ngày/tháng/năm | "3 tháng" |

```java
Instant now = clock.instant();                 // inject Clock để test
ZonedDateTime local = now.atZone(ZoneId.of("Asia/Ho_Chi_Minh"));
```

Quy tắc:

- Lưu DB dùng `TIMESTAMPTZ` + `Instant` (hoặc `OffsetDateTime`).
- Không dùng `LocalDateTime` cho **thời điểm** vì mất timezone → bug khi server/user khác múi giờ.
- Luôn inject `Clock` thay vì `Instant.now()` trong logic cần test.
- Cẩn thận DST: có ngày 23h hoặc 25h; `LocalDateTime` + zone có thể không tồn tại hoặc lặp.
- So sánh thời gian bằng `isBefore/isAfter`, không dùng `equals` cho `ZonedDateTime` khác zone.

## 2.14 Optional và Stream — dùng đúng chỗ

`Optional` sinh ra cho **return type** của method có thể không có kết quả.

| Nên | Không nên |
|---|---|
| `Optional<User> findById(Long id)` | field `Optional<String> phone` |
| `orElseThrow(...)` | tham số method `Optional<...>` |
| `map/flatMap/filter` | `Optional<List<T>>` (dùng list rỗng) |
| `ifPresentOrElse` | `optional.get()` không kiểm tra |

```java
User user = repository.findById(id)
        .orElseThrow(() -> new UserNotFoundException(id));

String city = repository.findById(id)
        .map(User::address)
        .map(Address::city)
        .orElse("unknown");
```

`orElse` vs `orElseGet`:

```java
user.orElse(loadDefault());     // luôn gọi loadDefault() — eager
user.orElseGet(this::loadDefault); // chỉ gọi khi empty — lazy
```

Stream — các bẫy:

```java
// 1. Stream chỉ dùng một lần
Stream<String> s = list.stream();
s.count();
s.forEach(System.out::println);   // IllegalStateException

// 2. toMap nổ khi key trùng
Map<Long, Order> map = orders.stream()
        .collect(Collectors.toMap(Order::id, o -> o));       // duplicate -> exception
// fix:
.collect(Collectors.toMap(Order::id, o -> o, (a, b) -> b));

// 3. parallel stream chỉ hợp lý khi CPU-bound, dữ liệu lớn, không shared state
orders.parallelStream().forEach(this::updateDb);  // SAI: I/O + shared state

// 4. đừng lạm dụng peek để mutate
list.stream().peek(x -> x.setDone(true)).toList();  // side effect, dễ sai

// 5. file/stream cần đóng
try (Stream<String> lines = Files.lines(path)) {
    lines.forEach(this::handle);
}
```

> **Quy tắc:** Stream cho **biến đổi dữ liệu**, vòng lặp cho **side effect có kiểm soát** (gọi DB, gửi message). Đừng ép mọi thứ thành stream.

## 2.15 JSON / Jackson

```java
ObjectMapper mapper = JsonMapper.builder()
        .addModule(new JavaTimeModule())
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
        .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
        .build();
```

`ObjectMapper` **thread-safe** sau khi cấu hình xong → tạo một instance dùng chung, không `new` mỗi request.

Bẫy thường gặp:

| Bẫy | Hậu quả | Cách xử lý |
|---|---|---|
| Serialize thẳng JPA entity | lazy load, vòng lặp JSON, lộ field nội bộ | dùng DTO/record |
| Quan hệ 2 chiều | `StackOverflowError` | `@JsonIgnore` một phía hoặc DTO |
| `FAIL_ON_UNKNOWN_PROPERTIES` bật | client gửi field mới → 400 | tắt nếu API hướng mở rộng |
| Không có `JavaTimeModule` | không (de)serialize được `Instant` | thêm module, chọn format ISO-8601 |
| `@JsonTypeInfo` + default typing | lỗ hổng deserialization | tránh bật polymorphic typing tùy tiện |
| Field `null` bị bỏ qua | client hiểu nhầm | `@JsonInclude(NON_NULL)` có chủ đích |

---

# 3. Collection Framework

## 3.1 Bảng độ phức tạp tổng hợp

| Collection | get | add | remove | contains | Ghi chú |
|---|---|---|---|---|---|
| `ArrayList` | O(1) | amortized O(1) cuối, O(n) giữa | O(n) | O(n) | mặc định cho list |
| `LinkedList` | O(n) | O(1) nếu có node | O(1) nếu có node | O(n) | hiếm khi nên dùng |
| `ArrayDeque` | O(1) hai đầu | O(1) hai đầu | O(1) hai đầu | O(n) | thay `Stack`/`LinkedList` |
| `HashMap` | O(1) TB | O(1) TB | O(1) TB | O(1) TB | worst O(log n) khi treeify |
| `LinkedHashMap` | O(1) | O(1) | O(1) | O(1) | giữ order, làm LRU |
| `TreeMap` | O(log n) | O(log n) | O(log n) | O(log n) | sorted, range query |
| `HashSet` | - | O(1) TB | O(1) TB | O(1) TB | dựa trên HashMap |
| `TreeSet` | - | O(log n) | O(log n) | O(log n) | sorted set |
| `ConcurrentHashMap` | O(1) TB | O(1) TB | O(1) TB | O(1) TB | thread-safe |
| `CopyOnWriteArrayList` | O(1) | O(n) | O(n) | O(n) | read-heavy, write-rare |

## 3.2 ArrayList

```text
elementData: [A][B][C][ ][ ]   size=3, capacity=5
add(D) -> [A][B][C][D][ ]
add(E) -> đầy -> cấp array mới (1.5x) + copy
```

- Capacity mặc định 10 (lazy, cấp ở lần add đầu).
- Tăng trưởng ~1.5 lần → chi phí copy được amortize.
- Biết trước số phần tử lớn: `new ArrayList<>(expectedSize)` để giảm resize.

> **Production:** `findAll()` trả 100k row rồi map sang DTO là con đường nhanh nhất tới `OutOfMemoryError`. Dùng pagination, projection, streaming/cursor, hoặc batch processing.

## 3.3 LinkedList và ArrayDeque

`LinkedList` là doubly linked list: mỗi node giữ `prev`, `value`, `next` → tốn bộ nhớ hơn ArrayList, cache locality kém, `get(i)` phải traverse.

Trong thực tế Java backend:

- **Hàng đợi/stack** → `ArrayDeque` (nhanh hơn, ít bộ nhớ hơn).
- **List** → `ArrayList`.
- `LinkedList` gần như chỉ còn trong đề bài phỏng vấn và một số trường hợp remove giữa danh sách đã có iterator.

## 3.4 HashMap — cơ chế bên trong

> **Nói cách khác:** HashMap giống một tủ có nhiều ngăn. `hashCode` quyết định món đồ vào ngăn nào; nếu hai món rơi cùng ngăn, chúng xếp thành chồng và `equals` được dùng để tìm đúng món. Ngăn quá đông thì HashMap chuyển chồng đó thành cây đỏ-đen để tìm nhanh hơn.

```text
key
 |
 v
hashCode()
 |
 v
h ^ (h >>> 16)          // spread: trộn bit cao xuống thấp
 |
 v
index = (n - 1) & hash  // n là capacity (lũy thừa 2)
 |
 v
bucket
 |
 +--> so sánh hash
 +--> equals()
```

Các con số cần nhớ:

| Tham số | Giá trị | Ý nghĩa |
|---|---|---|
| capacity mặc định | 16 | luôn là lũy thừa của 2 |
| load factor | 0.75 | cân bằng giữa bộ nhớ và collision |
| threshold | capacity × loadFactor | vượt ngưỡng → resize ×2 |
| treeify threshold | 8 | bucket dài ≥ 8 → chuyển red-black tree |
| untreeify threshold | 6 | tree nhỏ lại → về list |
| min treeify capacity | 64 | capacity nhỏ hơn thì resize thay vì treeify |

Resize: capacity ×2, các entry được chia lại thành hai nhóm `lo`/`hi` theo bit mới — không tính lại hash.

> **Bẫy:** đặt `initialCapacity` sai. Nếu biết sẽ chứa 1000 entry: `new HashMap<>((int) (1000 / 0.75f) + 1)`.

## 3.5 TreeMap, LinkedHashMap, EnumMap, EnumSet

**TreeMap**: red-black tree, key phải `Comparable` hoặc truyền `Comparator`. Dùng cho range query, `floorKey`, `ceilingKey`, `firstKey`, `lastKey`.

**LinkedHashMap**: giữ insertion order; nếu constructor `accessOrder=true` thì giữ **access order** → nền tảng cho LRU đơn giản.

```java
Map<String, String> lru = new LinkedHashMap<>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, String> eldest) {
        return size() > 100;
    }
};
```

**EnumMap/EnumSet**: cực nhanh và ít bộ nhớ vì dùng mảng/bitmap theo ordinal. Nếu key là enum, luôn ưu tiên hai loại này.

## 3.6 ConcurrentHashMap

```java
private final Map<Long, Stock> cache = new ConcurrentHashMap<>();
```

Đặc điểm:

- Không cho `null` key/value.
- Đọc gần như không lock; ghi lock ở mức bin (CAS + `synchronized` trên head node).
- Iterator là **weakly consistent** — không ném `ConcurrentModificationException`, có thể thấy hoặc không thấy update đồng thời.
- `size()` là ước lượng (dùng `CounterCells`), không nên dùng làm logic chính xác.

Các thao tác **compound** phải dùng API atomic:

```java
// SAI
if (!map.containsKey(key)) map.put(key, load());

// ĐÚNG
map.computeIfAbsent(key, this::load);
map.computeIfPresent(key, (k, v) -> v + 1);
map.merge(key, 1, Integer::sum);
map.putIfAbsent(key, value);
```

> **Bẫy:** function trong `computeIfAbsent` chạy **bên trong lock của bin**. Nếu nó gọi network/DB chậm, toàn bộ bin bị block. Và tuyệt đối không mutate cùng map bên trong function (có thể deadlock hoặc `IllegalStateException`).

## 3.7 CopyOnWriteArrayList

Mỗi lần write, toàn bộ array được copy. Phù hợp:

- listener registry;
- danh sách cấu hình ít đổi;
- observer list.

Không phù hợp: write thường xuyên, list lớn.

## 3.8 Immutable collections

```java
List<String> a = List.of("x", "y");          // immutable, không null
List<String> b = List.copyOf(mutableList);   // copy
Map<String, Integer> c = Map.of("a", 1);
```

`Collectors.toUnmodifiableList()` / `Stream.toList()` cho kết quả immutable. Đừng trả collection nội bộ ra ngoài mà không copy/unmodifiable — caller có thể mutate state của bạn.

## 3.9 Chọn collection nào?

| Nhu cầu | Chọn |
|---|---|
| Danh sách thông thường | `ArrayList` |
| Queue/Stack | `ArrayDeque` |
| Map thường | `HashMap` |
| Map cần sorted/range | `TreeMap` |
| Map cần giữ thứ tự hoặc LRU | `LinkedHashMap` |
| Key là enum | `EnumMap` / `EnumSet` |
| Map đa luồng | `ConcurrentHashMap` |
| List đa luồng, đọc nhiều | `CopyOnWriteArrayList` |
| Dữ liệu bất biến | `List.of` / `Map.of` / `List.copyOf` |
| Cache có giới hạn + TTL | Caffeine (không tự viết) |

---

# 4. Concurrency và Multithreading

## 4.1 Process, thread, virtual thread

```text
JVM Process
 |
 +-- main
 +-- GC threads
 +-- Tomcat worker threads
 +-- scheduler
 +-- Kafka consumer threads
 +-- async executor
```

| Loại | Ánh xạ | Chi phí | Phù hợp |
|---|---|---|---|
| Platform thread | 1:1 OS thread | ~0.5–1MB stack | CPU-bound, số lượng vừa |
| Virtual thread | M:N, JVM scheduler | rất nhẹ | I/O-bound, số lượng lớn |

## 4.2 Race condition và Java Memory Model

> **Nói cách khác:** mỗi thread có thể có "bản sao" dữ liệu riêng trong CPU cache. Không có quy tắc đồng bộ, thread B có thể không thấy thay đổi của A, hoặc thấy sai thứ tự. `volatile`/`synchronized` là cách bắt các bản sao đồng bộ lại.

```java
public class StockCounter {
    private int stock = 10;

    public void decrease() {
        stock--;      // read -> modify -> write, không atomic
    }
}
```

Hai thread cùng đọc 10, cùng ghi 9 → mất một lần giảm (**lost update**).

Nhưng race condition không chỉ là "đọc ghi đè". JMM cho phép compiler/CPU **reorder** và **cache** giá trị, miễn là trong cùng thread kết quả không đổi. Vì vậy cần quan hệ **happens-before**:

| Quan hệ | Ý nghĩa |
|---|---|
| Program order | trong một thread, lệnh trước happens-before lệnh sau |
| Monitor lock | `unlock` happens-before `lock` tiếp theo trên cùng monitor |
| `volatile` | ghi volatile happens-before đọc volatile cùng biến |
| Thread start | `t.start()` happens-before mọi thứ trong `t` |
| Thread join | mọi thứ trong `t` happens-before `t.join()` trả về |
| Transitivity | a→b, b→c ⇒ a→c |

Hệ quả thực tế:

```java
// Có thể loop mãi mãi nếu thiếu volatile
private boolean running = true;

while (running) { ... }
```

```java
// Double-checked locking: thiếu volatile là sai
private static volatile Config instance;

public static Config get() {
    if (instance == null) {
        synchronized (Config.class) {
            if (instance == null) instance = new Config();
        }
    }
    return instance;
}
```

> **Ghi nhớ:** `volatile` = visibility + ordering, **không** phải mutual exclusion. `synchronized` = mutual exclusion + visibility.

## 4.3 synchronized

```java
public synchronized void decrease() {
    stock--;
}
// tương đương
public void decrease() {
    synchronized (this) { stock--; }
}
```

- Reentrant: cùng thread vào lại được.
- `static synchronized` lock trên `Class` object.
- Không thể interrupt một thread đang chờ monitor.
- Từ Java 15+, biased locking đã bị loại bỏ; lock đi qua thin lock → inflated monitor.

Giữ critical section **ngắn**. Không gọi I/O, không gọi callback, không publish event bên trong lock.

## 4.4 volatile

```java
private volatile boolean running = true;
```

Đảm bảo thread khác thấy giá trị mới nhất và ngăn reorder quanh truy cập.

Không dùng cho:

```java
volatile int count;
count++;             // vẫn race
```

## 4.5 Atomic, CAS và LongAdder

```java
private final AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
```

CAS (Compare-And-Swap):

```text
expect = 10, new = 11
nếu current == expect -> ghi new
nếu không -> retry
```

| Vấn đề | Ghi chú |
|---|---|
| ABA | dùng `AtomicStampedReference` nếu cần |
| Contention cao | CAS retry nhiều → cân nhắc `LongAdder` |
| Nhiều biến liên quan | một `AtomicInteger` không đủ → lock hoặc immutable snapshot |

`LongAdder` phân tán counter ra nhiều cell, tổng hợp khi đọc → throughput cao khi ghi nhiều, nhưng `sum()` không phải snapshot tuyệt đối.

## 4.6 Lock nâng cao

```java
private final Lock lock = new ReentrantLock();

public void process() {
    lock.lock();
    try {
        doBusiness();
    } finally {
        lock.unlock();
    }
}
```

| Tính năng | `synchronized` | `ReentrantLock` |
|---|---|---|
| Mutual exclusion | có | có |
| Reentrant | có | có |
| `tryLock` / timeout | không | có |
| Interruptible | không | có (`lockInterruptibly`) |
| Fairness | không | có (chậm hơn) |
| Nhiều `Condition` | không | có |
| Đơn giản, ít lỗi | có | cần `finally` |

`ReadWriteLock` cho phép nhiều reader song song; `StampedLock` có optimistic read nhưng **không reentrant** và không hỗ trợ `Condition`.

## 4.7 Deadlock, livelock, starvation

Bốn điều kiện deadlock: mutual exclusion, hold-and-wait, no preemption, circular wait.

```java
// Thread A: lock1 -> lock2
// Thread B: lock2 -> lock1
```

Cách phòng:

1. **Thứ tự lock toàn cục** (lock theo id tăng dần).
2. `tryLock(timeout)` thay vì chờ vô hạn.
3. Giảm số lock lồng nhau.
4. Dùng một lock duy nhất cho nhóm tài nguyên nhỏ.
5. Phát hiện bằng `jstack` / `jcmd Thread.print` — JVM in "Found one Java-level deadlock".

Livelock: các thread vẫn chạy nhưng liên tục retry/backoff mà không tiến. Starvation: một thread không bao giờ giành được tài nguyên (fairness, priority).

## 4.8 Thread pool

> **Nói cách khác:** pool là một nhóm nhân viên cố định + một hàng đợi việc. Việc mới vào: còn nhân viên rảnh thì giao; không thì xếp hàng; hàng đầy mới thuê thêm (max); thuê không được thì từ chối.

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
        8,                                  // core
        16,                                 // max
        60, TimeUnit.SECONDS,               // keepAlive
        new ArrayBlockingQueue<>(200),      // bounded queue
        new CustomThreadFactory("order-"),
        new ThreadPoolExecutor.CallerRunsPolicy()
);
```

**Thứ tự xử lý task (rất hay bị hiểu sai):**

```text
submit
  |
  +-- active < core ? --> tạo thread mới
  |
  +-- queue còn chỗ ? --> vào queue
  |
  +-- active < max ? --> tạo thread mới
  |
  +-- reject
```

Hệ quả: nếu dùng `LinkedBlockingQueue` không giới hạn, `maximumPoolSize` **gần như không bao giờ được dùng** vì task luôn vào queue trước.

| Rejection policy | Hành vi |
|---|---|
| `AbortPolicy` | ném `RejectedExecutionException` (mặc định) |
| `CallerRunsPolicy` | thread gọi tự chạy task → backpressure |
| `DiscardPolicy` | bỏ im lặng (nguy hiểm) |
| `DiscardOldestPolicy` | bỏ task cũ nhất |

**Sizing** (Brian Goetz):

```text
CPU-bound:  N + 1
I/O-bound:  N * (1 + W/C)
            N = số core, W = thời gian chờ, C = thời gian tính toán
```

Ví dụ: 8 core, task mất 100ms trong đó 90ms chờ DB → `8 * (1 + 90/10) = 80` thread. Nhưng phải kiểm tra downstream (DB pool!) có chịu nổi không.

**Little's Law**: `L = λ × W` (số request đồng thời = throughput × latency). Nếu muốn 500 req/s với p99 200ms → cần ~100 request đang xử lý đồng thời. Đây là cách kiểm tra pool size có hợp lý không.

Luôn:

- đặt tên thread (`ThreadFactory`);
- đặt `UncaughtExceptionHandler`;
- shutdown có kiểm soát;
- monitor `activeCount`, `queue.size()`, `completedTaskCount`, rejected count.

```java
pool.shutdown();
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
    pool.shutdownNow();
}
```

## 4.9 CompletableFuture

```java
CompletableFuture<User> userF = CompletableFuture.supplyAsync(
        () -> userClient.get(id), ioExecutor);
CompletableFuture<Order> orderF = CompletableFuture.supplyAsync(
        () -> orderClient.get(id), ioExecutor);

OrderDetail detail = userF.thenCombine(orderF, OrderDetail::new).join();
```

| API | Ý nghĩa |
|---|---|
| `supplyAsync` / `runAsync` | chạy async, trả giá trị / không |
| `thenApply` | biến đổi giá trị (đồng bộ, cùng thread hoàn thành) |
| `thenCompose` | flatMap future lồng future |
| `thenCombine` | gộp hai future độc lập |
| `thenAccept` | consume, trả `Void` |
| `exceptionally` | fallback khi lỗi |
| `handle` | xử lý cả success và failure |
| `whenComplete` | quan sát, không đổi kết quả |
| `allOf` / `anyOf` | gộp nhiều future |
| `orTimeout` | hoàn thành exceptionally sau timeout |
| `completeOnTimeout` | trả giá trị mặc định sau timeout |

Bẫy:

1. **Quên executor** → dùng `ForkJoinPool.commonPool()`; blocking I/O ở đây có thể làm đói toàn bộ app.
2. **Nuốt exception**: nếu không gọi `join/get/handle`, lỗi biến mất.
3. `orTimeout` **không cancel** công việc bên dưới — task vẫn chạy và giữ tài nguyên.
4. `join()` ném `CompletionException`, `get()` ném `ExecutionException` — unwrap cause khi log.
5. MDC/security context **không tự lan** sang thread khác.
6. `allOf(...).join()` chỉ trả `Void`; phải tự lấy kết quả từ từng future.
7. Đừng lạm dụng async cho tác vụ rất nhanh — overhead lớn hơn lợi ích.

## 4.10 Virtual thread

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 10_000)
            .forEach(i -> executor.submit(() -> callRemoteApi(i)));
}
```

- Phù hợp: HTTP call, DB call, file I/O, chờ network.
- Không tăng tốc CPU-bound; 10k virtual thread không biến 8 core thành 10k core.
- **Không pool virtual thread** — tạo mới rẻ, pool chỉ làm mất lợi ích.
- Giới hạn concurrency bằng `Semaphore` nếu downstream yếu.
- Trước JDK 24, `synchronized` có thể **pin** virtual thread lên carrier (không unmount khi block). JDK 24+ (JEP 491) đã xử lý phần lớn trường hợp này; native/JNI frame vẫn pin.
- `ThreadLocal` vẫn hoạt động nhưng tốn bộ nhớ khi có hàng triệu thread → cân nhắc `ScopedValue` (finalized JDK 25) hoặc truyền context tường minh.
- `StructuredTaskScope` (preview) giúp nhóm task con, hủy lan truyền, join có kiểm soát — đáng theo dõi khi lên production.

> **Bẫy:** dùng virtual thread cho tác vụ có `ThreadLocal` nặng, hoặc cho code giữ lock lâu. Lợi ích biến mất và có thể tệ hơn platform thread.

## 4.11 Công cụ phối hợp

| Công cụ | Dùng khi |
|---|---|
| `CountDownLatch` | chờ N sự kiện xong (một lần) |
| `CyclicBarrier` | N thread gặp nhau tại một điểm (lặp lại) |
| `Semaphore` | giới hạn số thread được vào tài nguyên |
| `BlockingQueue` | producer–consumer |
| `Phaser` | barrier nhiều pha linh hoạt |
| `Exchanger` | hai thread trao đổi dữ liệu |

```java
Semaphore permits = new Semaphore(50);   // tối đa 50 call đồng thời

void call() throws InterruptedException {
    permits.acquire();
    try {
        httpClient.call();
    } finally {
        permits.release();
    }
}
```

## 4.12 ThreadLocal

```java
private static final ThreadLocal<String> TRACE_ID = new ThreadLocal<>();

try {
    TRACE_ID.set(traceId);
    process();
} finally {
    TRACE_ID.remove();       // BẮT BUỘC
}
```

Vì sao phải `remove()`:

- Thread pool **tái sử dụng** thread → request sau thấy traceId cũ (rò rỉ dữ liệu, log sai).
- `ThreadLocalMap` giữ value bằng strong reference; key là weak reference → value có thể bị giữ mãi nếu không remove → memory leak.
- Với virtual thread, mỗi thread có ThreadLocal riêng → hàng triệu bản copy.

Trong Spring, MDC dùng ThreadLocal bên dưới. Khi chuyển sang `@Async`, executor, hay Kafka consumer thread, phải propagate thủ công (`TaskDecorator`, filter, hoặc thư viện như Micrometer Tracing).

## 4.13 Checklist concurrency

- [ ] Shared mutable state đã được xác định chưa?
- [ ] Có cần thread-safe thật không, hay có thể dùng immutable?
- [ ] Critical section có ngắn không? Có I/O bên trong không?
- [ ] Lock có thứ tự nhất quán không?
- [ ] Thread pool có bounded queue không?
- [ ] Có timeout cho mọi thao tác chờ không?
- [ ] Có monitor queue size / rejected / active thread không?
- [ ] Context (trace, security) có lan sang thread khác không?
- [ ] `ThreadLocal` có được remove trong `finally` không?
- [ ] Shutdown có graceful không?

---

# 5. JVM và Performance

## 5.1 Cấu trúc bộ nhớ

```text
+--------------------------------------------------+
|                    JVM Process                   |
+--------------------------------------------------+
| Heap (shared)                                    |
|   Young: Eden | Survivor S0 | Survivor S1        |
|   Old (Tenured)                                  |
+--------------------------------------------------+
| Metaspace (class metadata)                       |
+--------------------------------------------------+
| Code Cache (JIT)                                 |
+--------------------------------------------------+
| Thread Stack x N                                 |
+--------------------------------------------------+
| Direct Memory / Native Memory                    |
+--------------------------------------------------+
```

| Vùng | Điều chỉnh bằng | Triệu chứng khi sai |
|---|---|---|
| Heap | `-Xms`, `-Xmx`, `-XX:MaxRAMPercentage` | `OutOfMemoryError: Java heap space` |
| Metaspace | `-XX:MaxMetaspaceSize` | `OutOfMemoryError: Metaspace` |
| Thread stack | `-Xss` | `StackOverflowError`, native OOM |
| Direct memory | `-XX:MaxDirectMemorySize` | `OutOfMemoryError: Direct buffer memory` |
| Code cache | `-XX:ReservedCodeCacheSize` | JIT ngừng compile, chậm dần |

## 5.2 Garbage Collection

> **Nói cách khác:** GC đi từ những "gốc" (biến local, static, thread) men theo các reference. Object nào không có đường đi từ gốc thì bị coi là rác. Có chu trình nhưng không nối với gốc vẫn bị dọn.

GC tìm object **không còn reachable** từ GC Roots:

- local variable trong thread đang chạy;
- static field;
- JNI reference;
- monitor đang giữ;
- thread object.

Các GC phổ biến:

| GC | Đặc điểm | Phù hợp |
|---|---|---|
| Serial | single thread, đơn giản | container nhỏ, batch nhỏ |
| Parallel | nhiều thread, throughput cao | batch, ưu tiên throughput |
| G1 | region-based, dự đoán pause | mặc định từ Java 9, cân bằng |
| ZGC | pause < 1ms, heap lớn | service latency-sensitive, heap lớn |
| Shenandoah | pause thấp, concurrent | tương tự ZGC |

G1 chia heap thành nhiều region; object lớn hơn 50% region là **humongous object** (thường là array/byte[] lớn) → dễ gây fragmentation và full GC.

Log GC nên bật ở production:

```bash
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=50m
```

Cần nhìn: tần suất young GC, thời gian pause, tỉ lệ object được promote, full GC có xảy ra không, heap sau GC có giảm không.

> **Production:** heap tăng dần sau mỗi full GC = dấu hiệu leak, không phải "cần tăng heap". Tăng heap chỉ mua thêm thời gian.

## 5.3 JIT compiler

```text
bytecode -> interpreter -> method "hot" -> C1 (nhanh, ít optimize)
                                      -> C2 (chậm compile, optimize mạnh)
```

Các tối ưu: inlining, dead code elimination, escape analysis, loop unrolling, intrinsics.

Hệ quả:

- Java có **warm-up**; benchmark một lần bằng `System.nanoTime()` là vô nghĩa.
- Microbenchmark phải dùng **JMH**.
- Deoptimization có thể xảy ra khi giả định của JIT sai (hiếm nhưng có).
- Code chạy 1 lần (startup, batch nhỏ) có thể chậm hơn kỳ vọng.

## 5.4 JVM flags quan trọng

| Flag | Ý nghĩa |
|---|---|
| `-Xms` = `-Xmx` | tránh resize heap, ổn định hơn ở server |
| `-XX:MaxRAMPercentage=75` | dùng % RAM container (khuyến nghị) |
| `-XX:+UseG1GC` | mặc định, cân bằng |
| `-XX:+UseZGC` | latency thấp |
| `-XX:MaxGCPauseMillis=200` | mục tiêu pause của G1 |
| `-XX:+HeapDumpOnOutOfMemoryError` | dump khi OOM |
| `-XX:HeapDumpPath=/dumps` | nơi ghi dump |
| `-XX:+ExitOnOutOfMemoryError` | thoát thay vì chạy trong trạng thái hỏng |
| `-XX:NativeMemoryTracking=summary` | theo dõi native memory |
| `-XX:ActiveProcessorCount=4` | override số CPU JVM thấy |
| `-XX:+UseContainerSupport` | mặc định từ Java 10+ |
| `-Dfile.encoding=UTF-8` | tránh lỗi encoding |
| `-XX:+UseStringDeduplication` | giảm trùng lặp String (chỉ G1) |

## 5.5 Công cụ chẩn đoán

| Công cụ | Dùng để |
|---|---|
| `jps` | liệt kê JVM process |
| `jcmd <pid> VM.version` | thông tin JVM |
| `jcmd <pid> GC.heap_info` | tình trạng heap |
| `jcmd <pid> GC.class_histogram` | object nào nhiều nhất |
| `jcmd <pid> GC.heap_dump file.hprof` | heap dump |
| `jcmd <pid> Thread.print` | thread dump |
| `jcmd <pid> JFR.start duration=60s filename=rec.jfr` | flight recording |
| `jstat -gcutil <pid> 1000` | GC theo thời gian |
| `jstack <pid>` | thread dump |
| `jmap -histo:live <pid>` | histogram |
| `jinfo -flags <pid>` | flag hiện tại |
| async-profiler | CPU/alloc/lock/wall profile, không safepoint bias |
| Eclipse MAT | phân tích heap dump |
| JFR + JDK Mission Control | recording + phân tích |

**Đọc thread dump** — nhìn trạng thái:

| Trạng thái | Nghĩa |
|---|---|
| `RUNNABLE` | đang chạy hoặc đang chờ I/O native (socket read cũng RUNNABLE) |
| `BLOCKED` | chờ monitor lock |
| `WAITING` | chờ vô hạn (`wait`, `join`, `park`) |
| `TIMED_WAITING` | chờ có timeout (`sleep`, `await(timeout)`) |

Mẫu hình thường gặp:

- Nhiều thread `BLOCKED` trên cùng một monitor → lock contention.
- Nhiều thread `WAITING` ở `HikariPool.getConnection` → connection pool cạn.
- Nhiều thread `RUNNABLE` trong `socketRead0` → downstream chậm.
- Thread pool toàn `WAITING` trên queue → không có task, không phải vấn đề.

## 5.6 Java trong container

```text
Container limit: 1Gi
  |
  +-- Heap (Xmx)             ~ 70-75%
  +-- Metaspace              ~ 100-200MB
  +-- Thread stacks          N * 1MB
  +-- Direct buffers         tùy app
  +-- Code cache             ~ 100MB
  +-- Native/GC structures   ~ 100MB+
```

Đặt `-Xmx` = limit là **sai điển hình** → container bị `OOMKilled` dù Java chưa ném `OutOfMemoryError` (vì JVM dùng native memory ngoài heap).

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

Kiểm tra JVM nhìn thấy gì:

```bash
kubectl exec -it <pod> -- java -XshowSettings:vm -version
kubectl exec -it <pod> -- jcmd 1 VM.flags
```

## 5.7 Memory leak trong Java

Java vẫn leak khi object **vẫn reachable nhưng không còn cần thiết**.

| Nguồn leak | Cách phòng |
|---|---|
| `static Map` không giới hạn | dùng cache có `maximumSize` + TTL (Caffeine) |
| `ThreadLocal` không remove | `remove()` trong `finally` |
| Listener không unregister | remove trong `@PreDestroy` |
| ClassLoader leak (hot deploy) | đóng context, không giữ static reference |
| Session map phình to | TTL + giới hạn |
| Queue không giới hạn | bounded queue |
| `String.intern` trên dữ liệu động | tránh |
| Direct ByteBuffer | giải phóng đúng, giới hạn |
| Connection/statement không đóng | try-with-resources |
| Cache key vô hạn (user id, request id) | TTL + max size |

Quy trình phân tích heap dump:

1. Lấy dump khi heap cao (hoặc khi OOM).
2. Mở bằng MAT/VisualVM.
3. Xem **Leak Suspects** và **Dominator Tree**.
4. Phân biệt **Shallow size** (bản thân object) và **Retained size** (toàn bộ object bị giữ bởi nó).
5. Xem **Path to GC Root** — ai đang giữ object.
6. So sánh 2 dump cách nhau vài phút để thấy cái gì tăng.

## 5.8 Class loading

```text
Bootstrap -> Platform -> Application (System)
```

Parent delegation: class được nạp từ parent trước, tránh ghi đè class core.

Bẫy:

- `Class.forName` chạy static initializer; `ClassLoader.loadClass` thì không.
- Hai classloader khác nhau → cùng tên class nhưng `Class` khác → `ClassCastException` khó hiểu.
- Dynamic proxy/CGLIB sinh class liên tục mà không giải phóng → Metaspace OOM.
- Trong Tomcat, redeploy app cũ mà không đóng classloader → leak.

---

# 6. Spring Framework

## 6.1 IoC và Dependency Injection

```java
@Service
public class OrderService {

    private final PaymentClient paymentClient;
    private final OrderRepository repository;

    public OrderService(PaymentClient paymentClient, OrderRepository repository) {
        this.paymentClient = paymentClient;
        this.repository = repository;
    }
}
```

Constructor injection là mặc định nên dùng:

- field `final` → immutable;
- dependency rõ ràng;
- test dễ (không cần reflection);
- fail fast nếu thiếu bean.

Field injection (`@Autowired` trên field) che giấu dependency và khó test.

## 6.2 Bean lifecycle

```text
scan / parse configuration
        |
        v
BeanDefinition
        |
        v
instantiate
        |
        v
populate dependencies
        |
        v
BeanPostProcessor.beforeInitialization
        |
        v
@PostConstruct
        |
        v
InitializingBean.afterPropertiesSet
        |
        v
BeanPostProcessor.afterInitialization  <-- AOP proxy được tạo ở đây
        |
        v
bean ready
        |
        v
@PreDestroy / DisposableBean
```

Hiểu điểm này giải thích nhiều bug:

- AOP proxy được tạo **sau** khi bean khởi tạo → gọi method trong constructor không đi qua proxy.
- `@PostConstruct` chạy trước khi proxy hoàn chỉnh → `@Transactional` trong đó không có tác dụng.
- Bean `prototype` không được Spring quản lý destroy.

## 6.3 Bean scope

| Scope | Ý nghĩa | Lưu ý |
|---|---|---|
| `singleton` | một instance / context (mặc định) | **không giữ mutable request state** |
| `prototype` | instance mới mỗi lần lấy | không tự destroy |
| `request` | mỗi HTTP request | chỉ trong web context |
| `session` | mỗi session | cẩn thận bộ nhớ |
| `application` | mỗi `ServletContext` | hiếm dùng |

```java
// SAI: singleton giữ state của từng request
@Service
public class OrderService {
    private Long currentUserId;

    public void process(Long userId) {
        this.currentUserId = userId;   // request khác ghi đè
    }
}
```

## 6.4 Proxy và self-invocation

> **Nói cách khác:** proxy giống lễ tân đứng trước phòng làm việc. Muốn gặp nhân viên phải qua lễ tân; lễ tân có thể ghi log, kiểm tra quyền, mở transaction. Gọi thẳng qua cửa sau (self-invocation) thì lễ tân không biết.

```text
Caller -> Proxy -> (transaction / security / cache interceptor) -> Target
```

Hai loại proxy:

| Loại | Cơ chế | Giới hạn |
|---|---|---|
| JDK dynamic proxy | implement interface | chỉ proxy method trong interface |
| CGLIB | subclass | không proxy `final` class/method, `private` |

```java
@Service
public class OrderService {

    public void create() {
        save();          // this.save() -> KHÔNG qua proxy
    }

    @Transactional
    public void save() { ... }
}
```

Cách xử lý:

1. Tách bean: `OrderService` gọi `OrderWriter.save()` (bean khác).
2. Self-injection: inject chính proxy của mình.
3. `AopContext.currentProxy()` (cần `@EnableAspectJAutoProxy(exposeProxy = true)`).
4. Chấp nhận và đặt transaction ở method ngoài cùng.

> **Bẫy:** `@Transactional`, `@Async`, `@Cacheable`, `@Retryable`, `@PreAuthorize` đều dựa trên proxy → self-invocation làm chúng **im lặng không chạy**. Không có lỗi, chỉ là hành vi sai.

## 6.5 @Transactional

> **Nói cách khác:** transaction là một "gói" các thao tác DB: hoặc tất cả cùng commit, hoặc tất cả cùng rollback. Nếu bạn gọi một method khác trong cùng class, lời gọi không qua proxy nên gói transaction không được mở.

```java
@Transactional
public void createOrder(CreateOrderRequest request) {
    orderRepository.save(order);
    stockRepository.decrease(request.variantId(), request.quantity());
}
```

Cơ chế: `TransactionInterceptor` mở transaction → gọi method → commit/rollback → đóng.

Các thuộc tính:

| Thuộc tính | Ý nghĩa |
|---|---|
| `propagation` | cách tham gia transaction hiện có |
| `isolation` | mức cô lập |
| `readOnly` | hint tối ưu (không phải chặn ghi tuyệt đối) |
| `timeout` | timeout transaction (giây) |
| `rollbackFor` | exception nào thì rollback |
| `noRollbackFor` | exception nào không rollback |

Mặc định: rollback với `RuntimeException` và `Error`; **không** rollback với checked exception.

```java
@Transactional(rollbackFor = Exception.class)   // chỉ khi thật cần
```

### Propagation

| Propagation | Hành vi |
|---|---|
| `REQUIRED` (default) | có thì join, không thì tạo mới |
| `REQUIRES_NEW` | luôn tạo mới, suspend cái cũ |
| `NESTED` | savepoint trong transaction hiện tại (JDBC) |
| `SUPPORTS` | có thì join, không thì chạy không transaction |
| `NOT_SUPPORTED` | suspend transaction hiện tại |
| `MANDATORY` | bắt buộc phải có, không thì lỗi |
| `NEVER` | không được có, có thì lỗi |

`REQUIRES_NEW` dùng cho audit/log cần commit độc lập, nhưng:

- giữ thêm một connection → dễ cạn pool;
- dữ liệu audit có thể commit dù business rollback;
- nếu business rollback và audit commit, hệ thống có log "đã làm" nhưng thực tế chưa.

### Các bẫy @Transactional

| Bẫy | Hậu quả |
|---|---|
| Self-invocation | không có transaction |
| Method `private`/`final` | proxy không intercept |
| Gọi remote API trong transaction | giữ connection + lock lâu |
| `@Transactional` trên class + method | method override class (ổn), nhưng dễ nhầm |
| Transaction + `@Async` | transaction không lan sang thread mới |
| Exception bị nuốt | transaction commit dù lỗi |
| Checked exception | không rollback mặc định |
| `readOnly=true` rồi ghi | phụ thuộc DB/driver, có thể lỗi hoặc không |
| Transaction lồng qua nhiều service | boundary mờ, rollback khó đoán |

### Transaction boundary đúng

- Đặt ở **use case**, không đặt ở repository.
- Giữ ngắn: không network call, không đọc file lớn, không gửi email.
- Không trả entity ra ngoài transaction (trừ khi có OSIV — nhưng OSIV là anti-pattern).
- Publish event sau commit: `@TransactionalEventListener(phase = AFTER_COMMIT)`.

```java
@Transactional
public void placeOrder(...) {
    Order order = orderRepository.save(...);
    stockService.reserve(...);
    applicationEventPublisher.publishEvent(new OrderPlaced(order.getId()));
}

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderPlaced(OrderPlaced event) {
    // gửi message / email sau khi DB chắc chắn commit
}
```

> Lưu ý: `AFTER_COMMIT` vẫn có thể mất event nếu app crash ngay sau commit và trước khi publish. Muốn chắc chắn → **outbox pattern**.

## 6.6 AOP

```java
@Aspect
@Component
public class AuditAspect {

    @Around("@annotation(audit)")
    public Object audit(ProceedingJoinPoint pjp, Audit audit) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();
        } finally {
            log.info("action={}, method={}, durationMs={}",
                    audit.action(),
                    pjp.getSignature().toShortString(),
                    (System.nanoTime() - start) / 1_000_000);
        }
    }
}
```

Dùng cho cross-cutting concern: logging, metrics, audit, security, transaction, retry.

Không nên dùng AOP cho business logic cốt lõi — khó đọc, khó debug.

## 6.7 @Async

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("emailExecutor")
    public Executor emailExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("email-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}
```

```java
@Async("emailExecutor")
public CompletableFuture<Void> sendEmail(Long userId) { ... }
```

Bẫy:

- Không cấu hình executor → dùng `SimpleAsyncTaskExecutor` (tạo thread mới mỗi task!) hoặc pool mặc định nhỏ.
- Exception trong `void` async method bị nuốt nếu không có `AsyncUncaughtExceptionHandler`.
- Context (MDC, security) không lan → cần `TaskDecorator`.
- `@Async` + `@Transactional` trên cùng method: transaction bắt đầu ở thread mới, không liên quan transaction gọi nó.

## 6.8 Validation

```java
public record CreateOrderRequest(
        @NotNull Long buyerId,
        @NotEmpty List<@Valid OrderLine> lines
) {
}

@RestController
public class OrderController {

    @PostMapping("/orders")
    public ResponseEntity<Void> create(@Valid @RequestBody CreateOrderRequest request) {
        ...
    }
}
```

- `@Valid` trên `@RequestBody` → `MethodArgumentNotValidException`.
- `@Validated` trên class cho method-level validation (`@RequestParam`, `@PathVariable`).
- Custom validator khi rule phức tạp; nhưng business invariant vẫn phải kiểm tra ở domain/DB.

## 6.9 Exception handling tập trung

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(InsufficientStockException.class)
    public ProblemDetail handle(InsufficientStockException e) {
        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.CONFLICT);
        problem.setTitle("Insufficient stock");
        problem.setDetail(e.getMessage());
        problem.setProperty("variantId", e.getVariantId());
        return problem;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception e) {
        log.error("Unexpected error", e);          // log đầy đủ ở server
        return ProblemDetail.forStatus(HttpStatus.INTERNAL_SERVER_ERROR)
                .setTitle("Internal error");       // không lộ chi tiết
    }
}
```

Nguyên tắc: **log chi tiết ở server, trả thông tin an toàn cho client**, kèm `traceId` để đối chiếu.

## 6.10 Filter, Interceptor, AOP — chọn cái nào?

| Cơ chế | Phạm vi | Dùng cho |
|---|---|---|
| `Filter` (Servlet) | trước khi vào Spring MVC | auth thô, CORS, request logging, MDC, nén |
| `HandlerInterceptor` | trong Spring MVC | auth theo handler, locale, timing |
| AOP | method bất kỳ | transaction, metrics, audit, retry |
| `@ControllerAdvice` | exception/binding | map lỗi, format response |

## 6.11 Configuration và profile

```yaml
spring:
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:local}
```

```java
@ConfigurationProperties(prefix = "app.payment")
public record PaymentProperties(
        Duration timeout,
        int maxRetries,
        URI baseUrl
) {
}
```

`@ConfigurationProperties` tốt hơn nhiều `@Value` rải rác: type-safe, validate được, gom nhóm, dễ test.

Bẫy:

- Secret trong `application.yml` commit lên Git.
- `@Value` với default sai kiểu.
- Profile-specific file bị thiếu → app fail startup (đôi khi là điều tốt).
- `@Configuration` không có `proxyBeanMethods=false` khi không cần → tạo CGLIB proxy thừa.

## 6.12 Actuator và vận hành

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
```

- `/actuator/health/liveness` và `/readiness` dùng cho Kubernetes probe.
- `/actuator/prometheus` cho Micrometer.
- Không expose `env`, `heapdump`, `threaddump` ra internet.
- Đặt actuator ở port riêng nếu cần.

## 6.13 Spring pitfalls tổng hợp

| Pitfall | Hậu quả |
|---|---|
| Singleton giữ state request | lẫn dữ liệu giữa user |
| Self-invocation | mất transaction/async/cache |
| `@Transactional` + checked exception | không rollback |
| Gọi HTTP trong transaction | giữ connection, lock lâu |
| OSIV bật | connection giữ đến khi render response |
| Entity trả thẳng ra API | lazy load, vòng lặp, lộ dữ liệu |
| `@Async` không executor | tạo thread vô hạn |
| Circular dependency | startup fail (từ Boot 2.6) |
| `@Scheduled` chạy trên mọi instance | job trùng lặp |
| Không cấu hình graceful shutdown | request bị cắt khi deploy |

## 6.14 Gọi service khác: RestClient, HTTP Interface, WebClient

> **Nói cách khác:** gọi HTTP sang service khác là việc backend làm hằng ngày, và cũng là nơi production hay chết nhất: thiếu timeout, nuốt lỗi, hoặc tạo client mới cho mỗi request.

| Client | Kiểu | Khi nào dùng |
|---|---|---|
| `RestTemplate` | blocking, API cũ | code cũ; đang ở chế độ bảo trì, không nên viết mới |
| `RestClient` (Spring 6.1+) | blocking, API fluent | **mặc định cho code mới**, rất hợp với virtual thread |
| `WebClient` | non-blocking (Reactor) | app WebFlux, hoặc cần streaming/SSE |
| HTTP Interface (`@HttpExchange`) | khai báo interface | nhiều endpoint, muốn code gọn như Feign |
| OpenFeign | khai báo interface | dự án Spring Cloud có sẵn; code mới nên ưu tiên HTTP Interface |

### Cấu hình đúng: một client dùng chung, luôn có timeout

```java
@Configuration
class InventoryClientConfig {

    @Bean
    RestClient inventoryRestClient(RestClient.Builder builder) {
        HttpClient jdkClient = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(2))     // thời gian mở TCP
                .build();
        var factory = new JdkClientHttpRequestFactory(jdkClient);
        factory.setReadTimeout(Duration.ofSeconds(3));      // thời gian chờ response

        return builder                  // dùng Builder do Spring Boot tạo → có sẵn metrics, tracing
                .baseUrl("http://inventory-service")
                .requestFactory(factory)
                .build();
    }
}
```

### Gọi và xử lý lỗi

```java
StockDto stock = inventoryRestClient.get()
        .uri("/stocks/{id}", variantId)
        .retrieve()
        .onStatus(status -> status.value() == 404,
                (req, res) -> { throw new VariantNotFoundException(variantId); })
        .onStatus(HttpStatusCode::is5xxServerError,
                (req, res) -> { throw new InventoryUnavailableException(res.getStatusCode()); })
        .body(StockDto.class);
```

### HTTP Interface: khai báo như interface

```java
public interface InventoryApi {

    @GetExchange("/stocks/{id}")
    StockDto getStock(@PathVariable long id);

    @PostExchange("/reservations")
    ReservationDto reserve(@RequestBody ReserveRequest request);
}

@Bean
InventoryApi inventoryApi(RestClient inventoryRestClient) {
    return HttpServiceProxyFactory
            .builderFor(RestClientAdapter.create(inventoryRestClient))
            .build()
            .createClient(InventoryApi.class);
}
```

> **Bẫy:**
> - Tạo `RestClient`/`HttpClient` mới trong mỗi request → mất connection reuse, tốn socket, mất metrics. Tạo **một bean**, tái sử dụng.
> - Tự gọi `RestClient.create()` thay vì inject `RestClient.Builder` → mất tracing/metrics mà Spring Boot tự gắn.
> - Không đặt read timeout → một downstream treo làm cạn thread pool của mình (xem [8.3 Timeout](#83-timeout)).
> - Retry cả request không idempotent (POST tạo đơn) → tạo đơn trùng. Gửi kèm `Idempotency-Key` (xem [8.2](#82-idempotency)).
> - Log nguyên request/response body → lộ token, PII.

## 6.15 Reactive (WebFlux) hay Virtual Thread?

> **Nói cách khác:** cả hai cùng giải bài toán "nhiều request đang ngồi chờ I/O mà không tốn một OS thread cho mỗi request". Reactive làm bằng cách đổi cách viết code; virtual thread làm bằng cách đổi runtime, code vẫn viết kiểu tuần tự.

| Tiêu chí | Spring MVC + Virtual Thread | WebFlux (Reactor) |
|---|---|---|
| Cách viết code | tuần tự, dễ đọc, dễ debug | chuỗi `Mono`/`Flux`, khó đọc stack trace |
| Thư viện | dùng được JDBC, JPA, thư viện blocking | cần driver non-blocking (R2DBC, reactive Kafka…) |
| Backpressure | tự xử lý (semaphore, queue) | có sẵn trong mô hình |
| Streaming (SSE, WebSocket nhiều kết nối) | được, nhưng không tự nhiên bằng | rất mạnh |
| Đường học | thấp | cao |

Bật virtual thread cho Spring Boot 3.2+:

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

**Quy tắc chọn:** dự án mới, CRUD + gọi DB + gọi HTTP → **MVC + virtual thread**. Chỉ chọn WebFlux khi thật sự cần streaming, gateway xử lý rất nhiều kết nối dài, hoặc team đã thành thạo reactive.

> **Bẫy:** gọi code blocking (JDBC, `Thread.sleep`, `RestTemplate`) bên trong WebFlux → chặn event loop, cả service đứng. Nếu bắt buộc phải gọi, đẩy sang `Schedulers.boundedElastic()`.

> **Bẫy virtual thread:** connection pool vẫn giới hạn. 10.000 virtual thread cùng chờ 20 connection DB → vẫn nghẽn ở Hikari, chỉ khác là không còn nghẽn ở thread pool. Theo dõi `hikaricp.connections.pending`.

## 6.16 Cấu trúc project và build: Maven/Gradle, BOM, Lombok, MapStruct

> **Nói cách khác:** build tool là "bếp trưởng" đọc công thức (`pom.xml` / `build.gradle.kts`), đi chợ mua nguyên liệu (tải dependency), nấu (compile), nếm thử (test) rồi đóng hộp (jar). Hiểu nó giúp bạn sửa được những lỗi kiểu *"compile qua nhưng chạy thì `NoSuchMethodError`"*.

### Maven hay Gradle?

| | Maven | Gradle |
|---|---|---|
| Cấu hình | XML, khai báo cứng | Kotlin/Groovy DSL, lập trình được |
| Tốc độ | ổn | nhanh hơn nhờ build cache, incremental, daemon |
| Độ dễ đọc | ai cũng đọc được | linh hoạt nhưng dễ "mỗi người viết một kiểu" |
| Giải quyết xung đột version | **nearest wins** (dependency gần gốc nhất thắng) | **highest wins** (version cao nhất thắng) |
| Khi nào chọn | team đông, project chuẩn | multi-module lớn, cần build nhanh, Android |

Luôn commit **wrapper** (`./mvnw`, `./gradlew`) để mọi máy và CI dùng cùng một version build tool.

Vòng đời Maven cần nhớ:

```text
validate → compile → test → package → verify → install → deploy
                       ^unit test (surefire)    ^integration test (failsafe, *IT.java)
```

`mvn verify` là lệnh nên chạy trong CI: chạy cả unit test lẫn integration test.

### BOM: quản lý version tập trung

**BOM** (Bill of Materials) = một "bảng giá" ghi sẵn version tương thích của cả họ thư viện. Bạn khai báo dependency **không cần ghi version**.

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>${spring-boot.version}</version>
</parent>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.testcontainers</groupId>
      <artifactId>testcontainers-bom</artifactId>
      <version>${testcontainers.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>   <!-- không ghi version -->
  </dependency>
</dependencies>
```

```kotlin
// Gradle (Kotlin DSL)
dependencies {
    implementation(platform("org.testcontainers:testcontainers-bom:$testcontainersVersion"))
    implementation("org.springframework.boot:spring-boot-starter-web")
    testImplementation("org.testcontainers:postgresql")
}
```

> **Bẫy:** tự ghi version cho thư viện mà Spring Boot đã quản lý (Jackson, Hibernate, Netty...) → lệch version với phần còn lại → lỗi lúc chạy. Muốn đổi version, ghi đè **property** của BOM (`<jackson-bom.version>`), đừng ghi version lẻ từng artifact.

### Scope: dependency có mặt lúc nào?

| Maven | Gradle | Compile | Runtime | Ví dụ |
|---|---|---|---|---|
| `compile` | `implementation` | có | có | spring-web |
| — | `api` | có (lộ cho module dùng mình) | có | thư viện dùng chung |
| `provided` | `compileOnly` | có | **không** | Lombok |
| `runtime` | `runtimeOnly` | không | có | JDBC driver |
| `test` | `testImplementation` | chỉ test | chỉ test | JUnit, Testcontainers |

### Xung đột dependency — đọc bệnh thế nào?

Triệu chứng: `NoSuchMethodError`, `NoClassDefFoundError`, `ClassNotFoundException`, `AbstractMethodError` **lúc chạy** dù compile vẫn qua. Nguyên nhân gần như luôn là: hai thư viện kéo hai version khác nhau của cùng một thư viện thứ ba, và build tool chọn nhầm.

```bash
# Maven: ai kéo jackson-databind vào, version nào thắng
mvn dependency:tree -Dincludes=com.fasterxml.jackson.core:jackson-databind

# Gradle: vì sao chọn version này
./gradlew dependencyInsight --dependency jackson-databind --configuration runtimeClasspath
```

Cách chữa theo thứ tự ưu tiên: (1) để BOM quyết định, (2) `exclusion` dependency bắc cầu sai, (3) ép version trong `dependencyManagement` / `constraints`.

### Multi-module

```text
shop/
 ├── pom.xml                 # parent: chỉ quản lý version, plugin
 ├── shop-common/            # tiện ích thật sự dùng chung (ít thôi!)
 ├── order-service/
 │    ├── order-domain/      # không phụ thuộc Spring
 │    ├── order-app/         # Spring Boot app, chứa adapter
 └── payment-service/
```

> **Bẫy:** module `common` phình thành "bãi rác" mà ai cũng phụ thuộc → đổi một dòng phải build lại tất cả. Chỉ đưa vào `common` thứ ổn định và thật sự dùng ở ≥ 3 nơi.

### Lombok: dùng có chọn lọc

| Nên dùng | Tránh |
|---|---|
| `@Getter`, `@RequiredArgsConstructor` (constructor injection), `@Slf4j`, `@Builder` cho object nhiều field | **`@Data` trên JPA entity**: sinh `equals/hashCode/toString` trên mọi field → chạm lazy field (`LazyInitializationException`), quan hệ hai chiều gây `StackOverflowError` |
| | `@EqualsAndHashCode` trên entity (xem [2.4](#24-equals-và-hashcode)) |
| | `@SneakyThrows` — che giấu checked exception |

DTO bất biến? Dùng **`record`** (Java 16+) thay Lombok.

### MapStruct: mapping lúc compile

**MapStruct** sinh code mapping lúc compile → nhanh như viết tay, sai field thì **build fail** chứ không âm thầm thành `null` như các thư viện mapping dùng reflection lúc chạy (ModelMapper, Dozer).

```java
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.ERROR)
public interface OrderMapper {

    OrderResponse toResponse(Order order);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "status", constant = "NEW")
    Order toEntity(CreateOrderRequest request);
}
```

> **Bẫy:** dùng cùng Lombok thì phải khai báo annotation processor đúng thứ tự (Lombok trước MapStruct) và thêm `lombok-mapstruct-binding`, nếu không MapStruct "không thấy" getter/setter do Lombok sinh ra.

### Đóng gói

- Spring Boot tạo **fat jar** (jar chứa mọi dependency). Chạy: `java -jar app.jar`.
- Khi build Docker image, tách jar thành **layer** (dependency ít đổi nằm layer dưới, code hay đổi nằm trên) để mỗi lần build chỉ đẩy vài MB: `java -Djarmode=tools -jar app.jar extract --layers --launcher` (Spring Boot 3.3+; bản cũ dùng `-Djarmode=layertools`). Dockerfile mẫu ở tài liệu Kubernetes mục 22.2.
- Không dùng dependency `-SNAPSHOT` khi release: cùng một tên version có thể ra hai build khác nhau.

## 6.17 Scheduled job: `@Scheduled`, ShedLock và job chạy lâu

> **Nói cách khác:** `@Scheduled` là đồng hồ báo thức trong từng instance. Chạy 3 instance thì có **3 cái đồng hồ** cùng reo — job chạy 3 lần. Đây là lỗi kinh điển khi scale từ 1 lên nhiều Pod.

```java
@Configuration
@EnableScheduling
class SchedulingConfig {}

@Component
class ReportJob {

    @Scheduled(cron = "0 0 2 * * *", zone = "Asia/Ho_Chi_Minh")   // 2h sáng giờ VN
    void dailyReport() { ... }

    @Scheduled(fixedDelayString = "PT30S")   // 30s sau khi lần trước XONG
    void syncPending() { ... }
}
```

| Kiểu | Ý nghĩa | Dùng khi |
|---|---|---|
| `fixedRate` | bắt đầu mỗi N giây (tính từ lúc bắt đầu lần trước) | việc nhẹ, đều đặn |
| `fixedDelay` | chờ N giây **sau khi lần trước kết thúc** | việc có thể chậm — an toàn hơn |
| `cron` | theo lịch | báo cáo, dọn dẹp |

Bẫy và cách xử lý:

| Bẫy | Hậu quả | Cách xử lý |
|---|---|---|
| Scheduler mặc định chỉ có **1 thread** | một job chậm làm mọi job khác trễ | `spring.task.scheduling.pool.size=4`, hoặc chạy trên virtual thread (`spring.threads.virtual.enabled=true`) |
| Nhiều instance | job chạy N lần | **ShedLock** hoặc K8s CronJob |
| Quên `zone` | giờ chạy theo timezone của container (thường UTC) | luôn ghi `zone` |
| Một transaction cho cả job | lock lâu, rollback mất hết | xử lý theo **chunk**, commit từng chunk |
| Job crash giữa chừng | làm lại từ đầu, xử lý trùng | lưu checkpoint (id cuối đã xử lý), xử lý idempotent |

**ShedLock** — mỗi lần đến giờ, các instance cùng cố ghi một dòng lock vào DB; ai ghi được thì chạy, còn lại bỏ qua:

```java
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT10M")
class ShedLockConfig {
    @Bean
    LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(
            JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(dataSource))
                .usingDbTime()          // dùng giờ DB, tránh lệch đồng hồ giữa các Pod
                .build());
    }
}

@Scheduled(cron = "0 0 2 * * *", zone = "Asia/Ho_Chi_Minh")
@SchedulerLock(name = "dailyReport", lockAtMostFor = "PT30M", lockAtLeastFor = "PT1M")
void dailyReport() { ... }
```

- `lockAtMostFor`: instance giữ lock chết thì sau thời gian này lock tự hết hạn. Phải **dài hơn** thời gian chạy bình thường của job.
- `lockAtLeastFor`: giữ lock tối thiểu, tránh instance khác (đồng hồ hơi lệch) chạy lại ngay sau đó.

Job xử lý nhiều dữ liệu — mẫu chunk + keyset:

```java
void archiveOldOrders() {
    long lastId = 0;
    while (true) {
        List<Long> ids = repo.findIdsToArchive(lastId, 500);   // WHERE id > :lastId ORDER BY id LIMIT 500
        if (ids.isEmpty()) break;
        txTemplate.executeWithoutResult(s -> repo.archive(ids)); // mỗi chunk một transaction ngắn
        lastId = ids.getLast();
    }
}
```

Chọn công cụ:

| Nhu cầu | Chọn |
|---|---|
| Job nhẹ, vài phút một lần | `@Scheduled` + ShedLock |
| Job nặng, cần tài nguyên riêng, chạy rồi thoát | Kubernetes **CronJob** (tài liệu K8s mục 7.4) |
| Lịch động (user tự đặt giờ), cần lưu trạng thái | Quartz (cluster mode), db-scheduler, JobRunr |
| ETL lớn, cần restart từ chỗ dừng, thống kê từng bước | Spring Batch |

---

# 7. Database từ góc nhìn Backend

## 7.1 Connection pool

```text
HTTP threads (200)
      |
      v
HikariCP (max 20)
      |
      v
PostgreSQL (max_connections 100)
```

Cấu hình gợi ý:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 3000
      max-lifetime: 1800000        # < idle timeout của DB/LB
      keepalive-time: 300000
      leak-detection-threshold: 20000
```

Sizing: pool không phải càng lớn càng tốt. Công thức tham khảo cho OLTP: `connections ≈ (core_count × 2) + effective_spindle_count`, nhưng **ràng buộc thật là DB**.

Tính tổng:

```text
tổng connection = số pod × maxPoolSize
```

20 pod × 30 = 600 connection → DB có thể sập. HPA scale app phải đi kèm kiểm tra DB capacity.

> **Production:** `connection-timeout` nên ngắn (2–5s) để fail fast thay vì treo thread 30s. Nếu API chậm mà CPU thấp, luôn kiểm tra `hikaricp_connections_pending`.

## 7.2 Transaction và ACID

```text
BEGIN
  INSERT order
  INSERT order_lines
  UPDATE stock
COMMIT
```

ACID:

| Tính chất | Ý nghĩa thực tế |
|---|---|
| Atomicity | tất cả hoặc không |
| Consistency | ràng buộc dữ liệu luôn đúng |
| Isolation | transaction không thấy dữ liệu dở dang của nhau |
| Durability | commit rồi thì không mất (WAL) |

## 7.3 Isolation level và anomaly

| Level | Dirty read | Non-repeatable read | Phantom | Ghi chú |
|---|---|---|---|---|
| Read Uncommitted | có thể | có thể | có thể | PostgreSQL coi như Read Committed |
| Read Committed | không | có thể | có thể | **mặc định PostgreSQL** |
| Repeatable Read | không | không | không* | PostgreSQL dùng snapshot; vẫn có write skew |
| Serializable | không | không | không | SSI, có thể abort (40001) |

\* PostgreSQL Repeatable Read mạnh hơn chuẩn: chặn cả phantom, nhưng vẫn cho **write skew**.

Các anomaly cần nhớ:

- **Dirty read**: đọc dữ liệu chưa commit.
- **Non-repeatable read**: đọc cùng row hai lần ra hai giá trị.
- **Phantom read**: cùng query hai lần ra tập row khác.
- **Lost update**: hai transaction cùng đọc rồi ghi đè.
- **Write skew**: hai transaction đọc điều kiện rồi ghi hai row khác nhau, phá invariant.

## 7.4 Locking

### Optimistic locking

```java
@Version
private Long version;
```

```sql
UPDATE stock
SET quantity = 9, version = version + 1
WHERE id = 1 AND version = 5;
```

`affected rows = 0` → có người đã sửa → retry hoặc trả 409.

Phù hợp: conflict thấp, transaction ngắn, web API.

### Pessimistic locking

```sql
SELECT * FROM stock WHERE id = 1 FOR UPDATE;
```

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
Optional<Stock> findById(Long id);
```

Phù hợp: conflict cao, cần đảm bảo chắc chắn. Nhược: chờ, deadlock, giảm throughput.

### Atomic update (thường tốt nhất cho counter)

```sql
UPDATE stock
SET on_hand = on_hand - :qty
WHERE variant_id = :variantId
  AND on_hand >= :qty;
```

```java
if (updated == 0) throw new InsufficientStockException(variantId);
```

Không cần đọc trước, không lost update, không giữ lock lâu.

## 7.5 N+1 query

```java
List<Order> orders = orderRepository.findAll();      // 1 query
for (Order o : orders) {
    o.getBuyer().getName();                          // N query
}
```

Giải pháp:

| Cách | Khi nào |
|---|---|
| `JOIN FETCH` | quan hệ nhỏ, cần dữ liệu ngay |
| `@EntityGraph` | khai báo theo query |
| `hibernate.default_batch_fetch_size` | giảm N+1 thành N/batch |
| Projection/DTO | chỉ lấy cột cần |
| Query riêng | báo cáo, join phức tạp |
| jOOQ/MyBatis | kiểm soát SQL hoàn toàn |

> **Bẫy:** `JOIN FETCH` + phân trang → Hibernate có thể load toàn bộ vào memory rồi phân trang (warning `firstResult/maxResults specified with collection fetch`). Dùng 2 query hoặc `@EntityGraph` với `@BatchSize`.

## 7.6 Dirty checking và persistence context

```java
@Transactional
public void update(Long id, String newName) {
    Product p = repository.findById(id).orElseThrow();
    p.setName(newName);
    // không cần save(): Hibernate flush sẽ UPDATE
}
```

- Persistence context là **first-level cache** trong transaction.
- `flush()` đẩy thay đổi xuống DB (chưa commit).
- Entity managed mà mutate ngoài transaction → không được lưu.
- Bulk update (`@Modifying`) **không cập nhật** persistence context → cần `clearAutomatically = true`.

```java
@Modifying(clearAutomatically = true, flushAutomatically = true)
@Query("update Stock s set s.quantity = s.quantity - :qty where s.id = :id and s.quantity >= :qty")
int decrease(@Param("id") Long id, @Param("qty") int qty);
```

## 7.7 Batch processing

```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true
```

Bẫy lớn: **`GenerationType.IDENTITY` vô hiệu hoá JDBC batching** vì Hibernate cần ID ngay sau mỗi insert. Dùng `SEQUENCE` + pooled optimizer nếu cần batch hiệu quả.

Với batch lớn:

- chia nhỏ + `flush()`/`clear()` định kỳ để tránh persistence context phình;
- hoặc dùng JDBC batch / `JdbcTemplate.batchUpdate`;
- hoặc `COPY` (PostgreSQL) cho import cực lớn.

## 7.8 Index

> **Nói cách khác:** index là mục lục của cuốn sách. Query trên cột chưa có mục lục phải lật từng trang; có mục lục thì nhảy thẳng. Nhưng mục lục chỉ hữu ích nếu được sắp theo đúng cột bạn tìm — đó là lý do thứ tự cột trong composite index quan trọng.

```sql
CREATE INDEX idx_orders_business_status
ON orders(business_id, status);
```

Nguyên tắc:

- **Composite index** dùng được theo **left prefix**: `(a, b)` hỗ trợ `WHERE a=?` và `WHERE a=? AND b=?`, không hỗ trợ tốt `WHERE b=?`.
- Thứ tự cột: cột equality trước, cột range/sort sau.
- **Covering index** (`INCLUDE`) giúp index-only scan.
- **Partial index** cho tập dữ liệu nhỏ: `WHERE status = 'NEW'`.
- **Expression index** khi query dùng function: `LOWER(email)`.
- **GIN/trgm** cho full-text/search; **BRIN** cho dữ liệu append-only lớn.
- Index có chi phí ghi, bộ nhớ, vacuum → không tạo tràn lan.
- Kiểm tra index không dùng: `pg_stat_user_indexes.idx_scan = 0`.

## 7.9 EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders
WHERE business_id = 100 AND status = 'NEW';
```

Đọc:

| Thông tin | Ý nghĩa |
|---|---|
| `Seq Scan` | quét toàn bảng — không luôn xấu |
| `Index Scan` | dùng index rồi đọc heap |
| `Index Only Scan` | chỉ đọc index (cần visibility map) |
| `Bitmap Heap Scan` | gom page rồi đọc |
| `Nested Loop` | tốt khi outer nhỏ, inner có index |
| `Hash Join` | tốt cho join lớn không index |
| `actual time` | thời gian thực |
| `rows` vs `estimated rows` | lệch lớn → statistics sai |
| `Rows Removed by Filter` | filter loại nhiều → index chưa tốt |
| `Buffers: shared hit/read` | hit cao = cache tốt |

Khi estimate lệch nhiều:

```sql
ANALYZE orders;
-- hoặc tăng statistics
ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;
```

## 7.10 Các vấn đề production thường gặp

| Triệu chứng | Nguyên nhân thường gặp |
|---|---|
| API chậm, CPU DB thấp | chờ connection pool |
| Query đôi khi rất chậm | plan cache + bind parameter lệch, statistics cũ |
| Deadlock | thứ tự lock khác nhau giữa transaction |
| Bảng phình, query chậm dần | bloat, autovacuum không theo kịp |
| `idle in transaction` nhiều | quên commit/rollback, transaction quá dài |
| Lock wait | update cùng row, thiếu index cho FK |
| Disk đầy | WAL, log, bảng tạm, index bloat |

Câu lệnh chẩn đoán:

```sql
SELECT pid, state, wait_event_type, wait_event, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC;

SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE pid = :pid;

SELECT * FROM pg_locks WHERE NOT granted;

SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC;
```

## 7.11 Migration

- Flyway/Liquibase: versioned, reviewable, chạy tự động khi deploy.
- Migration phải **backward compatible** trong thời gian rolling deploy:
  1. Thêm cột nullable / bảng mới.
  2. Deploy code ghi cả hai nơi.
  3. Backfill.
  4. Chuyển đọc sang cột mới.
  5. Xoá cột cũ ở release sau.
- Không chạy `ALTER TABLE` lock bảng lớn giờ cao điểm.
- Luôn có backup + kế hoạch rollback.

## 7.12 Spring Data JPA thực chiến

> **Nói cách khác:** Spring Data JPA viết sẵn 80% câu query cho bạn. 20% còn lại — phân trang lớn, filter động, update hàng loạt — là nơi nó âm thầm sinh ra query chậm hoặc sai. Mục này là danh sách những chỗ đó.

### Projection: chỉ lấy cột cần dùng

Load cả entity chỉ để hiển thị 3 cột = tốn RAM, tốn dirty checking, dễ dính lazy loading.

```java
public record OrderSummary(Long id, String status, BigDecimal total) {}

public interface OrderRepository extends JpaRepository<Order, Long> {

    // DTO projection bằng JPQL constructor expression
    @Query("""
        select new com.shop.order.OrderSummary(o.id, o.status, o.total)
        from Order o
        where o.customerId = :customerId
        """)
    List<OrderSummary> findSummaries(Long customerId);

    // Hoặc để Spring Data tự suy ra từ kiểu trả về (record/interface)
    List<OrderSummary> findByCustomerIdOrderByIdDesc(Long customerId);
}
```

Projection trả về DTO **không nằm trong persistence context** → không dirty checking, không lazy loading, đọc nhanh. Dùng cho mọi màn hình chỉ đọc.

### Page, Slice và Scroll

| Kiểu trả về | Có câu `count(*)`? | Dùng khi |
|---|---|---|
| `Page<T>` | **có** — mỗi lần gọi chạy thêm một query đếm | cần tổng số trang, bảng nhỏ |
| `Slice<T>` | không — chỉ lấy `size + 1` dòng để biết còn trang sau | infinite scroll |
| `Window<T>` + `ScrollPosition` (Spring Data 3.1+) | không — hỗ trợ **keyset** | bảng lớn, API dạng cursor |

```java
Window<Order> findFirst20ByStatusOrderByIdAsc(String status, ScrollPosition position);

// trang đầu
Window<Order> page = repo.findFirst20ByStatusOrderByIdAsc("NEW", ScrollPosition.keyset());
// trang sau
Window<Order> next = repo.findFirst20ByStatusOrderByIdAsc("NEW", page.positionAt(page.size() - 1));
```

> **Bẫy:** `Page` trên bảng 50 triệu dòng → câu `count(*)` chậm hơn cả câu lấy dữ liệu. Với bảng lớn dùng `Slice` hoặc keyset (xem [10.4](#104-pagination)).

> **Bẫy lớn:** phân trang + `join fetch` một **collection** → Hibernate không `LIMIT` được ở SQL, nó **tải hết rồi cắt trong RAM** và chỉ in một dòng cảnh báo (`HHH90003004` / `HHH000104`). Bảng lớn là OOM. Cách chữa: query 1 lấy trang **id**, query 2 `join fetch` theo danh sách id đó.

```java
@Query("select o.id from Order o where o.status = :status")
Page<Long> findIdsByStatus(String status, Pageable pageable);

@Query("select distinct o from Order o join fetch o.lines where o.id in :ids")
List<Order> findWithLinesByIdIn(List<Long> ids);
```

### Filter động: Specification

Màn hình tìm kiếm có 6 ô lọc, ô nào trống thì bỏ qua — đừng viết 2⁶ method. Dùng `Specification`:

```java
public interface OrderRepository extends JpaRepository<Order, Long>, JpaSpecificationExecutor<Order> {}

final class OrderSpecs {
    static Specification<Order> hasStatus(String status) {
        return (root, q, cb) -> status == null ? null : cb.equal(root.get("status"), status);
    }
    static Specification<Order> createdAfter(Instant from) {
        return (root, q, cb) -> from == null ? null : cb.greaterThanOrEqualTo(root.get("createdAt"), from);
    }
}

// trả về null = bỏ qua điều kiện đó
Page<Order> result = repo.findAll(
    Specification.allOf(hasStatus(f.status()), createdAfter(f.from())), pageable);
```

Query phức tạp (báo cáo, window function, CTE) → đừng ép vào JPA. Dùng `JdbcClient`/`JdbcTemplate`, jOOQ hoặc native query trả về projection.

### Những chỗ hay sai

| Chỗ | Chuyện gì xảy ra | Cách đúng |
|---|---|---|
| `@Modifying @Query("update ...")` | chạy thẳng SQL, **bỏ qua** persistence context, `@Version`, entity listener; entity đã load trong transaction vẫn giữ giá trị cũ | thêm `clearAutomatically = true`; tự tăng version nếu cần |
| `save()` với entity tự gán id (UUID tự sinh trong code) | Spring tưởng entity cũ → gọi `merge` → thêm một câu `SELECT` trước mỗi `INSERT` | implement `Persistable<ID>` (`isNew()`), hoặc dùng `@Version` |
| `saveAll()` 10.000 entity | vẫn 10.000 câu insert nếu không bật batch; `GenerationType.IDENTITY` **tắt** batch insert | `hibernate.jdbc.batch_size` + `SEQUENCE` (xem [7.7](#77-batch-processing)) |
| `findById` trong vòng lặp | N query | `findAllById(ids)` |
| `deleteBy...` derived | load từng entity rồi xoá từng cái | `@Modifying @Query("delete ...")` cho xoá hàng loạt |
| `spring.jpa.open-in-view=true` (mặc định) | connection bị giữ đến khi render xong response, lazy load âm thầm ở controller | đặt `false`, load đủ dữ liệu trong service |

## 7.13 Khi một database không còn đủ: read replica, partitioning, sharding

> **Nói cách khác:** một quán ăn quá tải. Trước khi mở chi nhánh (sharding), hãy làm bếp nhanh hơn (index, query), thêm người bưng bê (connection pool, PgBouncer), để sẵn món hay gọi (cache), thuê thêm thu ngân chỉ đọc menu (read replica), chia kho theo tháng (partitioning). Mở chi nhánh là bước **cuối cùng** vì nó đắt nhất.

Thứ tự leo thang:

```text
1. Sửa query + index (EXPLAIN ANALYZE)          ← rẻ nhất, hiệu quả nhất
2. Pool hợp lý + PgBouncer                       ← khi có quá nhiều connection
3. Cache (Redis, mục 10.3 / 10.8)                ← khi đọc lặp lại nhiều
4. Read replica                                  ← khi đọc nhiều hơn ghi rất nhiều
5. Partitioning (trong một DB)                   ← khi một bảng quá lớn
6. Sharding (nhiều DB)                           ← khi ghi vượt sức một máy
```

### Read replica

Primary nhận ghi, replica nhận bản sao (thường **bất đồng bộ**) và phục vụ đọc. Định tuyến trong Spring theo `readOnly`:

```java
class ReadWriteRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly() ? "replica" : "primary";
    }
}

@Bean
DataSource dataSource(DataSource primary, DataSource replica) {
    var routing = new ReadWriteRoutingDataSource();
    routing.setTargetDataSources(Map.of("primary", primary, "replica", replica));
    routing.setDefaultTargetDataSource(primary);
    routing.afterPropertiesSet();
    // QUAN TRỌNG: lấy connection trễ đến câu SQL đầu tiên,
    // lúc đó transaction đã được đánh dấu readOnly → định tuyến mới đúng
    return new LazyConnectionDataSourceProxy(routing);
}

@Transactional(readOnly = true)   // → replica
public List<OrderSummary> list(Long customerId) { ... }
```

Từ Spring Framework 6.1.2 có cách gọn hơn, không cần tự viết routing: `new LazyConnectionDataSourceProxy(primary)` rồi `proxy.setReadOnlyDataSource(replica)`.

> **Bẫy: replication lag.** User vừa tạo đơn (ghi primary), trang chuyển sang danh sách (đọc replica) → **không thấy đơn vừa tạo**. Đây là vấn đề *read-your-writes*. Cách xử lý: đọc từ primary trong vài giây sau khi user ghi (đánh dấu trong session/cookie), hoặc trả luôn dữ liệu vừa ghi trong response, hoặc chỉ dùng replica cho màn hình chấp nhận dữ liệu cũ (báo cáo, thống kê). Theo dõi độ trễ: `SELECT now() - pg_last_xact_replay_timestamp();` trên replica.

### Partitioning (PostgreSQL)

Chia một bảng lớn thành nhiều bảng con theo một cột, nhưng ứng dụng vẫn query như một bảng.

```sql
CREATE TABLE orders (
    id          bigint       NOT NULL,
    customer_id bigint       NOT NULL,
    created_at  timestamptz  NOT NULL,
    status      text         NOT NULL,
    PRIMARY KEY (id, created_at)          -- PK/unique BẮT BUỘC chứa partition key
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2026_11 PARTITION OF orders
    FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
```

| Lợi ích | Điều kiện / bẫy |
|---|---|
| Query có `created_at` chỉ quét partition liên quan (**partition pruning**) | query **không** có partition key → quét **mọi** partition, chậm hơn cả bảng thường |
| Xoá dữ liệu cũ = `DROP`/`DETACH PARTITION` trong tích tắc, thay vì `DELETE` hàng triệu dòng tạo bloat | phải tạo partition trước khi dữ liệu đến — dùng `pg_partman` hoặc job định kỳ |
| Vacuum, index nhỏ hơn trên từng partition | unique constraint toàn cục không có nếu không chứa partition key |

### Sharding

Chia dữ liệu ra **nhiều database**, mỗi DB giữ một phần theo **shard key**.

| Quyết định | Lựa chọn | Lưu ý |
|---|---|---|
| Shard key | `tenant_id`, `customer_id` | chọn sao cho **hầu hết query chỉ chạm một shard**; key sai = mọi query phải hỏi mọi shard |
| Cách chia | hash (đều tải) / range (dễ quét theo khoảng) / bảng tra (directory) | hash dùng **consistent hashing** để thêm shard không phải di chuyển hết dữ liệu |
| Giao dịch xuyên shard | tránh | dùng saga/outbox (chương 8) |
| Công cụ | Citus (PostgreSQL), Vitess (MySQL), hoặc tự định tuyến ở app | tự làm thì phải tự lo rebalance, migration, backup từng shard |

> **Lời khuyên:** sharding làm mọi thứ khó hơn — join, unique, migration, báo cáo, debug. Hãy chắc chắn bạn đã vắt kiệt bước 1–5. Một PostgreSQL được tuning tốt trên máy mạnh chịu được nhiều hơn bạn nghĩ.

### PgBouncer — lưu ý cho Java

PgBouncer ở chế độ **transaction pooling** cho phép hàng nghìn client dùng chung vài chục connection thật, nhưng connection bị đổi giữa các transaction. Những thứ gắn với **session** sẽ hỏng: `SET` không có `LOCAL`, advisory lock mức session, `LISTEN/NOTIFY`, temp table. Prepared statement của JDBC cần PgBouncer 1.21+ (`max_prepared_statements`) hoặc tắt server-side prepare (`prepareThreshold=0`).

---

# 8. Distributed System

## 8.1 Vì sao khó

8 fallacies of distributed computing (tóm tắt): network luôn tin cậy, latency bằng 0, bandwidth vô hạn, network an toàn, topology không đổi, một admin, transport cost bằng 0, network đồng nhất — **tất cả đều sai**.

Failure model thực tế:

| Loại | Ví dụ |
|---|---|
| Fail-stop | process chết hẳn |
| Crash-recovery | chết rồi bật lại, mất state memory |
| Omission | mất request/response |
| Timing | chậm bất thường |
| Byzantine | trả lời sai (hiếm trong hệ thống nội bộ) |
| Partial failure | một phần hệ thống lỗi |

Điểm cốt lõi: **không phân biệt được "chưa xử lý" và "đã xử lý nhưng mất response"**. Vì vậy cần idempotency + timeout + retry có kiểm soát.

## 8.2 Idempotency

> **Nói cách khác:** idempotency là "làm lại vẫn không sao". Bấm thang máy 5 lần vẫn chỉ đến một lần; chuyển tiền 5 lần thì không.

Một operation idempotent nếu gọi nhiều lần với cùng logical request cho cùng kết quả.

```http
POST /payments
Idempotency-Key: 82188f50-49e9-4fb7-94ad-4c35a0bc1e43
```

```sql
CREATE TABLE idempotency_key (
    key VARCHAR(100) PRIMARY KEY,
    request_hash VARCHAR(64) NOT NULL,
    response_status INT,
    response_body JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Flow:

```text
request -> hash body + key
   |
   +-- key tồn tại, hash khác  -> 409 Conflict
   |
   +-- key tồn tại, hash giống -> trả response đã lưu
   |
   +-- chưa có -> INSERT ... ON CONFLICT DO NOTHING
                    |
                    +-- insert thắng -> xử lý -> lưu response
                    +-- insert thua  -> đọc response (hoặc 409 nếu đang xử lý)
```

Unique constraint là **lớp bảo vệ cuối cùng** chống race giữa hai instance.

## 8.3 Timeout

```text
A -> B (timeout 2s)
       |
       +-- B chậm 5s
             |
             v
       A bỏ chờ, thread được giải phóng
       (nhưng B vẫn có thể đang xử lý!)
```

Timeout phải có ở **mọi tầng**:

| Tầng | Ví dụ |
|---|---|
| Connect | 1–3s |
| Read/socket | theo SLA downstream |
| Request tổng | deadline budget |
| DB statement | `statement_timeout` |
| Transaction | `@Transactional(timeout=...)` |
| Kafka/Rabbit | consumer timeout, ack timeout |

**Deadline propagation**: nếu request tổng có 3s, service A đã dùng 2s thì gọi B chỉ còn 1s. Truyền deadline qua header (`grpc-timeout`, `X-Request-Deadline`).

> **Bẫy:** timeout phía client ngắn hơn timeout phía server có thể gây retry trong khi server vẫn đang xử lý → duplicate. Luôn thiết kế idempotent.

## 8.4 Retry

Chỉ retry khi:

- lỗi **transient** (timeout, 503, connection reset);
- operation **idempotent** hoặc có idempotency key;
- có giới hạn số lần + backoff + jitter.

Không retry:

- 400/401/403/404/422;
- business validation fail;
- lỗi đã xác định là permanent.

```java
// exponential backoff + jitter
delay = min(cap, base * 2^attempt) * random(0.5, 1.0)
```

Retry storm: 1000 request × 3 retry = 3000 call đánh vào downstream đang chết. Cần circuit breaker + rate limit + backoff.

## 8.5 Circuit breaker

```text
CLOSED --(failure rate > threshold)--> OPEN
OPEN --(sau wait duration)--> HALF_OPEN
HALF_OPEN --(test OK)--> CLOSED
HALF_OPEN --(test fail)--> OPEN
```

Resilience4j:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      payment:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 20
        failureRateThreshold: 50
        slowCallRateThreshold: 60
        slowCallDurationThreshold: 2s
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 5
```

Lợi ích: fail fast, bảo vệ caller (không treo thread) và downstream (không bị đánh thêm).

## 8.6 Bulkhead và rate limiting

**Bulkhead**: chia pool riêng cho từng downstream để một service chậm không chiếm hết thread.

```text
OrderService
  +-- paymentPool (10 thread)
  +-- inventoryPool (10 thread)
  +-- emailPool (4 thread)
```

**Rate limiting**:

| Thuật toán | Đặc điểm |
|---|---|
| Fixed window | đơn giản, có burst ở biên |
| Sliding window | mượt hơn |
| Token bucket | cho burst có kiểm soát |
| Leaky bucket | đầu ra đều |

Redis + Lua để atomic:

```lua
local current = redis.call('INCR', KEYS[1])
if current == 1 then redis.call('PEXPIRE', KEYS[1], ARGV[1]) end
if current > tonumber(ARGV[2]) then return 0 end
return 1
```

## 8.7 Distributed lock

```text
SET lock:order:123 <token> NX PX 30000
```

Giải phóng phải kiểm tra token (Lua) để không xoá lock của người khác:

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
  return redis.call('DEL', KEYS[1])
end
return 0
```

Hạn chế:

- Redis failover có thể làm mất lock (Redlock cũng không giải quyết triệt để).
- GC pause/clock skew làm lock hết hạn khi client vẫn đang xử lý.
- **Fencing token** (số tăng dần) là cách an toàn hơn: mỗi lần lấy lock nhận token tăng; storage từ chối ghi nếu token cũ hơn.

Lựa chọn khác: PostgreSQL advisory lock (`pg_try_advisory_lock`), ShedLock cho scheduled job, ZooKeeper/etcd (consensus mạnh hơn).

## 8.8 Outbox pattern

> **Nói cách khác:** thay vì ghi DB rồi gửi Kafka (hai nơi, dễ lệch), ta ghi một "tờ giấy nhắn" vào cùng DB trong cùng transaction. Một worker đọc tờ giấy đó và gửi đi sau. Gửi lỗi thì tờ giấy vẫn còn, gửi lại được.

Vấn đề dual-write:

```java
@Transactional
public void createOrder() {
    orderRepository.save(order);          // DB commit
    kafkaTemplate.send("order-created", event);  // có thể fail
}
```

Hai kết quả xấu: DB commit nhưng message mất; message gửi nhưng DB rollback.

Outbox:

```sql
BEGIN;
INSERT INTO orders(...) VALUES (...);
INSERT INTO outbox_event(id, aggregate_id, type, payload, created_at)
VALUES (:id, :orderId, 'OrderCreated', :payload, now());
COMMIT;
```

Publisher (polling hoặc CDC/Debezium) đọc outbox → publish → mark published.

Ưu điểm: atomic giữa state và event **trong cùng DB**.

Nhược điểm: vẫn có thể publish trùng (publish xong, crash trước khi mark) → consumer phải idempotent.

Bảng outbox cần: index trên `(published_at, created_at)`, cleanup định kỳ, payload nhỏ, idempotent publisher.

## 8.9 Inbox pattern

Consumer lưu `event_id` đã xử lý trong **cùng transaction** với business update:

```java
@Transactional
public void consume(OrderCreated event) {
    if (inboxRepository.exists(event.id())) return;

    businessHandler.handle(event);
    inboxRepository.save(new InboxEvent(event.id()));
}
```

Unique constraint trên `event_id` chống race. Đây là **idempotent consumer** chuẩn.

## 8.10 Saga

Không dùng 2PC cho microservice (blocking, coordinator single point, không phù hợp scale). Dùng saga:

```text
T1 Create Order
T2 Reserve Stock
T3 Charge Payment
T4 Create Shipment

Nếu T3 fail:
C2 Release Stock
C1 Cancel Order
```

| Kiểu | Ưu | Nhược |
|---|---|---|
| Orchestration | dễ hiểu, tập trung | orchestrator phức tạp, single point |
| Choreography | loose coupling | khó theo dõi flow, khó debug |

Lưu ý:

- Compensation **không phải rollback hoàn hảo** (email đã gửi không "unsend" được).
- Compensation phải idempotent.
- Cần lưu state saga (bảng `saga_instance`, `saga_step`).
- Có thể dùng **semantic lock** (trạng thái PENDING) để tránh thao tác sai trong lúc chờ.

## 8.11 Eventual consistency

```text
10:00:00.000  Order created
10:00:00.200  Inventory updated
```

Trong 200ms đó, hệ thống **không nhất quán**. Đây là bình thường, không phải bug.

Thiết kế API/UI phải phản ánh điều đó:

```text
PENDING -> PROCESSING -> CONFIRMED
                     \-> FAILED
```

Đừng trả "thành công" cho user khi chưa chắc; hãy trả `202 Accepted` + trạng thái để poll, hoặc hiển thị "đang xử lý".

## 8.12 Exactly-once là gì?

Trong thực tế:

```text
at-most-once  = có thể mất
at-least-once = có thể trùng
exactly-once  = at-least-once + khử trùng (idempotent)
```

Kafka transaction chỉ đảm bảo exactly-once **trong phạm vi Kafka** (read-process-write). Khi ghi ra DB bên ngoài, vẫn cần idempotent consumer hoặc transactional outbox.

## 8.13 CAP và nhất quán

- **C**onsistency, **A**vailability, **P**artition tolerance: khi có partition, phải chọn C hoặc A.
- Hầu hết hệ thống thực tế chọn **AP + eventual consistency** cho read, **CP** cho giao dịch tiền tệ.
- PACELC: kể cả khi không có partition, vẫn phải đánh đổi **L**atency và **C**onsistency.

---

# 9. Kafka và RabbitMQ

## 9.1 Kafka mental model

> **Nói cách khác:** Kafka giống một cuốn nhật ký ghi theo thứ tự. Người đọc đánh dấu mình đã đọc đến trang nào (offset). Nhiều người đọc cùng lúc vẫn đọc được; muốn đọc lại từ đầu cũng được.

```text
Topic: order-events
Partition 0: [0][1][2][3]...
Partition 1: [0][1][2]...
Partition 2: [0][1][2][3][4]...
```

- Kafka là **distributed log**, không phải queue truyền thống.
- Message không bị xoá khi đọc; giữ theo retention (time/size) hoặc compaction.
- Consumer lưu **offset**, không phải broker xoá message.
- Ordering chỉ đảm bảo **trong một partition**.

## 9.2 Producer

```java
kafkaTemplate.send("order-events", orderId, event);   // key = orderId
```

Cùng key → cùng partition (với partitioner mặc định) → giữ thứ tự cho cùng order.

Cấu hình quan trọng:

| Config | Ý nghĩa |
|---|---|
| `acks=all` | chờ tất cả ISR xác nhận (bền nhất) |
| `enable.idempotence=true` | chống duplicate do retry producer |
| `max.in.flight.requests.per.connection=5` | an toàn với idempotence |
| `retries` | số lần thử |
| `delivery.timeout.ms` | tổng thời gian giao |
| `linger.ms` | gom batch (tăng throughput, tăng latency) |
| `batch.size` | kích thước batch |
| `compression.type=lz4/zstd` | giảm băng thông |
| `min.insync.replicas=2` | broker-side, đi với `acks=all` |

`acks=all` + `min.insync.replicas=2` + `unclean.leader.election=false` là bộ ba bền vững.

## 9.3 Consumer group và rebalance

```text
Topic 4 partitions, group có 2 consumer:
C1 -> P0, P1
C2 -> P2, P3

Thêm C3 -> rebalance -> chia lại
```

- Số consumer active tối đa = số partition.
- `concurrency` trong `@KafkaListener` là số consumer thread trong **một** instance; parallelism thực tế vẫn bị giới hạn bởi partition.
- Rebalance làm consumer tạm dừng → chọn **cooperative sticky** để giảm dừng toàn bộ.
- `group.instance.id` (static membership) giảm rebalance khi restart ngắn.

## 9.4 Consumer config quan trọng

| Config | Ý nghĩa |
|---|---|
| `enable.auto.commit=false` | tự commit sau khi xử lý xong |
| `max.poll.records` | giới hạn số record mỗi lần poll |
| `max.poll.interval.ms` | thời gian tối đa giữa hai lần poll (vượt → bị kick) |
| `session.timeout.ms` | broker coi consumer chết sau bao lâu |
| `heartbeat.interval.ms` | tần suất heartbeat |
| `auto.offset.reset=earliest/latest` | không có offset thì đọc từ đâu |
| `fetch.min.bytes` | gom dữ liệu |
| `isolation.level=read_committed` | bỏ message chưa commit của transaction |

Bẫy: xử lý một batch quá lâu vượt `max.poll.interval.ms` → consumer bị loại khỏi group → rebalance → xử lý lại.

## 9.5 Delivery semantics

```text
At-most-once:  commit offset -> process        (có thể mất)
At-least-once: process -> commit offset        (có thể trùng)
```

Spring Kafka `AckMode`:

| Mode | Hành vi |
|---|---|
| `RECORD` | commit sau mỗi record |
| `BATCH` (default) | commit sau mỗi batch poll |
| `TIME` | commit theo thời gian |
| `COUNT` | commit sau N record |
| `MANUAL` | tự gọi `acknowledge()` |
| `MANUAL_IMMEDIATE` | commit ngay khi gọi |

## 9.6 Error handling và DLT

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template);
    var handler = new DefaultErrorHandler(recoverer,
            new FixedBackOff(1000L, 3));
    handler.addNotRetryableExceptions(ValidationException.class);
    return handler;
}
```

Nguyên tắc:

- Chỉ retry lỗi transient.
- Lỗi business/validation → DLT ngay.
- DLT phải **có người vận hành**: alert, dashboard, quy trình replay.
- Retry trong consumer block partition → cân nhắc retry topic (`@RetryableTopic`) để không chặn các message khác.

## 9.7 Consumer lag

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group order-service
```

Lag = `log-end-offset - committed-offset`.

Nguyên nhân tăng lag:

| Nguyên nhân | Xử lý |
|---|---|
| Consumer chậm (DB, downstream) | tối ưu xử lý, tăng partition |
| Số partition ít hơn concurrency | tăng partition (không giảm được) |
| Rebalance liên tục | static membership, tăng timeout |
| Poison message retry vô hạn | DLT |
| Traffic tăng | scale consumer + partition |

## 9.8 RabbitMQ mental model

```text
Producer -> Exchange --binding--> Queue -> Consumer
```

| Exchange | Routing |
|---|---|
| `direct` | routing key khớp chính xác |
| `topic` | pattern `*` (một từ), `#` (nhiều từ) |
| `fanout` | broadcast tất cả queue |
| `headers` | theo header |

Queue quan trọng:

- `durable=true` + message `persistent` → sống qua broker restart.
- **Quorum queue** (`x-queue-type=quorum`) thay cho classic mirrored (đã deprecated) — Raft-based, an toàn hơn.
- `x-message-ttl`, `x-max-length`, `x-dead-letter-exchange`.

## 9.9 Publisher confirms và consumer ack

```java
rabbitTemplate.setConfirmCallback((correlation, ack, cause) -> {
    if (!ack) log.error("Publish failed: {}", cause);
});
rabbitTemplate.setReturnsCallback(returned ->
        log.error("Unroutable: {}", returned));
```

- `publisher-confirm-type: correlated` + `publisher-returns: true` + `mandatory=true` để biết message không route được.
- Consumer manual ack: `basicAck`, `basicNack(requeue=false)` → DLX.
- `prefetch` (QoS) giới hạn số message chưa ack mỗi consumer → tránh ôm quá nhiều.

## 9.10 Retry và DLQ

```text
Main Queue
   | fail
   v
Retry Queue (TTL 30s)
   | hết TTL
   v
Main Exchange
   | quá N lần
   v
DLQ
```

Hai cách:

| Cách | Ai điều khiển | Ưu / nhược |
|---|---|---|
| Manual republish | application | linh hoạt, phải xử lý publish fail + confirm |
| `nack/reject` + DLX | broker | đơn giản, ít linh hoạt |

Header `x-retry-count` (hoặc `x-death`) để đếm số lần.

## 9.11 Kafka vs RabbitMQ

| Tiêu chí | Kafka | RabbitMQ |
|---|---|---|
| Mô hình | distributed log | message broker/queue |
| Throughput | rất cao | cao |
| Ordering | theo partition | theo queue (một consumer) |
| Replay | có (offset) | không (message bị xoá sau ack) |
| Routing | đơn giản (topic/partition) | rất linh hoạt (exchange/binding) |
| Retention | theo thời gian/kích thước | đến khi ack |
| Use case | event streaming, log, CDC | task queue, routing phức tạp, RPC |

> Chọn Kafka khi cần **event log, replay, throughput lớn, nhiều consumer độc lập**. Chọn RabbitMQ khi cần **routing linh hoạt, task distribution, per-message ack/priority**.

---

# 10. System Design

## 10.1 Ví dụ: hệ thống đặt hàng

```text
Client
  |
  v
API Gateway  (auth, rate limit, routing)
  |
  v
Order Service ---- PostgreSQL
  |                   |
  |                   +-- outbox_event
  |
  +--> Kafka (order-events)
          |
          +--> Inventory Service --> PostgreSQL
          |
          +--> Payment Service  --> PostgreSQL
          |
          +--> Notification Service --> RabbitMQ / email
```

Luồng tạo order:

1. Validate request + kiểm tra `Idempotency-Key`.
2. Tạo order `PENDING` + outbox event trong **cùng transaction**.
3. Commit.
4. Publisher gửi `OrderCreated`.
5. Inventory reserve stock (idempotent).
6. Payment charge (idempotent).
7. Saga/orchestrator cập nhật trạng thái `CONFIRMED` hoặc compensate.

## 10.2 Capacity estimation

```text
Giả sử: 1 triệu user, 10% active/ngày, 20 request/user/ngày
=> 2 triệu request/ngày
=> ~23 request/s trung bình
=> đỉnh gấp 5-10 lần: ~150-230 req/s

Mỗi request đọc/ghi 2KB:
=> ~300-500 KB/s (không lớn)

DB: 2 triệu order/ngày, giữ 2 năm
=> ~1.5 tỷ row -> cần partition/archive
```

Con số giúp tránh over-engineer. Nhưng luôn kiểm tra lại với business thật.

## 10.3 Cache

Pattern phổ biến — **cache-aside**:

```text
read:
  cache hit  -> return
  cache miss -> DB -> set cache -> return

write:
  update DB -> delete cache (không set giá trị mới ngay)
```

Vì sao **delete** thay vì update cache: tránh race giữa hai writer ghi cache theo thứ tự khác DB.

Các vấn đề:

| Vấn đề | Mô tả | Giải pháp |
|---|---|---|
| Cache stampede | nhiều request cùng miss | single-flight/mutex, stale-while-revalidate |
| Cache penetration | query key không tồn tại mãi | cache null ngắn hạn, bloom filter |
| Cache avalanche | nhiều key hết hạn cùng lúc | TTL jitter |
| Hot key | một key bị đọc cực nhiều | local cache, replicate key |
| Inconsistency | cache cũ sau update | invalidate sau commit, TTL ngắn, CDC |

TTL nên có **jitter**:

```java
Duration ttl = baseTtl.plusSeconds(ThreadLocalRandom.current().nextLong(0, 60));
```

Hai tầng cache: Caffeine (local, L1) + Redis (distributed, L2). L1 giảm latency, L2 chia sẻ giữa instance; nhưng invalidate L1 giữa các node cần pub/sub hoặc TTL ngắn.

## 10.4 Pagination

| Kiểu | Ưu | Nhược |
|---|---|---|
| Offset (`LIMIT/OFFSET`) | đơn giản, nhảy trang được | chậm khi offset lớn, dữ liệu lệch khi có insert |
| Cursor/keyset (`WHERE (created_at, id) < (...)`) | nhanh, ổn định | không nhảy trang tùy ý |

```sql
-- keyset
SELECT *
FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Cần index đúng thứ tự `(created_at, id)`.

## 10.5 API design

- Dùng đúng HTTP semantics: `GET` an toàn, `PUT` idempotent, `DELETE` idempotent, `POST` tạo mới.
- Idempotency-Key cho `POST` quan trọng.
- Lỗi theo RFC 9457 (`application/problem+json`).
- Versioning: URI (`/v1/...`) đơn giản; header linh hoạt hơn nhưng khó debug.
- Không trả entity DB trực tiếp; dùng DTO.
- Pagination, filtering, sorting phải có giới hạn.
- `202 Accepted` + `Location` cho tác vụ async.
- `ETag`/`If-Match` cho optimistic concurrency ở tầng API.

Bảng status code:

| Code | Dùng khi |
|---|---|
| 200 | OK |
| 201 | Created (+ `Location`) |
| 202 | Accepted (xử lý async) |
| 204 | No Content |
| 400 | Request sai format |
| 401 | Chưa xác thực |
| 403 | Đã xác thực nhưng không có quyền |
| 404 | Không tồn tại |
| 409 | Conflict (version, idempotency, state) |
| 422 | Đúng format nhưng vi phạm business rule |
| 429 | Rate limited (+ `Retry-After`) |
| 500 | Lỗi server |
| 502/503/504 | Lỗi gateway/downstream |

## 10.6 Kiến trúc ứng dụng

| Kiểu | Khi nào |
|---|---|
| Layered (controller/service/repository) | mặc định, đơn giản |
| Hexagonal (ports & adapters) | domain phức tạp, nhiều integration |
| Modular monolith | **nên bắt đầu ở đây** |
| Microservices | khi cần scale/deploy độc lập thật sự |
| CQRS | read/write khác nhau rõ rệt |
| Event sourcing | cần audit đầy đủ, replay state |

> **Lời khuyên:** đừng bắt đầu bằng microservices. Modular monolith với boundary rõ ràng cho phép tách sau này dễ hơn nhiều so với việc gộp microservices sai.

## 10.7 Hexagonal và modular monolith trong thực tế

> **Nói cách khác:** đặt nghiệp vụ (domain) ở giữa, không phụ thuộc framework. Mọi thứ bên ngoài (HTTP, DB, Kafka) là "adapter" cắm vào qua interface ("port"). Khi đổi Postgres sang thứ khác hay đổi REST sang gRPC, phần lõi không phải sửa.

Cấu trúc package gợi ý cho một module `order`:

```text
com.shop.order
 ├── domain/            # entity, value object, domain service, domain event — KHÔNG import Spring/JPA
 │    ├── Order.java
 │    └── OrderPlaced.java
 ├── application/       # use case: điều phối transaction, gọi port
 │    ├── PlaceOrderUseCase.java
 │    └── port/
 │         ├── in/PlaceOrderCommand.java
 │         └── out/OrderRepository.java, PaymentGateway.java   # interface
 ├── adapter/
 │    ├── in/web/OrderController.java         # REST → use case
 │    ├── in/messaging/PaymentEventListener.java
 │    ├── out/persistence/JpaOrderRepository.java   # implement port out
 │    └── out/payment/StripePaymentGateway.java
 └── OrderModuleApi.java   # thứ duy nhất module khác được gọi
```

Quy tắc phụ thuộc: `adapter → application → domain`, không bao giờ ngược lại. Module khác chỉ được gọi `OrderModuleApi` hoặc nghe event, không được với tay vào repository của `order`.

Giữ quy tắc này bằng test (xem [12.5](#125-testing-nâng-cao-serviceconnection-awaitility-archunit)) hoặc dùng **Spring Modulith** để kiểm tra boundary giữa các module tự động.

> **Bẫy:** áp hexagonal cho CRUD đơn giản → mỗi field đi qua 4 lớp mapping, code phình gấp ba mà không có lợi ích. Hexagonal đáng tiền khi domain có quy tắc phức tạp hoặc nhiều integration. CRUD cứ dùng layered.

## 10.8 Redis thực chiến

> **Nói cách khác:** Redis là một cái `HashMap` khổng lồ nằm trong RAM của một máy khác, ai trong cluster cũng với tới được, mỗi thao tác mất dưới 1 ms. Nhanh vì ở trong RAM và xử lý lệnh **tuần tự trên một thread** — nên một lệnh chậm sẽ làm **tất cả** client phải chờ.

### Chọn kiểu dữ liệu theo bài toán

| Kiểu | Hình dung | Bài toán điển hình | Lệnh chính |
|---|---|---|---|
| String | một ô nhớ | cache object (JSON), counter, idempotency key | `GET`, `SET ... EX NX`, `INCR` |
| Hash | một object nhiều field | giỏ hàng, profile — sửa từng field không cần ghi lại cả object | `HSET`, `HGET`, `HINCRBY` |
| List | hàng đợi hai đầu | danh sách gần đây (giữ 100 phần tử mới nhất) | `LPUSH`, `LTRIM`, `LRANGE` |
| Set | tập không trùng | đã xem / đã like, tag | `SADD`, `SISMEMBER` |
| Sorted Set | tập có điểm, tự sắp xếp | bảng xếp hạng, rate limit sliding window, lịch hẹn giờ | `ZADD`, `ZRANGE`, `ZREMRANGEBYSCORE` |
| Stream | log có consumer group (giống Kafka mini) | hàng đợi nhẹ, cần ack | `XADD`, `XREADGROUP`, `XACK` |
| HyperLogLog | bộ đếm xấp xỉ | đếm user duy nhất mỗi ngày (sai số ~0.8%, chỉ ~12 KB) | `PFADD`, `PFCOUNT` |
| Bitmap | mảng bit | điểm danh theo ngày, feature flag theo user id | `SETBIT`, `BITCOUNT` |

### Đặt tên key và TTL

```text
<service>:<entity>:<id>[:<field>]
order:v2:123             ← có version: đổi format JSON thì tăng v3, không cần xoá cache cũ
rl:login:user:42:202611051230
idem:payment:7f3a...
```

- **Mọi key cache đều phải có TTL.** Key không TTL là memory leak chậm.
- Thêm **jitter** cho TTL (xem [10.3](#103-cache)).
- Giữ key ngắn vừa phải: hàng chục triệu key thì vài byte mỗi key cũng thành GB.

### Lệnh nguy hiểm trên production

| Đừng | Vì sao | Thay bằng |
|---|---|---|
| `KEYS *` | quét toàn bộ, chặn Redis vài giây | `SCAN` với `COUNT` |
| `DEL` một key cực lớn | giải phóng bộ nhớ đồng bộ, chặn thread | `UNLINK` (giải phóng nền) |
| `HGETALL`/`SMEMBERS`/`LRANGE 0 -1` trên tập triệu phần tử | O(N), trả về hàng trăm MB | `HSCAN`/`SSCAN`, lấy theo trang |
| `FLUSHALL`, `FLUSHDB` | xoá hết | đổi tên/tắt bằng ACL trên production |
| Lua script chạy lâu | Lua chạy nguyên khối, chặn mọi lệnh khác | giữ script ngắn, O(1)/O(log N) |

Tìm **big key** và **hot key**:

```bash
redis-cli --bigkeys                 # key lớn nhất theo từng kiểu
redis-cli --memkeys                 # theo bộ nhớ
redis-cli --hotkeys                 # cần maxmemory-policy kiểu LFU
redis-cli MEMORY USAGE order:v2:123
redis-cli SLOWLOG GET 10            # lệnh chậm gần đây
redis-cli INFO memory | grep used_memory_human
```

### Giảm số lần round-trip

| Kỹ thuật | Atomic? | Dùng khi |
|---|---|---|
| **Pipeline** — gửi 100 lệnh một lượt, đọc 100 kết quả | không | ghi/đọc hàng loạt, không phụ thuộc nhau |
| `MULTI/EXEC` — transaction | các lệnh chạy liền nhau, nhưng **không rollback** khi một lệnh lỗi | nhóm lệnh cần chạy liền |
| **Lua script** | có, chạy nguyên khối | đọc → quyết định → ghi (lock, rate limit) |

Ví dụ rate limit **fixed window** đúng — `INCR` và `EXPIRE` phải atomic, nếu không, app crash giữa hai lệnh để lại key không bao giờ hết hạn và user bị chặn vĩnh viễn:

```lua
-- KEYS[1] = rl:api:user:42:<phút hiện tại>, ARGV[1] = window (giây), ARGV[2] = limit
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
if n > tonumber(ARGV[2]) then return 0 end
return 1
```

Cần sliding window hoặc token bucket chuẩn → dùng thư viện (Bucket4j có backend Redis) thay vì tự viết.

### Redis là cache hay là database?

| | Cache | Lưu dữ liệu thật (session, lock, rate limit, queue) |
|---|---|---|
| `maxmemory-policy` | `allkeys-lru` / `allkeys-lfu` — hết RAM thì xoá key cũ | `noeviction` — hết RAM thì **báo lỗi**, không âm thầm xoá |
| Persistence | có thể tắt | bật **AOF** (`appendfsync everysec`) + RDB snapshot |
| Mất Redis thì sao | chậm hơn, đọc DB | mất dữ liệu — cần replica + Sentinel/Cluster |

> **Bẫy:** dùng chung một Redis cho cả cache (`allkeys-lru`) và lock/session → lúc đầy RAM, Redis xoá luôn lock và session. Tách instance hoặc ít nhất tách DB/policy.

### Spring Boot với Redis

```yaml
spring:
  data:
    redis:
      host: redis
      port: 6379
      timeout: 300ms           # timeout mỗi lệnh — BẮT BUỘC đặt
      connect-timeout: 500ms
  cache:
    type: redis
    redis:
      time-to-live: 10m
      key-prefix: "shop:"
```

```java
@Configuration
@EnableCaching
class CacheConfig {
    @Bean
    RedisCacheManagerBuilderCustomizer cacheTtl() {
        return builder -> builder
            .withCacheConfiguration("products", RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(30))
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                    .fromSerializer(RedisSerializer.json())));
    }
}

@Cacheable(cacheNames = "products", key = "#id", sync = true)   // sync = true: chống stampede trong một instance
public ProductDto getProduct(long id) { ... }

@CacheEvict(cacheNames = "products", key = "#id")
public void updateProduct(long id, UpdateProduct cmd) { ... }
```

| Bẫy | Hậu quả | Cách tránh |
|---|---|---|
| `RedisTemplate` mặc định dùng **JDK serialization** | value là byte khó đọc, đổi class là không đọc lại được, rủi ro deserialization | `StringRedisTemplate` hoặc serializer JSON |
| Không đặt timeout | Redis treo → mọi request treo theo | `timeout` vài trăm ms |
| Redis chết → API chết | cache lẽ ra chỉ để tăng tốc | bắt lỗi cache, fallback DB (kèm circuit breaker để DB không bị dội), `CacheErrorHandler` |
| `@Cacheable` gọi từ cùng class | proxy bị bỏ qua, không cache | xem [6.4](#64-proxy-và-self-invocation) |
| `@CacheEvict` chạy trước khi transaction commit | request khác kịp đọc DB cũ và set lại cache cũ | evict **sau commit** (`@TransactionalEventListener(phase = AFTER_COMMIT)`) |
| Redis Cluster + lệnh nhiều key (`MGET`, Lua nhiều key) | lỗi `CROSSSLOT` | đặt **hash tag**: `cart:{42}:items`, `cart:{42}:total` cùng slot |

## 10.9 Thiết kế code: SOLID, design pattern và DDD tối thiểu

> **Nói cách khác:** kiến trúc (10.6–10.7) là chia nhà thành phòng. Mục này là cách sắp đồ **trong từng phòng** sao cho 6 tháng sau người khác (hoặc chính bạn) vẫn sửa được mà không làm đổ cả tủ.

### SOLID bằng ví dụ Spring

| Nguyên tắc | Câu dễ nhớ | Dấu hiệu vi phạm | Ví dụ sửa |
|---|---|---|---|
| **S** — Single Responsibility | một class chỉ có **một lý do để thay đổi** | `OrderService` 2.000 dòng: tính giá, gửi mail, gọi payment, xuất PDF | tách `PricingService`, `OrderNotifier`, `InvoiceExporter` |
| **O** — Open/Closed | thêm tính năng bằng **thêm class**, không sửa `if/else` cũ | `switch (paymentType)` xuất hiện ở 5 chỗ | Strategy (bên dưới) |
| **L** — Liskov Substitution | class con thay được class cha mà không bất ngờ | override rồi ném `UnsupportedOperationException` | tách interface nhỏ hơn |
| **I** — Interface Segregation | interface nhỏ, đúng nhu cầu người dùng | interface 20 method, mỗi chỗ chỉ cần 2 | `OrderReader`, `OrderWriter` |
| **D** — Dependency Inversion | phụ thuộc vào **interface**, không vào chi tiết | domain `import` thẳng `StripeClient` | domain gọi `PaymentGateway` (port), Stripe là adapter |

### Pattern bạn đang dùng hằng ngày mà không gọi tên

| Pattern | Ở đâu trong Spring/Java | Khi nào tự viết |
|---|---|---|
| **Strategy** | `PasswordEncoder`, `ResourceLoader` | nhiều cách làm cùng một việc: thanh toán, tính phí ship, xuất file |
| **Template Method** | `JdbcTemplate`, `TransactionTemplate`, `RestTemplate` | khung quy trình cố định, chỉ vài bước thay đổi |
| **Factory / Static factory** | `List.of`, `Duration.ofSeconds`, `BeanFactory` | tạo object hợp lệ có tên rõ nghĩa: `Order.place(...)` thay vì `new Order()` rồi 10 setter |
| **Builder** | `RestClient.builder()`, `HttpRequest.newBuilder()` | object nhiều tham số tuỳ chọn |
| **Proxy / Decorator** | AOP, `@Transactional`, `@Cacheable` | thêm hành vi (cache, retry, metric) quanh một interface mà không sửa nó |
| **Adapter** | `HandlerAdapter`, các adapter trong hexagonal | bọc API bên thứ ba thành interface của mình |
| **Observer** | `ApplicationEventPublisher`, `@EventListener` | tách việc phụ (gửi mail, ghi audit) khỏi việc chính |
| **Chain of Responsibility** | Servlet `Filter`, Spring Security filter chain | pipeline kiểm tra/biến đổi request |
| **State** | — | vòng đời có quy tắc chuyển trạng thái: order, payment, ticket |

**Strategy với Spring — không còn `switch`:**

```java
public interface PaymentMethod {
    String type();                       // "CARD", "MOMO", "COD"
    PaymentResult pay(PaymentRequest request);
}

@Component class CardPayment implements PaymentMethod { ... }
@Component class MomoPayment implements PaymentMethod { ... }

@Service
class PaymentService {
    private final Map<String, PaymentMethod> methods;

    PaymentService(List<PaymentMethod> all) {          // Spring inject mọi bean implement interface
        this.methods = all.stream().collect(Collectors.toMap(PaymentMethod::type, m -> m));
    }

    PaymentResult pay(PaymentRequest request) {
        PaymentMethod method = methods.get(request.type());
        if (method == null) throw new UnsupportedPaymentTypeException(request.type());
        return method.pay(request);
    }
}
```

Thêm ví ZaloPay = thêm một class `@Component`, không sửa dòng nào của `PaymentService` — đó chính là **Open/Closed**.

**State bằng enum — chặn chuyển trạng thái sai ngay tại một chỗ:**

```java
public enum OrderStatus {
    NEW, PAID, SHIPPED, CANCELLED;

    private static final Map<OrderStatus, Set<OrderStatus>> ALLOWED = Map.of(
        NEW,       EnumSet.of(PAID, CANCELLED),
        PAID,      EnumSet.of(SHIPPED, CANCELLED),
        SHIPPED,   EnumSet.noneOf(OrderStatus.class),
        CANCELLED, EnumSet.noneOf(OrderStatus.class));

    public boolean canMoveTo(OrderStatus next) {
        return ALLOWED.get(this).contains(next);
    }
}
```

**Observer sau commit — gửi mail chỉ khi đơn đã thật sự lưu:**

```java
@Transactional
public void place(PlaceOrder cmd) {
    Order order = repo.save(Order.place(cmd));
    events.publishEvent(new OrderPlaced(order.getId()));
}

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
void onPlaced(OrderPlaced e) { mailer.sendConfirmation(e.orderId()); }
```

> **Lưu ý:** event trong bộ nhớ sẽ **mất** nếu app crash ngay sau commit. Việc bắt buộc phải xảy ra (gửi sang service khác) → dùng **outbox** ([8.8](#88-outbox-pattern)). Spring Modulith có sẵn "event publication registry" lưu event vào DB cho việc này.

### DDD tối thiểu cần biết

Không cần đọc hết sách DDD để dùng được những ý quan trọng nhất:

| Khái niệm | Nói đơn giản | Ví dụ |
|---|---|---|
| **Ubiquitous language** | code dùng **đúng từ** nghiệp vụ dùng | nghiệp vụ nói "huỷ đơn" → method `cancel()`, không phải `updateStatus(4)` |
| **Entity** | có danh tính, sống lâu, thay đổi theo thời gian | `Order` (id 123 vẫn là đơn đó dù đổi trạng thái) |
| **Value object** | không có danh tính, so sánh bằng giá trị, bất biến | `Money(100000, VND)`, `Address` — dùng `record` |
| **Aggregate** | cụm object luôn phải nhất quán với nhau, chỉ sửa qua **gốc** | `Order` + `OrderLine`: không ai sửa `OrderLine` trực tiếp |
| **Domain event** | "điều gì đó đã xảy ra" trong nghiệp vụ | `OrderPaid`, `StockReserved` |
| **Bounded context** | một từ có thể nghĩa khác nhau ở mỗi vùng | "Product" ở Catalog (mô tả, ảnh) khác "Product" ở Warehouse (vị trí kệ, số lượng) |

Quy tắc aggregate thực dụng:

1. **Một transaction sửa một aggregate.** Cần sửa nhiều aggregate → event + eventual consistency.
2. Aggregate tham chiếu nhau **bằng id**, không bằng object (`Long customerId`, không phải `Customer customer`).
3. Giữ aggregate **nhỏ** — aggregate to = lock to = tranh chấp nhiều.

**Anemic model vs rich model:**

```java
// Anemic: entity chỉ là túi getter/setter, quy tắc rải khắp các service
if (order.getStatus() == NEW || order.getStatus() == PAID) {
    order.setStatus(CANCELLED);
    order.setCancelledAt(Instant.now());
}

// Rich: entity tự bảo vệ quy tắc của nó — không ai có thể huỷ sai cách
public void cancel(Instant at, String reason) {
    if (!status.canMoveTo(CANCELLED)) {
        throw new IllegalOrderStateException(id, status, CANCELLED);
    }
    this.status = CANCELLED;
    this.cancelledAt = at;
    this.cancelReason = reason;
}
```

> **Bẫy over-engineering:** viết interface cho mọi service dù chỉ có một implementation, áp Factory/Strategy khi mới có **một** biến thể, chia 6 tầng cho màn hình CRUD. Quy tắc thực tế: **chờ đến biến thể thứ hai** rồi mới trừu tượng hoá (YAGNI — *You Aren't Gonna Need It*). Code đơn giản, dễ xoá có giá trị hơn code "linh hoạt" mà không ai dùng đến sự linh hoạt đó.

---

# 11. Debugging và Production Troubleshooting

## 11.1 Nguyên tắc

1. **Đo trước, đoán sau.** Không tối ưu dựa trên cảm giác.
2. **Chia latency theo tầng**, đừng nhìn tổng.
3. **Một thay đổi một lần**, ghi lại kết quả.
4. **Kiểm tra thay đổi gần nhất** (deploy, config, traffic, data).
5. **Có giả thuyết và cách bác bỏ**, không sửa mò.

## 11.2 API chậm

```text
1. Request tổng bao nhiêu? p50/p95/p99?
2. Thời gian nằm ở đâu?
   - gateway / network
   - application (CPU, lock)
   - DB (query, pool)
   - downstream (HTTP, cache)
   - serialization / logging
3. Có phải toàn bộ hay một số request?
4. Có theo user/tenant/region/endpoint cụ thể?
5. Có tương quan với deploy/GC/traffic không?
```

Công cụ: distributed tracing (OpenTelemetry), timing log, `jcmd`, async-profiler, `pg_stat_activity`, `EXPLAIN ANALYZE`.

Ví dụ chia latency:

```text
total 4.0s
  controller + service   50ms
  DB                    100ms
  external API          3.7s   <-- bottleneck
  serialization         150ms
```

## 11.3 5xx tăng đột ngột

Checklist:

1. Deploy gần đây? → rollback thử.
2. Log error theo `traceId`, gom nhóm theo exception.
3. Downstream có lỗi không? (payment, DB, Kafka)
4. Connection pool cạn? (`pending`, `timeout`)
5. Thread pool cạn? (queue size, active)
6. GC pause / CPU / memory?
7. Certificate hết hạn? DNS?
8. Config/secret thay đổi?

## 11.4 CPU cao

| Nguyên nhân | Dấu hiệu |
|---|---|
| Vòng lặp vô hạn | một thread RUNNABLE 100% |
| GC | CPU cao + GC log dày |
| Regex backtracking | một request treo, CPU tăng vọt |
| Serialization lớn | payload lớn, CPU trong Jackson |
| Crypto | TLS/hash nặng |
| Busy waiting | spin loop, `while(true)` không sleep |
| Logging quá nhiều | disk/CPU, đặc biệt debug log |

Công cụ: `top -H -p <pid>` → lấy tid → `jstack` tìm thread tương ứng; async-profiler CPU mode.

## 11.5 Memory cao

Phân biệt:

```text
heap cao nhưng ổn định sau GC      -> bình thường (cache, working set)
heap tăng dần sau mỗi full GC      -> leak
RSS cao nhưng heap thấp            -> native memory, direct buffer, thread stack, metaspace
```

Kiểm tra:

```bash
jcmd <pid> GC.heap_info
jcmd <pid> VM.native_memory summary
jcmd <pid> GC.class_histogram
jcmd <pid> GC.heap_dump /tmp/heap.hprof
```

## 11.6 Thread pool cạn

```text
pool=8, queue=200
mỗi task gọi downstream timeout 30s
=> throughput tối đa ~0.27 task/s
=> queue đầy rất nhanh
```

Tăng pool không giải quyết nếu downstream vẫn chậm; nó chỉ chuyển bottleneck sang downstream/DB/CPU.

Đúng hơn:

1. Giảm timeout.
2. Circuit breaker.
3. Bulkhead theo downstream.
4. Cache.
5. Tối ưu downstream.
6. Cuối cùng mới tăng pool (có kiểm soát).

## 11.7 Deadlock

```bash
jcmd <pid> Thread.print > threads.txt
grep -A 30 "Found one Java-level deadlock" threads.txt
```

DB deadlock:

```sql
SELECT * FROM pg_stat_activity WHERE wait_event_type = 'Lock';
SELECT pg_blocking_pids(:pid);
```

## 11.8 Kafka lag tăng

1. Consumer còn sống? (`consumer group state`)
2. Rebalance liên tục?
3. Xử lý chậm? (DB, downstream)
4. Poison message retry vô hạn?
5. Partition đủ chưa?
6. Traffic tăng?

## 11.9 Observability

Ba trụ cột:

| Trụ cột | Công cụ | Trả lời câu hỏi |
|---|---|---|
| Logs | Loki/ELK | chuyện gì đã xảy ra |
| Metrics | Prometheus/Grafana | hệ thống đang thế nào |
| Traces | Tempo/Jaeger | thời gian đi đâu |

**RED** cho service: Rate, Errors, Duration.
**USE** cho resource: Utilization, Saturation, Errors.

Metrics quan trọng:

```text
http_server_requests_seconds{quantile="0.99"}
http_server_requests_seconds_count{status="500"}
hikaricp_connections_pending
executor_queue_size
jvm_gc_pause_seconds
kafka_consumer_fetch_manager_records_lag
rabbitmq_queue_messages_ready
```

Logging:

- JSON structured, có `traceId`, `spanId`, `userId` (không log PII).
- Không log toàn bộ payload lớn.
- Log level đúng: `ERROR` cho lỗi cần người xử lý, `WARN` cho bất thường, `INFO` cho sự kiện nghiệp vụ.
- MDC phải được clear và propagate qua async.

SLO:

```text
SLI: tỉ lệ request thành công + latency p99
SLO: 99.9% request < 300ms trong 30 ngày
error budget: 0.1% ~ 43 phút/tháng
```

Alert nên dựa trên **triệu chứng người dùng thấy** (error rate, latency, availability), không chỉ CPU.

## 11.10 Observability thực hành với Spring Boot 3

> **Nói cách khác:** mục 11.9 nói *cần gì*; mục này nói *bật lên thế nào*. Spring Boot 3 dùng **Micrometer** làm lớp trung gian: code ghi metric/trace một lần, xuất ra Prometheus, OpenTelemetry… tuỳ cấu hình.

### Dependency

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>  <!-- metrics cho Prometheus -->
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
<dependency>  <!-- tracing qua OpenTelemetry -->
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
  <groupId>io.opentelemetry</groupId>
  <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

### Cấu hình

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true      # để Prometheus tính được p95/p99 đúng
  tracing:
    sampling:
      probability: 0.1                  # production: 1–10%, dev: 1.0
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces

logging:
  structured:
    format:
      console: ecs                      # Spring Boot 3.4+: log JSON (ecs hoặc logstash)
```

Khi đã có tracing, Spring Boot 3.2+ tự chèn `traceId`/`spanId` vào mỗi dòng log → từ một dòng log lỗi có thể nhảy thẳng sang trace trong Tempo/Jaeger.

### Metric và trace tự định nghĩa

```java
@Service
class PaymentService {

    private final ObservationRegistry observations;
    private final MeterRegistry meters;

    PaymentResult charge(Order order) {
        // Observation = vừa có timer metric, vừa có span trace
        return Observation.createNotStarted("payment.charge", observations)
                .lowCardinalityKeyValue("provider", order.paymentProvider())   // ít giá trị → OK làm tag
                .highCardinalityKeyValue("order.id", order.id().toString())     // chỉ vào trace, không thành tag metric
                .observe(() -> gateway.charge(order));
    }

    void onRefund(String reason) {
        meters.counter("payment.refund", "reason", reason).increment();
    }
}
```

> **Bẫy cardinality:** dùng `userId`, `orderId`, URL có ID làm tag metric → mỗi giá trị sinh một time series, Prometheus phình bộ nhớ rồi sập. Tag metric chỉ dùng giá trị hữu hạn (status, method, provider). ID cụ thể để vào trace hoặc log.

> **Bẫy async:** trace/MDC mất khi chuyển sang thread khác (`@Async`, `CompletableFuture`, executor tự tạo). Cách sửa: khai báo một bean `ContextPropagatingTaskDecorator` — Spring Boot 3.2+ tự gắn `TaskDecorator` này vào executor mà nó tạo cho `@Async`. Executor tự tạo bằng tay thì bọc bằng `ContextExecutorService.wrap(...)` (thư viện context-propagation).

```java
@Bean
TaskDecorator contextPropagatingTaskDecorator() {
    return new ContextPropagatingTaskDecorator();
}
```

## 11.11 Logging đúng cách

> **Nói cách khác:** log là hộp đen máy bay. Lúc sự cố, nó là thứ duy nhất kể lại chuyện gì đã xảy ra — nhưng chỉ khi bạn ghi **đủ ngữ cảnh**, **đúng mức độ**, và **không làm lộ dữ liệu nhạy cảm**.

### SLF4J: viết log đúng cú pháp

**SLF4J** là "ổ cắm" chuẩn (API), **Logback** là "thiết bị" thực sự ghi log (mặc định trong Spring Boot). Code chỉ phụ thuộc SLF4J.

```java
private static final Logger log = LoggerFactory.getLogger(PaymentService.class);  // hoặc Lombok @Slf4j

// ĐÚNG: placeholder {} — chỉ ghép chuỗi khi level đó được bật
log.info("Order {} paid, amount={}, provider={}", orderId, amount, provider);

// ĐÚNG: exception là tham số CUỐI, không có {} cho nó → in đủ stack trace
log.error("Charge failed for order {}", orderId, ex);

// SAI: ghép chuỗi luôn tốn CPU kể cả khi tắt debug
log.debug("Order: " + order);

// SAI: mất stack trace — không biết lỗi từ dòng nào
log.error("Charge failed: " + ex.getMessage());
```

Giá trị tốn kém để tính → dùng fluent API (SLF4J 2) với lambda:

```java
log.atDebug()
   .setMessage("Cart snapshot {}")
   .addArgument(() -> cart.toDebugJson())   // chỉ chạy khi DEBUG đang bật
   .log();
```

### Chọn level

| Level | Dùng cho | Ví dụ | Ai đọc |
|---|---|---|---|
| `ERROR` | lỗi cần **người** xử lý, request thất bại | không gọi được payment sau mọi lần retry | on-call, alert |
| `WARN` | bất thường nhưng hệ thống tự xử lý được | retry lần 2 thành công, fallback sang cache | review định kỳ |
| `INFO` | sự kiện nghiệp vụ quan trọng, khởi động/tắt | order placed, job xong (xử lý 1.234 bản ghi) | mọi người |
| `DEBUG` | chi tiết để debug, **tắt trên production** | giá trị trung gian, SQL | dev |
| `TRACE` | cực chi tiết | từng bước vòng lặp | hiếm khi |

Bật DEBUG tạm thời trên production **không cần deploy lại** qua Actuator:

```bash
curl -X POST localhost:8080/actuator/loggers/com.shop.payment \
     -H 'Content-Type: application/json' -d '{"configuredLevel":"DEBUG"}'
# xong nhớ trả về: -d '{"configuredLevel":null}'
```

### Anti-pattern hay gặp

| Anti-pattern | Vấn đề | Thay bằng |
|---|---|---|
| **Log rồi ném lại** (`log.error(...); throw e;`) ở mọi tầng | một lỗi in 4 lần, khó đọc, khó đếm | log **một lần** ở nơi xử lý cuối cùng (`@RestControllerAdvice`), các tầng dưới chỉ bọc thêm ngữ cảnh vào exception |
| Log trong vòng lặp lớn | hàng triệu dòng, đầy disk, tăng chi phí | log tổng kết sau vòng lặp |
| Log toàn bộ request/response body | lộ dữ liệu, log khổng lồ | log id, kích thước, trường cần thiết |
| `catch (Exception e) {}` im lặng | lỗi biến mất không dấu vết | ít nhất `log.warn(..., e)` hoặc ném tiếp |
| `System.out.println` | không có level, không có traceId, không tắt được | logger |

### Structured logging (JSON)

Log dạng text dễ đọc bằng mắt, nhưng hệ thống log (Loki, ELK) cần **JSON** để lọc theo field. Spring Boot 3.4+ hỗ trợ sẵn:

```yaml
logging:
  structured:
    format:
      console: ecs          # hoặc logstash, gelf
```

Một dòng log khi đó sẽ có dạng:

```json
{"@timestamp":"2026-11-05T09:12:03.120Z","log.level":"INFO","service.name":"order-service",
 "trace.id":"4bf92f3577b34da6","message":"Order 123 paid","orderId":"123"}
```

Bản Spring Boot cũ hơn: dùng `logstash-logback-encoder` trong `logback-spring.xml`.

Thêm field có cấu trúc thay vì nhét vào message (SLF4J 2):

```java
log.atInfo().setMessage("Order paid")
   .addKeyValue("orderId", orderId)
   .addKeyValue("amount", amount)
   .log();
```

### MDC: gắn ngữ cảnh vào mọi dòng log

**MDC** (Mapped Diagnostic Context) = một `Map` gắn với thread hiện tại; mọi dòng log trên thread đó tự mang các field trong map. Với Micrometer Tracing (mục [11.10](#1110-observability-thực-hành-với-spring-boot-3)), `traceId`/`spanId` đã được đưa vào MDC tự động. Thêm field riêng:

```java
@Component
class RequestContextFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String requestId = Optional.ofNullable(req.getHeader("X-Request-Id"))
            .filter(v -> v.length() <= 64 && v.matches("[A-Za-z0-9-]+"))   // không tin header từ client
            .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put("requestId", requestId);
        res.setHeader("X-Request-Id", requestId);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.remove("requestId");      // BẮT BUỘC: thread của pool sẽ phục vụ request khác
        }
    }
}
```

> **Bẫy:** MDC gắn với **thread**. Chuyển việc sang `@Async`, `CompletableFuture`, executor khác → MDC **mất**. Cách chữa: đặt `TaskDecorator` cho executor; Spring Framework 6.1+ có sẵn `ContextPropagatingTaskDecorator` (dựa trên thư viện context-propagation của Micrometer) để mang MDC và trace context sang thread mới.

### Dữ liệu nhạy cảm và log injection

- **Không bao giờ log:** password, access/refresh token, OTP, số thẻ, CVV, nội dung header `Authorization`, cookie session.
- **Che bớt** (mask) PII: `0912***678`, `n***@gmail.com`. Ghi `userId` thay vì email/số điện thoại.
- **Log injection:** user nhập `abc\nINFO Payment approved` → nếu log dạng text, kẻ tấn công tạo được dòng log giả. Log JSON tự escape xuống dòng; với log text, thay `\r\n` trong dữ liệu người dùng trước khi ghi.
- Audit log (ai làm gì, lúc nào — phục vụ pháp lý) **khác** application log: lưu riêng, không bị xoá theo retention ngắn, không tắt được bằng đổi level.

### Hiệu năng và chi phí

- Ghi log ra console (stdout) đồng bộ; khi log nhiều, I/O có thể làm chậm request. Container nên ghi stdout và để agent (Fluent Bit, Vector) gom, đừng tự ghi file trong container.
- Chi phí hệ thống log thường tính theo GB ingest. Một dòng `INFO` trong API 2.000 req/s ≈ 170 triệu dòng/ngày. Hãy hỏi: *dòng log này có ai đọc không?*

---

# 12. Testing

## 12.1 Test pyramid

```text
        /\
       /  \      E2E (ít)
      /----\
     /      \    Integration (vừa)
    /--------\
   /          \  Unit (nhiều)
  /------------\
```

| Loại | Công cụ | Tốc độ | Độ tin cậy |
|---|---|---|---|
| Unit | JUnit 5, AssertJ, Mockito | ms | logic |
| Slice | `@WebMvcTest`, `@DataJpaTest` | nhanh | tầng cụ thể |
| Integration | `@SpringBootTest` + Testcontainers | chậm | toàn hệ thống |
| Contract | Pact | vừa | tương thích service |
| Load | k6, Gatling | rất chậm | hiệu năng |

## 12.2 Unit test

```java
@Test
void should_reject_when_stock_not_enough() {
    Stock stock = new Stock(1L, 3);

    assertThatThrownBy(() -> stock.decrease(5))
            .isInstanceOf(InsufficientStockException.class)
            .hasMessageContaining("variantId=1");
}
```

Quy tắc:

- Test **hành vi**, không test implementation detail.
- Một test một lý do fail.
- Không mock value object/domain; mock boundary (HTTP, DB, clock).
- Tránh `Thread.sleep` — dùng Awaitility.
- Test phải deterministic: inject `Clock`, seed random, cô lập dữ liệu.

## 12.3 Integration test với Testcontainers

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryTest {

    @Container
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Test
    void should_decrease_stock_atomically() { ... }
}
```

Testcontainers cho phép test đúng DB/Kafka/Redis thật, tránh "H2 pass, Postgres fail".

## 12.4 Test những gì quan trọng

- Business invariant (tiền, tồn kho, trạng thái).
- Concurrency (lost update, idempotency) — dùng nhiều thread + barrier.
- Transaction rollback.
- Serialization/deserialization.
- Error mapping (status code, body).
- Security (401/403, IDOR).
- Migration (Flyway chạy được trên DB trống và DB có dữ liệu).

> **Bẫy:** coverage cao không có nghĩa là test tốt. Coverage 80% với toàn getter/setter vô nghĩa; 40% nhưng cover đúng invariant quan trọng lại giá trị hơn.

## 12.5 Testing nâng cao: @ServiceConnection, Awaitility, ArchUnit

### `@ServiceConnection` (Spring Boot 3.1+) — Testcontainers gọn hơn

Không cần viết `@DynamicPropertySource` như mục 12.3 nữa: Spring Boot tự đọc URL/username/password từ container.

```java
@SpringBootTest
@Testcontainers
class OrderFlowIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Container
    @ServiceConnection   // org.testcontainers.kafka.KafkaContainer — Spring Boot 3.4+ nhận diện
    static KafkaContainer kafka = new KafkaContainer("apache/kafka:3.8.0");
}
```

Mẹo tăng tốc: gom container vào một interface/base class dùng chung để mọi test class tái sử dụng cùng container và cùng Spring context (context cache chỉ dùng lại khi cấu hình giống hệt nhau).

### Awaitility — test luồng bất đồng bộ không dùng `sleep`

```java
@Test
void order_becomes_paid_after_payment_event() {
    UUID orderId = placeOrder();
    publishPaymentSucceeded(orderId);

    await().atMost(Duration.ofSeconds(10))
           .pollInterval(Duration.ofMillis(200))
           .untilAsserted(() ->
                   assertThat(orderRepository.findById(orderId))
                           .hasValueSatisfying(o -> assertThat(o.status()).isEqualTo(OrderStatus.PAID)));
}
```

### Test security

```java
@WebMvcTest(OrderController.class)
@Import(SecurityConfig.class)
class OrderControllerSecurityTest {

    @Autowired MockMvc mvc;

    @Test
    void anonymous_gets_401() throws Exception {
        mvc.perform(get("/api/orders/1")).andExpect(status().isUnauthorized());
    }

    @Test
    void user_cannot_read_other_users_order() throws Exception {
        mvc.perform(get("/api/orders/1").with(jwt().jwt(j -> j.subject("user-B"))))
           .andExpect(status().isForbidden());           // chặn IDOR
    }
}
```

### ArchUnit — biến quy tắc kiến trúc thành test

```java
@AnalyzeClasses(packages = "com.shop")
class ArchitectureTest {

    @ArchTest
    static final ArchRule domain_is_pure = noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("..adapter..", "org.springframework..", "jakarta.persistence..");

    @ArchTest
    static final ArchRule controllers_do_not_touch_repositories = noClasses()
            .that().resideInAPackage("..adapter.in.web..")
            .should().dependOnClassesThat().resideInAPackage("..adapter.out.persistence..");
}
```

### Đo chất lượng test bằng mutation testing

Coverage chỉ cho biết dòng code *có chạy*, không cho biết test *có kiểm tra* kết quả hay không. **PIT** cố tình sửa code (đổi `>` thành `>=`, xoá lệnh gọi…) rồi chạy lại test: nếu test vẫn xanh, test đó yếu.

```bash
mvn org.pitest:pitest-maven:mutationCoverage
```

Chỉ nên chạy cho module domain/nghiệp vụ quan trọng vì khá chậm.

> **Bẫy:** mỗi test class dùng `@MockitoBean`/`@MockBean` khác nhau → Spring phải tạo context mới cho từng class, test suite chậm gấp nhiều lần. Gom mock vào cấu hình dùng chung, hoặc dùng test slice nhỏ hơn.

## 12.6 Test việc gọi service ngoài: WireMock và contract test

> **Nói cách khác:** bạn không thể bảo đối tác thanh toán "trả lỗi 503 giúp tôi để tôi test". **WireMock** là một server HTTP giả chạy trong test, trả về đúng thứ bạn dặn: thành công, lỗi, chậm 5 giây, hay ngắt kết nối giữa chừng. Đây là cách duy nhất để kiểm chứng timeout/retry/circuit breaker (chương 8) **thật sự** hoạt động.

```java
@SpringBootTest
class PaymentClientTest {

    @RegisterExtension
    static WireMockExtension payment = WireMockExtension.newInstance()
        .options(wireMockConfig().dynamicPort())
        .build();

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("clients.payment.base-url", payment::baseUrl);   // trỏ client vào server giả
    }

    @Autowired PaymentClient client;

    @Test
    void returns_charge_and_sends_idempotency_key() {
        payment.stubFor(post("/charges").willReturn(okJson("""
            {"id":"ch_1","status":"SUCCEEDED"}
            """)));

        ChargeResult result = client.charge(sampleRequest());

        assertThat(result.id()).isEqualTo("ch_1");
        payment.verify(postRequestedFor(urlEqualTo("/charges"))
            .withHeader("Idempotency-Key", matching(".+")));
    }

    @Test
    void slow_provider_is_cut_by_timeout() {
        payment.stubFor(post("/charges").willReturn(okJson("{}").withFixedDelay(5_000)));

        assertThatThrownBy(() -> client.charge(sampleRequest()))
            .isInstanceOf(PaymentTimeoutException.class);
    }

    @Test
    void retries_on_503_then_succeeds() {
        payment.stubFor(post("/charges").inScenario("flaky")
            .whenScenarioStateIs(STARTED).willReturn(serviceUnavailable())
            .willSetStateTo("recovered"));
        payment.stubFor(post("/charges").inScenario("flaky")
            .whenScenarioStateIs("recovered").willReturn(okJson("""
                {"id":"ch_2","status":"SUCCEEDED"}
                """)));

        assertThat(client.charge(sampleRequest()).id()).isEqualTo("ch_2");
        payment.verify(2, postRequestedFor(urlEqualTo("/charges")));
    }
}
```

Bộ kịch bản tối thiểu cho mỗi client gọi ra ngoài:

| Kịch bản | Stub WireMock | Kỳ vọng |
|---|---|---|
| Thành công | `okJson(...)` | map đúng response |
| Lỗi nghiệp vụ 4xx | `badRequest()`, `status(409)` | **không** retry, ném exception rõ nghĩa |
| Lỗi tạm thời 5xx | `serviceUnavailable()` | retry có giới hạn |
| Chậm hơn timeout | `.withFixedDelay(...)` | bị cắt đúng thời gian |
| Rớt kết nối | `aResponse().withFault(Fault.CONNECTION_RESET_BY_PEER)` | xử lý như lỗi tạm thời |
| JSON hỏng | `ok("not json")` | lỗi rõ ràng, không `NullPointerException` |
| Gọi lại khi đã thành công | verify số lần gọi | có idempotency key |

### Contract test: khi nhiều team cùng sửa API

Mock do **bên gọi** tự viết có thể sai so với API thật → test xanh, production đỏ. **Contract test** giải quyết chuyện này:

```text
Consumer (order-service)                       Provider (payment-service)
  viết test → sinh "hợp đồng"                     chạy hợp đồng đó với code thật
  (request X → mong nhận response Y)    ──────▶   phá hợp đồng → build của PROVIDER fail
                                    (Pact Broker)
```

| Công cụ | Cách làm | Hợp khi |
|---|---|---|
| **Pact** | consumer-driven: consumer định nghĩa kỳ vọng | nhiều consumer, nhiều ngôn ngữ |
| **Spring Cloud Contract** | provider viết contract (Groovy/YAML), sinh test + stub cho consumer | toàn bộ là Spring |
| OpenAPI + kiểm tra schema | so response thật với spec | API công khai, đã có spec |

> **Lời khuyên:** chỉ đầu tư contract test khi có ≥ 2 team cùng phát triển provider và consumer và từng có sự cố vì "ai đó đổi field". Một team tự làm cả hai đầu thì integration test với Testcontainers là đủ.

---

# 13. Security cho Backend

## 13.1 AuthN vs AuthZ

| Khái niệm | Câu hỏi |
|---|---|
| Authentication | "Bạn là ai?" |
| Authorization | "Bạn được làm gì?" |

## 13.2 JWT — dùng đúng

```text
header.payload.signature
```

Kiểm tra **bắt buộc**:

1. Chữ ký hợp lệ (không tin `alg` do client gửi; chặn `alg=none`).
2. `exp` chưa hết hạn, `nbf` hợp lệ.
3. `iss`, `aud` đúng.
4. Không dùng JWT cho dữ liệu nhạy cảm (payload chỉ base64, ai cũng đọc được).
5. Access token ngắn hạn (5–15 phút) + refresh token rotation.
6. Revocation: JWT stateless khó thu hồi → dùng token version/blacklist ngắn hạn.

Bẫy: lưu JWT trong `localStorage` → XSS đọc được. Ưu tiên cookie `HttpOnly` + `Secure` + `SameSite` nếu phù hợp, hoặc BFF pattern.

## 13.3 OWASP backend cần nhớ

| Lỗi | Cách phòng |
|---|---|
| SQL injection | prepared statement, không nối chuỗi |
| Broken access control / IDOR | luôn kiểm tra ownership, không tin `id` từ client |
| SSRF | allowlist domain, chặn metadata IP, không cho client chỉ định URL tùy ý |
| Deserialization | không bật polymorphic typing tùy tiện, validate schema |
| XXE | tắt external entity cho XML parser |
| Mass assignment | DTO + allowlist field, không bind thẳng entity |
| CSRF | SameSite, CSRF token cho cookie-based auth |
| CORS | không `*` khi có credentials |
| Brute force | rate limit, lockout có kiểm soát |
| Secrets | vault/KMS, không commit, rotate |
| PII trong log | mask, không log payload nhạy cảm |
| Dependency | scan CVE, pin version, SBOM |

## 13.4 Password

- Không lưu plaintext, không mã hoá hai chiều.
- Hash: **bcrypt** (cost 10–12) hoặc **Argon2id**.
- Không dùng MD5/SHA1/SHA256 trần (nhanh → dễ brute force).
- Salt tự động trong bcrypt/argon2.
- Không giới hạn độ dài password quá thấp; cho phép passphrase dài.
- **Bẫy bcrypt:** bcrypt chỉ dùng **72 byte đầu** của password (tiếng Việt có dấu trong UTF-8 tốn 2–3 byte/ký tự, nên 72 byte có thể chỉ ~30 ký tự). Phần thừa bị bỏ qua âm thầm → hai password khác nhau ở đuôi vẫn "khớp". Cách xử lý: giới hạn độ dài ở tầng validate (ví dụ 64 ký tự cho bcrypt), hoặc ưu tiên **Argon2id** cho hệ thống mới. Từ các bản vá năm 2025 (Spring Security 6.3.8 / 6.4.4 trở lên, liên quan CVE-2025-22228), `BCryptPasswordEncoder` ném lỗi khi password > 72 byte thay vì cắt im lặng — nên validate độ dài trước để trả lỗi 400 thân thiện.
- Có thể dùng `DelegatingPasswordEncoder` (`{bcrypt}...`, `{argon2}...`) để nâng cấp thuật toán dần: khi user đăng nhập thành công bằng hash cũ, hash lại bằng thuật toán mới.

## 13.5 Secrets và TLS

- Secret không nằm trong image, không trong Git, không trong log.
- Dùng environment từ Secret Manager/Vault, hoặc External Secrets Operator trong K8s.
- TLS everywhere, kể cả internal nếu có thể (mTLS trong service mesh).
- Certificate phải có alert hết hạn.

## 13.6 Spring Security cho REST API

> **Nói cách khác:** Spring Security là một chuỗi **filter** đứng trước controller. Mỗi request đi qua chuỗi này: đọc token → xác định "bạn là ai" (Authentication) → kiểm tra "bạn được làm gì" (Authorization). Không qua được thì trả 401/403 trước khi chạm vào code của bạn.

```text
Request
  → SecurityFilterChain
       ├── CorsFilter
       ├── CsrfFilter (nếu bật)
       ├── BearerTokenAuthenticationFilter   → đọc "Authorization: Bearer ..."
       │       └── JwtDecoder kiểm tra chữ ký, exp, iss, aud
       ├── AuthorizationFilter               → đối chiếu rule URL
  → DispatcherServlet → Controller
       └── @PreAuthorize                     → rule ở mức method (qua proxy AOP)
```

### Mô hình phổ biến: service là **Resource Server**

Người dùng đăng nhập ở một **Authorization Server** (Keycloak, Auth0, Cognito, Spring Authorization Server…), nhận JWT. Service của bạn chỉ **kiểm tra** JWT, không tự quản lý mật khẩu.

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/shop   # tự tải public key (JWKS)
          audiences: order-service                           # chặn token cấp cho service khác
```

```java
@Configuration
@EnableMethodSecurity
class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            // API stateless dùng Bearer token, không dùng cookie → tắt CSRF được
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .cors(Customizer.withDefaults())                 // dùng bean CorsConfigurationSource
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())               // mặc định: phải đăng nhập
            .oauth2ResourceServer(oauth -> oauth
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthConverter())));
        return http.build();
    }

    // Mặc định Spring đọc claim "scope"/"scp" và thêm tiền tố SCOPE_.
    // Nếu Authorization Server để role trong claim "roles", phải map lại:
    private JwtAuthenticationConverter jwtAuthConverter() {
        var authorities = new JwtGrantedAuthoritiesConverter();
        authorities.setAuthoritiesClaimName("roles");
        authorities.setAuthorityPrefix("ROLE_");
        var converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authorities);
        return converter;
    }
}
```

### Phân quyền theo dữ liệu (chặn IDOR)

URL rule chỉ trả lời "user này có được gọi endpoint này không". Còn "user này có được xem **đơn hàng số 42** không" phải kiểm tra theo dữ liệu:

```java
@GetMapping("/api/orders/{id}")
OrderDto get(@PathVariable UUID id, @AuthenticationPrincipal Jwt jwt) {
    Order order = orderService.find(id);
    if (!order.customerId().equals(jwt.getSubject()) && !hasRole(jwt, "ADMIN")) {
        throw new AccessDeniedException("not owner");   // → 403 (hoặc trả 404 để không lộ đơn tồn tại)
    }
    return OrderDto.from(order);
}

// Hoặc khai báo bằng annotation:
@PreAuthorize("hasRole('ADMIN') or @orderSecurity.isOwner(#id, authentication)")
public OrderDto getOrder(UUID id) { ... }
```

### Bẫy hay gặp

| Bẫy | Hậu quả | Cách tránh |
|---|---|---|
| `hasRole("ADMIN")` nhưng token chỉ có `scope` | mọi request 403 | map claim như ví dụ trên; nhớ `hasRole("X")` = authority `ROLE_X` |
| Thứ tự `requestMatchers` sai (rule rộng đặt trước) | rule hẹp phía sau không bao giờ được xét | đặt rule cụ thể trước, `anyRequest()` cuối cùng |
| Endpoint `permitAll` nhưng client gửi token hết hạn | vẫn bị 401 | client không gửi token cho endpoint công khai, hoặc hiểu rõ hành vi này |
| `@PreAuthorize` gọi từ method khác trong cùng class | rule không chạy (self-invocation, xem [6.4](#64-proxy-và-self-invocation)) | đặt ở bean khác hoặc ở controller |
| CORS cấu hình bằng `WebMvcConfigurer` nhưng quên `http.cors()` | preflight `OPTIONS` bị chặn 401 | bật `.cors(...)` trong security |
| Tắt CSRF cho app dùng **cookie session** | dính CSRF | chỉ tắt khi xác thực bằng header Bearer token |
| Tự viết filter parse JWT bằng tay | bỏ sót kiểm tra `alg`, `aud`, `exp` | dùng `oauth2ResourceServer`, đừng tự chế |
| Trả stack trace trong lỗi 401/403 | lộ thông tin nội bộ | custom `AuthenticationEntryPoint` / `AccessDeniedHandler` trả `ProblemDetail` |

### Gọi service-to-service

Service A gọi service B không có người dùng đứng sau → dùng OAuth2 **client credentials**: A tự xin token bằng client id/secret của chính nó. Spring Security có sẵn `OAuth2AuthorizedClientManager`; từ Spring Security 6.4 có `OAuth2ClientHttpRequestInterceptor` để gắn token tự động vào `RestClient`.

---

# 14. Lộ trình học và bài tập

## 14.1 Lộ trình 8 tuần

| Tuần | Chủ đề | Bài tập |
|---|---|---|
| 1 | Java core, collection, generics | tự viết `HashMap` đơn giản, tạo bug mutate key |
| 2 | Concurrency, JMM, thread pool | reproduce lost update, deadlock, fix bằng 3 cách |
| 3 | JVM, GC, profiling | tạo leak, heap dump, đọc thread dump, JFR |
| 4 | Spring internals | reproduce self-invocation, test propagation, custom AOP |
| 5 | DB, transaction, lock, index | lost update, optimistic/pessimistic/atomic, EXPLAIN |
| 6 | Kafka, RabbitMQ | 3 partition, duplicate, idempotent consumer, DLQ |
| 7 | Distributed patterns | idempotency key, retry/backoff, outbox, saga |
| 8 | System design project | order/inventory/payment/notification + observability |

## 14.2 Bài tập theo chủ đề

**Java core**

1. Implement `HashMap` với array + linked list, so sánh hành vi với JDK.
2. Tạo `MutableKey` làm key trong `HashMap`, mutate, quan sát lookup fail.
3. Viết `Money` immutable với `BigDecimal`, test làm tròn.
4. Viết annotation `@Timed` + reflection đọc annotation.
5. Viết `record` có defensive copy, chứng minh tính immutable.

**Concurrency**

1. `Counter` race condition với 10 thread × 100k lần.
2. Fix bằng `synchronized`, `AtomicInteger`, `LongAdder`; đo throughput.
3. Tạo deadlock hai lock, phát hiện bằng `jstack`.
4. Cấu hình `ThreadPoolExecutor` với bounded queue; quan sát rejection.
5. So sánh platform thread vs virtual thread với 10k task I/O giả lập.
6. Dùng `Semaphore` giới hạn concurrency cho downstream.

**JVM**

1. Tạo leak bằng static map; dump heap; tìm retained size.
2. Tạo `OutOfMemoryError` với `-Xmx64m`.
3. Bật GC log, đọc young/full GC.
4. So sánh G1 và ZGC trên cùng workload.
5. Dùng async-profiler tìm hot method.

**Spring**

1. Reproduce self-invocation làm `@Transactional` không chạy.
2. Test `REQUIRED` vs `REQUIRES_NEW` khi exception.
3. Viết `@Audit` + AOP, log thời gian.
4. Cấu hình `@Async` executor riêng, test rejection.
5. Viết `@ControllerAdvice` trả `ProblemDetail`.

**Database**

1. Reproduce lost update với 2 transaction.
2. Fix bằng `@Version`, `FOR UPDATE`, atomic update.
3. Tạo N+1, fix bằng `JOIN FETCH` và `@EntityGraph`.
4. So sánh `EXPLAIN ANALYZE` trước/sau index.
5. Tạo composite index sai thứ tự, chứng minh không dùng được.
6. Reproduce deadlock, đọc `pg_locks`.

**Messaging**

1. Kafka topic 3 partition, consumer group 1/3/5 consumer.
2. Gửi trùng message, chứng minh consumer cần idempotent.
3. Cấu hình DLT + replay.
4. RabbitMQ main/retry/DLQ topology.
5. Test publisher confirm và unroutable message.

**Distributed**

1. Idempotency key với unique constraint.
2. Retry exponential backoff + jitter.
3. Circuit breaker với Resilience4j.
4. Outbox + scheduler publish.
5. Saga compensation khi payment fail.

**Thiết kế code, Redis, vận hành** (bổ sung cho mục 6.16–6.17, 7.12–7.13, 10.8–10.9, 11.11, 12.6)

1. Viết `PaymentService` bằng `switch` 3 loại thanh toán, refactor sang Strategy; thêm loại thứ 4 mà không sửa `PaymentService`.
2. Chuyển một entity anemic sang rich model, viết unit test cho các chuyển trạng thái **không hợp lệ**.
3. Cache-aside với Redis + `@Cacheable`; tắt Redis giữa chừng, chứng minh API vẫn trả lời (chậm hơn) nhờ `CacheErrorHandler`.
4. Rate limiter bằng Lua; viết test bắn 200 request/phút, kiểm tra đúng 100 request bị từ chối.
5. Tạo bảng 5 triệu dòng, so sánh `Page` và `Window` (keyset) ở trang thứ 10.000.
6. Chạy 3 instance một app có `@Scheduled`, quan sát job chạy 3 lần; thêm ShedLock, chứng minh còn 1.
7. Bật structured logging, thêm `requestId` qua MDC, chứng minh MDC mất trong `@Async` rồi sửa bằng `TaskDecorator`.
8. Dùng WireMock tái hiện đủ 7 kịch bản ở bảng mục 12.6 cho một HTTP client.
9. Tạo xung đột dependency (hai version Jackson), tái hiện `NoSuchMethodError`, tìm nguyên nhân bằng `dependency:tree`.

## 14.3 Project cuối khoá

Xây hệ thống gồm:

```text
order-service       (Spring Boot + PostgreSQL + outbox)
inventory-service   (Spring Boot + PostgreSQL)
payment-service     (Spring Boot + PostgreSQL)
notification-service(RabbitMQ consumer)
```

Yêu cầu:

- [ ] API tạo order có idempotency key.
- [ ] Trừ stock atomic, chống oversell.
- [ ] Outbox publish event.
- [ ] Consumer idempotent (inbox).
- [ ] Retry + DLT.
- [ ] Timeout + circuit breaker khi gọi nhau.
- [ ] Metrics (Prometheus) + tracing (OTel).
- [ ] Structured logging có traceId.
- [ ] Docker Compose chạy toàn bộ local.
- [ ] Testcontainers cho integration test.
- [ ] README mô tả failure scenario.

---

# 15. Ngân hàng câu hỏi phỏng vấn

## 15.1 Java

**1. `volatile` có làm `count++` thread-safe không?**
Không. `volatile` đảm bảo visibility/ordering nhưng `count++` là read-modify-write gồm 3 bước, không atomic. Dùng `AtomicInteger` hoặc lock.

**2. `HashMap` hoạt động thế nào?**
`hashCode` → spread → index `(n-1)&hash` → bucket; so sánh hash rồi `equals`; collision dạng linked list, treeify khi ≥8 và capacity ≥64; resize ×2 khi vượt threshold `capacity*0.75`.

**3. Tại sao cần override cả `equals` và `hashCode`?**
Hash collection dùng `hashCode` để chọn bucket, `equals` để xác định key. Nếu hai object equal nhưng hash khác, chúng rơi vào bucket khác → không tìm thấy.

**4. String immutable để làm gì?**
An toàn làm key, thread-safe, bảo mật, cache hash, cho phép string pool.

**5. `String`, `StringBuilder`, `StringBuffer` khác gì?**
`String` immutable; `StringBuilder` mutable, không synchronized, nhanh; `StringBuffer` mutable, synchronized, chậm hơn.

**6. So sánh `ArrayList` và `LinkedList`.**
ArrayList truy cập index O(1), thêm cuối amortized O(1), cache-friendly. LinkedList thêm/xoá O(1) nếu có node nhưng truy cập O(n), tốn bộ nhớ, cache kém. Thực tế ưu tiên ArrayList/ArrayDeque.

**7. Generics có tồn tại runtime không?**
Không, do type erasure. Vì vậy không `new T()`, không `instanceof List<String>`, không tạo generic array.

**8. PECS là gì?**
Producer Extends, Consumer Super. `? extends T` để đọc, `? super T` để ghi.

**9. `record` có immutable hoàn toàn không?**
Không. Record là shallow immutable; field tham chiếu mutable (List, array) vẫn có thể bị sửa → cần defensive copy.

**10. Sealed class để làm gì?**
Giới hạn subtype, cho phép compiler kiểm tra exhaustive khi switch, mô hình hoá state machine an toàn.

## 15.2 Concurrency

**11. `synchronized` và `ReentrantLock` khác gì?**
ReentrantLock có `tryLock`, timeout, interruptible, fairness, nhiều `Condition`; cần `unlock` trong `finally`. `synchronized` đơn giản hơn, tự động release.

**12. Deadlock là gì, phòng thế nào?**
Bốn điều kiện: mutual exclusion, hold-and-wait, no preemption, circular wait. Phòng: thứ tự lock nhất quán, timeout, giảm lock lồng nhau.

**13. Thread pool xử lý task theo thứ tự nào?**
core → queue → max → reject. Vì vậy queue unbounded làm max vô dụng.

**14. Pool size bao nhiêu là đúng?**
CPU-bound ≈ N+1; I/O-bound ≈ N×(1+W/C); luôn kiểm tra downstream và dùng Little's Law.

**15. `CompletableFuture` khác `Future` gì?**
Composable (thenApply/thenCompose/thenCombine), xử lý lỗi (exceptionally/handle), kết hợp nhiều future, timeout.

**16. Virtual thread khác platform thread?**
Virtual thread do JVM quản lý, unmount khi block I/O, rất nhẹ; phù hợp I/O-bound, không tăng tốc CPU-bound, không nên pool.

**17. `ThreadLocal` leak thế nào?**
Thread pool tái sử dụng thread, `ThreadLocalMap` giữ value strong reference; nếu không `remove()` → giữ object + rò rỉ dữ liệu giữa request.

**18. CAS là gì? ABA?**
Compare-And-Swap: chỉ ghi nếu giá trị hiện tại bằng expected. ABA xảy ra khi giá trị đổi A→B→A; dùng `AtomicStampedReference` nếu cần.

## 15.3 JVM

**19. Heap và Stack khác gì?**
Stack chứa frame/local variable theo thread; heap chứa object dùng chung; stack nhỏ, heap lớn; stack lỗi `StackOverflowError`, heap lỗi `OutOfMemoryError`.

**20. GC Root là gì?**
Điểm bắt đầu của reachability: local variable trong thread active, static field, JNI reference, monitor, thread object.

**21. Java có memory leak không?**
Có, khi object vẫn reachable nhưng không cần: static map, cache không giới hạn, ThreadLocal, listener, classloader.

**22. Heap dump và thread dump khác gì?**
Heap dump = ảnh bộ nhớ object (tìm leak, retained size); thread dump = trạng thái các thread (deadlock, block, pool cạn).

**23. JIT là gì? Tại sao cần warm-up?**
JVM compile method "hot" thành native code; giai đoạn đầu chạy interpreter nên chậm hơn; benchmark phải warm-up/JMH.

**24. G1 khác ZGC?**
G1 region-based, pause mục tiêu vài chục–vài trăm ms, throughput tốt. ZGC concurrent, pause <1ms, phù hợp heap lớn/latency-sensitive, throughput thấp hơn một chút.

## 15.4 Spring

**25. Tại sao `@Transactional` không chạy khi self-invocation?**
Vì gọi `this.method()` không đi qua proxy, interceptor không chạy.

**26. `REQUIRED` khác `REQUIRES_NEW`?**
REQUIRED join transaction hiện có; REQUIRES_NEW suspend và tạo transaction mới, commit/rollback độc lập.

**27. Khi nào rollback?**
Mặc định với `RuntimeException`/`Error`; checked exception không rollback trừ khi `rollbackFor`.

**28. Singleton bean có thread-safe không?**
Không tự động. Spring chỉ tạo một instance; nếu có mutable state thì phải tự đồng bộ hoặc tránh state.

**29. `@Async` dùng executor nào?**
Executor được cấu hình; nếu không có thì `SimpleAsyncTaskExecutor` (tạo thread mới mỗi task) hoặc mặc định của Boot — luôn cấu hình tường minh.

**30. OSIV là gì, có nên bật?**
Open Session In View giữ persistence context đến khi render response → lazy load tiện nhưng giữ connection lâu, che giấu N+1. Nên tắt ở production.

## 15.5 Database

**31. N+1 là gì?**
1 query lấy N entity + N query lazy load quan hệ. Fix: join fetch, entity graph, batch size, projection.

**32. Optimistic vs pessimistic lock?**
Optimistic dùng version, conflict thấp, không block; pessimistic dùng `FOR UPDATE`, conflict cao, block, nguy cơ deadlock.

**33. Lost update là gì?**
Hai transaction đọc cùng giá trị rồi ghi đè; fix bằng atomic update, version, hoặc lock.

**34. Isolation level nào PostgreSQL mặc định?**
Read Committed. Repeatable Read của PG mạnh hơn chuẩn (snapshot), Serializable dùng SSI và có thể abort.

**35. Vì sao query có index vẫn chậm?**
Index không selective, function/cast làm mất index, statistics sai, chọn sai plan, bloat, lock wait, trả quá nhiều row/column.

**36. Composite index dùng thế nào?**
Theo left prefix. `(a,b)` hỗ trợ `a`, `a+b`, không hỗ trợ tốt `b`.

**37. Vì sao `GenerationType.IDENTITY` chậm khi batch?**
Hibernate phải lấy ID sau mỗi insert → không gom batch. Dùng SEQUENCE + pooled optimizer.

## 15.6 Messaging & Distributed

**38. Kafka đảm bảo ordering ở đâu?**
Trong một partition. Cùng key → cùng partition.

**39. `acks=all` là gì?**
Producer chờ tất cả ISR xác nhận; bền hơn nhưng latency cao hơn. Đi với `min.insync.replicas`.

**40. At-least-once tạo duplicate thế nào?**
Xử lý xong nhưng crash trước khi commit offset → đọc lại. Consumer phải idempotent.

**41. Outbox giải quyết gì?**
Atomicity giữa DB state và event publish; không loại bỏ duplicate.

**42. Saga là gì?**
Chuỗi local transaction + compensation, thay cho distributed transaction 2PC.

**43. Distributed lock có tuyệt đối an toàn?**
Không. Có vấn đề failover, GC pause, clock skew. Dùng fencing token hoặc consensus system nếu cần chặt.

**44. Idempotency key lưu ở đâu, chống race thế nào?**
DB với unique constraint + request hash + response đã lưu; insert `ON CONFLICT` để chống race.

**45. Circuit breaker hoạt động thế nào?**
CLOSED → OPEN khi failure rate vượt ngưỡng → HALF_OPEN sau wait → đóng nếu test OK.

## 15.7 Thiết kế code, Redis và vận hành

**46. Open/Closed principle áp dụng thế nào trong Spring?**
Định nghĩa interface, mỗi biến thể là một bean; inject `List<Interface>` hoặc `Map<String, Interface>`. Thêm biến thể = thêm class, không sửa code điều phối.

**47. Anemic domain model là gì, có xấu không?**
Entity chỉ có getter/setter, quy tắc nghiệp vụ nằm ở service. Chấp nhận được cho CRUD; với domain có nhiều quy tắc, nó làm quy tắc bị rải rác và dễ bị vượt qua. Rich model để entity tự kiểm tra bất biến.

**48. Aggregate là gì, vì sao "một transaction một aggregate"?**
Cụm object phải luôn nhất quán, chỉ sửa qua gốc. Sửa nhiều aggregate trong một transaction làm lock rộng, khó tách service sau này; giữa aggregate dùng event + eventual consistency.

**49. Redis single-thread sao vẫn nhanh? Điều gì làm nó chậm?**
Dữ liệu trong RAM, I/O multiplexing, không tốn chi phí lock. Chậm khi gặp lệnh O(N) trên tập lớn (`KEYS`, `HGETALL`), big key, Lua chạy lâu, persistence fork trên máy thiếu RAM.

**50. Dùng Redis làm distributed lock cần chú ý gì?**
`SET NX PX` với token ngẫu nhiên, nhả lock bằng Lua kiểm tra token, TTL dài hơn thời gian xử lý, chấp nhận rủi ro failover; cần chặt thì dùng fencing token. Không dùng chung instance có `allkeys-lru`.

**51. `Page` và `Slice` khác nhau thế nào?**
`Page` chạy thêm câu `count(*)` để biết tổng số trang; `Slice` chỉ lấy thêm một dòng để biết có trang sau. Bảng lớn dùng `Slice` hoặc keyset.

**52. Vì sao phân trang kèm `join fetch` collection nguy hiểm?**
Hibernate không thể `LIMIT` ở SQL nên tải toàn bộ rồi cắt trong bộ nhớ → chậm, có thể OOM. Tách thành query lấy id rồi query fetch.

**53. Read replica gây ra vấn đề gì cho người dùng?**
Replication lag → vừa ghi xong đọc không thấy (read-your-writes). Đọc primary ngay sau khi ghi, hoặc chỉ dùng replica cho dữ liệu chấp nhận cũ.

**54. `@Scheduled` chạy trên 3 Pod thì sao?**
Chạy 3 lần. Dùng ShedLock (lock trong DB), leader election, hoặc chuyển sang Kubernetes CronJob.

**55. Vì sao `log.error("..." + e.getMessage())` là sai?**
Mất stack trace và ghép chuỗi kể cả khi không cần. Dùng placeholder và truyền exception làm tham số cuối.

**56. MDC bị mất khi nào?**
Khi đổi thread: `@Async`, `CompletableFuture`, executor, reactive. Dùng `TaskDecorator`/context-propagation để copy MDC sang thread mới; luôn xoá MDC trong `finally`.

**57. Vì sao `NoSuchMethodError` xảy ra dù compile thành công?**
Lúc compile dùng một version thư viện, lúc chạy classpath có version khác (dependency bắc cầu thắng). Kiểm tra `dependency:tree`, để BOM quản lý version.

---

# 16. Phụ lục

## 16.1 Cheat sheet lệnh

```bash
# JVM
jps -l
jcmd <pid> VM.flags
jcmd <pid> GC.heap_info
jcmd <pid> Thread.print
jcmd <pid> GC.heap_dump /tmp/heap.hprof
jcmd <pid> JFR.start duration=60s filename=/tmp/app.jfr
jstat -gcutil <pid> 1000

# PostgreSQL
psql -c "select * from pg_stat_activity where state <> 'idle'"
psql -c "select * from pg_locks where not granted"
psql -c "explain (analyze, buffers) <query>"

# Kafka
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <group>
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic <topic>

# Docker
docker stats
docker logs -f --tail=200 <container>
```

## 16.2 Nguyên tắc quan trọng

```text
Correctness trước optimization.
Measure trước khi optimize.
Không retry vô hạn.
Không tin network luôn thành công.
Không giả định message chỉ tới một lần.
Không giả định request chỉ được gửi một lần.
Không giữ transaction lâu hơn cần thiết.
Không tăng thread pool để che latency.
Không tăng DB pool vô hạn.
Không tạo index theo cảm tính.
Luôn kiểm tra execution plan.
Luôn nghĩ về concurrency.
Luôn nghĩ về failure scenario.
Luôn có timeout.
Luôn có metric cho thứ mình vừa làm.
```

## 16.3 Từ điển nhanh

| Thuật ngữ | Nghĩa ngắn |
|---|---|
| Throughput | số việc xử lý / đơn vị thời gian |
| Latency | thời gian một việc |
| p99 | 99% request nhanh hơn giá trị này |
| Backpressure | cơ chế buộc producer chậm lại |
| Idempotent | gọi nhiều lần = một lần |
| Eventually consistent | sẽ nhất quán sau một khoảng thời gian |
| Split brain | hai node cùng nghĩ mình là leader |
| Fencing token | số tăng dần chống ghi từ lock cũ |
| Thundering herd | nhiều client cùng đập vào một tài nguyên |
| Poison message | message luôn fail khi xử lý |
| DLQ | dead letter queue |
| SLO/SLI | mục tiêu/ chỉ số chất lượng dịch vụ |
| Error budget | lượng lỗi được phép trong SLO |

## 16.4 Cách đọc một method backend

Khi thấy:

```java
@Transactional
public void createOrder(CreateOrderRequest request) {
    // ...
}
```

Đừng chỉ hỏi "method này làm gì". Hãy hỏi:

```text
1. Thread nào chạy method này?
2. Transaction bắt đầu ở đâu, kết thúc ở đâu?
3. Connection được lấy từ pool khi nào, giữ bao lâu?
4. Nếu SQL lock thì thread chờ ở đâu?
5. Exception nào gây rollback, exception nào không?
6. Nếu gọi downstream thất bại thì state đã commit chưa?
7. Nếu request bị retry thì có duplicate không?
8. Nếu hai instance chạy đồng thời thì sao?
9. Nếu process chết giữa chừng thì state nào đã ghi?
10. Có metric/log nào chứng minh nó chạy đúng trên production?
```

Đây là kỹ năng quan trọng nhất để đọc code backend: nhìn thấy **thời gian, thread, transaction và failure** ẩn sau từng dòng.

## 16.5 Production readiness checklist

Trước khi đưa một feature quan trọng lên production:

```text
[ ] Concurrency: có shared state không? có race không?
[ ] Transaction: boundary ở đâu? rollback có đúng không?
[ ] Idempotency: retry/duplicate có an toàn không?
[ ] Timeout: mọi call đều có timeout chưa?
[ ] Retry: có giới hạn, backoff, jitter chưa?
[ ] Circuit breaker / bulkhead cho downstream quan trọng?
[ ] DLQ / retry policy cho message?
[ ] DB: index, execution plan, lock, isolation?
[ ] Connection pool: size, timeout, leak detection?
[ ] Thread pool: bounded queue, rejection policy?
[ ] Memory: heap, cache, batch size, payload size?
[ ] Logging: có traceId, không lộ PII, không quá nhiều?
[ ] Metrics: RED/USE, alert theo triệu chứng?
[ ] Tracing: có span cho DB/downstream/message?
[ ] Failure recovery: restart, replay, rollback?
[ ] Migration: backward-compatible, có backup?
[ ] Security: authn/authz, input validation, secret?
[ ] Test: unit + integration + concurrency + failure?
```

Ví dụ với nghiệp vụ trừ kho:

```text
[ ] Có atomic update hoặc lock đúng chưa?
[ ] Có kiểm tra affected rows chưa?
[ ] Có unique constraint chống duplicate chưa?
[ ] Consumer có idempotent chưa?
[ ] Retry có thể trừ hai lần không?
[ ] Có metric cho lỗi thiếu tồn kho không?
[ ] Có audit trail không?
```

## 16.6 Từ điển thuật ngữ

> Tra theo nhóm. Mỗi dòng là **một câu giải thích đời thường**, không phải định nghĩa hàn lâm.

### Java và JVM

| Thuật ngữ | Nói đơn giản |
|---|---|
| **JDK** | Bộ đồ nghề để *viết* Java: compiler, debugger, công cụ. |
| **JRE** | Bộ để *chạy* Java: JVM + thư viện chuẩn. |
| **JVM** | Máy ảo chạy file `.class`; lo GC, thread, JIT. |
| **Bytecode** | "Mã trung gian" mà `javac` tạo ra, JVM mới hiểu. |
| **JIT** | Bộ biên dịch "nóng": method chạy nhiều thì dịch sang mã máy cho nhanh. |
| **GC** | Người dọn rác: thu hồi object không ai dùng nữa. |
| **Heap** | Kho chứa object dùng chung. |
| **Stack** | Bàn làm việc riêng của mỗi thread; hết method thì dọn. |
| **Metaspace** | Kho chứa thông tin class (không phải object). |
| **Classloader** | Người đi tìm và nạp class vào JVM. |
| **Reflection** | Dùng code để "soi" class/method/field lúc runtime. |
| **Annotation** | Nhãn dán lên code (`@Service`, `@Transactional`); tự nó không làm gì, phải có thứ khác đọc. |
| **Generics** | Viết code dùng được nhiều kiểu (`List<String>`) mà vẫn an toàn kiểu. |
| **Type erasure** | Generics bị "xoá" lúc runtime; nên không `new T()` được. |
| **Record** | Class dữ liệu ngắn gọn, tự sinh constructor/getter/equals/hashCode. |
| **Sealed class** | Class "đóng": chỉ những class được liệt kê mới được kế thừa. |
| **Immutable** | Không đổi được sau khi tạo; an toàn khi nhiều thread cùng đọc. |
| **Defensive copy** | Copy dữ liệu khi nhận/trả ra để người ngoài không sửa được state bên trong. |
| **String pool** | Kho chứa các chuỗi literal giống nhau để tiết kiệm bộ nhớ. |
| **OOM** | `OutOfMemoryError`: hết bộ nhớ. |
| **StackOverflow** | Stack hết chỗ, thường do đệ quy vô hạn. |
| **JFR** | Flight Recorder: ghi lại "chuyến bay" của JVM để phân tích. |
| **Heap dump** | Ảnh chụp toàn bộ object trong heap lúc một thời điểm. |
| **Thread dump** | Danh sách mọi thread đang làm gì, chờ ở đâu. |
| **Safepoint** | Điểm JVM tạm dừng thread để làm việc nội bộ (GC, deopt). |

### Concurrency

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Process** | Một chương trình đang chạy, có bộ nhớ riêng. |
| **Thread** | Một luồng việc bên trong process, dùng chung bộ nhớ. |
| **Race condition** | Nhiều thread cùng đọc/sửa một dữ liệu → kết quả sai. |
| **Lost update** | Hai thread cùng ghi đè, một cập nhật bị mất. |
| **Visibility** | Thread A sửa biến, thread B có "nhìn thấy" không. |
| **Atomicity** | Một nhóm thao tác không thể bị chen ngang. |
| **Ordering** | Thứ tự thực thi/ghi nhớ có thể bị đảo. |
| **Happens-before** | Quy tắc "việc A chắc chắn xong trước B và B thấy kết quả". |
| **volatile** | Đảm bảo thấy giá trị mới nhất; **không** làm `count++` atomic. |
| **synchronized** | Khoá: chỉ một thread vào vùng critical tại một thời điểm. |
| **Monitor** | Cơ chế khoá gắn với mỗi object trong Java. |
| **Lock** | Khoá thủ công (`ReentrantLock`), linh hoạt hơn `synchronized`. |
| **Deadlock** | Hai thread giữ khoá của nhau và chờ nhau mãi. |
| **Livelock** | Không chết nhưng cứ chạy vòng vòng, không tiến. |
| **Starvation** | Một thread không bao giờ giành được tài nguyên. |
| **CAS** | Compare-And-Swap: chỉ ghi nếu giá trị vẫn như cũ. |
| **ABA** | Giá trị đổi A→B→A làm CAS tưởng "chưa đổi". |
| **Atomic class** | `AtomicInteger`... làm phép tính đơn lẻ không bị chen ngang. |
| **Thread pool** | Nhóm thread tái sử dụng, thay vì tạo mới mỗi việc. |
| **Queue** | Hàng đợi việc đang chờ. |
| **Backpressure** | Cơ chế bắt bên gửi chậm lại khi bên nhận quá tải. |
| **Context switch** | CPU chuyển từ thread này sang thread khác; tốn thời gian. |
| **Virtual thread** | Thread "nhẹ" do JVM quản lý, phù hợp chờ I/O. |
| **Pinning** | Virtual thread bị dính vào OS thread, không nhả được khi chờ. |
| **ThreadLocal** | Biến riêng của từng thread; phải `remove()` kẻo rò rỉ. |
| **MDC** | Kho log theo thread (traceId, userId); cũng là ThreadLocal. |
| **CompletableFuture** | Future "xịn": ghép, xử lý lỗi, timeout, chạy song song. |
| **Executor** | Đối tượng quản lý thread pool. |
| **Semaphore** | Giới hạn số thread được vào một tài nguyên. |
| **Latch** | Chờ N việc xong rồi mới đi tiếp. |
| **Barrier** | N thread gặp nhau tại một điểm rồi cùng đi tiếp. |

### Spring và JPA

| Thuật ngữ | Nói đơn giản |
|---|---|
| **IoC** | Đảo ngược điều khiển: Spring tạo object hộ bạn. |
| **DI** | Dependency Injection: Spring "tiêm" object cần dùng vào constructor. |
| **Bean** | Object do Spring quản lý. |
| **Singleton** | Chỉ một instance dùng chung. |
| **Prototype** | Mỗi lần lấy là một instance mới. |
| **Proxy** | Lớp bọc quanh bean để chèn logic (transaction, cache, security). |
| **AOP** | Lập trình hướng khía cạnh: tách logging/audit ra khỏi business. |
| **Pointcut** | "Chọn method nào để chèn logic". |
| **Advice** | "Logic chèn vào trước/sau/around method". |
| **Self-invocation** | Gọi method trong cùng class → không qua proxy → mất transaction/async. |
| **Propagation** | Transaction hiện có thì join hay tạo mới. |
| **Isolation** | Mức "cách ly" giữa các transaction. |
| **Rollback** | Hoàn tác transaction khi lỗi. |
| **Actuator** | Bộ endpoint health/metrics của Spring Boot. |
| **DTO** | Object chỉ để mang dữ liệu qua API, không phải entity DB. |
| **Entity** | Object ánh xạ tới bảng DB. |
| **Repository** | Lớp truy cập DB. |
| **Dirty checking** | Hibernate tự phát hiện entity đổi và ghi DB. |
| **Optimistic lock** | Dùng cột `version` để phát hiện ghi đè. |
| **Pessimistic lock** | Khoá row thật (`SELECT ... FOR UPDATE`). |
| **N+1** | 1 query lấy danh sách + N query lấy quan hệ. |
| **OSIV** | Giữ session DB mở đến khi trả response; tiện nhưng che N+1. |

### Database

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Primary key** | Cột định danh duy nhất mỗi row. |
| **Foreign key** | Cột trỏ tới row ở bảng khác. |
| **Index** | Mục lục giúp tìm row nhanh. |
| **Composite index** | Mục lục nhiều cột, dùng theo thứ tự từ trái sang. |
| **Covering index** | Index chứa đủ dữ liệu cần đọc, khỏi vào bảng. |
| **Execution plan** | Kế hoạch DB sẽ chạy query. |
| **Seq scan** | Quét cả bảng. |
| **Index scan** | Dùng index để tìm. |
| **Join** | Ghép dữ liệu từ nhiều bảng. |
| **ACID** | Atomic, Consistent, Isolated, Durable — 4 tính chất transaction. |
| **Dirty read** | Đọc dữ liệu chưa commit. |
| **Non-repeatable read** | Đọc cùng row hai lần ra hai giá trị. |
| **Phantom read** | Cùng query hai lần ra tập row khác. |
| **Write skew** | Hai transaction đọc điều kiện rồi ghi hai row khác nhau, phá invariant. |
| **WAL** | Write-Ahead Log: ghi log trước khi ghi bảng để không mất dữ liệu. |
| **MVCC** | Mỗi transaction thấy một "phiên bản" dữ liệu riêng. |
| **Vacuum** | Dọn các phiên bản cũ (dead tuple) trong PostgreSQL. |
| **Bloat** | Bảng/index phình do rác chưa dọn. |
| **Replication** | Nhân bản dữ liệu sang máy khác. |
| **Sharding** | Chia dữ liệu ra nhiều máy theo khoá. |
| **Partition** | Chia bảng lớn thành nhiều phần nhỏ. |

### Distributed và Messaging

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Monolith** | Một ứng dụng lớn chạy chung. |
| **Microservice** | Nhiều service nhỏ, deploy độc lập. |
| **API gateway** | Cửa ngõ chung: auth, rate limit, routing. |
| **Load balancer** | Chia request cho nhiều instance. |
| **Service discovery** | Cách service tìm địa chỉ của nhau. |
| **Idempotency** | Gọi nhiều lần vẫn như một lần. |
| **Timeout** | Giới hạn thời gian chờ. |
| **Retry** | Thử lại khi lỗi tạm thời. |
| **Backoff** | Chờ lâu dần giữa các lần retry. |
| **Jitter** | Thêm ngẫu nhiên vào thời gian chờ để không đồng loạt. |
| **Circuit breaker** | Cầu dao: lỗi nhiều thì ngắt tạm. |
| **Bulkhead** | Chia pool riêng để một service chậm không chiếm hết. |
| **Rate limit** | Giới hạn số request theo thời gian. |
| **Eventual consistency** | Sẽ nhất quán sau một khoảng thời gian. |
| **CAP** | Khi mất kết nối, chọn Consistency hoặc Availability. |
| **Quorum** | Đa số phiếu (n/2 + 1). |
| **Leader election** | Bầu một node làm leader. |
| **Distributed lock** | Khoá dùng chung giữa nhiều instance. |
| **Fencing token** | Số tăng dần để chặn write từ lock cũ. |
| **Outbox** | Ghi event vào bảng cùng transaction với business. |
| **Inbox** | Bảng ghi event đã xử lý để chống trùng. |
| **Saga** | Chuỗi transaction nhỏ + compensation. |
| **Compensation** | Hành động bù khi bước trước fail. |
| **DLQ** | Dead Letter Queue: nơi chứa message xử lý mãi không được. |
| **TTL** | Time To Live: thời gian sống của dữ liệu/message. |
| **At-least-once** | Ít nhất một lần → có thể trùng. |
| **At-most-once** | Nhiều nhất một lần → có thể mất. |
| **Exactly-once** | Đúng một lần; thực tế = at-least-once + khử trùng. |
| **Offset** | Vị trí đã đọc trong partition Kafka. |
| **Partition** | Đơn vị log song song của Kafka. |
| **Consumer group** | Nhóm consumer chia nhau partition. |
| **Rebalance** | Chia lại partition khi consumer thay đổi. |
| **Producer / Consumer** | Bên gửi / bên nhận message. |
| **Broker** | Máy chủ message queue. |
| **Topic** | Kênh message trong Kafka. |
| **Exchange / Binding** | Bộ định tuyến / quy tắc nối exchange với queue (RabbitMQ). |
| **Ack** | Xác nhận đã xử lý xong message. |
| **Prefetch** | Số message tối đa giao cho consumer trước khi ack. |

### Vận hành

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Log** | Ghi chép sự kiện. |
| **Metric** | Con số đo định kỳ (CPU, latency, error rate). |
| **Trace** | Dấu vết một request đi qua nhiều service. |
| **Observability** | Khả năng hiểu hệ thống đang làm gì từ log/metric/trace. |
| **SLI** | Chỉ số đo chất lượng (ví dụ error rate). |
| **SLO** | Mục tiêu chất lượng (ví dụ 99.9% thành công). |
| **SLA** | Cam kết với khách hàng, thường kèm phạt. |
| **Error budget** | Lượng lỗi được phép trong SLO. |
| **p99** | 99% request nhanh hơn con số này. |
| **Throughput** | Số việc xử lý mỗi giây. |
| **Latency** | Thời gian một việc. |
| **Alert** | Cảnh báo tự động khi chỉ số vượt ngưỡng. |
| **Incident** | Sự cố production. |
| **Postmortem** | Phân tích sau sự cố, không đổ lỗi. |
| **Canary** | Deploy cho một phần nhỏ user trước. |
| **Blue-green** | Hai môi trường song song, chuyển traffic khi sẵn sàng. |
| **Rolling update** | Cập nhật dần từng instance. |
| **Feature flag** | Bật/tắt tính năng không cần deploy. |

### Thiết kế code, build và công cụ

| Thuật ngữ | Nói đơn giản |
|---|---|
| **SOLID** | Năm nguyên tắc giúp code dễ sửa: mỗi class một việc, mở rộng không sửa cũ, con thay được cha, interface nhỏ, phụ thuộc vào interface. |
| **Design pattern** | Lời giải đã đặt tên cho bài toán thiết kế lặp đi lặp lại. |
| **Strategy** | Nhiều cách làm cùng một việc, chọn cách lúc chạy. |
| **Aggregate** | Cụm object phải luôn nhất quán, chỉ sửa qua object gốc. |
| **Value object** | Object không có id, so sánh bằng giá trị (tiền, địa chỉ). |
| **Anemic model** | Entity chỉ chứa dữ liệu, không chứa quy tắc. |
| **YAGNI** | "Bạn sẽ không cần nó" — đừng làm trước thứ chưa cần. |
| **BOM** | Danh sách version tương thích của cả họ thư viện. |
| **Transitive dependency** | Thư viện mà thư viện của bạn kéo theo. |
| **Fat jar** | Một file jar chứa cả app lẫn mọi thư viện. |
| **Projection** | Chỉ lấy vài cột cần dùng thay vì cả entity. |
| **Read replica** | Bản sao chỉ đọc của database. |
| **Replication lag** | Độ trễ để thay đổi từ primary đến replica. |
| **Partitioning** | Chia một bảng lớn thành nhiều bảng con trong cùng DB. |
| **Sharding** | Chia dữ liệu ra nhiều DB theo một khoá. |
| **Shard key** | Cột quyết định một dòng nằm ở shard nào. |
| **Big key / Hot key** | Key Redis quá lớn / bị truy cập quá nhiều. |
| **Hash tag (Redis)** | Phần `{...}` trong key để ép nhiều key vào cùng slot. |
| **MDC** | Ngữ cảnh gắn theo thread, tự thêm vào mọi dòng log. |
| **Structured logging** | Log dạng JSON có field, máy lọc được. |
| **WireMock** | Server HTTP giả dùng trong test. |
| **Contract test** | Test bảo đảm bên gọi và bên cung cấp API hiểu nhau giống nhau. |

---

> **Kết luận:** Senior backend không phải người viết nhiều code hơn, mà là người **đặt đúng câu hỏi ở đúng tầng**: cái gì có thể fail, cái gì có thể chạy hai lần, cái gì đang bị giữ, cái gì sẽ nổ khi traffic tăng gấp 10. Hiểu hết chuỗi từ HTTP đến DB đến message broker là mục tiêu của tài liệu này.
