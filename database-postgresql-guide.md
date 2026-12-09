# Database & PostgreSQL — Giáo trình thực chiến cho Backend

> **Mục tiêu:** Backend Developer tự thiết kế schema, viết query nhanh, đọc được `EXPLAIN`, migrate không downtime, backup/restore được và debug được database khi production chậm — không phải lúc nào cũng "gọi DBA".
>
> **Cách học:** mỗi chương gồm *mental model* → *SQL/cấu hình* → *bẫy production*. Lab ở [Chương 20](#20-lab) chạy hoàn toàn bằng Docker trên máy local.
>
> **Phạm vi:** tập trung **PostgreSQL** (16–18). Khác biệt quan trọng với MySQL được ghi chú ở từng chỗ.
>
> **Tài liệu đi kèm:** `java-advanced-backend-guide.md` (Chương 7: connection pool, isolation, locking từ góc nhìn Spring), `java-advanced-backend-guide-detailed.md` (Hibernate, HikariCP, Redis internals), `docker-container-guide.md` (chạy Postgres bằng Docker/Compose), `kubernetes-kubectl-infra-guide.md` (StatefulSet, PVC, NetworkPolicy), `frontend-react-guide.md` (hợp đồng API với FE).

---

## Mục lục

0. [Nhập môn: database bằng hình ảnh](#0-nhập-môn-database-bằng-hình-ảnh)
1. [Chọn database](#1-chọn-database)
2. [Chạy PostgreSQL local và psql](#2-chạy-postgresql-local-và-psql)
3. [SQL cần thuộc lòng](#3-sql-cần-thuộc-lòng)
4. [Thiết kế schema](#4-thiết-kế-schema)
5. [Index](#5-index)
6. [Đọc EXPLAIN](#6-đọc-explain)
7. [MVCC, transaction và lock](#7-mvcc-transaction-và-lock)
8. [VACUUM, bloat và XID wraparound](#8-vacuum-bloat-và-xid-wraparound)
9. [Migration không downtime](#9-migration-không-downtime)
10. [Kết nối từ Spring Boot](#10-kết-nối-từ-spring-boot)
11. [Connection pooling và PgBouncer](#11-connection-pooling-và-pgbouncer)
12. [Cấu hình và tuning](#12-cấu-hình-và-tuning)
13. [Backup và restore](#13-backup-và-restore)
14. [Replication và High Availability](#14-replication-và-high-availability)
15. [Partitioning và scale](#15-partitioning-và-scale)
16. [Database trên Kubernetes](#16-database-trên-kubernetes)
17. [Security](#17-security)
18. [Observability](#18-observability)
19. [Cache với Redis đi kèm database](#19-cache-với-redis-đi-kèm-database)
20. [Lab](#20-lab)
21. [Troubleshooting playbook](#21-troubleshooting-playbook)
22. [Cheat sheet, checklist, roadmap](#22-cheat-sheet-checklist-roadmap)
23. [Từ điển thuật ngữ](#23-từ-điển-thuật-ngữ)

---

# 0. Nhập môn: database bằng hình ảnh

> Chương này không có lệnh phức tạp. Mục tiêu là có hình ảnh trong đầu trước khi gõ SQL.

## 0.1 Database là gì, nói thật đơn giản

Backend nhận request rồi "quên" ngay khi trả response. Thứ gì cần **nhớ lâu** — đơn hàng, tài khoản, số dư — phải nằm ở database.

```text
Backend:   "Ghi giúp tôi đơn hàng #42"
Database:  "Đã ghi. Mất điện cũng không mất.
            Hai người cùng sửa một lúc tôi cũng xử lý đúng."
```

Hai lời hứa quan trọng nhất của database: **không mất dữ liệu đã commit** và **xử lý đúng khi nhiều người cùng làm**.

## 0.2 Ví dụ đời thường

| Khái niệm | Ví dụ đời thường |
|---|---|
| **Database** | Một tủ hồ sơ lớn của công ty. |
| **Schema** | Một ngăn tủ (ví dụ `shop`, `billing`). |
| **Table** | Một cuốn sổ có kẻ cột sẵn. |
| **Row** | Một dòng trong sổ. |
| **Column** | Một cột: "Tên", "Ngày", "Số tiền". |
| **Primary key** | Số thứ tự không trùng của mỗi dòng. |
| **Foreign key** | "Xem dòng số 7 ở sổ Khách hàng". |
| **Index** | Mục lục cuối sách: tìm nhanh mà không lật từng trang. |
| **Transaction** | Một phiếu giao dịch: hoặc ghi đủ mọi dòng, hoặc xé bỏ cả phiếu. |
| **Lock** | Tấm biển "đang sửa, chờ chút". |
| **WAL** | Sổ nháp ghi trước mọi thay đổi; cháy tủ vẫn dựng lại được từ sổ nháp. |
| **Replica** | Bản photo tủ hồ sơ ở chi nhánh khác, cập nhật liên tục. |
| **Backup** | Bản sao cất trong két ngoài văn phòng. |
| **Connection** | Một đường dây điện thoại tới phòng hồ sơ — số đường dây có hạn. |
| **Migration** | Phiếu yêu cầu "kẻ thêm cột vào sổ", có đánh số thứ tự. |

## 0.3 Một query đi qua những đâu?

```text
order-service (Spring)
   |  1. lấy connection từ HikariCP
   v
PostgreSQL backend process (1 process / connection)
   |  2. parse SQL -> 3. planner chọn kế hoạch (dùng index nào, join kiểu gì)
   v
4. executor đọc page 8KB
   |-- có trong shared_buffers (RAM)?  -> nhanh
   |-- không? đọc từ OS cache / disk    -> chậm hơn
   v
5. trả rows -> trả connection về pool
```

Ba nơi làm query chậm, xếp theo tần suất gặp:

1. **Planner chọn sai / thiếu index** → đọc quá nhiều page.
2. **Chờ lock** → query đơn giản nhưng đứng im.
3. **Chờ connection** → query chưa tới được DB (pool cạn).

## 0.4 Hai mươi thuật ngữ nền

| Thuật ngữ | Nói đơn giản |
|---|---|
| OLTP | Nhiều giao dịch nhỏ, nhanh (đặt hàng, thanh toán). |
| OLAP | Ít query nhưng quét rất nhiều dữ liệu (báo cáo). |
| DDL | Lệnh đổi cấu trúc: `CREATE`, `ALTER`, `DROP`. |
| DML | Lệnh đổi dữ liệu: `INSERT`, `UPDATE`, `DELETE`. |
| Tuple | Một phiên bản của row trong Postgres. |
| Page/Block | Đơn vị đọc/ghi 8KB. |
| Heap | File chứa dữ liệu bảng (không theo thứ tự). |
| Seq scan | Đọc toàn bộ bảng. |
| Index scan | Dùng index tìm vị trí row rồi đọc row. |
| Selectivity | Tỉ lệ row thỏa điều kiện; càng nhỏ index càng có lợi. |
| Cardinality | Số giá trị khác nhau của một cột. |
| MVCC | Mỗi lần update tạo phiên bản row mới; người đọc không chặn người ghi. |
| VACUUM | Dọn phiên bản row cũ không còn ai cần. |
| Bloat | Bảng/index phình to vì rác chưa dọn. |
| WAL | Write-Ahead Log: ghi log trước, ghi dữ liệu sau. |
| Checkpoint | Thời điểm đẩy page bẩn từ RAM xuống disk. |
| Replication lag | Replica chậm hơn primary bao lâu. |
| RPO | Chấp nhận mất tối đa bao nhiêu dữ liệu. |
| RTO | Chấp nhận ngừng tối đa bao lâu. |
| PITR | Khôi phục về đúng một thời điểm trong quá khứ. |

---

# 1. Chọn database

## 1.1 Relational trước, trừ khi có lý do rõ ràng

| Loại | Ví dụ | Dùng khi | Không dùng khi |
|---|---|---|---|
| Relational | PostgreSQL, MySQL | Dữ liệu có quan hệ, cần transaction, cần query linh hoạt | Ghi > vài trăm nghìn/giây trên một node |
| Key-value | Redis, DynamoDB | Cache, session, counter, rate limit | Cần join/query phức tạp |
| Document | MongoDB | Dữ liệu dạng cây, schema thay đổi liên tục | Cần ràng buộc chặt giữa nhiều collection |
| Wide-column | Cassandra, ScyllaDB | Ghi cực nhiều, truy cập theo partition key | Query ad-hoc |
| Search | Elasticsearch, OpenSearch | Full-text, faceted search | Làm nguồn dữ liệu chính |
| Time-series | TimescaleDB, Prometheus | Metric, sensor | Dữ liệu nghiệp vụ |
| Analytics | ClickHouse, BigQuery | Báo cáo trên hàng tỉ row | OLTP |

> **Quy tắc:** bắt đầu với PostgreSQL. Nó có `jsonb` (document), full-text search, extension cho vector (`pgvector`), time-series (`timescaledb`). Chỉ tách ra hệ khác khi **đo được** Postgres không đáp ứng.

## 1.2 PostgreSQL vs MySQL — khác biệt Backend cần biết

| Chủ đề | PostgreSQL | MySQL (InnoDB) |
|---|---|---|
| Isolation mặc định | Read Committed | Repeatable Read |
| MVCC | Lưu phiên bản mới trong heap, cần VACUUM | Undo log, purge thread |
| Bảng dữ liệu | Heap (không theo PK) | Clustered theo PK |
| DDL trong transaction | Có (rollback được `ALTER TABLE`) | Không (DDL tự commit) |
| Kiểu dữ liệu | Phong phú: `jsonb`, array, range, `uuid`, enum | Ít hơn |
| Connection | 1 process / connection → cần pooler khi nhiều | 1 thread / connection, chịu nhiều hơn |
| Upsert | `INSERT ... ON CONFLICT` | `INSERT ... ON DUPLICATE KEY UPDATE` |
| `RETURNING` | Có | Không (MariaDB có) |

> **Bẫy MySQL:** vì bảng clustered theo PK, PK ngẫu nhiên (UUIDv4) làm insert phân mảnh nặng. Với Postgres ảnh hưởng nhẹ hơn nhưng index PK vẫn bị — xem [4.3](#43-khóa-chính-bigint-hay-uuid).

## 1.3 Managed hay tự vận hành?

| | Managed (RDS, Cloud SQL, Azure Flexible, Neon, Supabase…) | Tự vận hành (VM / Kubernetes operator) |
|---|---|---|
| Backup, PITR | Có sẵn | Tự dựng (pgBackRest, Barman) |
| Failover | Có sẵn | Patroni / operator |
| Upgrade major | Bấm nút (vẫn cần test) | Tự làm |
| Chi phí | Cao hơn trên giấy | Rẻ hơn trên giấy, đắt ở giờ công |
| Quyền superuser | Không | Có |

> **Production:** team không có người trực database 24/7 → dùng managed. Tự vận hành chỉ đáng khi có người hiểu [Chương 13](#13-backup-và-restore) và [14](#14-replication-và-high-availability) đủ sâu để xử lý lúc 3 giờ sáng.

---

# 2. Chạy PostgreSQL local và psql

## 2.1 Chạy bằng Docker

```bash
docker run -d --name pg \
  -e POSTGRES_USER=shop \
  -e POSTGRES_PASSWORD=shop \
  -e POSTGRES_DB=shop \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql \
  postgres:18

docker exec -it pg psql -U shop -d shop
```

> **Bẫy:** image `postgres:18` đổi thư mục dữ liệu mặc định sang `/var/lib/postgresql/18/docker` và khuyến nghị mount volume ở `/var/lib/postgresql`. Với `postgres:17` trở xuống mount `/var/lib/postgresql/data`. Mount sai chỗ → container xoá là mất dữ liệu. Xem `docker-container-guide.md` chương Storage.

## 2.2 psql — các lệnh meta dùng hằng ngày

| Lệnh | Ý nghĩa |
|---|---|
| `\l` | Liệt kê database |
| `\c shop` | Chuyển database |
| `\dn` | Liệt kê schema |
| `\dt` / `\dt shop.*` | Liệt kê bảng |
| `\d orders` | Cấu trúc bảng, index, constraint |
| `\di+` | Index kèm kích thước |
| `\df` | Function |
| `\du` | Role/user |
| `\x auto` | Tự xoay kết quả dọc khi quá rộng |
| `\timing on` | In thời gian chạy |
| `\e` | Mở editor sửa query |
| `\i file.sql` | Chạy file |
| `\copy orders to 'o.csv' csv header` | Export CSV phía client |
| `\watch 2` | Chạy lại query mỗi 2s |
| `\conninfo` | Đang kết nối vào đâu |

File `~/.psqlrc` gợi ý:

```text
\set QUIET 1
\x auto
\timing on
\pset null '∅'
\set PROMPT1 '%n@%/%R%# '
\set QUIET 0
```

> **Production:** khi vào psql trên production, chạy `BEGIN;` trước mọi lệnh sửa dữ liệu, kiểm tra số row bị ảnh hưởng, rồi mới `COMMIT;`. Đặt `\set ON_ERROR_ROLLBACK interactive` để gõ sai một lệnh không làm hỏng cả transaction.

## 2.3 GUI

- **DBeaver** (miễn phí, đa DB), **DataGrip** (JetBrains), **pgAdmin** (chính chủ).
- IntelliJ Ultimate có sẵn Database tool.

> **Bẫy:** GUI thường mở transaction ngầm (auto-commit tắt). Một tab quên commit = một `idle in transaction` giữ lock và chặn VACUUM. Kiểm tra chế độ auto-commit của tool.

---

# 3. SQL cần thuộc lòng

Schema ví dụ dùng xuyên suốt:

```sql
create table customers (
  id          bigint generated always as identity primary key,
  email       text not null unique,
  full_name   text not null,
  created_at  timestamptz not null default now()
);

create table orders (
  id           bigint generated always as identity primary key,
  customer_id  bigint not null references customers(id),
  status       text not null check (status in ('NEW','PAID','SHIPPED','CANCELLED')),
  total        numeric(12,2) not null check (total >= 0),
  created_at   timestamptz not null default now()
);

create table order_lines (
  order_id    bigint not null references orders(id) on delete cascade,
  line_no     int    not null,
  sku         text   not null,
  qty         int    not null check (qty > 0),
  unit_price  numeric(12,2) not null,
  primary key (order_id, line_no)
);
```

## 3.1 JOIN

| JOIN | Trả về |
|---|---|
| `INNER JOIN` | Chỉ cặp khớp ở cả hai bên |
| `LEFT JOIN` | Mọi row bên trái, bên phải `NULL` nếu không khớp |
| `FULL JOIN` | Mọi row cả hai bên |
| `CROSS JOIN` | Tích Descartes |
| `LATERAL` | Subquery bên phải được tham chiếu cột bên trái (như vòng for lồng) |

```sql
-- Khách chưa từng đặt hàng
select c.*
from customers c
left join orders o on o.customer_id = c.id
where o.id is null;

-- 3 đơn mới nhất của mỗi khách (LATERAL)
select c.email, o.id, o.created_at
from customers c
cross join lateral (
  select id, created_at from orders
  where customer_id = c.id
  order by created_at desc
  limit 3
) o;
```

> **Bẫy:** điều kiện lọc bảng bên phải đặt ở `WHERE` biến `LEFT JOIN` thành `INNER JOIN`. Đặt nó trong `ON`:
>
> ```sql
> -- SAI: mất khách không có đơn PAID
> select ... from customers c left join orders o on o.customer_id = c.id where o.status = 'PAID';
> -- ĐÚNG
> select ... from customers c left join orders o on o.customer_id = c.id and o.status = 'PAID';
> ```

## 3.2 Aggregate và GROUP BY

```sql
select status, count(*) as n, sum(total) as revenue
from orders
where created_at >= now() - interval '7 days'
group by status
having count(*) > 10
order by revenue desc;

-- Đếm có điều kiện trong một lần quét
select
  count(*)                                  as total,
  count(*) filter (where status = 'PAID')   as paid,
  count(*) filter (where status = 'CANCELLED') as cancelled
from orders;
```

> **Bẫy NULL:** `count(col)` bỏ qua `NULL`, `count(*)` thì không. `sum` của tập rỗng là `NULL`, không phải 0 → dùng `coalesce(sum(total), 0)`. `NULL = NULL` là `NULL` (không phải true) → dùng `IS NULL` hoặc `IS NOT DISTINCT FROM`.

## 3.3 Window function

Tính trên "cửa sổ" row mà **không gộp** row lại.

```sql
-- Xếp hạng đơn của mỗi khách
select id, customer_id, total,
       row_number() over (partition by customer_id order by created_at desc) as rn,
       sum(total)   over (partition by customer_id)                           as customer_total,
       total - lag(total) over (partition by customer_id order by created_at) as diff_prev
from orders;

-- Đơn mới nhất của mỗi khách (cách 1: window)
select * from (
  select o.*, row_number() over (partition by customer_id order by created_at desc) rn
  from orders o
) t where rn = 1;

-- Cách 2: DISTINCT ON (riêng Postgres, thường nhanh và gọn)
select distinct on (customer_id) *
from orders
order by customer_id, created_at desc;
```

| Hàm | Dùng cho |
|---|---|
| `row_number()` | Thứ tự duy nhất |
| `rank()` / `dense_rank()` | Xếp hạng có đồng hạng |
| `lag()` / `lead()` | Row trước/sau |
| `sum() over (order by …)` | Tổng lũy kế |
| `ntile(4)` | Chia nhóm phân vị |

## 3.4 CTE

```sql
with recent as (
  select * from orders where created_at >= now() - interval '1 day'
), top_customers as (
  select customer_id, sum(total) s from recent group by customer_id order by s desc limit 10
)
select c.email, t.s
from top_customers t join customers c on c.id = t.customer_id;
```

Từ Postgres 12, CTE không còn luôn là "optimization fence": planner được inline CTE nếu nó chỉ được dùng một lần và không có side effect. Muốn ép giữ nguyên: `with x as materialized (...)`.

CTE đệ quy cho cây (danh mục, cây tổ chức):

```sql
with recursive tree as (
  select id, parent_id, name, 1 as depth from categories where id = 1
  union all
  select c.id, c.parent_id, c.name, t.depth + 1
  from categories c join tree t on c.parent_id = t.id
)
select * from tree;
```

## 3.5 Upsert, RETURNING, MERGE

```sql
-- Idempotent insert: request lặp lại không tạo bản ghi trùng
insert into payments (idempotency_key, order_id, amount)
values ($1, $2, $3)
on conflict (idempotency_key) do nothing
returning id;

-- Upsert counter
insert into daily_stats (day, orders)
values (current_date, 1)
on conflict (day) do update set orders = daily_stats.orders + excluded.orders;

-- UPDATE và lấy lại giá trị mới trong 1 round-trip
update orders set status = 'PAID' where id = $1 and status = 'NEW'
returning id, status;
```

`MERGE` (Postgres 15+, `RETURNING` cho `MERGE` từ 17) hữu ích khi đồng bộ dữ liệu từ bảng staging. Với upsert theo một unique key, `ON CONFLICT` vẫn là lựa chọn đơn giản và an toàn hơn với concurrency.

> **Production:** `update ... where id = $1 and status = 'NEW'` rồi kiểm tra số row bị ảnh hưởng là cách chuyển trạng thái **an toàn với concurrency** mà không cần lock tường minh. 0 row = có người khác đã chuyển trước.

## 3.6 Phân trang

```sql
-- OFFSET: đơn giản nhưng trang càng sâu càng chậm (vẫn phải đọc và bỏ qua N row)
select * from orders order by created_at desc, id desc limit 20 offset 100000;

-- Keyset (seek): luôn nhanh, cần index (created_at desc, id desc)
select * from orders
where (created_at, id) < ($last_created_at, $last_id)
order by created_at desc, id desc
limit 20;
```

| | Offset | Keyset |
|---|---|---|
| Nhảy tới trang N | Có | Không |
| Hiệu năng trang sâu | Kém dần | Ổn định |
| Dữ liệu thay đổi khi đang lật trang | Trùng/sót row | Ổn định |
| Phù hợp | Admin, ít dữ liệu | Feed, API public, infinite scroll |

> **Bẫy:** cột sắp xếp phải **duy nhất** (thêm `id` làm tie-breaker), nếu không hai row cùng `created_at` có thể bị lặp hoặc mất giữa hai trang.

## 3.7 JSONB

```sql
alter table orders add column metadata jsonb not null default '{}';

select metadata->>'channel' as channel, count(*)
from orders
where metadata @> '{"channel": "mobile"}'
group by 1;

update orders set metadata = jsonb_set(metadata, '{utm,source}', '"google"') where id = 1;
```

| Toán tử | Ý nghĩa |
|---|---|
| `->` | Lấy field, trả `jsonb` |
| `->>` | Lấy field, trả `text` |
| `#>>'{a,b}'` | Lấy theo đường dẫn |
| `@>` | Chứa (dùng được GIN index) |
| `?` | Có key |
| `jsonb_path_query` | SQL/JSON path |

> **Quy tắc:** cột nào dùng để `WHERE`, `JOIN`, ràng buộc hay báo cáo thường xuyên thì tách thành cột thật. `jsonb` cho phần "đuôi" linh hoạt (metadata, payload từ bên thứ ba).

## 3.8 Thời gian

```sql
select now();                                   -- timestamptz, cố định trong transaction
select clock_timestamp();                       -- thời điểm thực, đổi liên tục
select now() at time zone 'Asia/Ho_Chi_Minh';   -- đổi sang giờ địa phương (trả timestamp không tz)
select date_trunc('day', created_at at time zone 'Asia/Ho_Chi_Minh') as day_vn, count(*)
from orders group by 1;
```

> **Bẫy:** báo cáo "theo ngày" mà `date_trunc('day', created_at)` theo UTC → đơn 0h–7h sáng giờ Việt Nam bị tính vào ngày hôm trước. Luôn đổi timezone trước khi cắt ngày.

---

# 4. Thiết kế schema

## 4.1 Chuẩn hoá — đủ dùng

- **1NF:** mỗi ô một giá trị (không lưu `"a,b,c"` trong một cột text).
- **2NF/3NF:** mỗi thông tin chỉ có **một nơi là nguồn sự thật**. Tên khách nằm ở `customers`, không chép vào `orders`.
- **Phi chuẩn hoá có chủ đích:** chép dữ liệu khi cần **ảnh chụp lịch sử**. `order_lines.unit_price` là giá *tại thời điểm mua*, không join sang bảng `products` (giá ở đó sẽ đổi).

> **Quy tắc:** chuẩn hoá cho dữ liệu đang sống; chụp lại (snapshot) cho dữ liệu đã thành sự kiện lịch sử (hoá đơn, đơn hàng, giao dịch).

## 4.2 Chọn kiểu dữ liệu

| Dữ liệu | Dùng | Tránh | Lý do |
|---|---|---|---|
| Tiền | `numeric(12,2)` hoặc `bigint` (đơn vị nhỏ nhất) | `float`, `double`, `money` | Float sai số; `money` phụ thuộc locale |
| Thời điểm | `timestamptz` | `timestamp` | `timestamptz` lưu UTC, không mơ hồ timezone |
| Ngày thuần | `date` | `timestamptz` | Ngày sinh không có giờ |
| Chuỗi | `text` (+ `check (length(x) <= n)` nếu cần) | `varchar(255)` theo thói quen | Postgres lưu như nhau; giới hạn nên là quy tắc nghiệp vụ |
| Trạng thái | `text` + `check` hoặc bảng tra cứu | `enum` nếu giá trị đổi thường xuyên | Thêm giá trị vào `enum` được nhưng xoá/đổi tên thì khó |
| Bool | `boolean` | `char(1)` `'Y'/'N'` | |
| Định danh ngoài | `uuid` | `text` chứa uuid | `uuid` 16 byte, `text` 37 byte |
| IP | `inet` | `text` | Có toán tử mạng |
| Khoảng thời gian | `tstzrange` + exclusion constraint | 2 cột + kiểm tra ở app | DB chặn chồng lấn |

Ví dụ chặn đặt phòng trùng lịch ngay ở DB:

```sql
create extension if not exists btree_gist;

create table bookings (
  room_id  bigint not null,
  during   tstzrange not null,
  exclude using gist (room_id with =, during with &&)
);
```

Java ↔ Postgres:

| Java | Postgres |
|---|---|
| `Long` | `bigint` |
| `BigDecimal` | `numeric` |
| `Instant` / `OffsetDateTime` | `timestamptz` |
| `LocalDate` | `date` |
| `UUID` | `uuid` |
| `String` | `text` |
| record/Map + Jackson | `jsonb` |

> **Bẫy:** map `timestamptz` sang `LocalDateTime` → mất thông tin timezone, kết quả phụ thuộc timezone của JVM. Dùng `Instant` hoặc `OffsetDateTime` và chạy JVM với `-Duser.timezone=UTC`.

## 4.3 Khóa chính: bigint hay UUID?

| | `bigint identity` | UUIDv4 (ngẫu nhiên) | UUIDv7 (có thời gian) |
|---|---|---|---|
| Kích thước | 8 byte | 16 byte | 16 byte |
| Locality index | Tốt (tăng dần) | Kém (insert rải khắp B-tree) | Tốt (tăng theo thời gian) |
| Đoán được / đếm được | Có (`/orders/1001` → có 1001 đơn) | Không | Lộ thời điểm tạo |
| Sinh ở client trước khi insert | Không | Có | Có |
| Ghép dữ liệu nhiều DB | Dễ trùng | Không trùng | Không trùng |

```sql
-- Postgres 18 có sẵn uuidv7()
create table events (
  id uuid primary key default uuidv7(),
  ...
);
```

Gợi ý thực dụng: `bigint identity` làm PK nội bộ; nếu cần ID public thì thêm cột `public_id uuid unique default uuidv7()` và chỉ lộ cột này ra API.

> **Bẫy:** `serial` là kiểu cũ — dùng `generated always as identity`. Với Hibernate, `GenerationType.IDENTITY` tắt JDBC batch insert; dùng `SEQUENCE` với `allocationSize` khớp `INCREMENT BY` của sequence nếu cần batch.

## 4.4 Ràng buộc — để DB bảo vệ dữ liệu

```sql
alter table orders
  add constraint orders_total_nonneg check (total >= 0),
  add constraint orders_customer_fk foreign key (customer_id) references customers(id);

create unique index customers_email_lower_uq on customers (lower(email));
```

| Ràng buộc | Chặn được |
|---|---|
| `NOT NULL` | Thiếu dữ liệu bắt buộc |
| `UNIQUE` | Trùng lặp (kể cả khi 2 request đến cùng lúc — app check trước không chặn được race) |
| `CHECK` | Giá trị vô lý |
| `FOREIGN KEY` | Tham chiếu tới thứ không tồn tại |
| `EXCLUDE` | Chồng lấn khoảng |

> **Production:** validation ở app để trả lỗi đẹp cho người dùng; ràng buộc ở DB để **dữ liệu không bao giờ sai**, kể cả khi có bug, script tay hay service thứ hai ghi vào. Bắt `DataIntegrityViolationException` ở Spring và map sang `409 Conflict`.

> **Bẫy FK:** Postgres **không tự tạo index** cho cột foreign key phía con. Thiếu index `orders(customer_id)` → `DELETE FROM customers` phải seq scan `orders` cho mỗi row, và join chậm.

## 4.5 Các cột chuẩn và soft delete

```sql
created_at  timestamptz not null default now(),
updated_at  timestamptz not null default now(),
version     bigint      not null default 0     -- optimistic locking (@Version)
```

Soft delete (`deleted_at timestamptz`):

- Ưu: khôi phục được, giữ lịch sử.
- Nhược: **mọi** query phải nhớ `where deleted_at is null`; unique constraint phải thành partial index:

```sql
create unique index customers_email_active_uq on customers (email) where deleted_at is null;
```

> **Quy tắc:** cần audit/lịch sử thì cân nhắc bảng `*_history` hoặc event log thay vì soft delete khắp nơi.

## 4.6 Quy ước đặt tên

- `snake_case`, chữ thường, không dấu ngoặc kép (`"OrderLine"` buộc phải quote mãi mãi).
- Bảng số nhiều (`orders`) hoặc số ít — chọn một và nhất quán.
- Khoá ngoại: `<bảng số ít>_id` (`customer_id`).
- Index: `<bảng>_<cột>_idx`, unique: `_uq`, check: `_chk`, FK: `_fk`. Đặt tên tường minh để migration sau dễ `DROP`.

## 4.7 Multi-tenant

| Mô hình | Cách | Hợp khi |
|---|---|---|
| Cột `tenant_id` | Mọi bảng có `tenant_id`, mọi index bắt đầu bằng `tenant_id` | Nhiều tenant nhỏ; dùng thêm RLS ([17.4](#174-row-level-security)) |
| Schema mỗi tenant | `tenant_a.orders`, `tenant_b.orders` | Vài chục–vài trăm tenant, cần tách bạch |
| Database mỗi tenant | DB riêng | Tenant lớn, yêu cầu pháp lý tách dữ liệu |

---

# 5. Index

## 5.1 B-tree hoạt động thế nào?

```text
                 [ 50 | 100 ]
               /      |       \
       [10|30]     [60|80]     [120|150]
        / | \       / | \        / | \
      leaf leaf   leaf leaf    leaf leaf      <- leaf chứa (giá trị, TID -> vị trí row trong heap)
```

- Tìm `= 60`: đi từ gốc xuống lá, vài page → **O(log n)**.
- Tìm khoảng `between 60 and 90`: xuống lá rồi đi ngang.
- Index **đã sắp xếp** → `ORDER BY ... LIMIT` không cần sort.

Mỗi index là **chi phí ghi**: mỗi `INSERT` phải cập nhật mọi index; `UPDATE` cột có index cũng vậy.

## 5.2 Index nhiều cột — thứ tự quan trọng

Index `(customer_id, created_at)` giống danh bạ sắp theo (họ, tên):

| Query | Dùng index? |
|---|---|
| `where customer_id = 1` | Có |
| `where customer_id = 1 and created_at > X` | Có (tốt nhất) |
| `where customer_id = 1 order by created_at desc limit 10` | Có, không cần sort |
| `where created_at > X` | Thường không (thiếu cột đầu) |

**Quy tắc đặt thứ tự cột:**

1. Cột so sánh **bằng** (`=`) trước.
2. Cột **khoảng** (`>`, `<`, `between`) hoặc `ORDER BY` sau.
3. Trong các cột `=`, cột nào cũng được; ưu tiên cột hay xuất hiện một mình trong query khác.

## 5.3 Các loại index đặc biệt

```sql
-- Partial: chỉ index phần nhỏ đang cần (hàng đợi đơn chưa xử lý)
create index orders_new_idx on orders (created_at) where status = 'NEW';

-- Covering: thêm cột vào lá để index-only scan, khỏi đọc heap
create index orders_customer_cov_idx on orders (customer_id, created_at desc) include (status, total);

-- Expression: query phải dùng đúng biểu thức đó
create index customers_email_lower_idx on customers (lower(email));
-- query: where lower(email) = lower($1)

-- GIN cho jsonb (@>, ?)
create index orders_metadata_gin on orders using gin (metadata jsonb_path_ops);

-- GIN trigram cho LIKE '%abc%'
create extension if not exists pg_trgm;
create index customers_name_trgm on customers using gin (full_name gin_trgm_ops);

-- BRIN: bảng log cực lớn, dữ liệu chèn theo thời gian; index siêu nhỏ
create index events_created_brin on events using brin (created_at);
```

| Loại | Hợp với |
|---|---|
| B-tree | `=`, `<`, `>`, `between`, `order by`, `like 'abc%'` (với `text_pattern_ops` hoặc collation C) |
| Hash | Chỉ `=`; hiếm khi hơn B-tree |
| GIN | `jsonb`, array, full-text, trigram |
| GiST | Hình học, range, exclusion constraint, kNN |
| BRIN | Bảng rất lớn có cột tương quan với vị trí vật lý (thời gian) |
| HNSW/IVFFlat (`pgvector`) | Tìm kiếm vector gần đúng |

## 5.4 Khi nào index **không** được dùng

| Nguyên nhân | Ví dụ | Sửa |
|---|---|---|
| Bọc cột trong hàm | `where date(created_at) = '2026-01-01'` | Viết thành khoảng: `created_at >= '2026-01-01' and created_at < '2026-01-02'` |
| Ép kiểu ngầm | So `bigint` với `numeric`, `text` với `varchar` lệch collation | Đúng kiểu tham số |
| `LIKE '%abc'` | Wildcard đầu | Trigram GIN |
| `OR` giữa cột khác nhau | `where a = 1 or b = 2` | 2 index (bitmap OR) hoặc `UNION ALL` |
| Selectivity thấp | `where status = 'PAID'` mà 90% là PAID | Seq scan đúng là nhanh hơn |
| Thống kê cũ | Bảng vừa nạp 10 triệu row | `ANALYZE orders;` |
| Tham số generic | Prepared statement sau 5 lần chuyển sang generic plan | `plan_cache_mode`, xem [6.6](#66-generic-plan-và-prepared-statement) |

## 5.5 Tạo index trên production

```sql
create index concurrently orders_customer_idx on orders (customer_id);
```

- Không có `concurrently` → khoá chặn **ghi** vào bảng suốt thời gian build.
- `concurrently` không chạy được trong transaction block.
- Nếu thất bại để lại index `INVALID` → `drop index concurrently ...` rồi tạo lại.

```sql
select indexrelid::regclass, indisvalid from pg_index where not indisvalid;
```

## 5.6 Dọn index thừa

```sql
-- Index chưa từng được scan kể từ lần reset thống kê
select s.relname as table, s.indexrelname as index, pg_size_pretty(pg_relation_size(s.indexrelid)) as size, s.idx_scan
from pg_stat_user_indexes s
join pg_index i on i.indexrelid = s.indexrelid
where s.idx_scan = 0 and not i.indisunique and not i.indisprimary
order by pg_relation_size(s.indexrelid) desc;
```

> **Bẫy:** thống kê chỉ trên node hiện tại. Index không dùng trên primary có thể đang phục vụ query đọc trên **replica**. Kiểm tra cả replica trước khi xoá.

---

# 6. Đọc EXPLAIN

## 6.1 Lệnh

```sql
explain select ...;                                  -- chỉ kế hoạch, không chạy
explain (analyze, buffers) select ...;               -- chạy thật, đo thời gian và page
explain (analyze, buffers, format text, settings) select ...;
```

> **Bẫy:** `explain analyze` **chạy thật**. Với `UPDATE/DELETE` hãy bọc: `begin; explain analyze delete ...; rollback;`

## 6.2 Đọc từ trong ra ngoài, từ dưới lên

```text
Limit  (cost=0.43..8.95 rows=20 width=48) (actual time=0.031..0.110 rows=20 loops=1)
  Buffers: shared hit=24
  ->  Index Scan using orders_customer_cov_idx on orders  (cost=0.43..4251.10 rows=9980 width=48)
                                                          (actual time=0.030..0.105 rows=20 loops=1)
        Index Cond: (customer_id = 42)
        Buffers: shared hit=24
Planning Time: 0.15 ms
Execution Time: 0.13 ms
```

| Thành phần | Nghĩa |
|---|---|
| `cost=a..b` | Chi phí ước lượng (đơn vị tương đối): khởi động..tổng |
| `rows=` (trong cost) | Số row **ước lượng** |
| `actual time=a..b` | ms thật cho mỗi vòng lặp |
| `rows=` (trong actual) | Số row **thật** |
| `loops` | Node chạy bao nhiêu lần (nhân thời gian với loops) |
| `Buffers: shared hit` | Page đọc từ shared_buffers (RAM) |
| `shared read` | Page phải đọc từ OS/disk |
| `Rows Removed by Filter` | Đọc lên rồi bỏ đi — dấu hiệu thiếu index phù hợp |

> **Mẹo quan trọng nhất:** so **rows ước lượng** với **rows thật**. Lệch 10–100 lần → planner đang đoán sai → kế hoạch sai. Thường do thống kê cũ hoặc các cột tương quan với nhau.

## 6.3 Các node quét

| Node | Khi nào | Dấu hiệu xấu |
|---|---|---|
| `Seq Scan` | Đọc cả bảng | Bảng lớn + lọc ra rất ít row |
| `Index Scan` | Tìm trong index rồi đọc heap | `loops` lớn × nhiều row |
| `Index Only Scan` | Đủ cột ngay trong index | `Heap Fetches` cao → cần VACUUM để cập nhật visibility map |
| `Bitmap Heap Scan` | Nhiều row, gom vị trí rồi đọc heap theo thứ tự | `Recheck` + `lossy` → `work_mem` nhỏ |

## 6.4 Các kiểu join

| Join | Cơ chế | Tốt khi |
|---|---|---|
| Nested Loop | Với mỗi row ngoài, tìm bên trong (thường bằng index) | Bên ngoài ít row |
| Hash Join | Băm bảng nhỏ vào RAM, quét bảng lớn | Hai bên đều nhiều row, so `=` |
| Merge Join | Hai bên đã sắp xếp, đi song song | Cả hai có index theo khoá join |

> **Bẫy kinh điển:** planner ước lượng bên ngoài 1 row → chọn Nested Loop; thực tế 100.000 row → 100.000 lần index scan. Trong `EXPLAIN ANALYZE` sẽ thấy `rows=1` ước lượng nhưng `actual rows=100000`, và `loops=100000` ở node bên trong.

## 6.5 Sort, Hash và work_mem

```text
Sort Method: external merge  Disk: 102400kB     <- tràn ra disk
Sort Method: quicksort  Memory: 2048kB          <- trong RAM, tốt
Hash ... Batches: 16                             <- hash tràn, chia lô
```

Tăng `work_mem` **cho riêng session/query** thay vì toàn cục:

```sql
set local work_mem = '256MB';   -- chỉ trong transaction hiện tại
```

> **Bẫy:** `work_mem` là **cho mỗi node sort/hash, mỗi connection** (và mỗi worker song song). 200 connection × 3 node × 256MB = 150GB. Đừng đặt `work_mem` lớn trong `postgresql.conf`.

## 6.6 Generic plan và prepared statement

JDBC driver Postgres dùng server-side prepared statement sau `prepareThreshold` lần (mặc định 5). Postgres sau 5 lần thực thi có thể chuyển sang **generic plan** (không nhìn giá trị tham số cụ thể).

Hệ quả: `where status = $1` — với `'NEW'` (hiếm) nên dùng index, với `'PAID'` (phổ biến) nên seq scan. Generic plan chọn một kế hoạch cho tất cả → có lúc chậm bất thường.

```sql
-- Thử trên session để chẩn đoán
set plan_cache_mode = force_custom_plan;
```

## 6.7 Quy trình tối ưu một query chậm

```text
1. Lấy query thật + tham số thật (pg_stat_statements, log slow query, auto_explain)
2. EXPLAIN (ANALYZE, BUFFERS) trên dữ liệu gần giống production
3. Tìm node tốn thời gian nhất (actual time × loops)
4. So ước lượng vs thật -> ANALYZE / extended statistics nếu lệch
5. Tìm "Rows Removed by Filter" lớn -> thiếu index hoặc index sai thứ tự cột
6. Sửa MỘT thứ -> đo lại -> ghi lại kết quả
```

Extended statistics khi các cột tương quan (ví dụ `city` và `district`):

```sql
create statistics addr_stats (dependencies, ndistinct) on city, district from addresses;
analyze addresses;
```

> **Công cụ:** dán output vào `explain.dalibo.com` hoặc `explain.depesz.com` để xem dạng cây có tô màu. Lưu ý không dán query chứa dữ liệu nhạy cảm lên dịch vụ công cộng.

---

# 7. MVCC, transaction và lock

> Phần isolation level và anomaly đã có ở `java-advanced-backend-guide.md` Chương 7.3. Ở đây đi vào cơ chế Postgres và các tình huống vận hành.

## 7.1 MVCC trong Postgres

Mỗi row (tuple) có hai trường ẩn: `xmin` (transaction tạo ra nó) và `xmax` (transaction xoá/cập nhật nó).

```text
UPDATE orders SET status='PAID' WHERE id=1;

Trước:  tuple v1  xmin=100  xmax=0      status=NEW
Sau:    tuple v1  xmin=100  xmax=205    status=NEW     <- "chết" với ai bắt đầu sau 205 commit
        tuple v2  xmin=205  xmax=0      status=PAID    <- phiên bản mới
```

Hệ quả thực tế:

- **Đọc không chặn ghi, ghi không chặn đọc.**
- `UPDATE` = `INSERT` bản mới + đánh dấu bản cũ chết → bảng update nhiều sẽ phình nếu VACUUM không theo kịp.
- `UPDATE` một cột cũng ghi lại cả row (và cập nhật mọi index, trừ khi được **HOT update** — cột thay đổi không nằm trong index nào và page còn chỗ trống).

> **Production:** bảng update rất nhiều (counter, trạng thái) → đặt `fillfactor = 80–90` để chừa chỗ cho HOT update và tránh index cột hay đổi.

## 7.2 Các loại lock hay gặp

| Lệnh | Lock trên bảng | Chặn |
|---|---|---|
| `SELECT` | `ACCESS SHARE` | Chỉ chặn `ACCESS EXCLUSIVE` |
| `INSERT/UPDATE/DELETE` | `ROW EXCLUSIVE` | DDL nặng |
| `CREATE INDEX` | `SHARE` | Mọi ghi |
| `CREATE INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE` | DDL khác, VACUUM |
| `ALTER TABLE` (đa số) | `ACCESS EXCLUSIVE` | **Mọi thứ, kể cả SELECT** |
| `VACUUM` (thường) | `SHARE UPDATE EXCLUSIVE` | DDL |
| `VACUUM FULL` | `ACCESS EXCLUSIVE` | Mọi thứ |

Row lock:

```sql
select * from orders where id = 1 for update;            -- khoá để sửa
select * from orders where id = 1 for no key update;     -- nhẹ hơn, không chặn insert FK con
select * from orders where id = 1 for share;             -- khoá đọc
select * from orders where id = 1 for update nowait;     -- không chờ, lỗi ngay
```

## 7.3 Lock queue — vì sao một `ALTER TABLE` nhỏ làm sập cả hệ thống

```text
T1: SELECT dài 5 phút trên orders           -> giữ ACCESS SHARE
T2: ALTER TABLE orders ADD COLUMN x int     -> cần ACCESS EXCLUSIVE, XẾP HÀNG chờ T1
T3..T1000: SELECT * FROM orders             -> xếp hàng SAU T2 (không được chen lên)

=> Mọi query vào orders đứng im 5 phút. Pool cạn. API timeout hàng loạt.
```

Phòng tránh — **luôn** đặt `lock_timeout` trước DDL:

```sql
set lock_timeout = '3s';
set statement_timeout = '15min';
alter table orders add column note text;
-- nếu không lấy được lock trong 3s -> lỗi, thử lại sau, không làm tắc hàng đợi
```

## 7.4 Deadlock

```text
T1: lock row A  ------> chờ row B
T2: lock row B  ------> chờ row A
Postgres phát hiện sau deadlock_timeout (1s), huỷ một trong hai: ERROR 40P01
```

Phòng tránh:

- Luôn lock theo **cùng thứ tự** (ví dụ sắp xếp theo id): `select ... where id in (...) order by id for update`.
- Transaction ngắn.
- Retry ở app khi gặp `40P01` hoặc `40001`.

## 7.5 Hàng đợi công việc bằng `SKIP LOCKED`

```sql
-- Mỗi worker lấy 10 job chưa ai lấy, không chờ nhau
with next as (
  select id from jobs
  where status = 'PENDING' and run_at <= now()
  order by run_at
  limit 10
  for update skip locked
)
update jobs j set status = 'RUNNING', locked_at = now(), attempts = attempts + 1
from next where j.id = next.id
returning j.*;
```

Đủ tốt cho hàng nghìn job/giây và đi chung transaction với dữ liệu nghiệp vụ — nền tảng của **Transactional Outbox** (xem BE guide Chương 8).

## 7.6 Advisory lock

Lock theo số tuỳ ý, không gắn với row — dùng để đảm bảo chỉ một instance chạy cron job:

```sql
select pg_try_advisory_lock(42);        -- true: được chạy; false: instance khác đang chạy
select pg_advisory_unlock(42);
select pg_try_advisory_xact_lock(42);   -- tự nhả khi transaction kết thúc
```

> **Bẫy:** advisory lock cấp session + connection pool → lock "dính" vào connection được trả về pool. Ưu tiên `_xact_` hoặc dùng ShedLock.

## 7.7 Transaction dài là kẻ thù

Một transaction mở lâu (kể cả chỉ `SELECT` và đang `idle in transaction`):

- Giữ lock → chặn DDL → gây lock queue.
- Giữ snapshot cũ → **VACUUM không dọn được** row chết ở toàn cluster → bloat.
- Giữ connection khỏi pool.

```sql
alter database shop set idle_in_transaction_session_timeout = '60s';
alter role app set statement_timeout = '30s';
```

> **Bẫy Spring:** gọi HTTP sang service khác bên trong method `@Transactional` → transaction mở suốt thời gian chờ mạng. Gọi ngoài transaction hoặc tách method.

---

# 8. VACUUM, bloat và XID wraparound

## 8.1 VACUUM làm gì?

| Việc | Vì sao cần |
|---|---|
| Đánh dấu chỗ của row chết là tái sử dụng được | Bảng không phình vô hạn |
| Cập nhật visibility map | Index-only scan không phải đọc heap |
| Cập nhật free space map | Insert tìm chỗ trống |
| "Freeze" row cũ | Tránh XID wraparound |
| `ANALYZE` (autovacuum làm luôn) | Planner có thống kê mới |

`VACUUM` thường **không trả dung lượng về OS** (trừ trang trống ở cuối file); nó cho phép tái sử dụng. `VACUUM FULL` viết lại bảng và trả dung lượng nhưng **khoá toàn bộ bảng** → dùng `pg_repack` trên production.

## 8.2 Autovacuum

Bảng được vacuum khi số row chết > `autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × số row` (mặc định 50 + 20%).

Bảng 100 triệu row → phải có 20 triệu row chết mới vacuum → quá trễ. Chỉnh riêng cho bảng lớn:

```sql
alter table orders set (
  autovacuum_vacuum_scale_factor = 0.02,
  autovacuum_analyze_scale_factor = 0.01,
  autovacuum_vacuum_cost_limit = 2000
);
```

Theo dõi:

```sql
select relname, n_live_tup, n_dead_tup,
       round(n_dead_tup * 100.0 / nullif(n_live_tup + n_dead_tup, 0), 1) as dead_pct,
       last_autovacuum, last_autoanalyze
from pg_stat_user_tables
order by n_dead_tup desc
limit 20;
```

> **Bẫy:** "autovacuum ăn CPU/IO, tắt nó đi" — **không bao giờ**. Tắt autovacuum là con đường ngắn nhất tới bloat và wraparound. Nếu nó tốn tài nguyên, nghĩa là có nhiều việc cần làm.

## 8.3 XID wraparound

Transaction ID là số 32-bit (~4 tỉ). Postgres phải "freeze" row cũ trước khi bộ đếm quay vòng. Nếu không kịp, DB **từ chối ghi** để bảo vệ dữ liệu.

```sql
select datname, age(datfrozenxid) as xid_age,
       round(age(datfrozenxid) * 100.0 / 2000000000, 1) as pct_to_limit
from pg_database order by 2 desc;
```

> **Production:** cảnh báo khi `xid_age` > 500 triệu; khẩn cấp > 1 tỉ. Nguyên nhân thường gặp: transaction treo lâu, replication slot bỏ quên, prepared transaction mồ côi (`pg_prepared_xacts`).

## 8.4 Thứ chặn VACUUM

```sql
-- Transaction cũ nhất đang mở
select pid, usename, state, xact_start, now() - xact_start as age, left(query, 80)
from pg_stat_activity
where xact_start is not null
order by xact_start limit 5;

-- Replication slot giữ WAL / xmin
select slot_name, active, xmin, catalog_xmin,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) as retained_wal
from pg_replication_slots;
```

Replication slot không ai dùng (ví dụ connector CDC Debezium đã bị xoá) giữ WAL mãi → **đầy disk**. Đặt `max_slot_wal_keep_size` để giới hạn.

---

# 9. Migration không downtime

## 9.1 Công cụ

| | Flyway | Liquibase |
|---|---|---|
| Định dạng | SQL thuần (`V1__init.sql`) | XML/YAML/SQL changelog |
| Rollback | Bản trả phí có "undo"; thực tế viết migration tiến mới | Có `rollback` block |
| Độ đơn giản | Rất đơn giản | Nhiều tính năng hơn |

Với Spring Boot:

```xml
<!-- Spring Boot 4.x -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-flyway</artifactId>
</dependency>
<!-- Flyway 10+ cần module riêng cho Postgres -->
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

Với Spring Boot 3.x dùng `flyway-core` + `flyway-database-postgresql`.

```text
src/main/resources/db/migration/
  V1__create_customers.sql
  V2__create_orders.sql
  V3__add_orders_metadata.sql
  R__views.sql                  <- repeatable: chạy lại khi nội dung đổi
```

Quy tắc vàng:

1. **Không bao giờ sửa** migration đã chạy ở môi trường chung — viết migration mới.
2. Mỗi migration nhỏ, làm một việc.
3. Migration chạy được trên dữ liệu thật — test với bản snapshot production đã ẩn danh.
4. App phiên bản N và N+1 **phải cùng chạy được** với schema mới (rolling update chạy song song cả hai).

## 9.2 Chạy migration ở đâu?

| Cách | Ưu | Nhược |
|---|---|---|
| App tự chạy khi khởi động | Đơn giản | Nhiều pod cùng khởi động (Flyway có lock nên an toàn nhưng chậm); migration lâu → startup probe fail |
| K8s Job / init container riêng trước khi deploy | Tách bạch, có log riêng | Thêm bước trong pipeline |
| Bước CI/CD (`flyway migrate`) | Kiểm soát chặt | Cần quyền mạng từ CI tới DB |

> **Production:** app chạy bằng user **không có quyền DDL**; migration chạy bằng user riêng có quyền DDL. Xem [17.2](#172-role-và-quyền-tối-thiểu).

## 9.3 Expand / Contract

Đổi tên cột `full_name` → `display_name` mà không downtime:

```text
Phase 1  EXPAND     V10: add column display_name
Phase 2  DUAL WRITE App v2: ghi cả hai cột, đọc full_name
Phase 3  BACKFILL   Job: update theo lô display_name = full_name
Phase 4  SWITCH     App v3: đọc/ghi display_name
Phase 5  CONTRACT   V11 (deploy sau khi v2 không còn chạy): drop column full_name
```

Không bao giờ gộp "đổi schema phá vỡ tương thích" và "deploy code mới" vào cùng một bước.

## 9.4 DDL an toàn và nguy hiểm

| Thao tác | An toàn? | Làm đúng |
|---|---|---|
| `ADD COLUMN` nullable | An toàn | — |
| `ADD COLUMN ... DEFAULT <hằng số>` | An toàn (PG 11+, không rewrite) | Default volatile như `gen_random_uuid()` thì rewrite cả bảng |
| `ADD COLUMN ... NOT NULL DEFAULT x` | An toàn (PG 11+) | — |
| `SET NOT NULL` trên cột có sẵn | Quét cả bảng dưới `ACCESS EXCLUSIVE` | Thêm `CHECK (col is not null) NOT VALID` → `VALIDATE CONSTRAINT` → `SET NOT NULL` (PG 12+ bỏ qua quét) → drop check |
| `ADD FOREIGN KEY` | Quét + lock | `NOT VALID` rồi `VALIDATE CONSTRAINT` ở migration sau |
| `ADD CHECK` | Quét + lock | `NOT VALID` rồi `VALIDATE` |
| `CREATE INDEX` | Chặn ghi | `CONCURRENTLY` |
| `ALTER COLUMN TYPE` | Thường rewrite cả bảng | Thêm cột mới + backfill + đổi (expand/contract). Ngoại lệ an toàn: tăng `varchar(n)`, `varchar` → `text` |
| `RENAME COLUMN` | Nhanh nhưng phá code cũ | Expand/contract |
| `DROP COLUMN` | Nhanh, nhưng code cũ còn `SELECT` cột đó sẽ lỗi | Xoá khỏi code trước, drop sau |
| `UPDATE` cả bảng để backfill | Transaction khổng lồ, bloat, lag replica | Theo lô 1.000–10.000 row, commit từng lô |

Ví dụ thêm FK an toàn:

```sql
-- V20__orders_coupon_fk.sql
set lock_timeout = '3s';
alter table orders add constraint orders_coupon_fk
  foreign key (coupon_id) references coupons(id) not valid;

-- V21__validate_orders_coupon_fk.sql
alter table orders validate constraint orders_coupon_fk;   -- chỉ cần SHARE UPDATE EXCLUSIVE
```

Index concurrently trong Flyway — không được chạy trong transaction, khai báo bằng file cấu hình đi kèm script:

```text
db/migration/V22__orders_status_idx.sql
db/migration/V22__orders_status_idx.sql.conf     <- nội dung: executeInTransaction=false
```

```sql
-- V22__orders_status_idx.sql
create index concurrently if not exists orders_status_idx on orders (status) where status = 'NEW';
```

Backfill theo lô:

```sql
-- chạy lặp từ job/script cho tới khi 0 row
with batch as (
  select id from customers
  where display_name is null
  limit 5000
  for update skip locked
)
update customers c set display_name = c.full_name
from batch where c.id = batch.id;
```

## 9.5 Lint migration trong CI

- **squawk** — lint SQL migration cho Postgres, bắt các thao tác gây lock (thiếu `concurrently`, thêm `NOT NULL`, đổi kiểu…).
- Chạy `flyway migrate` trên Postgres trong Testcontainers ở CI để chắc migration chạy được từ đầu.

---

# 10. Kết nối từ Spring Boot

## 10.1 Cấu hình tối thiểu

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/${DB_NAME:shop}?ApplicationName=order-service
    username: ${DB_USER:shop}
    password: ${DB_PASSWORD:shop}
    hikari:
      maximum-pool-size: 10
      connection-timeout: 3000
      max-lifetime: 1800000
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate        # KHÔNG dùng update/create trên môi trường chung; để Flyway lo schema
    properties:
      hibernate.jdbc.time_zone: UTC
      hibernate.jdbc.batch_size: 50
      hibernate.order_inserts: true
      hibernate.order_updates: true
```

`ApplicationName` hiện ra ở cột `application_name` trong `pg_stat_activity` → biết ngay connection nào của service nào.

> **Bẫy:** `spring.jpa.open-in-view` mặc định `true` → connection giữ suốt request kể cả lúc render JSON. Tắt nó.

## 10.2 Chọn cách truy cập dữ liệu

| Cách | Hợp khi | Lưu ý |
|---|---|---|
| Spring Data JPA / Hibernate | CRUD domain phong phú, aggregate rõ ràng | N+1, dirty checking, lazy loading — xem deep-dive Chương 13 |
| `JdbcClient` (Spring 6.1+) | Query đơn giản, muốn kiểm soát SQL | Tự map |
| jOOQ | Query phức tạp, type-safe SQL | Cần bước codegen |
| MyBatis | SQL trong XML/annotation | |
| Spring Data JDBC | Aggregate đơn giản, không cần lazy/proxy | Ít "ma thuật" hơn JPA |

Thường kết hợp: JPA cho ghi theo aggregate, `JdbcClient`/jOOQ cho query đọc/báo cáo.

```java
record OrderSummary(long id, String status, BigDecimal total, Instant createdAt) {}

List<OrderSummary> recent(long customerId, int limit) {
  return jdbc.sql("""
        select id, status, total, created_at
        from orders where customer_id = :cid
        order by created_at desc limit :limit
        """)
      .param("cid", customerId)
      .param("limit", limit)
      .query(OrderSummary.class)
      .list();
}
```

## 10.3 Read replica routing

```java
@Transactional(readOnly = true)
public Page<OrderSummary> search(...) { ... }
```

Dùng `AbstractRoutingDataSource` + `LazyConnectionDataSourceProxy`, định tuyến theo `TransactionSynchronizationManager.isCurrentTransactionReadOnly()` sang datasource replica.

> **Bẫy:** đọc từ replica ngay sau khi ghi vào primary → không thấy dữ liệu vừa ghi (replication lag). Các luồng "ghi xong hiển thị ngay" phải đọc từ primary.

## 10.4 Test với database thật

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryIT {

  @Container
  @ServiceConnection
  static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:18");

  @Autowired OrderRepository repo;

  @Test
  void savesOrder() { ... }
}
```

- `@ServiceConnection` (Boot 3.1+) tự đặt URL/user/password.
- Flyway chạy migration lên container → test luôn khớp schema thật.
- **Không** dùng H2 để test thay Postgres: khác dialect, khác hành vi lock, khác kiểu dữ liệu → test xanh, production đỏ.
- Dùng cùng major version với production.

---

# 11. Connection pooling và PgBouncer

## 11.1 Vì sao Postgres cần pooler?

Mỗi connection = một **process** (~5–10MB RAM + chi phí fork/context switch). Postgres vận hành tốt với vài trăm connection hoạt động, không phải hàng nghìn.

```text
30 pod × Hikari 20 = 600 connection   -> quá nhiều cho một Postgres 8 vCPU

30 pod × Hikari 20 ---> PgBouncer (transaction mode) ---> 50 connection thật tới Postgres
```

## 11.2 Các chế độ PgBouncer

| Mode | Connection thật được trả lại khi | Dùng được |
|---|---|---|
| `session` | Client ngắt kết nối | Mọi tính năng, nhưng không tiết kiệm nhiều |
| `transaction` | Transaction kết thúc | **Phổ biến nhất**; không dùng được tính năng gắn với session |
| `statement` | Mỗi câu lệnh | Hiếm, chỉ autocommit |

Ở `transaction` mode **không** dùng được: `SET` cấp session, advisory lock cấp session, `LISTEN/NOTIFY`, temp table giữa các transaction. Prepared statement được hỗ trợ từ PgBouncer 1.21 khi đặt `max_prepared_statements > 0`.

```ini
; pgbouncer.ini (rút gọn)
[databases]
shop = host=postgres port=5432 dbname=shop

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
pool_mode = transaction
max_client_conn = 2000
default_pool_size = 40
max_prepared_statements = 200
server_idle_timeout = 600
```

> **Bẫy:** đặt pooler rồi nhưng `default_pool_size` × số database/user vẫn vượt `max_connections`. Luôn tính: tổng connection thật = Σ pool_size theo (db, user) + kết nối admin/replication/monitoring.

## 11.3 Sizing nhanh

```text
max_connections của Postgres  >=  (pool thật cho app) + 10-20 (admin, monitoring, replication, migration)
Hikari mỗi pod                 =  nhỏ (5-15); tăng pod chứ đừng tăng pool
Cảnh báo                       :  hikaricp_connections_pending > 0 kéo dài
```

---

# 12. Cấu hình và tuning

## 12.1 Các tham số quan trọng

Giả sử máy 8 vCPU, 32GB RAM, SSD, chỉ chạy Postgres:

| Tham số | Gợi ý | Ý nghĩa |
|---|---|---|
| `shared_buffers` | 8GB (~25% RAM) | Cache page của Postgres |
| `effective_cache_size` | 24GB (~75% RAM) | Gợi ý cho planner về tổng cache (kể cả OS); không cấp phát |
| `work_mem` | 16–64MB | Mỗi node sort/hash; xem [6.5](#65-sort-hash-và-work_mem) |
| `maintenance_work_mem` | 1–2GB | VACUUM, CREATE INDEX |
| `random_page_cost` | 1.1 | SSD; mặc định 4 dành cho HDD khiến planner né index |
| `effective_io_concurrency` | 200 | SSD |
| `max_wal_size` | 4–16GB | Checkpoint thưa hơn, ít IO đột biến |
| `checkpoint_completion_target` | 0.9 | Rải IO checkpoint |
| `max_connections` | 100–300 | Thấp + pooler |
| `wal_compression` | `zstd` hoặc `lz4` | Giảm WAL |
| `jit` | `off` cho OLTP | JIT hay làm query ngắn chậm hơn |

Postgres 18 có I/O bất đồng bộ (`io_method`, mặc định `worker`) cải thiện seq scan, bitmap heap scan và VACUUM khi đọc từ storage.

Timeout an toàn (đặt theo role/database thay vì toàn cục):

```sql
alter role app set statement_timeout = '30s';
alter role app set lock_timeout = '5s';
alter role app set idle_in_transaction_session_timeout = '60s';
alter role reporting set statement_timeout = '10min';
```

> **Quy tắc:** dùng `pgtune` làm điểm xuất phát, rồi chỉnh theo số đo. Đừng copy cấu hình từ blog cho máy khác cấu hình.

## 12.2 Cách đổi cấu hình

```sql
show shared_buffers;
select name, setting, unit, context, source from pg_settings where name like '%vacuum%';
alter system set random_page_cost = 1.1;   -- ghi vào postgresql.auto.conf
select pg_reload_conf();                   -- áp dụng cho tham số context = 'sighup'/'user'
```

Cột `context = 'postmaster'` (ví dụ `shared_buffers`, `max_connections`) → cần **restart**.

## 12.3 Upgrade major version

| Cách | Downtime | Ghi chú |
|---|---|---|
| `pg_dump` / `pg_restore` | Lâu (tỉ lệ với dữ liệu) | Đơn giản, hợp DB nhỏ |
| `pg_upgrade --link` | Vài phút | Cần cùng máy/volume; Postgres 18 giữ được thống kê planner qua upgrade |
| Logical replication sang cụm mới | Vài giây (switchover) | Phức tạp nhất; sequence và DDL không được replicate tự động |
| Managed (RDS blue/green…) | Ngắn | Vẫn phải test app với version mới |

> **Production:** sau upgrade chạy `ANALYZE` (hoặc `vacuumdb --analyze-in-stages`) nếu thống kê không được giữ lại — planner không có thống kê sẽ chọn kế hoạch rất tệ.

---

# 13. Backup và restore

## 13.1 Ba loại backup

| Loại | Công cụ | Khôi phục được | Hợp khi |
|---|---|---|---|
| Logical | `pg_dump`, `pg_dumpall` | Tới thời điểm dump | DB nhỏ, chuyển dữ liệu, xuất một bảng |
| Physical (base backup) | `pg_basebackup`, pgBackRest, Barman | Tới thời điểm backup | DB lớn |
| Physical + WAL archive | pgBackRest/Barman/WAL-G + WAL liên tục | **Bất kỳ thời điểm nào** (PITR) | Production |

```bash
# Logical: định dạng custom, nén, restore song song được
pg_dump -h db -U shop -Fc -Z zstd:3 -f shop.dump shop
pg_restore -h db2 -U shop -d shop_restore -j 4 --no-owner shop.dump

# Chỉ schema
pg_dump -s shop > schema.sql

# Một bảng
pg_dump -t orders -Fc shop > orders.dump
```

Postgres 17+ có **incremental backup**: `pg_basebackup --incremental=<manifest>` và `pg_combinebackup` để ghép.

## 13.2 PITR — khôi phục về đúng 10:41:59

```text
Base backup chủ nhật 02:00
   + WAL liên tục từ 02:00 tới nay
   = dựng lại DB ở bất kỳ thời điểm nào từ chủ nhật tới giờ

Ai đó chạy "DELETE FROM orders" không có WHERE lúc 10:42
   -> restore base backup + replay WAL tới 10:41:59 lên máy MỚI
   -> copy dữ liệu cần thiết về production
```

Ví dụ cấu hình pgBackRest rút gọn:

```ini
[global]
repo1-type=s3
repo1-s3-bucket=shop-pg-backup
repo1-path=/pgbackrest
repo1-retention-full=4
repo1-cipher-type=aes-256-cbc
compress-type=zst

[shop]
pg1-path=/var/lib/postgresql/18/main
```

```text
# postgresql.conf
archive_mode = on
archive_command = 'pgbackrest --stanza=shop archive-push %p'
```

## 13.3 RPO, RTO và lịch backup

| Yêu cầu | Giải pháp |
|---|---|
| RPO 24h, RTO vài giờ | `pg_dump` hằng đêm lên object storage |
| RPO vài phút | Base backup + WAL archive |
| RPO ≈ 0 | Thêm synchronous replica |
| RTO vài phút | Replica sẵn sàng + failover tự động |

> **Quy tắc vàng: backup chưa từng restore thử = không có backup.** Tự động hoá restore định kỳ (hằng tuần) lên môi trường tạm, chạy vài query kiểm tra số row, đo thời gian restore (đó chính là RTO thật).

Checklist:

- [ ] Backup lưu **ngoài** cụm/region chạy DB.
- [ ] Mã hoá backup; khoá lưu tách biệt.
- [ ] Object storage bật versioning/object lock (chống ransomware xoá backup).
- [ ] Cảnh báo khi backup/WAL archive thất bại.
- [ ] Runbook restore viết sẵn, người trực đã từng làm.

---

# 14. Replication và High Availability

## 14.1 Streaming replication

```text
            WAL stream
Primary  ─────────────────>  Standby 1 (hot standby, đọc được)
   │
   └──────────────────────>  Standby 2
```

| Chế độ | Commit trả về khi | Mất dữ liệu khi primary chết | Latency ghi |
|---|---|---|---|
| Async (mặc định) | WAL ghi xong ở primary | Có thể mất vài giây gần nhất | Thấp |
| Sync (`synchronous_commit = on` + `synchronous_standby_names`) | Standby xác nhận đã ghi | Không | Cao hơn (thêm 1 RTT) |
| `remote_apply` | Standby đã áp dụng (đọc thấy ngay) | Không | Cao nhất |

```text
synchronous_standby_names = 'ANY 1 (standby1, standby2)'   -- quorum: 1 trong 2 xác nhận là đủ
```

> **Bẫy:** sync replication với đúng **một** standby → standby chết là primary **ngừng nhận commit**. Dùng quorum `ANY 1 (...)` với ít nhất 2 standby.

## 14.2 Theo dõi lag

```sql
-- Trên primary
select application_name, state, sync_state,
       write_lag, flush_lag, replay_lag,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) as bytes_behind
from pg_stat_replication;

-- Trên standby
select now() - pg_last_xact_replay_timestamp() as replay_delay;
```

## 14.3 Failover tự động

Postgres không tự failover. Công cụ phổ biến:

| Công cụ | Ghi chú |
|---|---|
| **Patroni** | Chuẩn de-facto trên VM; dùng etcd/Consul/K8s API để bầu leader |
| **CloudNativePG** | Operator Kubernetes, tự lo failover, backup, rolling update |
| Managed (RDS Multi-AZ, Cloud SQL HA) | Có sẵn |

Điểm cần nghĩ tới khi failover:

- **Split brain:** primary cũ vẫn nhận ghi sau khi primary mới lên → dùng fencing, leader lease.
- **Client phải biết primary mới ở đâu:** DNS/Service K8s trỏ về leader, hoặc JDBC multi-host `jdbc:postgresql://db1,db2/shop?targetServerType=primary`.
- Connection cũ bị đứt → app phải retry an toàn (idempotency).

## 14.4 Logical replication

Replicate **theo bảng**, ở dạng thay đổi logic (insert/update/delete), giữa các major version khác nhau.

```sql
-- Nguồn
create publication shop_pub for table orders, customers;
-- Đích
create subscription shop_sub connection 'host=old dbname=shop user=repl' publication shop_pub;
```

Dùng cho: upgrade major gần như không downtime, tách dữ liệu sang DB khác, CDC (Debezium đọc logical decoding để đẩy sang Kafka).

> **Bẫy:** logical replication **không** replicate DDL và giá trị sequence. Trước khi switchover phải đồng bộ sequence (`setval`) và áp dụng DDL ở cả hai bên.

---

# 15. Partitioning và scale

## 15.1 Khi nào cần partition?

- Bảng hàng trăm triệu – hàng tỉ row, truy vấn gần như luôn lọc theo thời gian/tenant.
- Cần **xoá dữ liệu cũ hàng loạt** nhanh (`DROP` partition thay vì `DELETE` hàng tỉ row).
- VACUUM/index của bảng khổng lồ quá chậm.

Không cần partition chỉ vì bảng "có vẻ lớn" — 50 triệu row với index tốt vẫn ổn.

## 15.2 Declarative partitioning

```sql
create table events (
  id          bigint generated always as identity,
  tenant_id   bigint not null,
  created_at  timestamptz not null,
  payload     jsonb not null,
  primary key (id, created_at)          -- PK/unique phải chứa partition key
) partition by range (created_at);

create table events_2026_12 partition of events
  for values from ('2026-12-01') to ('2027-01-01');
create table events_2027_01 partition of events
  for values from ('2027-01-01') to ('2027-02-01');

create index on events (tenant_id, created_at);   -- tự tạo trên mọi partition

-- Lưu trữ dữ liệu cũ
alter table events detach partition events_2025_01 concurrently;
drop table events_2025_01;     -- hoặc dump ra object storage trước
```

| Kiểu | Ví dụ |
|---|---|
| `RANGE` | Theo tháng |
| `LIST` | Theo region: `('VN')`, `('TH')` |
| `HASH` | Rải đều theo `tenant_id` |

Dùng extension **pg_partman** để tự tạo partition tương lai và dọn partition cũ.

> **Bẫy:** query không lọc theo partition key → quét **mọi** partition (không có partition pruning). Kiểm tra `EXPLAIN` có dòng `Subplans Removed`.

## 15.3 Các nấc scale

```text
1. Tối ưu query + index                   (rẻ nhất, hiệu quả nhất)
2. Connection pooling                      (PgBouncer)
3. Cache                                   (Redis, xem chương 19)
4. Scale dọc                               (CPU/RAM/IOPS lớn hơn)
5. Read replica                            (tách đọc)
6. Partitioning                            (bảng khổng lồ)
7. Tách database theo service/domain
8. Sharding                                (Citus, sharding ở app) - đắt, làm cuối cùng
```

---

# 16. Database trên Kubernetes

## 16.1 Có nên chạy Postgres trong K8s?

| Câu hỏi | Nếu "không" → dùng managed |
|---|---|
| Có storage class ổn định, snapshot được, IOPS đủ? | |
| Có người hiểu operator và Postgres để xử lý sự cố? | |
| Có backup ra ngoài cluster và đã thử restore? | |
| Chấp nhận nâng cấp K8s/node mà không ảnh hưởng DB? | |

Dev/staging/CI: chạy trong K8s rất tiện. Production: cân nhắc kỹ — operator trưởng thành (CloudNativePG) đã làm việc này khả thi, nhưng trách nhiệm vẫn thuộc về team.

## 16.2 Đừng tự viết StatefulSet cho Postgres production

`StatefulSet` + `PVC` (xem K8s guide Chương 7, 17) cho bạn một Pod có ổ đĩa ổn định — **không** cho bạn replication, failover, backup, PITR, upgrade. Dùng operator.

## 16.3 CloudNativePG — ví dụ

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: shop-db
  namespace: shop
spec:
  instances: 3                       # 1 primary + 2 standby, tự failover
  imageName: ghcr.io/cloudnative-pg/postgresql:18
  primaryUpdateStrategy: unsupervised

  storage:
    size: 50Gi
    storageClass: fast-ssd
  walStorage:
    size: 10Gi

  resources:
    requests: { cpu: "2", memory: 8Gi }
    limits:   { memory: 8Gi }

  postgresql:
    parameters:
      shared_buffers: 2GB
      max_connections: "200"
      random_page_cost: "1.1"

  bootstrap:
    initdb:
      database: shop
      owner: shop_app
      secret:
        name: shop-db-app            # Secret chứa username/password

  affinity:
    enablePodAntiAffinity: true      # mỗi instance một node
    topologyKey: kubernetes.io/hostname

  monitoring:
    enablePodMonitor: true
```

Operator tạo sẵn các Service:

| Service | Trỏ tới | Dùng cho |
|---|---|---|
| `shop-db-rw` | Primary | Ghi (app mặc định) |
| `shop-db-ro` | Chỉ standby | Đọc báo cáo |
| `shop-db-r` | Mọi instance | Đọc bất kỳ |

App kết nối: `jdbc:postgresql://shop-db-rw.shop.svc:5432/shop`.

Backup ra object storage: các bản CloudNativePG gần đây chuyển sang **plugin Barman Cloud** (CRD `ObjectStore` + `ScheduledBackup`) thay cho khối `spec.backup.barmanObjectStore` cũ — đọc tài liệu đúng phiên bản operator bạn cài.

```bash
kubectl cnpg status shop-db -n shop
kubectl cnpg psql shop-db -n shop
kubectl cnpg promote shop-db shop-db-2 -n shop     # switchover chủ động
```

## 16.4 Kết nối an toàn từ app

- Mật khẩu từ `Secret` (hoặc External Secrets / Vault), không nằm trong image hay Git.
- `NetworkPolicy`: chỉ pod `order-service` gọi được `shop-db` cổng 5432 (Lab ở K8s guide Chương 25).
- Readiness probe của app **không** nên fail khi DB chậm thoáng qua — nếu không mọi pod cùng rời Service và gây sập dây chuyền. Xem K8s guide Chương 15.

---

# 17. Security

## 17.1 Mạng và xác thực

- DB **không** có IP public. Chỉ truy cập qua mạng riêng, bastion, hoặc VPN.
- `pg_hba.conf` chỉ cho phép dải IP cần thiết, phương thức `scram-sha-256` (không dùng `md5`, `trust`).
- Bật TLS: client dùng `sslmode=verify-full` (kiểm tra cả chứng chỉ lẫn hostname).

```text
# pg_hba.conf
hostssl  shop  shop_app  10.0.0.0/16  scram-sha-256
```

## 17.2 Role và quyền tối thiểu

```sql
-- Owner sở hữu schema, chỉ migration dùng
create role shop_owner login password '...';
create schema shop authorization shop_owner;

-- App: chỉ DML
create role shop_app login password '...';
grant usage on schema shop to shop_app;
grant select, insert, update, delete on all tables in schema shop to shop_app;
grant usage, select on all sequences in schema shop to shop_app;
alter default privileges for role shop_owner in schema shop
  grant select, insert, update, delete on tables to shop_app;
alter default privileges for role shop_owner in schema shop
  grant usage, select on sequences to shop_app;

-- Báo cáo: chỉ đọc
create role shop_readonly login password '...';
grant usage on schema shop to shop_readonly;
grant select on all tables in schema shop to shop_readonly;

-- Không ai tạo object trong public (mặc định từ PG 15)
revoke create on schema public from public;
```

> **Bẫy:** quên `alter default privileges` → bảng tạo bởi migration sau không có quyền cho `shop_app` → app lỗi `permission denied` ngay sau deploy.

## 17.3 SQL injection

```java
// SAI
jdbc.sql("select * from orders where status = '" + status + "'");

// ĐÚNG: tham số
jdbc.sql("select * from orders where status = :s").param("s", status);
```

Tên cột/bảng **không** thể tham số hoá → khi cho người dùng chọn cột sắp xếp, ánh xạ qua whitelist:

```java
var column = switch (sort) {
  case "created" -> "created_at";
  case "total"   -> "total";
  default        -> throw new IllegalArgumentException("sort");
};
```

## 17.4 Row-Level Security

```sql
alter table orders enable row level security;

create policy tenant_isolation on orders
  using (tenant_id = current_setting('app.tenant_id')::bigint);

-- App đặt tenant cho mỗi transaction
set local app.tenant_id = '42';
```

> **Bẫy:** owner của bảng và superuser **bỏ qua** RLS (trừ khi `alter table ... force row level security`). App phải kết nối bằng role không sở hữu bảng. Với pooler transaction mode, dùng `set local` (theo transaction), không dùng `set` (theo session).

## 17.5 Dữ liệu nhạy cảm

- Mật khẩu người dùng: **hash** (bcrypt/argon2) ở app, không mã hoá hai chiều.
- PII (CCCD, số điện thoại): cân nhắc mã hoá cấp cột ở app (khoá trong KMS), che khi log.
- Không log câu SQL kèm giá trị tham số trên production.
- Môi trường dev/staging dùng dữ liệu **đã ẩn danh**, không copy thẳng production.
- Bật `pgaudit` khi cần audit trail cho yêu cầu tuân thủ.

---

# 18. Observability

## 18.1 pg_stat_statements — câu hỏi "query nào tốn nhất?"

```text
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
```

```sql
create extension if not exists pg_stat_statements;

-- Top 10 tốn tổng thời gian nhất
select round(total_exec_time::numeric / 1000, 1) as total_s,
       calls,
       round(mean_exec_time::numeric, 2) as mean_ms,
       rows,
       round(100 * total_exec_time / sum(total_exec_time) over (), 1) as pct,
       left(query, 120) as query
from pg_stat_statements
order by total_exec_time desc
limit 10;
```

> **Quy tắc:** tối ưu theo **tổng thời gian** (`total_exec_time`), không phải query chậm nhất. Query 2ms gọi 10 triệu lần/ngày quan trọng hơn query 5s gọi 3 lần.

## 18.2 Đang có chuyện gì ngay lúc này?

```sql
-- Query đang chạy, lâu nhất trước
select pid, usename, application_name, client_addr, state,
       wait_event_type, wait_event,
       now() - query_start as running_for,
       left(query, 100) as query
from pg_stat_activity
where state <> 'idle' and pid <> pg_backend_pid()
order by query_start;

-- Ai chặn ai
select blocked.pid as blocked_pid, left(blocked.query, 60) as blocked_query,
       blocking.pid as blocking_pid, left(blocking.query, 60) as blocking_query,
       now() - blocking.xact_start as blocking_xact_age
from pg_stat_activity blocked
join lateral unnest(pg_blocking_pids(blocked.pid)) as b(pid) on true
join pg_stat_activity blocking on blocking.pid = b.pid;

-- Huỷ query (nhẹ) / ngắt connection (mạnh)
select pg_cancel_backend(12345);
select pg_terminate_backend(12345);
```

`wait_event_type` cho biết đang chờ gì:

| Giá trị | Nghĩa |
|---|---|
| `NULL` + state `active` | Đang dùng CPU |
| `Lock` | Chờ lock |
| `LWLock` | Chờ cấu trúc nội bộ (thường do tải cao) |
| `IO` | Chờ disk |
| `Client` | Chờ client gửi/nhận (app chậm đọc kết quả) |
| `IPC` | Chờ process khác (parallel query, replication) |

## 18.3 Kích thước và cache hit

```sql
-- Bảng lớn nhất (bảng + index + toast)
select relname, pg_size_pretty(pg_total_relation_size(relid)) as total,
       pg_size_pretty(pg_relation_size(relid)) as table,
       pg_size_pretty(pg_indexes_size(relid)) as indexes
from pg_statio_user_tables order by pg_total_relation_size(relid) desc limit 10;

-- Cache hit ratio (OLTP nên > 99%)
select round(sum(blks_hit) * 100.0 / nullif(sum(blks_hit) + sum(blks_read), 0), 2) as hit_pct
from pg_stat_database;
```

## 18.4 Log slow query và auto_explain

```text
log_min_duration_statement = 500ms
log_lock_waits = on
log_temp_files = 0
log_autovacuum_min_duration = 1s
log_checkpoints = on

shared_preload_libraries = 'pg_stat_statements,auto_explain'
auto_explain.log_min_duration = '1s'
auto_explain.log_analyze = on
auto_explain.log_buffers = on
```

## 18.5 Metric cần có trên dashboard

| Metric | Cảnh báo khi |
|---|---|
| Connection đang dùng / `max_connections` | > 80% |
| `idle in transaction` lâu | > 1 phút |
| Replication lag | > vài giây (tuỳ SLO) |
| Tuổi XID | > 500 triệu |
| Dead tuples / bloat | Tăng liên tục |
| Disk còn trống | < 20% |
| WAL archive thất bại | > 0 |
| Deadlock | > 0 |
| Cache hit ratio | < 99% |
| Query p95/p99 (từ app: Micrometer) | Vượt SLO |
| `hikaricp_connections_pending` (app) | > 0 kéo dài |

Công cụ: `postgres_exporter` + Prometheus + Grafana, hoặc pgwatch, hoặc dashboard của dịch vụ managed (Performance Insights…).

---

# 19. Cache với Redis đi kèm database

> Redis internals xem deep-dive guide. Ở đây chỉ là quan hệ giữa cache và DB.

| Pattern | Đọc | Ghi | Rủi ro |
|---|---|---|---|
| Cache-aside | App đọc cache, miss → đọc DB → set cache | Ghi DB → **xoá** cache | Dữ liệu cũ trong khoảng ngắn |
| Read-through | Thư viện cache tự đọc DB | | |
| Write-through | | Ghi cache và DB đồng bộ | Chậm ghi |
| Write-behind | | Ghi cache, đẩy DB sau | Mất dữ liệu khi cache chết |

Quy tắc:

- Khi ghi: **ghi DB trước, xoá cache sau** (không "update cache") — tránh ghi đè bằng giá trị cũ khi hai request chạy đua.
- Luôn có TTL; thêm jitter để không hết hạn đồng loạt.
- Chống cache stampede: single-flight/lock khi rebuild key nóng.
- Cache là **tối ưu**, không phải nguồn sự thật: Redis chết, hệ thống phải chậm đi chứ không sai.
- Trước khi thêm cache, chắc chắn query đã được tối ưu ([Chương 6](#6-đọc-explain)).

---

# 20. Lab

Chuẩn bị:

```bash
docker run -d --name pglab -e POSTGRES_PASSWORD=lab -p 5433:5432 postgres:18 \
  -c shared_preload_libraries=pg_stat_statements
docker exec -it pglab psql -U postgres
```

## Lab 1 — Dữ liệu giả và index

```sql
create extension pg_stat_statements;

create table orders (
  id bigint generated always as identity primary key,
  customer_id bigint not null,
  status text not null,
  total numeric(12,2) not null,
  created_at timestamptz not null
);

insert into orders (customer_id, status, total, created_at)
select (random() * 100000)::bigint,
       (array['NEW','PAID','PAID','PAID','SHIPPED','CANCELLED'])[1 + floor(random()*6)::int],
       round((random() * 1000)::numeric, 2),
       now() - random() * interval '365 days'
from generate_series(1, 5000000);

analyze orders;
```

Bài tập:

1. `explain (analyze, buffers) select * from orders where customer_id = 42 order by created_at desc limit 10;` — ghi lại thời gian.
2. Tạo `index (customer_id)` → đo lại. Tạo `index (customer_id, created_at desc)` → đo lại. Giải thích khác biệt (có node Sort hay không).
3. Thêm `include (status, total)` và chỉ `select status, total` → có `Index Only Scan` không? `Heap Fetches` bao nhiêu? Chạy `vacuum orders;` rồi đo lại.
4. So sánh `where date(created_at) = current_date - 1` với cách viết theo khoảng.

## Lab 2 — Lock queue

Mở 3 terminal psql:

```sql
-- T1
begin; select count(*) from orders;     -- KHÔNG commit

-- T2
alter table orders add column note text; -- đứng chờ

-- T3
select * from orders where id = 1;       -- cũng đứng chờ! Vì sao?

-- T4: quan sát
select pid, state, wait_event_type, left(query,60), pg_blocking_pids(pid) from pg_stat_activity where datname = current_database();
```

Làm lại với `set lock_timeout = '2s';` trước lệnh `ALTER` ở T2 và quan sát T3.

## Lab 3 — Deadlock

```sql
-- T1                                   -- T2
begin;                                   begin;
update orders set total=1 where id=1;    update orders set total=2 where id=2;
update orders set total=1 where id=2;    update orders set total=2 where id=1;
```

Đọc thông báo lỗi; sửa bằng cách cả hai lock theo thứ tự id tăng dần.

## Lab 4 — Bloat và VACUUM

```sql
create table counters (id int primary key, n bigint);
insert into counters select g, 0 from generate_series(1, 1000) g;
select pg_size_pretty(pg_total_relation_size('counters'));

-- tắt autovacuum riêng bảng này để thấy rõ
alter table counters set (autovacuum_enabled = false);
update counters set n = n + 1;  -- lặp lại 50 lần (\watch hoặc script)
select n_dead_tup from pg_stat_user_tables where relname = 'counters';
select pg_size_pretty(pg_total_relation_size('counters'));

vacuum (verbose) counters;
alter table counters reset (autovacuum_enabled);
```

## Lab 5 — Migration an toàn

Trên bảng `orders` 5 triệu row, đo thời gian và lock của từng cách:

1. `alter table orders add column channel text default 'web';` (nhanh — vì sao?)
2. `alter table orders alter column channel set not null;` (quét bảng)
3. Làm lại bước 2 theo cách `CHECK NOT VALID` → `VALIDATE` → `SET NOT NULL`.
4. `create index` vs `create index concurrently` trên `channel` trong khi terminal khác liên tục `insert`.

## Lab 6 — Backup và PITR thu nhỏ

1. `pg_dump -Fc` database lab, xoá bảng, `pg_restore` lại.
2. Ghi lại thời gian dump/restore → đó là RTO cho cách này.
3. (Nâng cao) Dựng pgBackRest hoặc WAL-G với MinIO trong Docker Compose, làm PITR về thời điểm trước một lệnh `DELETE`.

## Lab 7 — Spring Boot + Testcontainers + Flyway

1. Tạo project Spring Boot, thêm Flyway, viết `V1__init.sql` cho schema ở [Chương 3](#3-sql-cần-thuộc-lòng).
2. Viết integration test dùng `PostgreSQLContainer` + `@ServiceConnection`.
3. Thêm `V2` theo expand/contract đổi tên cột; chạy test ở cả hai bước.
4. Bật `ApplicationName`, chạy load nhẹ, xem `pg_stat_activity` và `pg_stat_statements`.

---

# 21. Troubleshooting playbook

## 21.1 "API chậm, nghi do database"

```text
1. App: hikaricp_connections_pending > 0?
      có -> pool cạn: query chậm giữ connection lâu, hoặc leak, hoặc pool quá nhỏ
2. DB: pg_stat_activity
      nhiều 'active' + wait Lock     -> mục 21.2
      nhiều 'idle in transaction'    -> app giữ transaction (gọi HTTP trong @Transactional, quên commit)
      nhiều 'active' + wait IO       -> thiếu index / cache nhỏ / disk chậm
      'active' không wait, CPU cao   -> query nặng CPU: xem pg_stat_statements
3. pg_stat_statements: query nào tăng total_exec_time gần đây?
4. EXPLAIN (ANALYZE, BUFFERS) query đó
5. Có deploy/migration/job gì vừa chạy?
```

## 21.2 Bị lock

```text
1. Query "ai chặn ai" (18.2)
2. Kẻ chặn là transaction 'idle in transaction'?  -> pg_terminate_backend, rồi sửa app
3. Kẻ chặn là migration DDL?                       -> huỷ, thêm lock_timeout, chạy lại giờ thấp điểm
4. Kẻ chặn là query báo cáo dài?                  -> chuyển báo cáo sang replica
```

## 21.3 Bảng lẫy

| Triệu chứng | Nguyên nhân thường gặp | Kiểm tra | Xử lý |
|---|---|---|---|
| `FATAL: sorry, too many clients already` | Vượt `max_connections` | Đếm `pg_stat_activity` theo `application_name` | Giảm pool, thêm PgBouncer, tìm leak |
| `remaining connection slots are reserved` | Gần đầy | như trên | như trên |
| `canceling statement due to statement timeout` | Query vượt `statement_timeout` | Log + EXPLAIN | Tối ưu query hoặc timeout riêng cho job |
| `deadlock detected` (40P01) | Lock khác thứ tự | Log Postgres in cả 2 query | Lock theo thứ tự, retry |
| `could not serialize access` (40001) | Serializable/Repeatable Read xung đột | | Retry cả transaction |
| `duplicate key value violates unique constraint` | Trùng — có thể do retry | | Idempotency key, `ON CONFLICT` |
| `canceling statement due to conflict with recovery` | Query dài trên replica xung đột với VACUUM từ primary | | `hot_standby_feedback = on` (đổi lại có bloat trên primary) hoặc `max_standby_streaming_delay` |
| Disk đầy nhanh | WAL bị giữ (slot, archive lỗi), bloat, log | `pg_replication_slots`, `pg_ls_waldir()` | Xoá slot chết, sửa archive |
| Query nhanh ở local, chậm ở prod | Khác dữ liệu, khác thống kê, generic plan | `EXPLAIN` trên prod với tham số thật | Index, `ANALYZE`, xem [6.6](#66-generic-plan-và-prepared-statement) |
| Đột nhiên chậm sau khi không đổi gì | Thống kê thay đổi → kế hoạch đổi; bloat | So `EXPLAIN` cũ/mới | `ANALYZE`, extended statistics |
| `Connection reset` ngẫu nhiên | LB/firewall cắt kết nối idle | | `max-lifetime` Hikari < timeout LB; `tcp_keepalives_idle` |
| Replica lag tăng dần | Replica yếu hơn, query dài trên replica, IO | `pg_stat_replication` | Nâng replica, giảm tải |

---

# 22. Cheat sheet, checklist, roadmap

## 22.1 Cheat sheet

```sql
-- Kết nối & thông tin
select version();
select current_user, current_database(), inet_server_addr();

-- Đang chạy gì
select pid, state, wait_event_type, now()-query_start dur, left(query,80) from pg_stat_activity where state<>'idle';
select pg_cancel_backend(:pid);
select pg_terminate_backend(:pid);

-- Lock
select pid, pg_blocking_pids(pid), left(query,60) from pg_stat_activity where cardinality(pg_blocking_pids(pid))>0;

-- Kích thước
select pg_size_pretty(pg_database_size(current_database()));
select pg_size_pretty(pg_total_relation_size('orders'));

-- Index
select * from pg_stat_user_indexes where relname='orders';
select indexrelid::regclass from pg_index where not indisvalid;

-- VACUUM
select relname, n_dead_tup, last_autovacuum from pg_stat_user_tables order by n_dead_tup desc limit 10;
select datname, age(datfrozenxid) from pg_database;

-- Replication
select * from pg_stat_replication;
select * from pg_replication_slots;

-- Top query
select calls, round(mean_exec_time::numeric,2) mean_ms, left(query,80) from pg_stat_statements order by total_exec_time desc limit 10;
select pg_stat_statements_reset();

-- Cấu hình
show all;
select name, setting, source from pg_settings where source <> 'default';
select pg_reload_conf();
```

```bash
pg_dump -Fc -f db.dump shop
pg_restore -j 4 -d shop_new db.dump
pg_basebackup -D /backup -Ft -z -P
pg_isready -h db -p 5432
vacuumdb --analyze-in-stages -d shop
```

## 22.2 Checklist trước khi lên production

**Schema & migration**

- [ ] Tiền dùng `numeric`/`bigint`, thời gian dùng `timestamptz`.
- [ ] Có `NOT NULL`, `UNIQUE`, `CHECK`, `FK` đúng chỗ; FK có index.
- [ ] Migration bằng Flyway/Liquibase, `ddl-auto: validate`.
- [ ] Migration có `lock_timeout`; index dùng `concurrently`; thay đổi phá vỡ dùng expand/contract.
- [ ] Migration đã chạy thử trên bản sao dữ liệu cỡ production.

**Query**

- [ ] Query chính đã xem `EXPLAIN (ANALYZE, BUFFERS)`.
- [ ] Không có N+1 (bật log SQL/Hibernate statistics ở môi trường test).
- [ ] Phân trang keyset cho danh sách lớn.
- [ ] `statement_timeout` theo role.

**Vận hành**

- [ ] Pool size × số pod < `max_connections` (hoặc có PgBouncer).
- [ ] `pg_stat_statements` bật.
- [ ] Log slow query, lock wait, autovacuum.
- [ ] Dashboard + cảnh báo theo [18.5](#185-metric-cần-có-trên-dashboard).
- [ ] Backup + WAL archive + **đã restore thử**; biết RPO/RTO thật.
- [ ] HA/failover đã diễn tập.
- [ ] App kết nối bằng role tối thiểu; TLS bật; không có IP public.

## 22.3 Roadmap

| Giai đoạn | Mục tiêu | Chương |
|---|---|---|
| Tuần 1–2 | SQL vững: join, window, CTE, upsert, phân trang | 2–3 |
| Tuần 3–4 | Thiết kế schema, index, đọc EXPLAIN | 4–6 |
| Tuần 5 | MVCC, lock, VACUUM — làm Lab 2–4 | 7–8 |
| Tuần 6 | Migration không downtime, Spring + Testcontainers | 9–10 |
| Tuần 7–8 | Pooling, tuning, observability | 11–12, 18 |
| Tuần 9–10 | Backup/PITR, replication, HA | 13–14 |
| Sau đó | Partitioning, Postgres trên K8s, security nâng cao | 15–17 |

Tài liệu nên đọc tiếp: tài liệu chính thức PostgreSQL (chương *Performance Tips*, *Concurrency Control*, *Routine Database Maintenance*), sách *The Art of PostgreSQL*, *PostgreSQL 14 Internals* (Egor Rogov), trang *use-the-index-luke.com*.

---

# 23. Từ điển thuật ngữ

| Thuật ngữ | Giải thích |
|---|---|
| ACID | Atomicity, Consistency, Isolation, Durability — bốn đảm bảo của transaction. |
| Advisory lock | Lock theo số do app tự đặt ý nghĩa. |
| ANALYZE | Thu thập thống kê phân phối dữ liệu cho planner. |
| Autovacuum | Tiến trình nền tự chạy VACUUM/ANALYZE. |
| Bitmap scan | Gom vị trí row từ index thành bitmap rồi đọc heap theo thứ tự vật lý. |
| Bloat | Dung lượng bị chiếm bởi row chết / trang rỗng. |
| BRIN | Index tóm tắt theo dải block, rất nhỏ. |
| B-tree | Cây cân bằng, loại index mặc định. |
| Checkpoint | Đẩy mọi page bẩn xuống disk, đánh dấu điểm khôi phục. |
| CloudNativePG | Operator chạy Postgres trên Kubernetes. |
| Covering index | Index chứa đủ cột cho query (`INCLUDE`). |
| CTE | `WITH ...` — query con có tên. |
| Dead tuple | Phiên bản row đã bị update/delete, chờ VACUUM. |
| Deadlock | Hai transaction chờ nhau vòng tròn. |
| Expand/contract | Kỹ thuật đổi schema qua nhiều bước tương thích ngược. |
| Fillfactor | Phần trăm page được lấp khi insert; chừa chỗ cho HOT update. |
| Flyway | Công cụ migration schema theo phiên bản. |
| Freeze | Đánh dấu row đủ cũ để không còn phụ thuộc XID. |
| GIN | Generalized Inverted Index — cho jsonb, array, full-text. |
| GiST | Index tổng quát cho range, hình học. |
| HOT update | Update không phải sửa index khi cột thay đổi không được index. |
| Index-only scan | Trả kết quả chỉ từ index, không đọc heap. |
| Isolation level | Mức độ cách ly giữa các transaction. |
| Keyset pagination | Phân trang theo giá trị khoá cuối cùng thay vì OFFSET. |
| Lock queue | Hàng đợi lock; request sau xếp sau request đang chờ. |
| Logical replication | Replicate thay đổi dạng logic theo bảng. |
| LSN | Log Sequence Number — vị trí trong WAL. |
| MVCC | Multi-Version Concurrency Control. |
| Partition pruning | Planner bỏ qua partition không liên quan. |
| Patroni | Công cụ HA/failover cho Postgres. |
| PgBouncer | Connection pooler nhẹ cho Postgres. |
| pgBackRest | Công cụ backup/restore vật lý, hỗ trợ PITR. |
| pg_stat_statements | Extension thống kê theo câu query. |
| PITR | Point-In-Time Recovery. |
| Planner | Thành phần chọn kế hoạch thực thi. |
| Replication slot | Đảm bảo primary giữ WAL cho tới khi consumer đọc xong. |
| RLS | Row-Level Security — lọc row theo policy. |
| RPO / RTO | Lượng dữ liệu chấp nhận mất / thời gian chấp nhận ngừng. |
| Selectivity | Tỉ lệ row thỏa điều kiện. |
| Seq scan | Quét tuần tự toàn bảng. |
| Shared buffers | Bộ nhớ cache page của Postgres. |
| SKIP LOCKED | Bỏ qua row đang bị lock — dùng cho hàng đợi. |
| Standby | Máy nhận WAL từ primary. |
| TOAST | Cơ chế lưu giá trị lớn (text, jsonb dài) ra bảng phụ. |
| Tuple | Một phiên bản của row. |
| VACUUM | Dọn row chết, cập nhật visibility map, freeze. |
| WAL | Write-Ahead Log. |
| work_mem | Bộ nhớ cho mỗi thao tác sort/hash. |
| XID wraparound | Bộ đếm transaction 32-bit quay vòng; phải freeze trước. |
