# Java Backend Deep Dive — Cơ chế bên trong

> **Đây là tài liệu bạn đọc khi muốn trả lời được câu "tại sao".**
>
> Bản `java-advanced-backend-guide.md` là handbook thực chiến (làm gì, chọn gì, tránh gì).
> Bản này đi sâu vào **cơ chế**: JVM làm gì, Spring tạo proxy thế nào, Hibernate flush ra sao, Kafka lưu log ra sao, và vì sao các quyết định thiết kế lại như vậy.
>
> Mỗi chương theo cấu trúc:
>
> 1. **Mô hình** — hình dung bằng hình.
> 2. **Cơ chế** — bên trong chạy thế nào.
> 3. **Hệ quả thực tế** — bug/perf nào sinh ra từ đó.
> 4. **Câu hỏi "tại sao"** — dùng cho phỏng vấn và review thiết kế.

---

## Mục lục

0. [Đọc trước: hiểu bản deep-dive này](#0-đọc-trước-hiểu-bản-deep-dive-này)

**Phần I — Java & JVM internals**

1. [Object model và bộ nhớ](#1-object-model-và-bộ-nhớ)
2. [Class loading và bytecode](#2-class-loading-và-bytecode)
3. [Java Memory Model](#3-java-memory-model)
4. [Concurrency internals](#4-concurrency-internals)
5. [Collection internals](#5-collection-internals)
6. [String internals](#6-string-internals)
7. [Garbage Collection internals](#7-garbage-collection-internals)
8. [JIT internals](#8-jit-internals)
9. [Profiling methodology](#9-profiling-methodology)

**Phần II — Framework internals**

10. [Spring container](#10-spring-container)
11. [Spring AOP và proxy](#11-spring-aop-và-proxy)
12. [Transaction internals](#12-transaction-internals)
13. [Hibernate/JPA internals](#13-hibernatejpa-internals)
14. [HikariCP internals](#14-hikaricp-internals)
15. [Jackson internals](#15-jackson-internals)

**Phần III — Distributed internals**

16. [Timeout, retry và circuit breaker](#16-timeout-retry-và-circuit-breaker)
17. [Consensus và coordination](#17-consensus-và-coordination)
18. [Kafka internals](#18-kafka-internals)
19. [RabbitMQ internals](#19-rabbitmq-internals)
20. [Storage và consistency](#20-storage-và-consistency)

21. [Network và HTTP server internals](#21-network-và-http-server-internals)
22. [Redis internals](#22-redis-internals)

**Phần IV — Production engineering**

23. [Performance methodology](#23-performance-methodology)
24. [Incident response](#24-incident-response)
25. [Debug recipes](#25-debug-recipes)
26. [Câu hỏi "tại sao" nâng cao](#26-câu-hỏi-tại-sao-nâng-cao)
27. [Từ điển thuật ngữ tầng thấp](#27-từ-điển-thuật-ngữ-tầng-thấp)

---

# 0. Đọc trước: hiểu bản deep-dive này

> **"Internals" nghĩa là "bên trong".** Tài liệu này không dạy bạn viết API; nó trả lời câu hỏi *"vì sao nó chạy như vậy"*.
>
> Nếu bạn thấy khó, đừng đọc tuần tự. Hãy chọn một câu hỏi đang làm bạn tò mò, đọc chương tương ứng, rồi quay lại sau.

## 0.1 Vì sao phải biết "bên trong"?

Ví dụ thực tế:

| Chỉ biết dùng | Hiểu bên trong |
|---|---|
| Dùng `HashMap` | Biết key bị mutate thì entry "biến mất", vì sao capacity nên là lũy thừa 2 |
| Dùng `@Transactional` | Biết self-invocation không qua proxy nên transaction không mở |
| Dùng `findAll()` | Biết vì sao N+1 làm chết DB, `IDENTITY` làm batch vô dụng |
| Dùng Kafka | Biết vì sao đổi số partition phá ordering, vì sao duplicate là bình thường |
| Thấy GC pause | Biết vì sao tăng heap không cứu được leak, vì sao humongous object gây full GC |

**Cơ chế không phải để thi.** Nó là thứ giúp bạn đoán đúng khi hệ thống chạy sai.

## 0.2 Cách đọc một chương

Mỗi chương trả lời 4 câu:

```text
1. Cơ chế này giải quyết vấn đề gì?
2. Nếu không có nó thì chuyện gì xảy ra?
3. Nó tạo ra bug/perf nào trong thực tế?
4. Khi nào nên quan tâm, khi nào bỏ qua?
```

Đừng học thuộc tên class. Hãy nhớ **hình ảnh** và **hệ quả**.

## 0.3 Hai mươi thuật ngữ nền

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Object header** | Phần "thẻ căn cước" gắn trước mỗi object: hash, tuổi GC, khoá, trỏ tới class. |
| **Mark word** | 8 byte đầu của object, chứa trạng thái khoá và tuổi GC. |
| **Compressed oops** | Nếu heap < 32GB, reference chỉ chiếm 4 byte thay vì 8 → tiết kiệm bộ nhớ. |
| **TLAB** | "Bàn làm việc" cấp phát object riêng của mỗi thread, giúp `new` cực nhanh. |
| **Bump pointer** | Cách cấp phát: chỉ tăng con trỏ, không tìm chỗ trống. |
| **Escape analysis** | JIT thấy object không "thoát" khỏi method thì có thể bỏ luôn việc tạo object. |
| **Bytecode** | Mã trung gian trong file `.class`, JVM mới đọc được. |
| **Classloader** | Người tìm và nạp class vào JVM. |
| **Parent delegation** | Classloader hỏi cha trước, tự nạp sau — để không ghi đè class core. |
| **JMM** | Java Memory Model: luật về việc thread nào thấy dữ liệu nào, khi nào. |
| **Happens-before** | Quan hệ "A chắc chắn xong trước B và B thấy kết quả của A". |
| **Memory barrier** | Hàng rào ngăn CPU/compiler đảo thứ tự truy cập bộ nhớ. |
| **Monitor** | Cơ chế khoá gắn với object; `synchronized` dùng nó. |
| **AQS** | Bộ khung hàng đợi khoá, nền tảng của `ReentrantLock`, `Semaphore`, `CountDownLatch`. |
| **CAS** | Compare-And-Swap: "nếu vẫn là giá trị cũ thì đổi, không thì thử lại". |
| **Park / unpark** | Cách JVM cho thread ngủ và đánh thức, nhẹ hơn `wait/notify`. |
| **Work stealing** | Thread rảnh "ăn cắp" việc từ hàng đợi của thread khác. |
| **Continuation** | "Cuộn" stack của virtual thread để cất đi khi chờ I/O. |
| **Pinning** | Virtual thread bị dính vào OS thread, không cất stack được. |
| **Safepoint** | Điểm JVM tạm dừng thread để làm việc nội bộ (GC, deopt). |

## 0.4 Nếu bạn chỉ đọc 5 chương

1. **Chương 3 — JMM**: hiểu vì sao có bug "chạy máy tôi được".
2. **Chương 4 — Concurrency internals**: hiểu lock, CAS, virtual thread.
3. **Chương 7 — GC**: hiểu vì sao heap tăng, pause lâu.
4. **Chương 12 — Transaction internals**: hiểu vì sao `@Transactional` "không chạy".
5. **Chương 13 — Hibernate**: hiểu vì sao DB chậm vì N+1.

Các chương còn lại đọc khi gặp vấn đề tương ứng.

> **Mẹo:** gặp từ lạ, tra [chương 27](#27-từ-điển-thuật-ngữ-tầng-thấp). Nếu vẫn không hiểu, hãy hỏi AI: *"giải thích [term] trong ngữ cảnh [đoạn văn] bằng ví dụ đời thường"*.

---

# 1. Object model và bộ nhớ

## 1.1 Layout của một object

```text
64-bit JVM, compressed oops bật (heap < 32GB):

+----------------------+  offset 0
| Mark Word (8 bytes)  |  hash, GC age, lock bits, biased(removed)
+----------------------+  offset 8
| Klass pointer (4B)   |  trỏ tới metadata class
+----------------------+  offset 12
| Field 1 (4B)         |  ví dụ int
+----------------------+  offset 16
| Field 2 (8B)         |  ví dụ long (phải align 8)
+----------------------+  offset 24
| Padding              |  đệm cho đủ bội số 8
+----------------------+
```

| Khái niệm | Giá trị điển hình |
|---|---|
| Header tối thiểu | 12 bytes (8 mark + 4 klass) |
| Object rỗng | 16 bytes (12 + 4 padding) |
| Reference | 4 bytes nếu compressed oops, 8 nếu không |
| Alignment | 8 bytes |
| Array | header + 4 bytes length + phần tử |

Hệ quả:

- Một `Integer` tốn ~16 bytes, không phải 4. `Map<Integer, Integer>` tốn gấp nhiều lần mảng `int[]`.
- `boolean` trong object thường chiếm 1 byte nhưng bị padding; nhiều boolean nên gom thành bitmask nếu thật cần.
- Object nhỏ, nhiều → áp lực allocation + GC; primitive array/collection chuyên dụng (Eclipse Collections, fastutil) giúp giảm.

## 1.2 Đường đi của một lần allocation

```text
new Object()
   |
   +-- TLAB còn chỗ? --yes--> bump pointer, zero memory, trả về
   |
   +-- no --> CAS lấy vùng mới trong Eden
                |
                +-- Eden đầy --> Young GC
                                  |
                                  +-- object còn sống --> copy sang Survivor
                                  +-- sống lâu --> promote Old
```

- **TLAB** (Thread Local Allocation Buffer): mỗi thread có buffer riêng trong Eden → allocation gần như không lock.
- **Bump-the-pointer**: chỉ tăng con trỏ, cực nhanh.
- Object quá lớn (G1: > 50% region) → **humongous**, cấp trực tiếp vùng riêng.

## 1.3 Escape analysis và scalar replacement

```java
public int sum(int a, int b) {
    Point p = new Point(a, b);   // có thể bị loại bỏ hoàn toàn
    return p.x() + p.y();
}
```

Nếu JIT chứng minh object không thoát khỏi method:

- **scalar replacement**: tách field thành biến local;
- **stack allocation** (một số JVM);
- **lock elision**: bỏ lock nếu object chỉ dùng trong một thread.

Hệ quả: đừng tối ưu bằng cách tránh `new` một cách mù quáng. Nhưng cũng đừng dựa vào escape analysis cho object lớn hoặc thoát khỏi method.

## 1.4 False sharing

Hai biến khác nhau nhưng nằm cùng **cache line 64 bytes**; hai core ghi liên tục vào hai biến đó → cache line bị invalidate qua lại.

```java
// xấu: hai counter cạnh nhau
class Counters {
    volatile long a;
    volatile long b;
}

// tốt hơn: đệm để tách cache line
class Padded {
    volatile long a;
    long p1, p2, p3, p4, p5, p6, p7;
    volatile long b;
}
```

Trong Java có `@sun.misc.Contended` (cần `-XX:-RestrictContended`) cho trường hợp thật sự cần.

## 1.5 Câu hỏi "tại sao"

- **Tại sao object rỗng vẫn tốn 16 bytes?** Vì header 12 bytes + padding align 8.
- **Tại sao heap < 32GB lại nhanh hơn?** Compressed oops giữ reference 4 bytes → ít bộ nhớ, cache tốt hơn, ít băng thông.
- **Tại sao allocation trong Java rẻ?** TLAB + bump pointer; chết trẻ thì GC copy rất rẻ.
- **Tại sao nhiều object nhỏ lại tệ?** Tốn header, giảm locality, tăng số object GC phải duyệt.

---

# 2. Class loading và bytecode

## 2.1 File `.class`

```text
CAFEBABE | minor | major | constant_pool | access_flags
| this_class | super_class | interfaces
| fields | methods | attributes
```

`javap -c -p -v` để xem:

```bash
javap -c -p target/classes/com/example/OrderService.class
```

## 2.2 Loading → Linking → Initialization

```text
Loading      : tìm bytecode, tạo Class object
   |
Verification : kiểm tra bytecode hợp lệ, stack map
   |
Preparation  : cấp bộ nhớ static field, gán giá trị mặc định
   |
Resolution   : phân giải symbolic reference (lazy)
   |
Initialization: chạy <clinit>, static initializer
```

Thứ tự khởi tạo quan trọng:

1. Static field/block của superclass.
2. Static field/block của class.
3. Instance field/block của superclass.
4. Constructor superclass.
5. Instance field/block của class.
6. Constructor class.

Bẫy kinh điển:

```java
class Parent {
    static int x = 1;
    static { System.out.println("Parent static"); }
}

class Child extends Parent {
    static { System.out.println("Child static"); }
}
```

`new Child()` in "Parent static" rồi "Child static" — không phải ngược lại.

## 2.3 Parent delegation

```text
Application ClassLoader
        |
        v
Platform ClassLoader
        |
        v
Bootstrap ClassLoader
```

Class được hỏi parent trước; nếu parent không có mới tự load. Mục đích: bảo vệ class core (`java.lang.String`) khỏi bị ghi đè.

Ngoại lệ: application server (Tomcat) dùng webapp classloader ưu tiên webapp cho một số package, và có thể tạo **classloader leak** khi redeploy.

## 2.4 invokedynamic

```java
Runnable r = () -> System.out.println("hi");
```

Compile thành `invokedynamic` với bootstrap method `LambdaMetafactory.metafactory`. Lần đầu gọi, JVM tạo `CallSite`; các lần sau gần như direct call.

Đây cũng là cách `String` concat (Java 9+) và nhiều API mới hoạt động.

## 2.5 Câu hỏi "tại sao"

- **Tại sao không được ghi đè `java.lang.String`?** Parent delegation + package protection.
- **Tại sao `Class.forName` có thể chạy static block?** Nó thực hiện initialization; `loadClass` thì không.
- **Tại sao hot reload dễ leak?** Classloader cũ vẫn bị giữ bởi static/thread/ThreadLocal → Metaspace không được giải phóng.

---

# 3. Java Memory Model

## 3.1 Vấn đề JMM giải quyết

Mỗi thread có thể có cache riêng; compiler/CPU có thể reorder. JMM định nghĩa **thread nào được thấy giá trị nào, khi nào**.

## 3.2 Happens-before

```text
A happens-before B  =>  mọi thay đổi của A đều visible với B
```

Các cạnh chuẩn:

| Cạnh | Ví dụ |
|---|---|
| Program order | `x=1; y=2;` trong cùng thread |
| Monitor | `unlock` trước `lock` cùng monitor |
| Volatile | ghi volatile trước đọc volatile cùng biến |
| Thread start | `start()` trước mọi lệnh trong thread mới |
| Thread join | mọi lệnh trong thread trước `join()` trả về |
| Finalizer | object được finalize trước khi bộ nhớ được thu hồi |
| Transitivity | a→b, b→c ⇒ a→c |

## 3.3 Ví dụ visibility

```java
class Worker {
    private boolean running = true;   // thiếu volatile

    void stop() { running = false; }

    void run() {
        while (running) {
            // có thể không bao giờ thấy false
        }
    }
}
```

JIT có thể "hoist" `running` ra khỏi vòng lặp vì không có lý do nó thay đổi trong thread này.

## 3.4 Safe publication

Một object được publish an toàn khi thread khác thấy **đầy đủ state đã khởi tạo**, không phải object "nửa vời".

Các cách an toàn:

```java
// 1. static initializer
private static final Config CONFIG = new Config();

// 2. final field (đúng constructor)
private final List<String> items;

// 3. volatile
private volatile Cache cache;

// 4. lock
synchronized (this) { shared = new Object(); }

// 5. concurrent collection
map.put(key, value);
queue.offer(value);
```

Không an toàn:

```java
private Config config;         // không final, không volatile
config = new Config();         // thread khác có thể thấy reference trước khi field được gán
```

## 3.5 Final field semantics

JVM đảm bảo: nếu constructor không để `this` thoát ra ngoài, thì sau khi constructor xong, mọi thread thấy giá trị đúng của `final` field — kể cả khi object được publish không an toàn.

Đây là nền tảng của immutable object.

> **Bẫy:** publish `this` trong constructor (gọi callback, đăng ký listener, start thread) → final semantics bị phá vỡ.

## 3.6 Word tearing và atomicity

- Ghi `int`, reference là atomic.
- `long`/`double` không volatile có thể bị **word tearing** trên một số nền tảng 32-bit.
- `volatile long` đảm bảo atomic + visibility.
- Không có gì đảm bảo `count++` atomic.

## 3.7 Câu hỏi "tại sao"

- **Tại sao DCL cần `volatile`?** Vì `instance = new Config()` gồm allocate → construct → gán reference; thiếu volatile, thread khác có thể thấy reference trước khi constructor xong.
- **Tại sao immutable object an toàn?** Final field + không mutate → không có race; nhưng vẫn cần publish đúng cách nếu không dùng final.
- **Tại sao `synchronized` giải quyết cả visibility?** Vì monitor enter/exit tạo happens-before.

---

# 4. Concurrency internals

## 4.1 Monitor

```text
Object
 +-- Mark Word
 |     +-- lock bits
 |     +-- pointer tới ObjectMonitor (khi inflated)
 |
 +-- ObjectMonitor
       +-- owner
       +-- recursion count
       +-- cxq / EntryList (threads chờ)
       +-- WaitSet (threads trong wait())
```

- **Thin lock**: thread id + recursion trong mark word (nhanh).
- **Inflated**: khi contention, JVM tạo `ObjectMonitor`.
- **Biased locking**: đã bị loại bỏ từ JDK 15 (JEP 374).
- `wait()` nhả lock và vào WaitSet; `notify()` chuyển một thread ra EntryList; `notifyAll()` chuyển tất cả.
- `wait/notify` phải gọi trong `synchronized`, nếu không → `IllegalMonitorStateException`.

## 4.2 AQS — nền tảng của lock hiện đại

`AbstractQueuedSynchronizer` dùng:

```text
volatile int state
CLH queue (doubly linked, prev/next)
Node: SHARED / EXCLUSIVE, waitStatus
```

| Class | state nghĩa là |
|---|---|
| `ReentrantLock` | số lần giữ lock |
| `Semaphore` | số permit còn lại |
| `CountDownLatch` | số đếm còn lại |
| `ReentrantReadWriteLock` | 16 bit cao = read, 16 bit thấp = write |

`acquire`:

```text
tryAcquire (CAS state)
  |
  +-- fail -> thêm node vào queue -> LockSupport.park()
  |
  +-- được unpark -> thử lại
```

`LockSupport.park/unpark` dùng `Unsafe` và cho phép interrupt.

## 4.3 CAS và ABA

```java
// pseudo
do {
    old = value.get();
    next = compute(old);
} while (!value.compareAndSet(old, next));
```

Vấn đề ABA:

```text
Thread 1 đọc A
Thread 2 đổi A -> B -> A
Thread 1 CAS(A, C) thành công
```

Nếu logic phụ thuộc "giá trị chưa từng đổi", dùng `AtomicStampedReference` (kèm version) hoặc lock.

## 4.4 LongAdder

```text
LongAdder
 +-- base
 +-- Cell[0]  (thread A)
 +-- Cell[1]  (thread B)
 +-- Cell[2]  (thread C)

sum() = base + sum(cells)
```

Ghi phân tán → ít contention; đọc tổng hợp → không phải snapshot tuyệt đối. Phù hợp metrics/counter, không phù hợp khi cần giá trị chính xác tức thời.

## 4.5 ForkJoinPool

```text
Worker A deque: [t1][t2][t3]   <- lấy từ đuôi (LIFO)
Worker B deque: [t4][t5]
Worker B hết việc -> steal từ đầu deque của A (FIFO)
```

- Work stealing giảm idle.
- `commonPool` parallelism = `Runtime.availableProcessors() - 1`.
- Task blocking trong common pool → starvation. Vì vậy I/O không nên chạy ở đây.
- `ForkJoinTask.join` có thể giúp worker khác chạy task trong lúc chờ (work helping).

## 4.6 Virtual thread internals

```text
Virtual thread
   |
   +-- Continuation (stack có thể unmount khỏi carrier)
   |
   +-- Scheduler: ForkJoinPool (carrier threads)
```

- Khi virtual thread gọi blocking I/O được hỗ trợ, JVM **unmount** continuation, carrier thread được giải phóng.
- Stack của virtual thread nằm trên heap, lớn dần theo nhu cầu.
- **Pinning**: virtual thread không unmount được khi:
  - đang trong `synchronized` (trước JDK 24 — JEP 491 đã xử lý),
  - đang trong native/JNI frame,
  - một số trường hợp class initializer.
- Pinning nhiều → carrier pool cạn → throughput giảm, có thể deadlock nếu carrier bị giữ.

Kiểm tra pinning:

```bash
# JDK 21+: dùng JFR (cách khuyến nghị; còn hoạt động ở JDK 24/25)
jcmd <pid> JFR.start duration=60s filename=pin.jfr
jfr print --events jdk.VirtualThreadPinned pin.jfr
```

> **Lưu ý phiên bản:** cờ `-Djdk.tracePinnedThreads=full` chỉ có ở JDK 21–23 và **đã bị gỡ bỏ từ JDK 24** (cùng lúc với JEP 491). Ở bản mới, chỉ dùng sự kiện JFR `jdk.VirtualThreadPinned` (mặc định ghi khi pin quá 20ms).

Giới hạn concurrency:

```java
Semaphore permits = new Semaphore(100);
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (var task : tasks) {
        executor.submit(() -> {
            permits.acquire();            // ném InterruptedException (checked)
            try { task.run(); } finally { permits.release(); }
            return null;                  // biến lambda thành Callable để được phép ném checked exception
        });
    }
}
```

Không pool virtual thread: `newVirtualThreadPerTaskExecutor` tạo mới mỗi task, chi phí rất thấp.

## 4.7 ScopedValue và structured concurrency

`ThreadLocal` mutable, phải copy/clean, tốn bộ nhớ khi nhiều thread. `ScopedValue` (finalized JDK 25) là immutable, bound theo scope, tự động kết thúc:

```java
static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();

ScopedValue.where(CURRENT_USER, user).run(() -> handleRequest());
```

`StructuredTaskScope` (preview) nhóm task con:

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var user = scope.fork(() -> userClient.get(id));
    var order = scope.fork(() -> orderClient.get(id));
    scope.join().throwIfFailed();
    return new Detail(user.get(), order.get());
}
```

Lợi ích: cancellation lan truyền, không leak task, stack trace rõ.

## 4.8 Câu hỏi "tại sao"

- **Tại sao `synchronized` chậm hơn `ReentrantLock` trong một số case?** Monitor có thể inflate, không có tryLock/timeout, không fair; nhưng JVM tối ưu rất tốt nên đừng mặc định thay.
- **Tại sao `LongAdder` nhanh hơn `AtomicLong`?** Ít contention nhờ nhiều cell.
- **Tại sao virtual thread không giúp CPU-bound?** Vì CPU chỉ có N core; scheduler vẫn phải chia thời gian.
- **Tại sao không nên pool virtual thread?** Tạo mới rẻ; pool làm giảm khả năng scale và mang lại state rò rỉ.

---

# 5. Collection internals

## 5.1 ArrayList

```java
DEFAULT_CAPACITY = 10
grow: newCapacity = oldCapacity + (oldCapacity >> 1)   // 1.5x
Arrays.copyOf(elementData, newCapacity)
```

- Lần add đầu cấp capacity 10.
- `modCount` + `expectedModCount` → `ConcurrentModificationException` (fail-fast).
- `remove` giữa mảng: `System.arraycopy` dịch phần tử.
- `subList` là view, không phải copy.

## 5.2 HashMap chi tiết

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

- Trộn bit cao xuống thấp vì index chỉ dùng `n-1` bit thấp.
- `tableSizeFor(cap)` làm tròn lên lũy thừa 2.
- `putVal`: nếu bucket null → CAS/khởi tạo node; nếu là TreeNode → `putTreeVal`; nếu list → duyệt, thêm cuối, nếu `binCount >= 7` → `treeifyBin`.
- `treeifyBin` chỉ treeify nếu `tab.length >= 64`, ngược lại resize.
- Resize: tách thành `loHead/loTail` và `hiHead/hiTail` theo bit `oldCap`, không tính lại hash.

Vì sao capacity là lũy thừa 2: `hash & (n-1)` nhanh hơn `%`, và phân bố đều nếu hash tốt.

Vì sao load factor 0.75: cân bằng giữa collision (thấp hơn thì ít collision nhưng tốn bộ nhớ) và không gian.

## 5.3 ConcurrentHashMap

```text
table: Node<K,V>[]
node: hash | key | val | next
tree: TreeBin (red-black)
```

- `put`: CAS vào bucket rỗng; nếu có node → `synchronized (f)` trên head node.
- `get`: không lock (đọc volatile).
- `size`: `baseCount` + `CounterCell[]` (giống LongAdder).
- `transfer`: resize có thể có nhiều thread cùng giúp (helping), dùng `ForwardingNode`.
- `computeIfAbsent`: có thể đặt **ReservationNode** để giữ chỗ; function chạy trong lock của bin.
- Không cho `null`: vì `get` trả `null` không phân biệt được "không có" và "có giá trị null"; trong concurrent context còn cần phân biệt rõ.
- Iterator weakly consistent: dựa trên snapshot từng node, không throw CME.

## 5.4 CopyOnWriteArrayList

```java
add(E e) {
    synchronized (lock) {
        Object[] es = getArray();
        int len = es.length;
        es = Arrays.copyOf(es, len + 1);
        es[len] = e;
        setArray(es);
    }
}
```

- Write O(n) + allocation.
- Iterator giữ snapshot array → không thấy thay đổi sau khi tạo.
- Phù hợp listener list, config ít đổi.

## 5.5 Immutable collections

`List.of` dùng `ImmutableCollections.ListN/List12`; cấm `null`; `contains(null)` ném NPE với một số implementation. `Map.of` không đảm bảo thứ tự; `Map.copyOf` từ chối null key/value.

## 5.6 Câu hỏi "tại sao"

- **Tại sao HashMap capacity là lũy thừa 2?** Để dùng bitmask thay modulo và giữ phân bố đều.
- **Tại sao treeify ở 8 và untreeify ở 6?** Tránh dao động treeify/untreeify liên tục; 8 là ngưỡng hiếm gặp với hash tốt (xác suất ~1e-6 theo Poisson).
- **Tại sao ConcurrentHashMap không cho null?** Không phân biệt được absent và null, và tránh race khi kiểm tra.
- **Tại sao ArrayList tăng 1.5x mà không 2x?** Cân bằng giữa số lần copy và bộ nhớ dư thừa.

---

# 6. String internals

## 6.1 Compact Strings

```java
String {
    byte[] value;
    byte coder;     // LATIN1 = 0, UTF16 = 1
    int hash;       // lazy
}
```

- Text ASCII/Latin-1: 1 byte/ký tự.
- Có ký tự ngoài Latin-1: toàn bộ chuyển UTF-16.
- `length()` = số ký tự, không phải số byte.

## 6.2 Hash và pool

```java
hash = 31 * hash + value[i];
```

`31` được chọn vì lẻ, nguyên tố, nhân nhanh bằng shift (`32*i - i`).

`intern()`:

- Trả về String canonical trong **string pool** (nằm trên heap từ Java 7).
- Pool là `StringTable` (hash table native), có thể tinh chỉnh `-XX:StringTableSize`.
- Intern dữ liệu động → pool phình, khó thu hồi.

## 6.3 Concat

Java 9+:

```java
invokedynamic makeConcatWithConstants
  -> StringConcatFactory
  -> tối ưu theo kiểu và số lượng tham số
```

Trong vòng lặp, `+` vẫn tạo nhiều object/`StringBuilder` ngầm → dùng `StringBuilder` tường minh.

## 6.4 Câu hỏi "tại sao"

- **Tại sao String immutable?** Pool, thread-safe, security, hash cache, key an toàn.
- **Tại sao `new String("x")` tạo 2 object?** Một trong pool (literal) + một trên heap (constructor).
- **Tại sao `intern()` nguy hiểm với dữ liệu động?** Pool không tự giải phóng hiệu quả; dữ liệu lớn làm tăng Metaspace/native memory.

---

# 7. Garbage Collection internals

## 7.1 Nền tảng

```text
Reachability: GC Root -> ... -> object
```

Các thuật toán cơ bản:

| Thuật toán | Đặc điểm |
|---|---|
| Mark-Sweep | đánh dấu rồi xoá, để lại fragmentation |
| Mark-Compact | dồn object, chậm hơn nhưng không fragmentation |
| Copying | copy object sống sang vùng mới, rất nhanh nếu ít object sống |

Generational hypothesis: phần lớn object chết trẻ → young GC dùng copying, old GC dùng mark-compact/region.

## 7.2 Write barrier và remembered set

Khi object old trỏ tới object young, young GC cần biết để không thu hồi nhầm. JVM dùng **card table** (mỗi card 512 bytes) và **write barrier** khi ghi reference.

```text
Old gen object --ref--> Young object
        |
        v
   card marked dirty
        |
        v
   young GC scan dirty cards
```

## 7.3 G1

```text
Heap chia thành region (1-32MB)
+----+----+----+----+
| E  | S  | O  | H  |   E=Eden, S=Survivor, O=Old, H=Humongous
+----+----+----+----+
```

Chu kỳ:

1. Young GC (STW): thu Eden + Survivor.
2. Concurrent marking: đánh dấu object sống toàn heap (SATB).
3. Mixed GC: thu young + một số region old có nhiều rác.
4. Full GC (hiếm, xấu): khi không kịp hoặc humongous fragmentation.

Tham số:

```bash
-XX:MaxGCPauseMillis=200
-XX:G1HeapRegionSize=8m
-XX:InitiatingHeapOccupancyPercent=45
-XX:G1NewSizePercent=5
-XX:G1MaxNewSizePercent=60
```

Humongous object: object > 50% region → cấp chuỗi region liên tiếp; dễ gây fragmentation, full GC.

## 7.4 ZGC

- Dùng **colored pointers**: bit trong reference đánh dấu trạng thái (marked0, marked1, remapped, finalizable).
- **Load barrier** khi đọc reference để self-heal.
- Relocation concurrent, pause chỉ còn vài phase ngắn (<1ms điển hình).
- Generational: thêm ở JDK 21 (bật bằng `-XX:+ZGenerational`), thành mặc định ở JDK 23, và từ JDK 24 chế độ non-generational bị gỡ hẳn.
- Hỗ trợ heap rất lớn (TB).
- Chi phí: throughput thấp hơn G1 một chút, tốn memory/metadata.

```bash
# JDK 23+: chỉ cần UseZGC là đã generational
-XX:+UseZGC
-XX:SoftMaxHeapSize=8g

# Chỉ trên JDK 21–22 mới cần thêm:
# -XX:+ZGenerational
```

> **Bẫy:** giữ `-XX:+ZGenerational` khi lên JDK 24+ sẽ chỉ sinh cảnh báo "obsolete option" — vô hại nhưng dễ gây hiểu nhầm khi đọc flag.

## 7.5 Đọc GC log

```bash
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Cần trả lời:

1. Young GC bao lâu một lần? Pause bao lâu?
2. Object nào được promote? Promotion rate cao?
3. Có full GC không? Vì sao (allocation failure, humongous, metaspace)?
4. Heap sau GC có giảm không?
5. Allocation rate bao nhiêu? (dùng JFR hoặc `-Xlog:gc+heap`)

## 7.6 Câu hỏi "tại sao"

- **Tại sao young GC nhanh?** Copying chỉ duyệt object sống, phần lớn object đã chết.
- **Tại sao full GC lâu?** Phải mark/compact toàn heap, thường STW.
- **Tại sao ZGC pause thấp?** Hầu hết công việc làm concurrent, dùng barrier + colored pointer.
- **Tại sao tăng heap không giải quyết leak?** Leak làm heap đầy chậm hơn nhưng vẫn đầy; full GC ngày càng lâu.

---

# 8. JIT internals

## 8.1 Tiered compilation

```text
Level 0: interpreter
Level 1: C1 (không profiling)
Level 2: C1 + profiling nhẹ
Level 3: C1 + profiling đầy đủ
Level 4: C2 (tối ưu mạnh)
```

- Method được gọi nhiều → compile.
- C1 nhanh, ít tối ưu; C2 chậm, tối ưu mạnh.
- **OSR** (On-Stack Replacement): compile vòng lặp đang chạy.
- **Deoptimization**: khi giả định sai (uncommon trap), quay lại interpreter.

## 8.2 Tối ưu chính

| Tối ưu | Ý nghĩa |
|---|---|
| Inlining | thay call bằng thân method, mở đường cho tối ưu khác |
| Escape analysis | bỏ allocation/lock không cần |
| Dead code elimination | bỏ code không ảnh hưởng |
| Loop unrolling/vectorization | tăng tốc vòng lặp |
| Intrinsics | thay method bằng instruction tối ưu (`System.arraycopy`, `Math`) |
| Constant folding | tính trước hằng số |

Inlining bị giới hạn bởi kích thước method (`-XX:MaxInlineSize`, `FreqInlineSize`). Method quá lớn/khó → không inline → chậm hơn.

## 8.3 Benchmark đúng

```java
@Benchmark
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(3)
public int test(Blackhole bh) { ... }
```

Sai lầm thường gặp:

- không warm-up;
- kết quả bị constant folding;
- dead code bị loại;
- đo cả I/O/GC;
- chạy trên máy bận.

## 8.4 Khởi động nhanh: CDS, Leyden, CRaC, GraalVM native image

> **Nói cách khác:** JIT làm Java chạy rất nhanh *sau khi đã nóng máy*, nhưng mất vài giây đến vài chục giây để nóng. Trên Kubernetes, nơi Pod liên tục được tạo mới (autoscale, rolling update), thời gian khởi động và warm-up là chi phí thật. Có bốn hướng giảm, từ an toàn đến triệt để:

| Kỹ thuật | Ý tưởng | Startup giảm | Đánh đổi |
|---|---|---|---|
| **CDS / AppCDS** | lưu sẵn class đã parse vào file archive, lần sau map thẳng vào bộ nhớ | ~20–40% | gần như không; chỉ thêm một bước build |
| **AOT cache (Project Leyden, JDK 24–25)** | ngoài class, lưu cả trạng thái đã link và profile JIT từ một lần chạy thử | thêm ~30–40% so với CDS | archive phải tạo đúng JDK + classpath đó |
| **CRaC** | chụp snapshot cả tiến trình JVM đã warm-up, khôi phục khi start | còn vài chục ms, *đã nóng sẵn* | chỉ chạy trên Linux, cần JDK hỗ trợ (Azul, Liberica); phải đóng/mở lại socket, connection khi checkpoint/restore; snapshot có thể chứa secret trong bộ nhớ |
| **GraalVM native image** | biên dịch AOT toàn bộ app thành file thực thi native | còn ~50–100ms, RAM thấp hơn nhiều | build lâu (vài phút), reflection/proxy/dynamic class phải khai báo trước, không có JIT nên peak throughput có thể thấp hơn, debug/profiling khác JVM |

### CDS / AOT cache — bước dễ nhất, nên làm trước

```bash
# Spring Boot 3.3+: tạo archive bằng một lần "chạy thử" rồi thoát
java -XX:ArchiveClassesAtExit=app.jsa -Dspring.context.exit=onRefresh -jar app.jar
java -XX:SharedArchiveFile=app.jsa -jar app.jar

# JDK 25 (JEP 514/515): AOT cache gọn trong một bước huấn luyện
java -XX:AOTCacheOutput=app.aot -Dspring.context.exit=onRefresh -jar app.jar
java -XX:AOTCache=app.aot -jar app.jar
```

Làm bước tạo archive ngay trong Dockerfile (stage build) để image chứa sẵn file archive.

### GraalVM native image — vì sao reflection là vấn đề?

Native image dựa trên giả định **closed world**: lúc build phải biết hết mọi class sẽ dùng. Spring vốn dựa nhiều vào reflection, proxy, đọc annotation lúc runtime → Spring Boot 3 có **AOT processing** chạy lúc build để sinh code thay thế và file "hint" (`reflect-config`, `proxy-config`). Thư viện nào không có hint thì phải tự khai báo bằng `RuntimeHintsRegistrar`.

```bash
./mvnw -Pnative native:compile          # cần GraalVM
./mvnw -Pnative spring-boot:build-image # build image native bằng buildpacks
```

### Khi nào dùng gì?

- Service chạy lâu, scale ít: JVM thường + CDS là đủ. JIT cho peak throughput tốt hơn.
- Scale theo traffic liên tục, cần Pod sẵn sàng nhanh: CDS/AOT cache trước, cân nhắc CRaC.
- Serverless, CLI, function chạy ngắn, cần RAM thấp: native image.

> **Bẫy:** chuyển sang native image rồi phát hiện một thư viện dùng reflection động chỉ lỗi *lúc runtime* ở production. Luôn chạy integration test trên chính bản native (`./mvnw -PnativeTest test`).


## 8.5 Câu hỏi "tại sao"

- **Tại sao Java khởi động chậm hơn Go?** Interpreter + JIT warm-up + class loading.
- **Tại sao microbenchmark bằng `nanoTime` sai?** Không warm-up, JIT loại code, nhiễu.
- **Tại sao method quá lớn lại chậm?** Không được inline, mất cơ hội tối ưu.
- **Tại sao native image khởi động nhanh nhưng có thể chạy chậm hơn lúc cao điểm?** Không có JIT nên không tối ưu dựa trên profile thực tế (inline theo nhánh nóng, devirtualization). Bản Oracle GraalVM có PGO để bù một phần.
- **Tại sao CRaC cần đóng connection trước khi checkpoint?** Snapshot chứa trạng thái tiến trình; socket/connection DB không thể "đóng băng" rồi dùng lại trên máy khác, phải mở lại khi restore.

---

# 9. Profiling methodology

## 9.1 Chọn công cụ theo câu hỏi

| Câu hỏi | Công cụ |
|---|---|
| CPU đang tiêu vào đâu? | async-profiler CPU, JFR execution sample |
| Object nào allocate nhiều? | async-profiler alloc, JFR allocation sample |
| Lock nào contention? | async-profiler lock, JFR monitor enter |
| Thread nào block? | thread dump, JFR thread park |
| Heap giữ gì? | heap dump + MAT |
| GC ảnh hưởng gì? | GC log, JFR GC events |
| Request chậm ở đâu? | tracing, timing log |

## 9.2 Safepoint bias

Nhiều profiler chỉ lấy mẫu tại safepoint → bỏ sót code không có safepoint (vòng lặp tight). async-profiler dùng `perf_events` nên tránh được bias này.

## 9.3 Flame graph

- Trục X: tỉ lệ mẫu (không phải thời gian tuyệt đối).
- Trục Y: stack depth.
- Đọc từ dưới lên: frame rộng = tốn nhiều.
- Tìm "plateau" rộng ở leaf hoặc frame nghi ngờ.

## 9.4 JFR

```bash
jcmd <pid> JFR.start name=profile settings=profile duration=60s filename=/tmp/app.jfr
```

Event quan trọng:

```text
jdk.ExecutionSample
jdk.ObjectAllocationSample
jdk.GarbageCollection
jdk.JavaMonitorEnter
jdk.ThreadPark
jdk.SocketRead / SocketWrite
jdk.FileRead / FileWrite
```

JFR overhead thấp (~1-2%) → có thể bật ở production có kiểm soát.

## 9.5 Quy trình điều tra hiệu năng

```text
1. Xác định triệu chứng (latency? throughput? CPU? memory?)
2. Đo baseline + phạm vi ảnh hưởng
3. Chia nhỏ theo tầng (network/app/DB/downstream)
4. Profile tầng nghi ngờ
5. Tìm root cause (allocation? lock? query? serialization?)
6. Sửa một thứ, đo lại
7. Kiểm tra regression
```

> **Nguyên tắc:** không tối ưu khi chưa đo; không đo khi chưa xác định triệu chứng; không sửa nhiều thứ cùng lúc.

---

# 10. Spring container

## 10.1 `refresh()` — 12 bước

```text
AbstractApplicationContext.refresh()

 1. prepareRefresh()                  đánh dấu active, init property source
 2. obtainFreshBeanFactory()          tạo/đọc BeanFactory
 3. prepareBeanFactory()              đăng ký resolver, post-processor mặc định
 4. postProcessBeanFactory()          hook cho subclass (web context)
 5. invokeBeanFactoryPostProcessors() chạy @Configuration, PropertySources
 6. registerBeanPostProcessors()      đăng ký BeanPostProcessor
 7. initMessageSource()               i18n
 8. initApplicationEventMulticaster() event bus
 9. onRefresh()                       tạo web server (Tomcat)
10. registerListeners()               đăng ký listener
11. finishBeanFactoryInitialization() khởi tạo singleton (non-lazy)
12. finishRefresh()                   publish ContextRefreshedEvent
```

Hiểu thứ tự này giải thích:

- Vì sao `@PostConstruct` chạy trước khi AOP proxy hoàn chỉnh (bước 11 mới tạo proxy trong `BeanPostProcessor.afterInitialization`).
- Vì sao `@Configuration` được CGLIB proxy (bước 5).
- Vì sao lỗi tạo bean hiện ra lúc startup (eager singleton).

## 10.2 Quá trình tạo một bean

```text
getBean(name)
  |
  v
doGetBean -> đã có singleton? trả về
  |
  v
createBean
  |
  +-- resolveBeforeInstantiation (InstantiationAwareBeanPostProcessor)
  |
  +-- doCreateBean
        |
        +-- createBeanInstance (constructor, factory method)
        |
        +-- populateBean (inject field/setter)
        |
        +-- initializeBean
              |
              +-- invokeAwareMethods (BeanNameAware, BeanFactoryAware...)
              |
              +-- BeanPostProcessor.beforeInitialization
              |
              +-- @PostConstruct (CommonAnnotationBeanPostProcessor)
              |
              +-- InitializingBean.afterPropertiesSet
              |
              +-- BeanPostProcessor.afterInitialization  <-- AOP proxy
```

## 10.3 Circular dependency

```java
@Service
class A { A(B b) {} }
@Service
class B { B(A a) {} }
```

- Constructor injection → **không thể** giải quyết → startup fail (từ Boot 2.6 mặc định cấm circular reference).
- Setter/field injection → có thể giải quyết bằng **early reference** (`getSingleton(name, true)` + `ObjectFactory`), nhưng đây là thiết kế xấu.

Cách sửa đúng: tách interface/bean, dùng event, hoặc `@Lazy` có kiểm soát. Đừng bật `allow-circular-references` để che vấn đề.

## 10.4 BeanFactoryPostProcessor vs BeanPostProcessor

| Loại | Chạy khi nào | Dùng cho |
|---|---|---|
| `BeanFactoryPostProcessor` | trước khi tạo bean | sửa `BeanDefinition`, property placeholder |
| `BeanPostProcessor` | quanh initialization từng bean | AOP, annotation processing, proxy |

`@ConfigurationProperties` binding, `@Value` resolution, `@Autowired` đều dựa vào các post-processor.

## 10.5 `@Configuration` và CGLIB

```java
@Configuration
public class AppConfig {
    @Bean
    public A a() { return new A(b()); }

    @Bean
    public B b() { return new B(); }
}
```

`@Configuration(proxyBeanMethods = true)` (mặc định) → CGLIB subclass để `b()` trả cùng singleton, không tạo instance mới.

Nếu không cần gọi bean method trực tiếp, đặt `proxyBeanMethods = false` → bớt proxy, startup nhanh hơn.

## 10.6 Scope và lifecycle

| Scope | Tạo khi nào | Destroy |
|---|---|---|
| singleton | startup | context close |
| prototype | mỗi `getBean` | không tự động |
| request | mỗi request | hết request |
| session | mỗi session | hết session |

Với prototype giữ resource (file, connection), phải tự đóng hoặc dùng `ObjectProvider`/`DisposableBean`.

## 10.7 Câu hỏi "tại sao"

- **Tại sao `@PostConstruct` không chạy `@Transactional`?** Vì proxy được tạo sau `@PostConstruct`.
- **Tại sao singleton bean phải stateless?** Một instance dùng chung cho mọi request.
- **Tại sao constructor injection được khuyến nghị?** Immutable, fail-fast, test dễ, không cần reflection.

---

# 11. Spring AOP và proxy

## 11.1 Ai tạo proxy?

```text
AnnotationAwareAspectJAutoProxyCreator
        extends AbstractAutoProxyCreator
        implements BeanPostProcessor

postProcessAfterInitialization(bean, name)
   |
   +-- tìm Advisor phù hợp (pointcut match)
   |
   +-- nếu có -> ProxyFactory.getProxy()
   |
   +-- nếu không -> trả bean gốc
```

## 11.2 JDK proxy vs CGLIB

| Tiêu chí | JDK dynamic proxy | CGLIB |
|---|---|---|
| Cơ chế | `Proxy.newProxyInstance` | subclass bytecode |
| Yêu cầu | bean implement interface | class không final |
| Method final | không áp dụng | không intercept |
| Constructor | không cần | không cần (Objenesis) |
| Performance | thường đủ | thường nhanh hơn khi gọi nhiều |

Spring Boot mặc định `spring.aop.proxy-target-class=true` → dùng CGLIB.

## 11.3 Chuỗi interceptor

```text
Caller
  |
  v
Proxy
  |
  +-- ExposeInvocationInterceptor
  +-- TransactionInterceptor
  +-- CacheInterceptor
  +-- SecurityInterceptor
  +-- custom Aspect
  |
  v
Target method
```

Thứ tự `@Order`/`Ordered` quyết định thứ tự chạy. Transaction thường nên ở ngoài cùng (nhưng có thể cấu hình).

## 11.4 Self-invocation — vì sao mất?

```java
public void create() {
    this.save();     // bytecode: invokevirtual trên this
}
```

`this` là target object, không phải proxy. Không có lời gọi qua proxy → không có interceptor.

Các cách sửa:

```java
// 1. tách bean
@Service class OrderService { private final OrderWriter writer; }

// 2. self injection
@Autowired @Lazy private OrderService self;

// 3. expose proxy
@EnableAspectJAutoProxy(exposeProxy = true)
((OrderService) AopContext.currentProxy()).save();

// 4. TransactionTemplate
transactionTemplate.execute(status -> { ... });
```

## 11.5 Pointcut matching

```java
@Around("execution(* com.example.service.*.*(..))")
@Around("@annotation(com.example.Audit)")
@Around("within(@org.springframework.stereotype.Service *)")
@Around("bean(orderService)")
```

Matching chạy lúc tạo proxy (một lần), không phải mỗi call — nhưng pointcut phức tạp làm startup chậm.

## 11.6 Câu hỏi "tại sao"

- **Tại sao `private` method không được AOP?** Proxy subclass không override được private; JDK proxy chỉ interface.
- **Tại sao `final` class không CGLIB được?** Không thể subclass.
- **Tại sao self-invocation không qua proxy?** Vì gọi trực tiếp trên `this`.

---

# 12. Transaction internals

## 12.1 Thành phần

```text
@Transactional
   |
   v
TransactionInterceptor (AOP)
   |
   v
TransactionAspectSupport.invokeWithinTransaction
   |
   v
PlatformTransactionManager
   |
   +-- DataSourceTransactionManager
   +-- JpaTransactionManager
   +-- JtaTransactionManager
```

## 12.2 Luồng một transaction

```text
createTransactionIfNecessary
   |
   +-- getTransaction(definition)
         |
         +-- doGetTransaction()
         +-- nếu đã có transaction -> handleExistingTransaction (propagation)
         +-- doBegin(): lấy Connection, setAutoCommit(false), bind vào ThreadLocal
   |
   v
proceed()  -- gọi method
   |
   +-- exception? -> completeTransactionAfterThrowing -> rollback
   |
   v
commitTransactionAfterReturning -> doCommit -> doCleanupAfterCompletion
```

## 12.3 Connection được bind vào đâu?

`TransactionSynchronizationManager` giữ `ThreadLocal<Map<DataSource, ConnectionHolder>>`.

Hệ quả:

- Transaction **gắn với thread**.
- `@Async`, thread pool, reactive → mất transaction.
- Hai `DataSource` khác nhau → hai transaction riêng (trừ JTA).
- `TransactionSynchronization` cho phép hook `beforeCommit`, `afterCommit`, `afterCompletion`.

```java
TransactionSynchronizationManager.registerSynchronization(
    new TransactionSynchronization() {
        @Override public void afterCommit() {
            publishEvent();     // chỉ chạy sau commit
        }
    });
```

## 12.4 Propagation — bên trong

| Propagation | Cơ chế |
|---|---|
| REQUIRED | có transaction → join; không → tạo |
| REQUIRES_NEW | suspend transaction hiện tại (`SuspendedResourcesHolder`), tạo mới |
| NESTED | tạo savepoint (`SavepointManager`), rollback về savepoint |
| SUPPORTS | có thì join, không thì không transaction |
| NOT_SUPPORTED | suspend |
| MANDATORY | không có → `IllegalTransactionStateException` |
| NEVER | có → exception |

`REQUIRES_NEW` nguy hiểm vì:

- giữ **hai connection** cùng lúc → pool cạn nhanh;
- nếu outer giữ lock trên row mà inner cũng cần → **self-deadlock**;
- commit inner không rollback theo outer.

## 12.5 readOnly

`@Transactional(readOnly = true)`:

- đặt connection read-only (driver có thể tối ưu);
- Hibernate set `FlushMode.MANUAL` → không dirty check/flush;
- **không** đảm bảo chặn ghi tuyệt đối (tùy DB).

Dùng cho query path để giảm việc flush ngoài ý muốn.

## 12.6 Rollback rules

```java
@Transactional(rollbackFor = Exception.class)
@Transactional(noRollbackFor = NotificationException.class)
```

Mặc định: `RuntimeException` + `Error` → rollback. Checked → commit (thường là bẫy).

Ngoài ra: nếu exception bị catch bên trong method và không ném ra, transaction vẫn commit — đây là lý do **không được nuốt exception**.

## 12.7 Transaction timeout

```java
@Transactional(timeout = 5)
```

- `DataSourceTransactionManager` gọi `setQueryTimeout`.
- Hết timeout → `TransactionTimedOutException`, rollback.
- Không thay thế được `statement_timeout` ở DB và deadline propagation.

## 12.8 Câu hỏi "tại sao"

- **Tại sao transaction không lan sang thread khác?** Vì bind qua ThreadLocal.
- **Tại sao `REQUIRES_NEW` có thể deadlock?** Hai transaction giữ lock chéo nhau trên cùng row.
- **Tại sao checked exception không rollback?** Quy ước của Spring dựa trên `RuntimeException` là lỗi không phục hồi.

---

# 13. Hibernate/JPA internals

## 13.1 Session và persistence context

```text
EntityManager (proxy)
   |
   v
SessionImpl
   |
   +-- PersistenceContext
   |     +-- identity map: id -> EntityEntry
   |     +-- EntityEntry: entity, loadedState, status
   |
   +-- ActionQueue
   |     +-- insertions, updates, deletions, collection actions
   |
   +-- FlushMode
```

Trạng thái entity:

| Trạng thái | Ý nghĩa |
|---|---|
| transient/new | chưa gắn session |
| managed/persistent | đang trong persistence context |
| detached | đã từng managed, session đóng |
| removed | đánh dấu xoá |

## 13.2 Flush order

Khi flush, Hibernate thực hiện theo thứ tự:

```text
1. OrphanRemovalAction
2. EntityInsertAction
3. EntityUpdateAction
4. CollectionRemoveAction
5. CollectionUpdateAction
6. CollectionCreateAction
7. EntityDeleteAction
```

Lý do: đảm bảo FK constraint không bị vi phạm (insert trước delete).

`FlushModeType.AUTO` (mặc định): flush trước query nếu query có thể bị ảnh hưởng bởi thay đổi chưa flush (Hibernate kiểm tra query space).

## 13.3 Dirty checking

```java
Product p = em.find(Product.class, 1L);   // loadedState = snapshot
p.setName("new");                          // entity thay đổi
// flush: so sánh từng field với snapshot
```

- So sánh dựa trên `equals`/`==` tùy kiểu; với mutable type (Date, array) có thể dùng deep copy.
- Nhiều entity managed → nhiều snapshot → tốn bộ nhớ.
- Bulk update/JPQL update **không** cập nhật snapshot → cần `clearAutomatically`.

## 13.4 Proxy và lazy loading

```java
Order order = em.getReference(Order.class, 1L);   // proxy, chưa query
order.getId();                                     // không init
order.getBuyer().getName();                        // init proxy -> query
```

- Proxy do ByteBuddy tạo subclass.
- `LazyInitializationException` khi session đã đóng mà vẫn truy cập.
- `equals/hashCode` trên proxy có thể trigger load hoặc sai.
- `@ManyToOne(fetch = LAZY)` nên là mặc định; `@OneToMany` mặc định LAZY.

## 13.5 N+1 — bên trong

```java
List<Order> orders = em.createQuery("select o from Order o", Order.class)
        .getResultList();          // 1 query
orders.get(0).getBuyer().getName(); // mỗi buyer -> 1 query
```

Giải pháp và trade-off:

| Cách | Cơ chế | Trade-off |
|---|---|---|
| `join fetch` | 1 query, join | cartesian explosion nếu nhiều collection |
| `@EntityGraph` | fetch graph | vẫn có thể duplicate row |
| `@BatchSize` | `IN (...)` theo batch | thêm query nhưng ít |
| `hibernate.default_batch_fetch_size` | global batch | đơn giản |
| projection/DTO | chỉ select cột cần | mất tính "entity" |
| 2-step query | lấy id trước, query theo `IN` | kiểm soát tốt |

Với nhiều collection: không join fetch cùng lúc (cartesian product). Dùng `@BatchSize` hoặc query riêng.

## 13.6 ID generation

| Chiến lược | Cơ chế | Batch |
|---|---|---|
| `IDENTITY` | auto increment, lấy key sau insert | **không** |
| `SEQUENCE` | lấy trước từ sequence | có, nếu pooled optimizer |
| `TABLE` | bảng giả lập sequence | chậm, tránh |
| `UUID` | sinh client-side | có, nhưng index phân mảnh |

```java
@SequenceGenerator(name = "order_seq", sequenceName = "order_seq", allocationSize = 50)
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
```

`allocationSize` khớp với `INCREMENT BY` của sequence để tránh lệch.

## 13.7 Lock

```java
@Version
private Long version;                       // optimistic

@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select s from Stock s where s.id = :id")
Optional<Stock> findForUpdate(@Param("id") Long id);
```

- Optimistic: `UPDATE ... WHERE version = ?`; 0 row → `OptimisticLockException`.
- Pessimistic: `SELECT ... FOR UPDATE`; giữ lock đến hết transaction.
- `LockModeType.OPTIMISTIC_FORCE_INCREMENT` tăng version dù không sửa field.

## 13.8 Second-level cache

- Chia sẻ giữa các session.
- Cần cấu hình `RegionFactory` (Ehcache, Caffeine, Redis...).
- Chỉ nên cache entity ít thay đổi, đọc nhiều.
- Vấn đề: invalidation giữa các node, stale data, collection cache phức tạp.
- Query cache dễ sai nếu không hiểu cache key.

## 13.9 Câu hỏi "tại sao"

- **Tại sao `save()` không nhất thiết chạy SQL ngay?** Vì có thể chỉ đánh dấu managed, flush sau.
- **Tại sao `IDENTITY` không batch?** Cần ID ngay sau mỗi insert.
- **Tại sao OSIV nguy hiểm?** Giữ session/connection đến khi render xong, che N+1, cạn pool.
- **Tại sao `merge` có thể select trước?** Nó cần load entity managed để copy state.

---

# 14. HikariCP internals

## 14.1 Cấu trúc

```text
HikariPool
 +-- ConcurrentBag<PoolEntry>
 |     +-- threadLocalList (mỗi thread giữ entry gần nhất)
 |     +-- sharedList
 |     +-- waiters (thread đang chờ)
 |
 +-- HouseKeeper (background)
 +-- connectionTimeout, maxLifetime, idleTimeout
```

`ConcurrentBag` giảm contention: mỗi thread ưu tiên lấy lại connection nó vừa dùng (thread-local), rồi mới đến shared list.

## 14.2 Vòng đời connection

```text
borrow:
  có entry rảnh? -> trả về (kiểm tra validation nếu cần)
  không -> tạo mới nếu < max
  không -> chờ đến connectionTimeout
  hết -> SQLTransientConnectionException

return:
  còn valid? -> trả vào bag
  hết maxLifetime / idleTimeout -> đóng, thay mới
```

## 14.3 Các timeout

| Tham số | Ý nghĩa | Gợi ý |
|---|---|---|
| `connectionTimeout` | chờ lấy connection | 2–5s |
| `validationTimeout` | kiểm tra connection sống | 1–3s |
| `idleTimeout` | đóng connection idle | 10 phút |
| `maxLifetime` | tuổi tối đa | < DB/LB idle timeout |
| `keepaliveTime` | ping định kỳ | 5 phút |
| `leakDetectionThreshold` | cảnh báo giữ lâu | 20s (dev/staging) |

## 14.4 Vì sao pool nhỏ thường tốt hơn?

- DB có giới hạn connection; quá nhiều → context switch, lock, memory.
- Throughput tối ưu thường ở pool nhỏ (10–20) cho OLTP.
- Pool lớn chỉ hữu ích khi có nhiều I/O chờ, nhưng thường che giấu query chậm.

Công thức tham khảo: `pool ≈ (core × 2) + spindle`, nhưng luôn đo.

## 14.5 Metrics

```text
hikaricp_connections_active
hikaricp_connections_idle
hikaricp_connections_pending      <-- quan trọng
hikaricp_connections_timeout_total
hikaricp_connections_acquire_seconds
hikaricp_connections_usage_seconds
```

`pending` tăng = thread đang chờ connection = pool cạn hoặc query giữ lâu.

## 14.6 Câu hỏi "tại sao"

- **Tại sao `maxLifetime` phải nhỏ hơn idle timeout của DB/LB?** Tránh dùng connection đã bị phía kia đóng.
- **Tại sao `pending` quan trọng hơn `active`?** Nó cho biết có thread đang bị block.
- **Tại sao pool lớn không tăng throughput?** DB là bottleneck thật; thêm connection tăng contention.

---

# 15. Jackson internals

## 15.1 Kiến trúc

```text
JsonParser (streaming)  ->  ObjectMapper (databind)  ->  POJO
JsonGenerator (streaming) <-
```

- `JsonParser`/`JsonGenerator`: token-level, nhanh, ít allocation.
- `ObjectMapper`: dùng `SerializerProvider`/`DeserializerProvider`, `BeanSerializer`, `BeanDeserializer`.
- `TypeFactory`: xây `JavaType` từ generic.
- `Module`: nhóm serializer/deserializer (JavaTimeModule, ParameterNamesModule).

## 15.2 Thread safety

`ObjectMapper` an toàn sau khi cấu hình xong. Nếu cần nhiều cấu hình khác nhau → `mapper.copy()`.

Không nên:

```java
new ObjectMapper()   // mỗi request -> tốn khởi tạo, mất cache
```

## 15.3 Deserialization

```java
public record CreateOrderRequest(Long buyerId, List<Line> lines) {}
```

Jackson cần biết tên tham số:

- record: dùng `-parameters` + `ParameterNamesModule`;
- class thường: cần no-arg constructor + setter, hoặc `@JsonCreator` + `@JsonProperty`.

```java
@JsonCreator
public Order(@JsonProperty("id") Long id, @JsonProperty("amount") BigDecimal amount) { ... }
```

## 15.4 Bảo mật deserialization

Nguy hiểm:

```java
mapper.enableDefaultTyping();                    // ❌
mapper.activateDefaultTyping(..., Id.CLASS);     // ❌
```

Kẻ tấn công có thể chỉ định class tùy ý → gadget chain → RCE. Chỉ dùng polymorphic typing với allowlist:

```java
@JsonTypeInfo(use = Id.NAME, property = "type")
@JsonSubTypes({
    @Type(value = CardPayment.class, name = "CARD"),
    @Type(value = BankTransfer.class, name = "BANK")
})
```

## 15.5 Các bẫy hiệu năng

| Bẫy | Hậu quả |
|---|---|
| Serialize entity lớn kèm lazy relation | N+1 + payload khổng lồ |
| `ObjectMapper` mới mỗi request | mất cache serializer |
| Dùng `JsonNode` cho mọi thứ | allocation nhiều, chậm hơn POJO |
| Log toàn bộ payload | CPU + disk + PII |
| Không giới hạn kích thước request | OOM / DoS |

## 15.6 Câu hỏi "tại sao"

- **Tại sao không serialize entity trực tiếp?** Lazy load, vòng lặp, lộ field, coupling DB với API.
- **Tại sao `FAIL_ON_UNKNOWN_PROPERTIES` mặc định bật?** Để phát hiện lỗi chính tả/contract; nhưng API mở rộng nên tắt có chủ đích.
- **Tại sao default typing nguy hiểm?** Cho phép chỉ định class tùy ý trong JSON.

---

# 16. Timeout, retry và circuit breaker

## 16.1 Toán học của retry

Với `n` lần thử, tải lên downstream tăng tối đa `n` lần.

```text
1,000 req/s, retry 3 lần, tất cả fail:
=> 3,000 req/s đánh vào downstream đang chết
```

Xác suất ít nhất một lần thành công (giả sử độc lập, p = xác suất lỗi):

```text
P(success) = 1 - p^n
```

Nhưng lỗi thường **không độc lập** (downstream quá tải → lỗi hàng loạt), nên retry không "cứu" được mà còn làm nặng thêm.

## 16.2 Backoff và jitter

```text
Không jitter:  1s, 2s, 4s, 8s   -> nhiều client đồng bộ, tạo sóng
Full jitter:   random(0, cap)
Equal jitter:  cap/2 + random(0, cap/2)
Decorrelated:  random(base, prev*3)
```

```java
long cap = Math.min(maxDelay, base * (1L << attempt));
long delay = ThreadLocalRandom.current().nextLong(cap / 2, cap);
```

## 16.3 Retry budget

Thay vì retry mọi lỗi, giới hạn tổng retry:

```text
retry_budget = 10% tổng request
```

Khi vượt budget → dừng retry, fail fast. Tránh retry storm toàn hệ thống.

## 16.4 Circuit breaker — trạng thái và số liệu

```text
sliding window (count/time)
  |
  +-- failure rate > threshold  -> OPEN
  +-- slow call rate > threshold -> OPEN
```

| Tham số | Ý nghĩa |
|---|---|
| `slidingWindowSize` | số call trong cửa sổ |
| `failureRateThreshold` | % lỗi để mở |
| `slowCallDurationThreshold` | bao lâu là chậm |
| `waitDurationInOpenState` | chờ trước HALF_OPEN |
| `permittedNumberOfCallsInHalfOpenState` | số call thử |
| `minimumNumberOfCalls` | tránh mở khi chưa đủ mẫu |

## 16.5 Bulkhead và isolation

```text
Thread pool bulkhead: mỗi downstream một pool
Semaphore bulkhead: giới hạn số call đồng thời (nhẹ hơn)
```

Mục tiêu: một downstream chậm **không** chiếm hết thread của service.

## 16.6 Timeout budget

```text
Client deadline 3s
  |
  +-- gateway 100ms
  +-- service A 2.5s
        |
        +-- DB 500ms
        +-- service B 1.5s
              |
              +-- service C 1s
```

Nguyên tắc: `timeout(con) < timeout(cha) - overhead`. Nếu không, cha bỏ chờ trước khi con kịp trả lời → duplicate/retry.

## 16.7 Hedging

Gửi request thứ hai nếu request đầu chưa trả lời sau p95. Giảm tail latency nhưng tăng tải → chỉ dùng cho read idempotent.

## 16.8 Câu hỏi "tại sao"

- **Tại sao retry cần jitter?** Tránh đồng bộ hóa các client tạo retry storm.
- **Tại sao circuit breaker cần cấu hình theo từng downstream?** Vì mỗi downstream có đặc tính lỗi/latency khác nhau; một breaker chung sẽ mở nhầm cho service còn khỏe.
- **Tại sao timeout phải nhỏ hơn deadline?** Để có thời gian fallback/trả lỗi sạch.

---

# 17. Consensus và coordination

## 17.1 Vì sao cần consensus?

Khi nhiều node cần thống nhất một giá trị (leader, config, lock) trong điều kiện mạng không tin cậy. Không thể chỉ dùng "node nào cũng ghi" → split brain.

## 17.2 Raft — trực giác

```text
1. Follower không nhận heartbeat -> thành Candidate
2. Tăng term, xin vote
3. Được majority -> Leader
4. Leader nhận log, replicate cho follower
5. Majority ack -> commit
```

| Khái niệm | Ý nghĩa |
|---|---|
| Term | số nhiệm kỳ, tăng mỗi bầu cử |
| Quorum | `(n/2)+1` |
| Log index | vị trí entry |
| Commit index | entry đã được majority ack |
| Leader lease | tránh đọc stale |

## 17.3 Ứng dụng

| Hệ thống | Dùng cho |
|---|---|
| etcd | config, service discovery, leader election |
| ZooKeeper | coordination, lock, metadata (ZAB) |
| Consul | service discovery, KV |
| Kafka KRaft | metadata cluster (Raft) |

## 17.4 Fencing token

Vấn đề: lock hết hạn trong khi client vẫn đang xử lý (GC pause, network delay).

```text
Client A lấy lock (token 33)
  ... GC pause 40s ...
Lock hết hạn, Client B lấy lock (token 34)
Client A tỉnh, ghi dữ liệu  <-- sai
```

Giải pháp: storage kiểm tra token:

```sql
UPDATE resource
SET value = :v, lock_token = :token
WHERE id = :id AND lock_token < :token;
```

Token tăng đơn điệu → write từ lock cũ bị từ chối.

## 17.5 Câu hỏi "tại sao"

- **Tại sao cần majority?** Để tránh hai leader cùng tồn tại khi partition.
- **Tại sao Redis lock không tuyệt đối?** Redis không phải consensus system; failover có thể mất lock.
- **Tại sao cần fencing token?** Vì lock hết hạn không dừng được công việc đang chạy.

---

# 18. Kafka internals

## 18.1 Log structure

```text
/var/lib/kafka/topic-order-events-0/
  00000000000000000000.log
  00000000000000000000.index      (offset -> vị trí)
  00000000000000000000.timeindex  (timestamp -> offset)
  leader-epoch-checkpoint
```

- Segment cuộn khi đạt `segment.bytes` hoặc `segment.ms`.
- Index thưa (sparse) → tìm gần đúng rồi scan.
- Đọc tuần tự, dùng page cache + `sendfile` (zero-copy) → throughput cao.

## 18.2 Replication

```text
Partition 0
  Leader (broker 1)  <-- producer ghi, consumer đọc
  Follower (broker 2)
  Follower (broker 3)

ISR = in-sync replicas
HW = high watermark (offset đã replicate đủ)
LEO = log end offset
```

- `acks=all` chờ toàn bộ ISR.
- `min.insync.replicas=2` đảm bảo còn ít nhất 2 bản.
- `unclean.leader.election=false` tránh mất dữ liệu (nhưng giảm availability).

## 18.3 Producer

```text
send()
  |
  v
Serializer
  |
  v
Partitioner (key -> partition)
  |
  v
RecordAccumulator (batch theo partition)
  |
  v
Sender thread -> broker
```

- `linger.ms` + `batch.size` đánh đổi latency/throughput.
- Idempotent producer: `PID` + sequence number; broker khử trùng.
- Transaction: `transactional.id`, `beginTransaction/commit`, coordinator, `__transaction_state`.
- `max.in.flight` > 1 có thể đảo thứ tự nếu không idempotent; idempotent cho phép 5.

## 18.4 Consumer

```text
poll()
  |
  v
Fetcher -> CompletedFetch
  |
  v
Deserializer
  |
  v
process
  |
  v
commit offset (sync/async)
```

- `position` = offset tiếp theo sẽ đọc; `committed` = offset đã lưu.
- `auto.offset.reset` chỉ dùng khi không có committed offset.
- `max.poll.records` và `max.poll.interval.ms` quyết định batch và thời gian xử lý tối đa.
- Rebalance: eager (thu hồi tất cả) vs cooperative (thu hồi dần).
- `group.instance.id` giữ membership khi restart ngắn.

## 18.5 Compaction

```text
key=A value=1
key=B value=2
key=A value=3   <-- giữ lại
```

`cleanup.policy=compact` giữ bản ghi mới nhất theo key → phù hợp changelog/state. Tombstone (`null`) xoá sau `delete.retention.ms`.

## 18.6 Exactly-once

- Trong Kafka: transaction + `read_committed` + idempotent producer.
- Ra ngoài Kafka (DB): vẫn cần idempotent consumer hoặc outbox.
- `sendOffsetsToTransaction` cho phép commit offset cùng transaction (read-process-write trong Kafka).

## 18.7 Câu hỏi "tại sao"

- **Tại sao ordering chỉ trong partition?** Vì partition là đơn vị log độc lập, replicate song song.
- **Tại sao tăng partition không giảm được?** Vì sẽ phá vỡ mapping key→partition và thứ tự.
- **Tại sao consumer không được vượt `max.poll.interval`?** Broker coi là chết → rebalance → xử lý lại.
- **Tại sao `acks=1` có thể mất dữ liệu?** Leader nhận nhưng chưa replicate, leader chết → mất.

---

# 19. RabbitMQ internals

## 19.1 AMQP model

```text
Connection (TCP)
  +-- Channel 1
  +-- Channel 2
  +-- Channel N
```

- Connection tốn kém; channel nhẹ, nhưng **không thread-safe** → mỗi thread một channel hoặc dùng pool.
- `basic.publish` → exchange → binding → queue.
- `basic.deliver` → consumer; `basic.ack/nack/reject`.

## 19.2 Exchange routing

| Exchange | Routing key | Ví dụ |
|---|---|---|
| direct | exact | `order.created` |
| topic | pattern `*`, `#` | `order.*.created` |
| fanout | bỏ qua | broadcast |
| headers | header match | `x-type=order` |

## 19.3 Queue types

| Loại | Đặc điểm |
|---|---|
| Classic | một node, nhanh, có thể mirror (deprecated) |
| Quorum | Raft, replicate, durable, an toàn hơn |
| Stream | log-like, replay, throughput cao |

Quorum queue không hỗ trợ exclusive/auto-delete; cần disk và majority.

## 19.4 Publisher confirm và return

```text
publish -> broker
   |
   +-- confirm ack/nack (đã ghi nhận)
   |
   +-- return nếu không route được (mandatory=true)
```

Hai cơ chế khác nhau:

- **confirm**: broker đã nhận message.
- **return**: message không vào queue nào.

Cần bật cả hai để không mất message im lặng.

## 19.5 Prefetch và flow control

```java
rabbitTemplate... // consumer
factory.setPrefetchCount(50);
```

- Prefetch = số message chưa ack tối đa mỗi consumer.
- Prefetch cao → throughput cao nhưng memory/duplicate khi crash cao.
- Prefetch thấp → an toàn nhưng idle.
- Broker còn flow control bằng credit (memory/disk alarm) → publisher bị block.

## 19.6 DLX và vòng retry

```text
Queue (x-dead-letter-exchange=dlx)
   |
   | reject/nack(requeue=false) hoặc TTL/max-length
   v
DLX -> DLQ
```

`x-death` header ghi lý do, số lần, queue gốc. Retry bằng TTL queue rồi quay lại main exchange.

> **Bẫy:** retry queue không có TTL hoặc TTL sai → message nằm mãi; hoặc retry vô hạn không có max → loop.

## 19.7 Ordering

RabbitMQ chỉ đảm bảo thứ tự trong một queue với **một consumer**. Nhiều consumer → xử lý song song → mất thứ tự. Nếu cần ordering theo entity: dùng consistent hash exchange hoặc single active consumer.

## 19.8 Câu hỏi "tại sao"

- **Tại sao channel không thread-safe?** AMQP frame có sequence number; chia sẻ channel giữa thread gây interleave sai.
- **Tại sao quorum queue chậm hơn classic?** Phải replicate và consensus qua Raft.
- **Tại sao ack thủ công quan trọng?** Auto-ack trước khi xử lý → mất message khi crash.

---

# 20. Storage và consistency

## 20.1 WAL

```text
UPDATE -> ghi WAL (append) -> fsync -> cập nhật page trong memory
                                    |
                                    v (checkpoint)
                              ghi page xuống disk
```

- WAL đảm bảo durability và atomicity.
- `synchronous_commit=on` → fsync mỗi commit (chậm hơn, an toàn).
- `off` → có thể mất vài transaction gần nhất khi crash.
- Checkpoint ghi page bẩn; checkpoint dày → I/O nhiều, thưa → recovery lâu.

## 20.2 MVCC

```text
Tuple version:
  xmin = transaction tạo
  xmax = transaction xoá (0 nếu chưa)
```

- Reader thấy snapshot theo `xmin/xmax` và isolation level.
- Update tạo version mới, version cũ thành "dead tuple".
- **Vacuum** dọn dead tuple; autovacuum chậm → bloat.
- `VACUUM FULL` lock bảng, rewrite — tránh giờ cao điểm.

## 20.3 B-tree index

```text
         [50]
        /    \
     [20]    [80]
     / \      / \
   ...  ...  ... ...
```

- Page 8KB, fillfactor (mặc định 90) để chừa chỗ insert.
- Split page khi đầy → fragmentation.
- Index-only scan cần **visibility map** (đã vacuum).
- Composite index theo left prefix.
- Heap fetch tốn random I/O → đôi khi seq scan nhanh hơn.

## 20.4 Replication

```text
Primary --WAL--> Replica (streaming)
```

- Async: replica trễ → đọc có thể cũ.
- Sync: chờ replica ack → chậm hơn, an toàn hơn.
- Read-your-writes: user vừa ghi phải đọc từ primary (hoặc chờ LSN).
- Replica lag ảnh hưởng cache invalidation và event ordering.

## 20.5 Câu hỏi "tại sao"

- **Tại sao cần vacuum?** MVCC để lại dead tuple; không dọn → bloat, query chậm, disk đầy.
- **Tại sao index không được dùng?** Không selective, function/cast, statistics sai, cost model, hoặc query lấy phần lớn bảng.
- **Tại sao đọc replica có thể sai?** Replication lag.

# 21. Network và HTTP server internals

> **Vì sao cần chương này?** Rất nhiều sự cố "Java chậm" thật ra nằm ở tầng mạng: connection không được tái sử dụng, hết port, keep-alive lệch giữa load balancer và app, backlog đầy. Không hiểu TCP thì không đọc được `Connection reset by peer`, `502` hay `TIME_WAIT`.

## 21.1 Một kết nối TCP sống thế nào?

```text
Client                                   Server
  | --- SYN ---------------------------->  |   (1) bắt tay 3 bước: 1 RTT
  | <-- SYN-ACK -------------------------  |
  | --- ACK ---------------------------->  |   → nằm trong accept queue (backlog)
  | === TLS handshake (1–2 RTT) ========>  |   → app gọi accept() lấy ra
  | --- HTTP request ------------------->  |
  | <-- HTTP response -------------------  |
  |        ... keep-alive: dùng lại ...    |
  | --- FIN ---------------------------->  |   (2) bên nào đóng TRƯỚC sẽ vào TIME_WAIT
  | <-- ACK / FIN -----------------------  |
```

Chi phí mở một kết nối mới qua mạng 20 ms RTT: TCP 1 RTT + TLS 1.3 1 RTT ≈ **40 ms trước khi gửi được byte đầu tiên**. Vì vậy **tái sử dụng kết nối** (keep-alive, connection pool) quan trọng hơn hầu hết mọi tối ưu code.

| Trạng thái | Ý nghĩa | Khi nào đáng lo |
|---|---|---|
| `ESTABLISHED` | đang dùng | số lượng tăng mãi → leak connection |
| `TIME_WAIT` | bên đóng trước giữ ~60 s (Linux) để nhận gói trễ | hàng chục nghìn ở **phía client** → sắp hết ephemeral port |
| `CLOSE_WAIT` | bên kia đã đóng, **app mình chưa `close()`** | luôn là bug của app (quên đóng response/stream) |
| `SYN_RECV` | đang bắt tay | nhiều bất thường → backlog đầy hoặc SYN flood |

```bash
ss -s                                   # tổng hợp theo trạng thái
ss -tan state time-wait | wc -l
ss -tanp state close-wait               # ai đang giữ CLOSE_WAIT
ss -ltn                                 # cột Recv-Q của LISTEN = số kết nối đang chờ accept
```

## 21.2 Ephemeral port và "Cannot assign requested address"

Mỗi kết nối ra ngoài cần một bộ `(src IP, src port, dst IP, dst port)`. Gọi tới **cùng một** đích, biến thay đổi duy nhất là `src port` — chỉ khoảng 28.000 port (`net.ipv4.ip_local_port_range`). Mở–đóng kết nối liên tục (không pool, không keep-alive) với tốc độ ~500/s × 60 s `TIME_WAIT` = 30.000 → **hết port**, lỗi `java.net.BindException: Cannot assign requested address`.

Chữa đúng: **dùng lại kết nối** (một HTTP client dùng chung, có pool). Chỉnh kernel (`tcp_tw_reuse`) chỉ là băng dán.

## 21.3 Keep-alive và lỗi 502 "ngẫu nhiên"

```text
LB idle timeout = 60s          App (Tomcat) keepAliveTimeout = 20s
   giữ kết nối tới app             đóng kết nối sau 20s không dùng
            \                       /
             ── giây thứ 21: LB gửi request vào kết nối app VỪA đóng ──▶ RST → LB trả 502
```

**Quy tắc vàng:** idle timeout phía **server phải dài hơn** phía client/proxy đứng trước nó. Server đóng sau, client đóng trước.

| Thành phần | Cấu hình liên quan |
|---|---|
| AWS ALB | idle timeout mặc định 60 s |
| Nginx → upstream | `keepalive_timeout`, `proxy_http_version 1.1`, `keepalive` trong `upstream` |
| Tomcat (Spring Boot) | `server.tomcat.keep-alive-timeout`, `server.tomcat.max-keep-alive-requests` |
| Java HTTP client (phía gọi) | idle timeout của pool **ngắn hơn** keep-alive của server đích |

Phía client, lỗi tương tự xuất hiện dưới dạng `Connection reset` / `NoHttpResponseException` khi pool cầm một kết nối mà server đã đóng. Cách chữa: đặt idle eviction của pool ngắn hơn timeout server, và retry an toàn cho request idempotent.

## 21.4 Tomcat bên trong: acceptor, poller, worker

```text
              accept()                 epoll/kqueue                 thread pool
  socket ──▶ [Acceptor] ──▶ queue ──▶ [Poller] ── có dữ liệu ──▶ [Worker exec-1..200]
                                       (NIO, vài thread             đọc request, chạy
                                        theo dõi hàng nghìn          filter → controller
                                        kết nối nhàn rỗi)            → ghi response
```

| Cấu hình (`server.tomcat.*`) | Mặc định | Ý nghĩa |
|---|---|---|
| `threads.max` | 200 | số worker xử lý đồng thời — giới hạn **request đang chạy** |
| `max-connections` | 8192 | số kết nối Tomcat giữ (đa số là nhàn rỗi keep-alive) |
| `accept-count` | 100 | backlog của OS khi đã đủ `max-connections` |
| `connection-timeout` | 60 s (Tomcat nhúng) | chờ request line đầu tiên sau khi kết nối |

Khi 200 worker đều bận (thường do chờ DB/HTTP chậm), request mới **xếp hàng** dù CPU rảnh → latency tăng vọt. Metric: `tomcat.threads.busy` so với `tomcat.threads.config.max`. Virtual thread (`spring.threads.virtual.enabled=true`) gỡ giới hạn worker nhưng **không** gỡ giới hạn pool DB (handbook 6.15).

## 21.5 Netty và event loop

WebFlux/Reactor Netty, gRPC, Kafka client... đều theo mô hình **event loop**: vài thread (≈ số core) xử lý I/O cho hàng chục nghìn kết nối, **không bao giờ được block**.

```text
EventLoop-1:  [conn A đọc] [conn B ghi] [conn C đọc] [conn A ghi] ...   ← mỗi việc vài µs
                                ▲
             một lời gọi JDBC 200 ms ở đây = 200 ms MỌI kết nối của loop này đứng yên
```

Phát hiện: BlockHound trong test; trong production nhìn thread dump thấy `reactor-http-nio-*` đang ở trạng thái chờ I/O blocking.

## 21.6 HTTP/1.1, HTTP/2, HTTP/3

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Truyền tải | TCP | TCP | QUIC (UDP) |
| Request song song trên 1 kết nối | không (một request một lúc) | **multiplexing** nhiều stream | multiplexing |
| Head-of-line blocking | ở tầng HTTP | còn ở tầng TCP (mất 1 gói, mọi stream chờ) | không |
| Hệ quả với load balancing | nhiều kết nối → dễ chia đều | **ít kết nối sống lâu** → LB tầng 4 chia lệch | — |

> **Bẫy gRPC trên Kubernetes:** gRPC dùng HTTP/2, một client giữ **một** kết nối lâu dài → Service (L4, kube-proxy) gửi mọi request về **một Pod**, các Pod khác rảnh. Cần load balancing tầng 7 (service mesh, Envoy, hoặc client-side LB với headless Service) — xem tài liệu Kubernetes mục 18.8.

## 21.7 Timeout nào là timeout nào?

| Timeout | Đo từ đâu đến đâu | Hết hạn thì |
|---|---|---|
| **Connect timeout** | gửi SYN → bắt tay xong | đích không tồn tại / bị firewall chặn (gói bị bỏ) |
| **TLS handshake timeout** | sau TCP → xong TLS | server quá tải |
| **Read (socket) timeout** | khoảng lặng **giữa hai lần nhận byte** | server chậm — nhưng server nhỏ giọt từng byte thì timeout này **không bao giờ** nổ |
| **Response / request timeout** | gửi request → nhận đủ response | giới hạn tổng thật sự — nên luôn có |
| **Pool acquire timeout** | chờ mượn kết nối từ pool | pool cạn |

`Connection refused` (RST ngay) ≠ `connect timed out` (không ai trả lời): cái đầu là có máy nhưng không có tiến trình nghe cổng; cái sau thường là firewall/NetworkPolicy/route sai.

## 21.8 Câu hỏi "tại sao"

**Vì sao nhiều `CLOSE_WAIT` luôn là lỗi của app mình?** Vì bên kia đã đóng xong; chỉ còn chờ app gọi `close()`. Thường là quên đóng response body của HTTP client hoặc stream.

**Vì sao thêm thread Tomcat không giải quyết latency khi DB chậm?** Nút thắt nằm ở pool DB; thêm worker chỉ làm hàng đợi chuyển từ Tomcat sang Hikari và tăng tải lên DB.

**Vì sao 502 chỉ xảy ra lác đác, khó tái hiện?** Race giữa lúc server đóng kết nối nhàn rỗi và lúc proxy tái sử dụng nó — chỉ xảy ra với kết nối vừa đúng ngưỡng idle timeout.

**Vì sao gRPC cần load balancing khác REST?** HTTP/2 multiplexing gom mọi request vào ít kết nối sống lâu; cân bằng theo kết nối (L4) không còn cân bằng theo request.

---

# 22. Redis internals

> **Vì sao cần chương này?** Redis "nhanh" chỉ khi bạn dùng đúng cách nó được thiết kế. Hiểu event loop đơn luồng, cách lưu xuống đĩa và cách cluster chia slot giúp giải thích các sự cố như latency nhảy vọt mỗi giờ, mất lock sau failover, hay lỗi `CROSSSLOT`.

## 22.1 Event loop đơn luồng

```text
  hàng nghìn client ──▶ epoll ──▶ [ 1 thread chính: đọc lệnh → thực thi → ghi kết quả ] ──▶ ...
                                     │
                                     └─ (Redis 6+) I/O threads chỉ giúp đọc/ghi socket,
                                        THỰC THI lệnh vẫn tuần tự trên một thread
```

Hệ quả:

- Mỗi lệnh là **atomic** tự nhiên — không cần lock (đó là lý do `INCR` an toàn).
- Một lệnh O(N) trên tập lớn chặn **mọi** client. 1 lệnh 200 ms = p99 của cả hệ thống ≥ 200 ms.
- Muốn tận dụng nhiều core: chạy nhiều instance/shard (Redis Cluster), không phải thêm thread.

## 22.2 Bộ nhớ và encoding

Redis tự chọn cấu trúc lưu gọn khi tập dữ liệu nhỏ, chuyển sang cấu trúc tổng quát khi vượt ngưỡng:

| Kiểu | Nhỏ (gọn, quét tuyến tính) | Lớn |
|---|---|---|
| Hash | listpack | hashtable |
| Sorted Set | listpack | skiplist + hashtable |
| Set | intset (chỉ số nguyên) / listpack | hashtable |
| List | quicklist (danh sách liên kết các listpack) | quicklist |

Ngưỡng chỉnh bằng `hash-max-listpack-entries`, `zset-max-listpack-entries`... Xem encoding: `OBJECT ENCODING key`. Mẹo kinh điển: chia triệu key nhỏ thành các Hash nhỏ (ví dụ theo `id / 1000`) để được lưu dạng listpack, tiết kiệm đáng kể RAM.

## 22.3 Expire và eviction

**Hết hạn (expire)** xảy ra theo hai cách: *lazy* — khi ai đó đọc key thì kiểm tra; và *active* — định kỳ lấy mẫu ngẫu nhiên các key có TTL rồi xoá key đã hết hạn. Vì thế key hết hạn **không biến mất đúng từng mili-giây**, và hàng triệu key hết hạn cùng lúc có thể làm Redis bận dọn dẹp (thêm một lý do cho TTL jitter).

**Eviction** xảy ra khi chạm `maxmemory`:

| Policy | Xoá gì |
|---|---|
| `noeviction` | không xoá, ghi mới bị lỗi `OOM command not allowed` |
| `allkeys-lru` / `allkeys-lfu` | key ít dùng gần đây / ít dùng nhất, trong mọi key |
| `volatile-lru` / `volatile-lfu` / `volatile-ttl` | chỉ trong các key **có TTL** |
| `allkeys-random` / `volatile-random` | ngẫu nhiên |

LRU/LFU của Redis là **xấp xỉ** (lấy mẫu `maxmemory-samples` key rồi chọn key tệ nhất) — đổi một chút độ chính xác lấy tốc độ.

## 22.4 Persistence: RDB, AOF và fork

| | RDB (snapshot) | AOF (append-only file) |
|---|---|---|
| Cách làm | `fork()` → tiến trình con ghi toàn bộ dữ liệu ra file | ghi từng lệnh ghi vào log |
| Mất dữ liệu khi crash | từ lần snapshot cuối (phút) | `appendfsync everysec` → tối đa ~1 s |
| Khởi động lại | nhanh | chậm hơn (phát lại log; có rewrite để nén) |

**`fork()` và copy-on-write** là nguồn gốc nhiều sự cố latency: fork một tiến trình 20 GB phải sao chép page table (có thể mất hàng trăm ms, Redis đứng hình), sau đó mỗi page bị ghi trong lúc snapshot bị sao chép thêm → RAM có thể tăng gần gấp đôi khi ghi nhiều. Hệ quả thực tế: để dư RAM, tắt **Transparent Huge Pages**, theo dõi `latest_fork_usec` trong `INFO persistence`.

## 22.5 Replication và failover

Replication của Redis là **bất đồng bộ**: master trả OK cho client rồi mới gửi lệnh sang replica.

```text
1. Client A: SET lock:x tokenA NX  → master trả OK
2. Master chết TRƯỚC khi gửi sang replica
3. Sentinel đưa replica lên làm master mới — không có lock:x
4. Client B: SET lock:x tokenB NX  → OK          ← hai client cùng giữ lock
```

Đây là lý do handbook (8.7) nói lock Redis không tuyệt đối an toàn. `WAIT numreplicas timeout` giảm rủi ro nhưng không biến Redis thành hệ thống consensus. Cần đảm bảo tuyệt đối → fencing token (chương 17) hoặc etcd/ZooKeeper.

## 22.6 Redis Cluster

```text
16384 hash slot, slot = CRC16(key) mod 16384
  master A: slot 0–5460      master B: 5461–10922      master C: 10923–16383
     └ replica A'               └ replica B'               └ replica C'
```

- Client giữ bảng slot → node; gửi nhầm node thì nhận `MOVED` (cập nhật bảng) hoặc `ASK` (đang di chuyển slot). Lettuce xử lý tự động, nhưng cần bật **topology refresh** để nhận biết failover kịp thời.
- Lệnh nhiều key phải cùng slot, nếu không lỗi `CROSSSLOT`. **Hash tag**: chỉ phần trong `{}` được băm → `order:{42}:items` và `order:{42}:total` chắc chắn cùng slot.
- Hash tag lạm dụng (ví dụ `{tenant}` cho tenant lớn) → một slot quá tải = **hot shard**.

## 22.7 Câu hỏi "tại sao"

**Vì sao Redis không cần lock cho `INCR` nhưng app vẫn cần Lua cho "đọc rồi ghi"?** Mỗi lệnh atomic, nhưng giữa hai lệnh của bạn, client khác có thể chen vào. Lua (hoặc `MULTI` + `WATCH`) gom chúng thành một khối.

**Vì sao latency Redis nhảy vọt đúng giờ snapshot?** `fork()` của RDB/AOF rewrite đóng băng thread chính trong lúc sao chép page table; dataset càng lớn càng lâu.

**Vì sao key đã hết TTL vẫn chiếm RAM một lúc?** Expire là lazy + lấy mẫu định kỳ, không quét toàn bộ.

**Vì sao chạy Redis trên máy 32 core không nhanh hơn 4 core?** Thực thi lệnh dùng một thread; muốn scale phải chia shard.

**Vì sao tắt Redis replica không làm mất dữ liệu nhưng failover có thể?** Replication bất đồng bộ — các lệnh master đã xác nhận nhưng chưa sao chép sẽ mất khi replica được thăng cấp.

---

# 23. Performance methodology

## 23.1 Định luật cơ bản

```text
Little's Law:      L = λ × W
Utilization:       U = λ × S
Response time:     R = S / (1 - U)     (M/M/1, gần đúng)
```

- `λ`: throughput (req/s)
- `W`: thời gian trong hệ thống
- `S`: thời gian phục vụ
- `U`: utilization

Khi `U → 1`, response time tăng phi tuyến. Vì vậy headroom 30–50% là cần thiết.

## 23.2 p99 và tail latency

- Trung bình che giấu tail.
- p99 bị ảnh hưởng bởi GC, queue, retry, downstream chậm.
- Một request chậm có thể kéo nhiều request khác nếu dùng chung pool/lock.

## 23.3 Coordinated omission

Load test kiểu "gửi request, chờ response, gửi tiếp" bỏ qua thời gian chờ → p99 đẹp giả tạo. Dùng open model (gửi theo tốc độ cố định) hoặc công cụ hỗ trợ (k6, Gatling, wrk2).

## 23.4 Load test đúng

```text
1. Xác định mục tiêu: throughput? latency? độ ổn định?
2. Mô phỏng traffic thật: tỉ lệ endpoint, payload, think time
3. Ramp-up từ từ, giữ tải, ramp-down
4. Đo: throughput, p50/p95/p99, error rate, CPU, GC, pool, DB
5. Tìm "knee" — điểm throughput tăng nhưng latency tăng vọt
6. Test failure: downstream chậm, DB chết, một pod chết
```

## 23.5 Capacity planning

```text
peak req/s × thời gian xử lý = số request đồng thời
số request đồng thời / (thread pool × 1) = số instance cần
```

Luôn cộng headroom cho failover (N+1) và traffic spike.

## 23.6 Câu hỏi "tại sao"

- **Tại sao không tối ưu theo average?** Tail mới là thứ user cảm nhận và SLO đo.
- **Tại sao thêm instance không luôn tăng throughput?** DB/lock/downstream là bottleneck chung.
- **Tại sao load test local không đại diện?** Khác network, DB, cache, data size.

---

# 24. Incident response

## 24.1 Vòng đời

```text
Detect -> Triage -> Mitigate -> Communicate -> Root cause -> Postmortem -> Action
```

| Bước | Mục tiêu |
|---|---|
| Detect | alert/dashboard phát hiện |
| Triage | xác định mức độ, phạm vi, thay đổi gần nhất |
| Mitigate | giảm tác động (rollback, scale, feature flag, shed load) |
| Communicate | cập nhật stakeholder theo nhịp |
| Root cause | tìm nguyên nhân gốc, không dừng ở triệu chứng |
| Postmortem | blameless, timeline, action item có owner |

## 24.2 Mitigation trước, fix sau

Trong incident, ưu tiên **giảm tác động**:

1. Rollback deploy gần nhất.
2. Tắt feature flag.
3. Scale thêm (nếu bottleneck không phải DB).
4. Rate limit / shed load.
5. Failover DB/region.
6. Tăng timeout tạm thời (cẩn thận) hoặc giảm retry.

## 24.3 Câu hỏi cần trả lời

```text
Cái gì hỏng?
Từ khi nào?
Ảnh hưởng ai, bao nhiêu?
Thay đổi gần nhất là gì?
Có thể giảm tác động ngay không?
Dữ liệu có bị mất/sai không?
Cần thông báo ai?
```

## 24.4 Postmortem tốt

- Không đổ lỗi cá nhân.
- Timeline chính xác (dùng log/trace).
- Phân biệt **trigger** và **root cause**.
- Action item cụ thể, có deadline, có người chịu trách nhiệm.
- Cải thiện detection, không chỉ fix bug.

---

# 25. Debug recipes

## 25.1 CPU cao

```bash
top -H -p <pid>                 # tìm thread id (tid)
printf '%x\n' <tid>             # đổi sang hex
jstack <pid> | grep -A 30 nid=0x<hex>
```

Hoặc:

```bash
async-profiler/profiler.sh -d 30 -e cpu -f cpu.html <pid>
```

## 25.2 Memory

```bash
jcmd <pid> GC.heap_info
jcmd <pid> GC.class_histogram | head -30
jcmd <pid> GC.heap_dump /tmp/heap.hprof
jcmd <pid> VM.native_memory summary
```

## 25.3 Thread

```bash
jcmd <pid> Thread.print > threads.txt
grep -c "java.lang.Thread.State: BLOCKED" threads.txt
grep -A 20 "Found one Java-level deadlock" threads.txt
```

## 25.4 Database

```sql
SELECT pid, state, wait_event_type, wait_event,
       now() - query_start AS dur, query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY dur DESC;

SELECT pg_blocking_pids(:pid);
SELECT * FROM pg_locks WHERE NOT granted;
```

## 25.5 Kafka

```bash
kafka-consumer-groups.sh --bootstrap-server :9092 --describe --group <g>
kafka-topics.sh --bootstrap-server :9092 --describe --topic <t>
kafka-log-dirs.sh --bootstrap-server :9092 --describe
```

## 25.6 Network

```bash
ss -s
ss -tnp | grep :8080
curl -w "@curl-format.txt" -o /dev/null -s https://api/...
dig +short api.example.com
openssl s_client -connect api.example.com:443 -servername api.example.com
```

## 25.7 Bảng triệu chứng → nghi ngờ

| Triệu chứng | Nghi ngờ đầu tiên |
|---|---|
| CPU 100%, một thread | vòng lặp vô hạn, regex |
| CPU cao, nhiều thread | GC, traffic, crypto |
| RAM tăng dần | leak, cache, queue |
| API chậm, CPU thấp | chờ DB/connection/downstream |
| 5xx tăng sau deploy | code/config/migration |
| 502/504 | gateway timeout, pod không ready |
| Thread BLOCKED | lock contention |
| Thread WAITING ở pool | connection pool cạn |
| Kafka lag tăng | consumer chậm, rebalance |
| DLQ tăng | lỗi business/poison message |

---

# 26. Câu hỏi "tại sao" nâng cao

## 26.1 Java

**Tại sao `HashMap` dùng `h ^ (h >>> 16)`?**
Index chỉ dùng bit thấp của hash; trộn bit cao xuống giúp phân bố đều hơn khi capacity nhỏ.

**Tại sao `HashMap` treeify cần capacity ≥ 64?**
Nếu capacity nhỏ, nguyên nhân collision thường là capacity chứ không phải hash; resize sẽ hiệu quả hơn treeify.

**Tại sao `ArrayList` dùng `modCount`?**
Phát hiện structural modification trong lúc iterate → fail-fast, tránh hành vi không xác định.

**Tại sao `ConcurrentHashMap` dùng `synchronized` trên bin?**
Với collision, cần bảo vệ cả list/tree; lock theo bin giảm contention so với lock toàn map.

**Tại sao `ThreadLocal` dùng weak key?**
Để `ThreadLocal` object có thể bị GC khi không còn reference; nhưng value vẫn strong → phải remove.

**Tại sao `String` hash dùng 31?**
Số nguyên tố lẻ, nhân nhanh bằng shift, phân bố tốt, từng được kiểm chứng qua thời gian.

**Tại sao `Integer` cache -128..127?**
Giá trị nhỏ phổ biến; cache giảm allocation. Có thể tăng bằng `-XX:AutoBoxCacheMax`.

**Tại sao `record` không dùng cho JPA entity?**
Entity cần no-arg constructor, mutable state cho dirty checking, proxy subclass, identity ổn định.

**Tại sao `sealed` giúp exhaustive switch?**
Compiler biết toàn bộ subtype trong cùng module/package → kiểm tra đủ case.

**Tại sao `BigDecimal` `equals` khác `compareTo`?**
`equals` so cả scale (`1.0` ≠ `1.00`), `compareTo` so giá trị.

## 26.2 Concurrency

**Tại sao `volatile` không đủ cho `count++`?**
Vì là ba thao tác; volatile chỉ đảm bảo visibility từng lần đọc/ghi, không đảm bảo nguyên tử cả chuỗi.

**Tại sao `synchronized` có thể bị deadlock dù chỉ một lock?**
Nếu gọi callback/lock khác bên trong, hoặc lock không nhất quán giữa các method.

**Tại sao `ReentrantLock` cần `finally`?**
Vì không tự release khi exception; quên unlock → treo vĩnh viễn.

**Tại sao `LongAdder.sum()` không chính xác tuyệt đối?**
Nó tổng hợp cell trong lúc thread khác đang ghi; không phải snapshot.

**Tại sao virtual thread có thể pin?**
Khi stack có native frame hoặc (trước JDK 24) monitor `synchronized`, JVM không thể unmount continuation.

**Tại sao không nên dùng `parallelStream` cho I/O?**
Nó dùng common ForkJoinPool với parallelism = core-1; blocking làm đói pool toàn app.

**Tại sao `CompletableFuture.orTimeout` không dừng task?**
Nó chỉ hoàn thành future với exception; task bên dưới vẫn chạy đến hết.

## 26.3 JVM

**Tại sao heap < 32GB?**
Compressed oops giữ reference 4 byte; trên 32GB phải dùng 8 byte → tốn bộ nhớ, cache kém.

**Tại sao G1 có humongous object?**
Object lớn hơn 50% region không vừa một region; cấp nhiều region liên tiếp gây fragmentation.

**Tại sao ZGC pause thấp?**
Dùng colored pointer + load barrier, hầu hết marking/relocation chạy concurrent.

**Tại sao full GC nguy hiểm?**
STW toàn heap, có thể vài giây đến vài chục giây → timeout, health check fail.

**Tại sao cần `-XX:+ExitOnOutOfMemoryError`?**
Sau OOM, JVM có thể ở trạng thái hỏng; thoát để orchestrator restart sạch.

## 26.4 Spring

**Tại sao `@Transactional` trên `private` không chạy?**
Proxy không override được private; CGLIB chỉ override method protected/public không final.

**Tại sao `@Transactional` trên method gọi từ cùng class không chạy?**
Không đi qua proxy.

**Tại sao `REQUIRES_NEW` có thể làm cạn pool?**
Giữ đồng thời hai connection (outer + inner) cho mỗi request.

**Tại sao `@Async` mất MDC?**
MDC dùng ThreadLocal; thread mới không copy.

**Tại sao `@PostConstruct` không thấy transaction?**
Proxy tạo sau khi `@PostConstruct` chạy.

**Tại sao singleton bean cần stateless?**
Một instance chia sẻ cho mọi request; state sẽ race.

## 26.5 Database

**Tại sao `IDENTITY` không batch?**
Cần ID ngay sau insert để gán entity; JDBC batch không trả key từng dòng hiệu quả.

**Tại sao `SELECT FOR UPDATE` có thể deadlock?**
Hai transaction lock row theo thứ tự khác nhau.

**Tại sao `REPEATABLE READ` vẫn có write skew?**
Snapshot đọc không thấy ghi của transaction khác; hai transaction có thể cùng thoả điều kiện rồi ghi khác row.

**Tại sao index composite không dùng được khi query cột thứ hai?**
B-tree sắp theo thứ tự `(a,b)`; không có `a` thì không định vị được range của `b`.

**Tại sao `EXPLAIN` estimate sai?**
Statistics cũ, correlation giữa cột, function, hoặc histogram không đủ.

**Tại sao transaction dài làm bloat?**
Giữ snapshot cũ → vacuum không dọn được dead tuple.

## 26.6 Messaging & distributed

**Tại sao Kafka cần key để ordering?**
Key quyết định partition; cùng partition mới có thứ tự.

**Tại sao `acks=all` vẫn có thể mất?**
Nếu `min.insync.replicas=1` và leader chết trước khi replicate, hoặc unclean election bật.

**Tại sao consumer cần idempotent?**
At-least-once + retry/rebalance → duplicate là bình thường.

**Tại sao outbox không cho exactly-once?**
Publisher có thể publish rồi crash trước khi mark → publish lại.

**Tại sao saga không thể rollback hoàn hảo?**
Side effect bên ngoài (email, payment) không thể "undo" tuyệt đối; chỉ compensation.

**Tại sao idempotency key cần unique constraint?**
Kiểm tra `exists` rồi `insert` là race; unique constraint là bảo vệ cuối.

**Tại sao retry cần giới hạn?**
Tránh retry storm và giữ latency bounded.

**Tại sao distributed lock cần fencing?**
Lock hết hạn không dừng được công việc đang chạy; token ngăn write cũ.

# 27. Từ điển thuật ngữ tầng thấp

> Dùng khi đọc chương mà gặp từ lạ. Mỗi dòng là một câu, không phải định nghĩa SGK.

## 27.1 Object và bộ nhớ

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Object header** | "Thẻ căn cước" của object: hash, tuổi GC, trạng thái khoá, trỏ tới class. |
| **Mark word** | 8 byte đầu object, chứa khoá + tuổi GC + hash. |
| **Klass pointer** | Con trỏ từ object tới metadata class. |
| **oop** | Ordinary Object Pointer — cách JVM gọi một reference tới object. |
| **Compressed oops** | Reference 4 byte thay vì 8 khi heap < 32GB. |
| **Alignment** | Object được đệm cho tròn bội số 8 byte. |
| **TLAB** | Vùng cấp phát riêng của mỗi thread trong Eden. |
| **PLAB** | TLAB dùng khi promote object sang Survivor/Old. |
| **Bump pointer** | Cấp phát bằng cách tăng con trỏ — cực nhanh. |
| **Escape analysis** | JIT phát hiện object không thoát khỏi method. |
| **Scalar replacement** | Tách object thành các biến local, bỏ allocation. |
| **False sharing** | Hai biến khác nhau nằm cùng cache line, ghi qua lại làm chậm. |
| **Cache line** | Đơn vị cache CPU, thường 64 byte. |

## 27.2 Class loading

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Bytecode** | Mã trung gian trong `.class`. |
| **Constant pool** | Bảng hằng số/tên trong file class. |
| **Verification** | JVM kiểm tra bytecode có hợp lệ/an toàn. |
| **Preparation** | Cấp bộ nhớ static field, gán giá trị mặc định. |
| **Resolution** | Phân giải reference symbolic thành thật. |
| **Initialization** | Chạy static initializer (`<clinit>`). |
| **Parent delegation** | Hỏi classloader cha trước khi tự nạp. |
| **invokedynamic** | Lệnh gọi method do bootstrap method quyết định (lambda, string concat). |
| **MethodHandle** | Con trỏ tới method, thay thế reflection nhanh hơn. |

## 27.3 JMM và concurrency

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Happens-before** | A xong trước B và B thấy kết quả của A. |
| **Memory barrier** | Hàng rào chặn CPU/compiler đảo thứ tự. |
| **Safe publication** | Công bố object sao cho thread khác thấy đủ state. |
| **Final field semantics** | Final field được đảm bảo thấy đúng sau constructor. |
| **Word tearing** | Ghi `long`/`double` không atomic trên nền 32-bit. |
| **Monitor** | Cơ chế khoá gắn với object. |
| **Thin lock** | Khoá nhẹ lưu trong mark word. |
| **Inflated lock** | Khoá nặng dùng `ObjectMonitor` khi contention. |
| **Biased locking** | Tối ưu khoá cho một thread, đã bị loại bỏ. |
| **AQS** | Bộ khung hàng đợi khoá của `java.util.concurrent`. |
| **CLH queue** | Hàng đợi thread chờ khoá trong AQS. |
| **CAS** | Compare-And-Swap. |
| **ABA** | Giá trị đổi A→B→A làm CAS tưởng chưa đổi. |
| **Park/unpark** | Cho thread ngủ/đánh thức ở mức thấp. |
| **Reentrant** | Cùng thread vào lại vùng khoá được. |
| **Fairness** | Thread chờ lâu được ưu tiên (chậm hơn). |
| **Work stealing** | Thread rảnh lấy việc từ hàng đợi thread khác. |
| **Continuation** | Stack của virtual thread có thể cất/khôi phục. |
| **Mount/unmount** | Gắn/bỏ virtual thread khỏi carrier thread. |
| **Pinning** | Virtual thread không unmount được. |
| **Carrier thread** | OS thread đang chạy virtual thread. |
| **ScopedValue** | Biến immutable theo scope, thay ThreadLocal. |
| **Structured concurrency** | Nhóm task con, hủy lan truyền, join có kiểm soát. |

## 27.4 Collection và String

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Bucket** | Ngăn trong bảng hash. |
| **Collision** | Hai key khác nhau rơi cùng bucket. |
| **Treeify** | Chuyển list dài thành cây đỏ-đen. |
| **Load factor** | Ngưỡng đầy trước khi resize (0.75). |
| **Threshold** | `capacity × loadFactor`. |
| **Resize** | Tăng gấp đôi bảng và chia lại entry. |
| **Fail-fast** | Iterator phát hiện collection bị sửa và ném lỗi. |
| **Weakly consistent** | Iterator không lỗi khi có sửa đồng thời, có thể thấy hoặc không. |
| **Compact Strings** | String dùng 1 byte/ký tự nếu chỉ Latin-1. |
| **Coder** | Cờ cho biết String đang Latin-1 hay UTF-16. |
| **StringTable** | Bảng hash native của string pool. |
| **Intern** | Đưa String về bản canonical trong pool. |

## 27.5 GC

| Thuật ngữ | Nói đơn giản |
|---|---|
| **GC root** | Điểm bắt đầu reachability (local, static, thread...). |
| **Reachability** | Có đường đi từ GC root tới object hay không. |
| **Mark-sweep** | Đánh dấu rồi xoá, để lại lỗ hổng. |
| **Mark-compact** | Đánh dấu rồi dồn object. |
| **Copying** | Copy object sống sang vùng mới. |
| **Generational** | Chia heap theo tuổi object. |
| **Eden / Survivor** | Vùng chứa object mới / object sống sót. |
| **Promotion** | Object sống lâu được chuyển lên Old. |
| **Card table** | Bảng đánh dấu vùng nhớ bẩn để GC quét. |
| **Remembered set** | Tập reference từ Old sang Young. |
| **Write barrier** | Đoạn code chèn khi ghi reference để cập nhật card. |
| **SATB** | Snapshot-at-the-beginning: kỹ thuật mark concurrent của G1. |
| **Region** | Đơn vị heap của G1. |
| **Humongous object** | Object lớn hơn 50% region. |
| **Mixed GC** | G1 thu young + một phần old. |
| **Full GC** | Thu toàn heap, thường STW lâu. |
| **Stop-the-world** | Dừng mọi thread ứng dụng để GC. |
| **Colored pointer** | Reference có bit đánh dấu trạng thái (ZGC). |
| **Load barrier** | Đoạn code chèn khi đọc reference (ZGC). |
| **Relocation** | Di chuyển object để dồn bộ nhớ. |

## 27.6 JIT và profiling

| Thuật ngữ | Nói đơn giản |
|---|---|
| **Tiered compilation** | Interpreter → C1 → C2. |
| **C1 / C2** | Compiler nhanh / compiler tối ưu mạnh. |
| **OSR** | On-Stack Replacement: compile vòng lặp đang chạy. |
| **Deopt** | Quay lại interpreter khi giả định của JIT sai. |
| **Uncommon trap** | Điểm kích hoạt deopt. |
| **Intrinsic** | Method được JVM thay bằng instruction tối ưu. |
| **Inlining** | Thay call bằng thân method. |
| **Code cache** | Nơi chứa mã máy do JIT sinh. |
| **Safepoint bias** | Profiler chỉ lấy mẫu ở safepoint nên bỏ sót code. |
| **Flame graph** | Biểu đồ stack, bề rộng = tỉ lệ thời gian. |
| **Allocation rate** | Tốc độ tạo object (byte/giây). |
| **Live set** | Lượng object còn sống sau GC. |
| **Shallow size** | Bộ nhớ của riêng object. |
| **Retained size** | Bộ nhớ object + mọi thứ nó giữ. |
| **Dominator tree** | Cây cho biết object nào giữ object nào. |
| **Path to GC root** | Chuỗi reference đang giữ object. |

## 27.7 Spring, JPA, DB, Kafka

| Thuật ngữ | Nói đơn giản |
|---|---|
| **BeanDefinition** | "Bản mô tả" bean trước khi tạo instance. |
| **BeanPostProcessor** | Hook chạy quanh initialization của bean. |
| **BeanFactoryPostProcessor** | Hook sửa BeanDefinition trước khi tạo bean. |
| **Refresh** | Quá trình khởi tạo toàn bộ ApplicationContext. |
| **Advisor** | Cặp pointcut + advice trong AOP. |
| **Join point** | Điểm có thể chèn advice (thường là method call). |
| **Transaction synchronization** | Hook `beforeCommit/afterCommit` của transaction. |
| **Savepoint** | Điểm rollback bên trong transaction (NESTED). |
| **Persistence context** | "Bộ nhớ đệm" entity trong một session Hibernate. |
| **Action queue** | Hàng đợi insert/update/delete chờ flush. |
| **First-level cache** | Cache entity trong persistence context. |
| **Second-level cache** | Cache chia sẻ giữa các session. |
| **WAL** | Write-Ahead Log. |
| **MVCC** | Đa phiên bản dữ liệu cho mỗi transaction. |
| **xmin / xmax** | Transaction tạo/xoá một tuple version. |
| **Dead tuple** | Phiên bản cũ đã bị xoá logic, chờ vacuum. |
| **Bloat** | Bảng/index phình do dead tuple. |
| **Fillfactor** | % trang B-tree được lấp đầy. |
| **Visibility map** | Bảng cho biết page đã được vacuum (index-only scan). |
| **LEO** | Log End Offset — cuối log của partition. |
| **HW** | High Watermark — offset đã replicate đủ. |
| **ISR** | In-Sync Replicas — các replica theo kịp leader. |
| **Leader epoch** | Phiên bản leader của partition. |
| **PID** | Producer ID dùng cho idempotent producer. |
| **LSO** | Last Stable Offset — giới hạn đọc của `read_committed`. |
| **Quorum** | Đa số phiếu (n/2 + 1). |
| **Fencing token** | Số tăng dần chống write từ lock cũ. |

## 27.8 Network và Redis

| Thuật ngữ | Nói đơn giản |
|---|---|
| **RTT** | Round-trip time — thời gian một gói đi và về. |
| **Three-way handshake** | SYN → SYN-ACK → ACK, bắt tay mở kết nối TCP. |
| **Backlog / accept queue** | Hàng chờ các kết nối đã bắt tay xong nhưng app chưa `accept()`. |
| **TIME_WAIT** | Trạng thái chờ của bên đóng kết nối trước, giữ port một lúc. |
| **CLOSE_WAIT** | Bên kia đã đóng, app mình chưa đóng — dấu hiệu leak. |
| **Ephemeral port** | Port tạm phía client cho mỗi kết nối ra ngoài. |
| **Keep-alive** | Giữ kết nối mở để dùng lại cho request sau. |
| **RST** | Gói "huỷ ngang" kết nối — nguồn gốc `Connection reset`. |
| **Event loop** | Vài thread xử lý I/O cho rất nhiều kết nối, không được block. |
| **Multiplexing (HTTP/2)** | Nhiều request song song trên một kết nối. |
| **Head-of-line blocking** | Một gói/request chậm làm mọi thứ phía sau phải chờ. |
| **Listpack** | Cách Redis lưu gọn tập nhỏ trong một khối bộ nhớ liền. |
| **Eviction policy** | Quy tắc Redis chọn key để xoá khi đầy RAM. |
| **RDB / AOF** | Snapshot định kỳ / nhật ký từng lệnh ghi của Redis. |
| **Copy-on-write** | Sau `fork()`, page chỉ bị sao chép khi có bên ghi vào. |
| **Hash slot** | Một trong 16384 ngăn chia key trong Redis Cluster. |
| **MOVED / ASK** | Redis Cluster báo client "key này ở node khác". |

---

## Kết

Nếu handbook trả lời **"làm gì"**, tài liệu này trả lời **"vì sao nó hoạt động như vậy"**. Khi đã hiểu cơ chế, bạn có thể suy ra cách xử lý cho tình huống chưa từng gặp — đó là điểm khác biệt giữa người học thuộc API và người làm backend thực thụ.
