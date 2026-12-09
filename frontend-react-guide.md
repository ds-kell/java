# Frontend với React + TypeScript — Giáo trình cho Backend Developer

> **Mục tiêu:** Backend Developer tự dựng được một giao diện web nghiêm túc cho service của mình (danh sách, chi tiết, form, đăng nhập), gọi API đúng cách, đóng gói thành container và deploy lên Kubernetes — đồng thời hiểu đủ để thiết kế API "dễ dùng" cho team Frontend.
>
> **Cách học:** mỗi chương gồm *mental model* → *code* → *bẫy production*. Chương 3 đối chiếu JavaScript/TypeScript với Java để rút ngắn thời gian làm quen. Lab ở [Chương 19](#19-lab) dựng UI cho `order-service`.
>
> **Stack chọn sẵn:** React 19 · TypeScript · Vite · React Router · TanStack Query · React Hook Form + Zod · Vitest + Testing Library + MSW · Playwright. Đây là bộ phổ biến, ít "ma thuật", hợp với SPA gọi REST API của Spring Boot.
>
> **Tài liệu đi kèm:** `java-advanced-backend-guide.md` (API, security phía server), `docker-container-guide.md` (Chương 6: Dockerfile cho FE), `kubernetes-kubectl-infra-guide.md` (Ingress), `database-postgresql-guide.md` (phân trang keyset), `mobile-flutter-react-native-guide.md` (React Native dùng lại phần lớn chương này).

---

## Mục lục

0. [Nhập môn: trình duyệt bằng hình ảnh](#0-nhập-môn-trình-duyệt-bằng-hình-ảnh)
1. [Chọn kiến trúc và stack](#1-chọn-kiến-trúc-và-stack)
2. [Môi trường và cấu trúc project](#2-môi-trường-và-cấu-trúc-project)
3. [JavaScript/TypeScript cho dev Java](#3-javascripttypescript-cho-dev-java)
4. [React cốt lõi](#4-react-cốt-lõi)
5. [Routing](#5-routing)
6. [Gọi API và server state](#6-gọi-api-và-server-state)
7. [Hợp đồng API giữa BE và FE](#7-hợp-đồng-api-giữa-be-và-fe)
8. [CORS và dev proxy](#8-cors-và-dev-proxy)
9. [Xác thực và phân quyền](#9-xác-thực-và-phân-quyền)
10. [Form và validation](#10-form-và-validation)
11. [Client state](#11-client-state)
12. [Styling và UI component](#12-styling-và-ui-component)
13. [Security phía Frontend](#13-security-phía-frontend)
14. [Hiệu năng](#14-hiệu-năng)
15. [Testing](#15-testing)
16. [Build và cấu hình theo môi trường](#16-build-và-cấu-hình-theo-môi-trường)
17. [Deploy: Docker, Kubernetes, CDN](#17-deploy-docker-kubernetes-cdn)
18. [Observability phía Frontend](#18-observability-phía-frontend)
19. [Lab](#19-lab)
20. [Troubleshooting playbook](#20-troubleshooting-playbook)
21. [Cheat sheet, checklist, roadmap](#21-cheat-sheet-checklist-roadmap)
22. [Từ điển thuật ngữ](#22-từ-điển-thuật-ngữ)

---

# 0. Nhập môn: trình duyệt bằng hình ảnh

## 0.1 Frontend làm gì?

Backend trả **dữ liệu** (JSON). Frontend biến dữ liệu thành **thứ người dùng nhìn và bấm được**, rồi biến cú bấm thành **request** gửi về Backend.

```text
Người dùng bấm "Thanh toán"
   |
   v
React: disable nút, hiện spinner
   |  fetch POST /api/orders/42/pay
   v
order-service: kiểm tra, ghi DB, trả 200 {status: "PAID"}
   |
   v
React: cập nhật màn hình "Đã thanh toán", bật lại nút
```

## 0.2 Ví dụ đời thường

| Khái niệm | Ví dụ đời thường |
|---|---|
| **HTML** | Khung nhà: tường, cửa, phòng. |
| **CSS** | Sơn, rèm, nội thất. |
| **JavaScript** | Điện nước: bấm công tắc thì đèn sáng. |
| **DOM** | Bản vẽ hiện tại của căn nhà mà trình duyệt đang giữ. |
| **Component** | Một món nội thất lắp ghép được: "thẻ đơn hàng", "nút bấm". |
| **Props** | Thông số đặt hàng món nội thất (màu, kích thước) — từ ngoài truyền vào. |
| **State** | Trạng thái bên trong món đó: đèn đang bật hay tắt. |
| **Render** | Vẽ lại phần nhà thay đổi khi trạng thái đổi. |
| **SPA** | Một căn nhà có vách ngăn di động: đổi "phòng" không cần xây nhà mới. |
| **Bundle** | Toàn bộ đồ đạc được đóng thùng để chở tới nhà khách. |
| **CDN** | Kho hàng ở gần khách, giao nhanh. |
| **CORS** | Bảo vệ toà nhà hỏi: "Anh từ toà nào sang? Có giấy phép không?" |
| **Cookie** | Thẻ ra vào khách mang theo, tự quẹt mỗi lần vào. |

## 0.3 Một trang SPA tải như thế nào?

```text
1. Trình duyệt GET https://shop.example.com/orders/42
2. Server (nginx/CDN) trả index.html  (gần như rỗng: <div id="root"></div>)
3. Trình duyệt tải /assets/index-3f9a1c.js (bundle React)
4. JS chạy: React Router thấy URL /orders/42 -> render trang chi tiết
5. Component gọi fetch('/api/orders/42')
6. Có dữ liệu -> React render nội dung
7. Người dùng bấm link /orders -> KHÔNG tải lại trang; React đổi nội dung, gọi API khác
```

## 0.4 Hai mươi thuật ngữ nền

| Thuật ngữ | Nói đơn giản |
|---|---|
| Node.js | Chạy JavaScript ngoài trình duyệt — dùng để **build** FE, không dùng lúc chạy SPA. |
| npm / pnpm | Như Maven/Gradle: quản lý thư viện. |
| `package.json` | Như `pom.xml`. |
| Lockfile | `pnpm-lock.yaml` — chốt phiên bản chính xác, phải commit. |
| TypeScript | JavaScript có kiểu tĩnh; biên dịch ra JavaScript. |
| JSX/TSX | Cú pháp viết "HTML" trong JS: `<Button onClick={pay}>Pay</Button>`. |
| Bundler | Gộp và tối ưu hàng trăm file thành vài file (Vite dùng Rollup/Rolldown). |
| Dev server | Server lúc phát triển, tự reload khi sửa code (HMR). |
| Hook | Hàm `useXxx` cho component dùng state, effect, context. |
| Effect | Đoạn code chạy *sau khi render* để đồng bộ với thế giới bên ngoài. |
| Promise | Như `CompletableFuture`. |
| `async/await` | Cú pháp viết code bất đồng bộ trông như tuần tự. |
| Event loop | JS chạy **một luồng**; việc chờ (mạng, timer) không chặn luồng đó. |
| Origin | `scheme + host + port`, ví dụ `https://shop.example.com:443`. |
| CORS | Cơ chế trình duyệt cho phép/không cho phép gọi API khác origin. |
| XSS | Kẻ tấn công chèn được JS chạy trên trang của bạn. |
| CSRF | Trang khác lừa trình duyệt gửi request kèm cookie của bạn. |
| SSR | Render HTML ở server rồi mới gửi về. |
| Hydration | JS "gắn" sự kiện vào HTML đã render sẵn từ server. |
| Core Web Vitals | LCP, INP, CLS — chỉ số trải nghiệm người dùng của Google. |

---

# 1. Chọn kiến trúc và stack

## 1.1 SPA, SSR hay server-rendered truyền thống?

| Kiểu | Ví dụ công nghệ | Hợp khi | Không hợp khi |
|---|---|---|---|
| **SPA** | React + Vite | App nội bộ, dashboard, admin, sau đăng nhập; SEO không quan trọng | Trang public cần SEO, cần hiển thị cực nhanh lần đầu |
| **SSR / meta-framework** | Next.js, React Router (framework mode), Remix, Nuxt | Trang public, e-commerce, SEO, nội dung | Team không muốn vận hành thêm server Node |
| **Server-rendered** | Thymeleaf + htmx, JTE | Team toàn Java, tương tác vừa phải | UI rất tương tác, offline |
| **Static site** | Astro, Docusaurus | Tài liệu, landing page | App nhiều trạng thái |

> **Quy tắc cho team Backend:** app nội bộ / sau đăng nhập → **SPA (Vite)**: chỉ là file tĩnh, deploy bằng nginx/CDN, không thêm runtime Node trên production. Cần SEO → cân nhắc meta-framework và chấp nhận vận hành thêm một service Node.

## 1.2 React, Vue hay Angular?

| | React | Vue | Angular |
|---|---|---|---|
| Bản chất | Thư viện UI, tự chọn phần còn lại | Framework nhẹ, có chính chủ router/state | Framework đầy đủ, "có sẵn mọi thứ" |
| Gần với dev Java | Trung bình | Dễ học | Rất gần (DI, class, decorator, module) |
| Hệ sinh thái / tuyển dụng | Lớn nhất | Lớn | Lớn trong doanh nghiệp |

Tài liệu này dùng **React** vì phổ biến nhất; tư duy về server state, hợp đồng API, auth, deploy áp dụng y nguyên cho Vue/Angular.

## 1.3 Stack và vai trò

| Nhu cầu | Thư viện | Tương đương bên Java |
|---|---|---|
| Ngôn ngữ | TypeScript | Java |
| Build/dev server | Vite | Maven/Gradle + Spring DevTools |
| UI | React | Thymeleaf template (về vai trò) |
| Điều hướng URL | React Router | `@RequestMapping` |
| Gọi API + cache | TanStack Query | Spring `RestClient` + `@Cacheable` |
| Client sinh từ OpenAPI | openapi-typescript + openapi-fetch | OpenAPI Generator |
| Form | React Hook Form | Spring MVC form binding |
| Validation | Zod | Bean Validation |
| Unit/component test | Vitest + Testing Library | JUnit + AssertJ |
| Mock API | MSW | WireMock |
| E2E | Playwright | Selenium |
| Lint/format | ESLint + Prettier (hoặc Biome) | Checkstyle/Spotless |

---

# 2. Môi trường và cấu trúc project

## 2.1 Cài đặt

```bash
# Node LTS qua trình quản lý phiên bản (như sdkman cho Java)
fnm install --lts       # hoặc: nvm install --lts / mise use node@lts
node -v

corepack enable         # bật pnpm đi kèm Node
pnpm -v
```

Ghim phiên bản Node cho cả team: file `.nvmrc` / `.node-version` hoặc trường `"engines"` và `"packageManager"` trong `package.json`.

## 2.2 Tạo project

```bash
pnpm create vite web --template react-ts
cd web
pnpm install
pnpm dev                # http://localhost:5173

pnpm add react-router @tanstack/react-query react-hook-form zod @hookform/resolvers openapi-fetch
pnpm add -D openapi-typescript vitest @testing-library/react @testing-library/user-event @testing-library/jest-dom jsdom msw @playwright/test
```

| Lệnh | Tương đương Maven |
|---|---|
| `pnpm install` | `mvn dependency:resolve` |
| `pnpm add x` / `pnpm add -D x` | Thêm dependency / dependency scope `test` |
| `pnpm dev` | `mvn spring-boot:run` |
| `pnpm build` | `mvn package` |
| `pnpm test` | `mvn test` |
| `pnpm install --frozen-lockfile` | Build tái lập trong CI |

## 2.3 Cấu trúc thư mục theo tính năng

```text
web/
├── index.html
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── vite.config.ts
├── public/                    # file copy nguyên trạng (favicon, robots.txt)
└── src/
    ├── main.tsx               # điểm vào: tạo root, providers
    ├── app/
    │   ├── router.tsx         # khai báo route
    │   ├── providers.tsx      # QueryClient, Auth...
    │   └── layout/            # khung trang: header, sidebar
    ├── api/
    │   ├── schema.d.ts        # SINH TỰ ĐỘNG từ OpenAPI của BE
    │   ├── client.ts          # openapi-fetch client + xử lý lỗi chung
    │   └── problem.ts         # kiểu ProblemDetail
    ├── features/
    │   ├── orders/
    │   │   ├── api.ts         # hook useOrders, useOrder, usePayOrder
    │   │   ├── OrderListPage.tsx
    │   │   ├── OrderDetailPage.tsx
    │   │   ├── OrderForm.tsx
    │   │   └── OrderListPage.test.tsx
    │   └── auth/
    ├── components/            # UI dùng chung: Button, Table, ErrorBanner
    ├── lib/                   # tiện ích: format tiền, ngày
    └── test/                  # setup test, MSW handlers
```

> **Quy tắc:** tổ chức theo **tính năng** (`features/orders`) như package-by-feature bên Java, không theo loại file (`components/`, `hooks/`, `services/` chứa lẫn mọi tính năng).

## 2.4 tsconfig — bật chế độ nghiêm ngặt

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": false,
    "verbatimModuleSyntax": true
  }
}
```

`strict` bật kiểm tra `null`/`undefined` — tương đương có NullAway bên Java. Đừng tắt nó.

---

# 3. JavaScript/TypeScript cho dev Java

## 3.1 Bảng đối chiếu nhanh

| Java | TypeScript | Ghi chú |
|---|---|---|
| `final var x = 1;` | `const x = 1;` | Dùng `const` mặc định, `let` khi cần gán lại, **không** dùng `var` |
| `int`, `long`, `double` | `number` | Một kiểu số duy nhất (double 64-bit); số nguyên an toàn tới 2^53 |
| `BigDecimal` | Không có sẵn | Tiền: nhận từ API dạng **string** hoặc số nguyên đơn vị nhỏ nhất ([7.3](#73-quy-ước-dữ-liệu)) |
| `String` | `string` | Template: `` `Đơn ${id}` `` |
| `boolean` | `boolean` | |
| `null` | `null` **và** `undefined` | `undefined` = chưa có/thiếu field |
| `List<T>` | `T[]` / `readonly T[]` | |
| `Map<K,V>` | `Record<K,V>` hoặc `Map<K,V>` | Object JSON dùng `Record` |
| `record Order(long id, String status)` | `type Order = { id: number; status: string }` | |
| `enum Status { NEW, PAID }` | `type Status = 'NEW' \| 'PAID'` | Union string literal, gọn hơn `enum` |
| `Optional<T>` | `T \| undefined` + `?.` và `??` | `order?.customer?.name ?? 'N/A'` |
| `equals()` | `===` | **Không** dùng `==` |
| `CompletableFuture<T>` | `Promise<T>` | |
| `.thenApply().join()` | `await` | |
| `stream().map().filter()` | `arr.map().filter()` | Eager, không lazy |
| `interface` + `implements` | `type`/`interface` — kiểu **cấu trúc** | Đủ field là khớp, không cần `implements` |
| `try/catch` | `try/catch` | `catch (e)` có kiểu `unknown` |
| `package` / `import` | ES module `import { x } from './x'` | |
| Generic `<T>` | Generic `<T>` | Tương tự, mạnh hơn (conditional type) |
| Annotation | Không có (decorator chỉ ở vài framework) | |

## 3.2 Kiểu cấu trúc (structural typing)

```ts
type HasId = { id: number };
type Order = { id: number; status: 'NEW' | 'PAID'; total: string };

function logId(x: HasId) { console.log(x.id); }

const o: Order = { id: 1, status: 'NEW', total: '10.00' };
logId(o);   // OK: Order có field id, không cần "implements HasId"
```

## 3.3 Discriminated union — thay cho kế thừa

```ts
type PaymentResult =
  | { kind: 'success'; transactionId: string }
  | { kind: 'declined'; reason: string }
  | { kind: 'error'; message: string };

function render(r: PaymentResult) {
  switch (r.kind) {
    case 'success':  return `OK: ${r.transactionId}`;
    case 'declined': return `Từ chối: ${r.reason}`;
    case 'error':    return `Lỗi: ${r.message}`;
    default: {
      const never: never = r;   // thêm case mới mà quên xử lý -> lỗi biên dịch
      return never;
    }
  }
}
```

Giống `sealed interface` + `switch` pattern matching của Java 21.

## 3.4 Bất đồng bộ

```ts
async function loadOrder(id: number): Promise<Order> {
  const res = await fetch(`/api/orders/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json() as Promise<Order>;
}

// Song song (như CompletableFuture.allOf)
const [order, customer] = await Promise.all([loadOrder(1), loadCustomer(7)]);
```

> **Bẫy:** `fetch` **không throw** khi HTTP 4xx/5xx — chỉ throw khi lỗi mạng. Luôn kiểm tra `res.ok`.

> **Bẫy:** JS một luồng. Vòng lặp tính toán nặng 2 giây = giao diện đơ 2 giây. Việc nặng → Web Worker hoặc để Backend làm.

## 3.5 Bất biến

React so sánh state bằng **tham chiếu** (`===`). Phải tạo object/array **mới** khi đổi:

```ts
// SAI: sửa tại chỗ -> React không thấy thay đổi
order.status = 'PAID';
setOrder(order);

// ĐÚNG
setOrder({ ...order, status: 'PAID' });
setLines(lines.filter(l => l.sku !== sku));
setLines([...lines, newLine]);
setLines(lines.map(l => l.sku === sku ? { ...l, qty: l.qty + 1 } : l));
```

## 3.6 Kiểu từ API không đáng tin

TypeScript chỉ kiểm tra lúc **biên dịch**. `res.json() as Order` chỉ là "lời hứa", lúc chạy dữ liệu có thể khác. Hai lớp phòng thủ:

1. **Sinh kiểu từ OpenAPI** của Backend ([Chương 7](#7-hợp-đồng-api-giữa-be-và-fe)) → kiểu luôn khớp với hợp đồng.
2. **Validate lúc chạy** (Zod) với dữ liệu từ nguồn không kiểm soát (API bên thứ ba, `localStorage`, query string).

---

# 4. React cốt lõi

## 4.1 Component = hàm trả về UI

```tsx
type OrderCardProps = {
  order: { id: number; status: 'NEW' | 'PAID' | 'SHIPPED' | 'CANCELLED'; total: string };
  onPay?: (id: number) => void;
};

export function OrderCard({ order, onPay }: OrderCardProps) {
  return (
    <article className="order-card">
      <h3>Đơn #{order.id}</h3>
      <p>Trạng thái: {order.status}</p>
      <p>Tổng: {formatMoney(order.total)}</p>
      {order.status === 'NEW' && onPay && (
        <button onClick={() => onPay(order.id)}>Thanh toán</button>
      )}
    </article>
  );
}
```

- Tên component viết hoa (`OrderCard`).
- `className` thay cho `class`; `onClick` thay cho `onclick`.
- `{...}` nhúng biểu thức JS.
- Điều kiện: `cond && <X/>` hoặc `cond ? <A/> : <B/>`.

## 4.2 Danh sách và `key`

```tsx
<ul>
  {orders.map(o => (
    <li key={o.id}><OrderCard order={o} /></li>
  ))}
</ul>
```

> **Bẫy:** `key={index}` → khi xoá/sắp xếp lại, React gán nhầm state (nội dung ô input, checkbox) sang row khác. Dùng ID ổn định từ dữ liệu.

## 4.3 State và render

```tsx
function QuantityPicker({ initial = 1 }: { initial?: number }) {
  const [qty, setQty] = useState(initial);
  return (
    <div>
      <button onClick={() => setQty(q => Math.max(1, q - 1))}>-</button>
      <span>{qty}</span>
      <button onClick={() => setQty(q => q + 1)}>+</button>
    </div>
  );
}
```

Mô hình:

```text
state đổi (setQty) -> React gọi lại hàm component -> ra UI mới -> React so sánh với UI cũ
                   -> chỉ cập nhật phần DOM thật sự khác
```

- Component **chạy lại toàn bộ** mỗi lần render; biến cục bộ bị tạo mới.
- `setX` không đổi giá trị ngay lập tức; giá trị mới có ở lần render sau.
- Cập nhật dựa trên giá trị cũ → dùng dạng hàm `setQty(q => q + 1)`.

**Rules of Hooks:** chỉ gọi hook ở **cấp cao nhất** của component (không trong `if`, vòng lặp, callback). React nhận diện hook theo **thứ tự gọi**.

## 4.4 Dẫn xuất thay vì lưu thêm state

```tsx
// SAI: state thừa, dễ lệch nhau
const [lines, setLines] = useState<Line[]>([]);
const [total, setTotal] = useState(0);   // phải nhớ cập nhật mỗi lần lines đổi

// ĐÚNG: tính ra từ state có sẵn
const [lines, setLines] = useState<Line[]>([]);
const total = lines.reduce((s, l) => s + l.qty * l.unitPrice, 0);
```

> **Quy tắc:** cái gì **tính được** từ props/state khác thì **không** lưu vào state.

## 4.5 `useEffect` — đồng bộ với bên ngoài, không phải "chạy khi..."

```tsx
useEffect(() => {
  const id = setInterval(refreshClock, 1000);
  return () => clearInterval(id);       // cleanup: chạy khi unmount hoặc trước lần effect sau
}, []);                                 // mảng dependency
```

Dùng effect cho: subscribe/unsubscribe (WebSocket, event listener), đồng bộ với thư viện không phải React (bản đồ, chart), đặt `document.title`.

**Không** dùng effect cho:

| Sai | Đúng |
|---|---|
| `useEffect(() => setTotal(...), [lines])` | Tính trực tiếp khi render ([4.4](#44-dẫn-xuất-thay-vì-lưu-thêm-state)) |
| `useEffect(() => { fetch(...).then(setData) }, [id])` | TanStack Query ([Chương 6](#6-gọi-api-và-server-state)) |
| Effect phản ứng với cú bấm nút | Xử lý ngay trong `onClick` |

> **Bẫy:** ở chế độ dev, `<StrictMode>` cố ý chạy effect **hai lần** (mount → unmount → mount) để lộ ra effect thiếu cleanup. Thấy API bị gọi hai lần ở dev là bình thường; ở production chỉ một lần.

## 4.6 Context — truyền dữ liệu xuyên nhiều tầng

```tsx
const CurrentUserContext = createContext<User | null>(null);

export function useCurrentUser() {
  const u = useContext(CurrentUserContext);
  if (!u) throw new Error('useCurrentUser must be used inside <CurrentUserProvider>');
  return u;
}
```

Hợp cho dữ liệu ít đổi: người dùng hiện tại, theme, ngôn ngữ. Không dùng Context làm "kho state" cho mọi thứ — mọi component đọc context sẽ render lại khi giá trị đổi.

## 4.7 Custom hook — tái sử dụng logic

```tsx
function useDebouncedValue<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(t);
  }, [value, delayMs]);
  return debounced;
}
```

## 4.8 React 19 và React Compiler

- **Actions** (`useActionState`, `useFormStatus`, `useOptimistic`): xử lý submit form có trạng thái pending/lỗi gọn hơn.
- `ref` truyền như prop thường, không cần `forwardRef`.
- **React Compiler** tự memo hoá component/hàm lúc build → hầu như không cần tự viết `useMemo`/`useCallback`/`memo`. Nếu chưa bật compiler, chỉ memo khi **đo được** render chậm ([Chương 14](#14-hiệu-năng)).

---

# 5. Routing

```tsx
// src/app/router.tsx
import { createBrowserRouter } from 'react-router';
import { lazy } from 'react';
import { AppLayout } from './layout/AppLayout';
import { RequireAuth } from '../features/auth/RequireAuth';

const OrderListPage   = lazy(() => import('../features/orders/OrderListPage'));
const OrderDetailPage = lazy(() => import('../features/orders/OrderDetailPage'));

export const router = createBrowserRouter([
  {
    path: '/',
    element: <AppLayout />,
    errorElement: <RouteError />,
    children: [
      { index: true, element: <Home /> },
      {
        element: <RequireAuth />,
        children: [
          { path: 'orders', element: <OrderListPage /> },
          { path: 'orders/:orderId', element: <OrderDetailPage /> },
        ],
      },
      { path: 'login', element: <LoginPage /> },
      { path: '*', element: <NotFound /> },
    ],
  },
]);
```

```tsx
// src/main.tsx
import { RouterProvider } from 'react-router';
import { Suspense } from 'react';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <AppProviders>
      <Suspense fallback={<PageSpinner />}>
        <RouterProvider router={router} />
      </Suspense>
    </AppProviders>
  </StrictMode>,
);
```

```tsx
// Trong AppLayout: <Outlet /> là chỗ render route con
export function AppLayout() {
  return (
    <>
      <Header />
      <main><Outlet /></main>
    </>
  );
}

// Đọc tham số, điều hướng
const { orderId } = useParams();             // string | undefined
const navigate = useNavigate();
navigate(`/orders/${id}`);

// Query string: ?status=PAID&page=2 — state nằm trên URL, share link được, Back hoạt động
const [params, setParams] = useSearchParams();
const status = params.get('status') ?? 'ALL';
setParams(p => { p.set('status', 'PAID'); return p; });
```

> **Quy tắc:** filter, trang, sắp xếp, tab đang chọn → đặt trên **URL** (`useSearchParams`), không đặt trong state. Người dùng refresh, copy link, bấm Back đều giữ đúng màn hình.

> **Bẫy deploy:** SPA cần server trả `index.html` cho mọi đường dẫn không phải file tĩnh — xem `docker-container-guide.md` Chương 6 (`try_files`).

---

# 6. Gọi API và server state

## 6.1 Server state khác client state

| | Server state | Client state |
|---|---|---|
| Ví dụ | Danh sách đơn, chi tiết khách | Modal đang mở, tab đang chọn, nội dung ô tìm kiếm |
| Nguồn sự thật | Backend | Trình duyệt |
| Có thể cũ đi | **Có** — người khác sửa | Không |
| Cần | Cache, refetch, dedupe, retry, invalidate | `useState` là đủ |
| Công cụ | **TanStack Query** | `useState`, Context, Zustand |

Tự viết `useEffect + fetch + useState` cho server state sẽ thiếu: huỷ request cũ, chống race condition, cache giữa các trang, retry, refetch khi quay lại tab, trạng thái loading/error nhất quán. TanStack Query giải quyết tất cả.

## 6.2 Thiết lập

```tsx
// src/app/providers.tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,              // 30s coi là "tươi", không refetch
      retry: (count, err) => !(err instanceof ApiError && err.status < 500) && count < 2,
      refetchOnWindowFocus: true,
    },
  },
});

export function AppProviders({ children }: { children: React.ReactNode }) {
  return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>;
}
```

## 6.3 Query — đọc dữ liệu

```tsx
// src/features/orders/api.ts
export const orderKeys = {
  all:    ['orders'] as const,
  list:   (f: OrderFilter) => ['orders', 'list', f] as const,
  detail: (id: number)     => ['orders', 'detail', id] as const,
};

export function useOrder(id: number) {
  return useQuery({
    queryKey: orderKeys.detail(id),
    queryFn: async ({ signal }) => {
      const { data, error, response } = await api.GET('/orders/{id}', {
        params: { path: { id } },
        signal,                                // huỷ request khi không còn cần
      });
      if (error) throw ApiError.from(response, error);
      return data;
    },
  });
}
```

```tsx
export default function OrderDetailPage() {
  const id = Number(useParams().orderId);
  const { data: order, isPending, isError, error, refetch } = useOrder(id);

  if (isPending) return <Spinner />;
  if (isError)   return <ErrorBanner error={error} onRetry={refetch} />;
  return <OrderView order={order} />;
}
```

`queryKey` giống **cache key** của `@Cacheable`: cùng key → dùng chung dữ liệu, gọi trùng được gộp làm một.

## 6.4 Mutation — ghi dữ liệu

```tsx
export function usePayOrder() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: async (id: number) => {
      const { data, error, response } = await api.POST('/orders/{id}/pay', {
        params: { path: { id } },
        headers: { 'Idempotency-Key': crypto.randomUUID() },
      });
      if (error) throw ApiError.from(response, error);
      return data;
    },
    onSuccess: (order) => {
      qc.setQueryData(orderKeys.detail(order.id), order);      // cập nhật ngay chi tiết
      qc.invalidateQueries({ queryKey: orderKeys.all });       // danh sách refetch
    },
  });
}

function PayButton({ id }: { id: number }) {
  const pay = usePayOrder();
  return (
    <button disabled={pay.isPending} onClick={() => pay.mutate(id)}>
      {pay.isPending ? 'Đang xử lý…' : 'Thanh toán'}
    </button>
  );
}
```

> **Production:** **disable nút** khi mutation đang chạy + gửi **`Idempotency-Key`** để Backend chống double-submit (người dùng bấm hai lần, mạng chập chờn, retry). Key nên sinh **một lần cho mỗi ý định** của người dùng (ví dụ khi mở form), không sinh mới ở mỗi lần retry. Xem BE guide về idempotency.

## 6.5 Optimistic update

Cập nhật UI **trước** khi server trả lời, rollback nếu lỗi — cho thao tác nhỏ, hay thành công (like, đánh dấu đã đọc):

```tsx
useMutation({
  mutationFn: toggleStar,
  onMutate: async (id) => {
    await qc.cancelQueries({ queryKey: orderKeys.detail(id) });
    const prev = qc.getQueryData<Order>(orderKeys.detail(id));
    qc.setQueryData<Order>(orderKeys.detail(id), o => o && { ...o, starred: !o.starred });
    return { prev };
  },
  onError: (_e, id, ctx) => qc.setQueryData(orderKeys.detail(id), ctx?.prev),
  onSettled: (_d, _e, id) => qc.invalidateQueries({ queryKey: orderKeys.detail(id) }),
});
```

> **Không** dùng optimistic update cho thanh toán, chuyển tiền, thao tác không đảo ngược được.

## 6.6 Phân trang và infinite scroll

```tsx
// Keyset/cursor pagination từ Backend: { items: [...], nextCursor: "..." | null }
const q = useInfiniteQuery({
  queryKey: orderKeys.list(filter),
  queryFn: ({ pageParam, signal }) => fetchOrders({ ...filter, cursor: pageParam }, signal),
  initialPageParam: undefined as string | undefined,
  getNextPageParam: (last) => last.nextCursor ?? undefined,
});

const orders = q.data?.pages.flatMap(p => p.items) ?? [];
```

Phía Backend nên trả cursor (keyset) thay vì `page/offset` cho danh sách lớn — xem `database-postgresql-guide.md` 3.6.

## 6.7 Bốn trạng thái mọi màn hình phải có

| Trạng thái | Hiển thị |
|---|---|
| Loading | Skeleton/spinner (tránh nhấp nháy: chỉ hiện spinner nếu > 200–300ms) |
| Error | Thông báo dễ hiểu + nút thử lại; lỗi 401 → về trang đăng nhập |
| Empty | "Chưa có đơn hàng nào" + hành động gợi ý |
| Success | Dữ liệu |

---

# 7. Hợp đồng API giữa BE và FE

## 7.1 OpenAPI là nguồn sự thật

```text
Spring Boot (springdoc-openapi)  ->  /v3/api-docs (OpenAPI JSON)
                                         |
                            openapi-typescript (CI hoặc script)
                                         v
                              web/src/api/schema.d.ts  (kiểu TS)
                                         |
                                  openapi-fetch client
                                         v
                       api.GET('/orders/{id}')  -> có gợi ý + kiểm tra kiểu
```

Backend:

```xml
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <!-- chọn version tương thích với Spring Boot đang dùng -->
</dependency>
```

Frontend:

```json
// package.json
"scripts": {
  "api:gen": "openapi-typescript http://localhost:8080/v3/api-docs -o src/api/schema.d.ts"
}
```

```ts
// src/api/client.ts
import createClient from 'openapi-fetch';
import type { paths } from './schema';

export const api = createClient<paths>({ baseUrl: '/api', credentials: 'include' });
```

```ts
const { data, error } = await api.GET('/orders', {
  params: { query: { status: 'PAID', limit: 20 } },   // sai tên tham số -> lỗi biên dịch
});
```

> **Production:** commit file OpenAPI (hoặc sinh trong CI từ BE) và chạy `tsc` ở CI của FE. Backend đổi tên field → **build FE đỏ ngay**, thay vì lỗi ở production. Có thể thêm bước so sánh breaking change của OpenAPI (oasdiff) ở CI của BE.

## 7.2 Format lỗi thống nhất: Problem Details (RFC 9457)

Backend:

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true
```

```java
@RestControllerAdvice
class ApiExceptionHandler extends ResponseEntityExceptionHandler {

  @ExceptionHandler(OrderNotPayableException.class)
  ProblemDetail notPayable(OrderNotPayableException ex) {
    var pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
    pd.setType(URI.create("https://api.shop.example.com/problems/order-not-payable"));
    pd.setTitle("Order cannot be paid");
    pd.setProperty("code", "ORDER_NOT_PAYABLE");
    return pd;
  }
}
```

Response:

```json
{
  "type": "https://api.shop.example.com/problems/validation",
  "title": "Validation failed",
  "status": 400,
  "detail": "2 fields are invalid",
  "instance": "/api/orders",
  "code": "VALIDATION_FAILED",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "errors": [
    { "field": "lines[0].qty", "message": "must be greater than 0" },
    { "field": "shippingAddress.city", "message": "must not be blank" }
  ]
}
```

Frontend:

```ts
// src/api/problem.ts
export type Problem = {
  type?: string; title?: string; status: number; detail?: string;
  code?: string; traceId?: string;
  errors?: { field: string; message: string }[];
};

export class ApiError extends Error {
  constructor(public status: number, public problem: Problem) {
    super(problem.detail ?? problem.title ?? `HTTP ${status}`);
  }
  static from(res: Response, body: unknown) {
    const p = (body && typeof body === 'object' ? body : {}) as Partial<Problem>;
    return new ApiError(res.status, { status: res.status, ...p });
  }
}
```

FE hiển thị theo `code` (ổn định, dịch được) thay vì so khớp chuỗi `detail`. `traceId` hiển thị nhỏ trong thông báo lỗi để người dùng gửi cho support → tra ngay log/trace ở Backend.

## 7.3 Quy ước dữ liệu

| Dữ liệu | Quy ước | Lý do |
|---|---|---|
| Tiền | **String** `"1250000.00"` + `currency` riêng; hoặc số nguyên đơn vị nhỏ nhất | `number` của JS là double, sai số với số lẻ và số lớn |
| ID kiểu `long` > 2^53 | **String** | JS mất độ chính xác: `9007199254740993` → `9007199254740992` |
| Thời điểm | ISO-8601 UTC `"2026-12-09T03:15:00Z"` | FE tự đổi sang giờ người dùng |
| Ngày thuần | `"2026-12-09"` | Không gắn timezone |
| Enum | String `"PAID"` | Đọc được, thêm giá trị an toàn hơn số |
| Field không có giá trị | Thống nhất: bỏ field **hoặc** `null` | FE xử lý nhất quán |
| Danh sách | `{ "items": [...], "nextCursor": "..." }` | Mở rộng được, không trả mảng trần |
| Tên field | `camelCase` | Đúng thói quen JS và Jackson mặc định |

Format tiền và ngày ở FE:

```ts
const vnd = new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' });
vnd.format(Number('1250000'));   // "1.250.000 ₫" — chỉ để HIỂN THỊ, không tính toán tiền ở FE

const dt = new Intl.DateTimeFormat('vi-VN', { dateStyle: 'medium', timeStyle: 'short', timeZone: 'Asia/Ho_Chi_Minh' });
dt.format(new Date('2026-12-09T03:15:00Z'));   // "9 thg 12, 2026 10:15"
```

> **Quy tắc:** FE **không tự tính** tổng tiền, thuế, giảm giá để gửi lên server. FE có thể hiển thị ước tính; **Backend tính lại và là nguồn sự thật**.

## 7.4 Thiết kế API "thân thiện FE"

- Endpoint trả đủ dữ liệu cho một màn hình (tránh FE gọi 10 API rồi tự ghép — N+1 qua mạng). Nếu cần, thêm endpoint/BFF cho màn hình cụ thể.
- Trả về **danh sách hành động được phép** khi quyền phức tạp: `"allowedActions": ["PAY", "CANCEL"]` → FE không phải tự suy luận luật nghiệp vụ.
- Mutation trả về **trạng thái mới** của resource → FE cập nhật cache không cần gọi lại.
- Mã HTTP đúng nghĩa: 400 dữ liệu sai, 401 chưa đăng nhập, 403 không có quyền, 404, 409 xung đột trạng thái, 422 (tuỳ quy ước), 429 rate limit (kèm `Retry-After`).

---

# 8. CORS và dev proxy

## 8.1 CORS là gì — và không là gì

```text
Trang ở  https://shop.example.com      (origin A)
gọi API  https://api.shop.example.com  (origin B — khác host)

Trình duyệt: "Request khác origin. Hỏi server B có cho phép origin A không."
  - Request "đơn giản" (GET, POST form) -> gửi luôn, kiểm tra header Access-Control-Allow-Origin ở response
  - Request khác (PUT/DELETE, Content-Type: application/json, header tuỳ chỉnh)
       -> gửi PREFLIGHT: OPTIONS + Access-Control-Request-Method/Headers trước
       -> server phải trả Access-Control-Allow-* phù hợp, rồi request thật mới được gửi
```

- CORS là cơ chế của **trình duyệt**. `curl`, Postman, service-to-service **không** bị CORS.
- CORS **không** phải cơ chế bảo mật cho API của bạn — nó bảo vệ **người dùng** khỏi trang độc hại đọc dữ liệu của họ. API vẫn phải xác thực/phân quyền.

## 8.2 Cách tốt nhất: cùng origin, không cần CORS

```text
https://shop.example.com/          -> nginx/CDN phục vụ FE
https://shop.example.com/api/...   -> Ingress định tuyến sang order-service
```

Không có CORS, cookie hoạt động đơn giản, không có preflight (nhanh hơn).

Khi dev, dùng **proxy của Vite** để mô phỏng cùng origin:

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        // nếu BE không có tiền tố /api:
        // rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});
```

FE gọi `fetch('/api/orders')` → Vite chuyển tiếp sang `http://localhost:8080/api/orders`. Code FE giống hệt nhau ở dev và production.

## 8.3 Khi bắt buộc khác origin: cấu hình CORS ở Spring

```java
@Bean
CorsConfigurationSource corsConfigurationSource(@Value("${app.cors.allowed-origins}") List<String> origins) {
  var cfg = new CorsConfiguration();
  cfg.setAllowedOrigins(origins);                       // liệt kê cụ thể, KHÔNG "*"
  cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
  cfg.setAllowedHeaders(List.of("Content-Type", "Authorization", "Idempotency-Key", "X-XSRF-TOKEN"));
  cfg.setExposedHeaders(List.of("Location", "Retry-After"));
  cfg.setAllowCredentials(true);                        // nếu dùng cookie
  cfg.setMaxAge(Duration.ofHours(1));                   // cache preflight
  var source = new UrlBasedCorsConfigurationSource();
  source.registerCorsConfiguration("/api/**", cfg);
  return source;
}

// Spring Security: phải bật cors, nếu không preflight OPTIONS bị chặn bởi filter xác thực
http.cors(Customizer.withDefaults());
```

> **Bẫy:** `allowedOrigins("*")` + `allowCredentials(true)` là **không hợp lệ** (trình duyệt từ chối). Và phản chiếu nguyên `Origin` của request vào response = mở cửa cho mọi trang web.

> **Bẫy:** lỗi CORS trên console đôi khi thực chất là **500 hoặc 401** từ server (response lỗi không có header CORS) — xem tab Network, đọc status thật.

---

# 9. Xác thực và phân quyền

## 9.1 Token lưu ở đâu?

| Cách | XSS đọc được token? | Cần chống CSRF? | Ghi chú |
|---|---|---|---|
| JWT trong `localStorage` | **Có** — một lỗ XSS là mất token | Không | Phổ biến nhưng rủi ro nhất |
| JWT trong bộ nhớ (biến JS) + refresh token trong cookie HttpOnly | Access token có thể bị dùng trong lúc XSS đang chạy | Có (cho endpoint refresh) | Phức tạp hơn |
| **Session cookie `HttpOnly; Secure; SameSite`** (cùng origin) | Không đọc được | Có (SameSite giảm phần lớn rủi ro + CSRF token) | **Khuyến nghị** cho SPA cùng domain |
| **BFF** (Backend-for-Frontend) giữ token OAuth, trình duyệt chỉ có session cookie | Không | Có | Khuyến nghị khi đăng nhập qua OAuth2/OIDC (Keycloak, Auth0…) |

> **Quy tắc:** trình duyệt **không giữ** access token dài hạn nếu tránh được. SPA cùng domain với API → session cookie `HttpOnly`. Dùng OAuth2/OIDC → mô hình BFF (Spring Cloud Gateway hoặc Spring Boot với `oauth2Login` làm BFF), trình duyệt chỉ thấy cookie.

## 9.2 Luồng BFF với OIDC

```text
Trình duyệt          BFF (Spring, cùng domain)              Identity Provider (Keycloak)
    | GET /login  -------> redirect -------------------------> trang đăng nhập
    | <-------------------------- redirect về /login/oauth2/code?code=...
    |                     BFF đổi code lấy token (server-to-server), lưu token trong session
    | <-- Set-Cookie: SESSION=...; HttpOnly; Secure; SameSite=Lax
    | GET /api/orders (cookie tự gửi)
    |                     BFF gắn "Authorization: Bearer <access_token>" -> order-service
```

## 9.3 CSRF khi dùng cookie

Cookie tự động đi kèm request → trang độc hại có thể khiến trình duyệt gửi `POST /api/orders/42/cancel` kèm cookie của bạn.

Phòng thủ:

1. Cookie `SameSite=Lax` (hoặc `Strict`) — chặn phần lớn request cross-site có cookie.
2. **CSRF token**: Spring Security đặt cookie `XSRF-TOKEN` (đọc được bởi JS), FE gửi lại trong header `X-XSRF-TOKEN` cho mọi request thay đổi dữ liệu.

```java
http.csrf(csrf -> csrf
    .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
    // + CsrfTokenRequestHandler phù hợp cho SPA: xem mục "Single-Page Applications"
    //   trong tài liệu Spring Security; các bản mới có sẵn cấu hình csrf.spa()
);
```

```ts
// FE: middleware cho openapi-fetch
function readCookie(name: string) {
  return document.cookie.split('; ').find(c => c.startsWith(name + '='))?.split('=')[1];
}

api.use({
  onRequest({ request }) {
    if (!['GET', 'HEAD', 'OPTIONS'].includes(request.method)) {
      const token = readCookie('XSRF-TOKEN');
      if (token) request.headers.set('X-XSRF-TOKEN', decodeURIComponent(token));
    }
    return request;
  },
});
```

## 9.4 Xử lý 401/403 tập trung

```ts
api.use({
  onResponse({ response }) {
    if (response.status === 401) {
      queryClient.clear();
      window.location.assign(`/login?returnTo=${encodeURIComponent(location.pathname + location.search)}`);
    }
    return response;
  },
});
```

```tsx
// Bảo vệ route
export function RequireAuth() {
  const { data: me, isPending } = useMe();       // GET /api/me
  const location = useLocation();
  if (isPending) return <PageSpinner />;
  if (!me) return <Navigate to="/login" state={{ from: location }} replace />;
  return <Outlet />;
}

// Ẩn/hiện theo quyền
{me.permissions.includes('ORDER_CANCEL') && <CancelButton id={order.id} />}
```

> **Quy tắc vàng:** ẩn nút ở FE chỉ là **trải nghiệm người dùng**, không phải bảo mật. Mọi kiểm tra quyền **phải** có ở Backend. Kẻ tấn công gọi thẳng API, không cần nút.

> **Bẫy:** `returnTo` lấy từ URL rồi `navigate(returnTo)` không kiểm tra → **open redirect**. Chỉ chấp nhận đường dẫn tương đối bắt đầu bằng `/` và không bắt đầu bằng `//`.

---

# 10. Form và validation

```tsx
import { useForm, useFieldArray } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const orderSchema = z.object({
  customerId: z.number().int().positive(),
  note: z.string().max(500).optional(),
  lines: z.array(z.object({
    sku: z.string().min(1, 'Bắt buộc'),
    qty: z.number().int().min(1, 'Tối thiểu 1'),
  })).min(1, 'Cần ít nhất một sản phẩm'),
});
type OrderInput = z.infer<typeof orderSchema>;   // kiểu TS sinh từ schema

export function OrderForm({ onCreated }: { onCreated: (id: number) => void }) {
  const form = useForm<OrderInput>({
    resolver: zodResolver(orderSchema),
    defaultValues: { lines: [{ sku: '', qty: 1 }] },
  });
  const lines = useFieldArray({ control: form.control, name: 'lines' });
  const create = useCreateOrder();

  const onSubmit = form.handleSubmit(async (values) => {
    try {
      const order = await create.mutateAsync(values);
      onCreated(order.id);
    } catch (e) {
      if (e instanceof ApiError && e.problem.errors) {
        // Map lỗi validation của Backend vào đúng ô
        for (const { field, message } of e.problem.errors) {
          form.setError(field as any, { type: 'server', message });
        }
      } else {
        form.setError('root', { message: e instanceof Error ? e.message : 'Lỗi không xác định' });
      }
    }
  });

  return (
    <form onSubmit={onSubmit} noValidate>
      {lines.fields.map((f, i) => (
        <div key={f.id}>
          <input {...form.register(`lines.${i}.sku`)} placeholder="SKU" />
          <input type="number" {...form.register(`lines.${i}.qty`, { valueAsNumber: true })} />
          <span role="alert">{form.formState.errors.lines?.[i]?.qty?.message}</span>
          <button type="button" onClick={() => lines.remove(i)}>Xoá</button>
        </div>
      ))}
      <button type="button" onClick={() => lines.append({ sku: '', qty: 1 })}>Thêm dòng</button>
      {form.formState.errors.root && <p role="alert">{form.formState.errors.root.message}</p>}
      <button type="submit" disabled={form.formState.isSubmitting}>Tạo đơn</button>
    </form>
  );
}
```

| Lớp validation | Mục đích |
|---|---|
| FE (Zod) | Phản hồi tức thì, đỡ request thừa — **chỉ là tiện ích** |
| BE (Bean Validation) | **Bắt buộc** — nguồn sự thật |
| DB (constraint) | Lưới an toàn cuối cùng |

> **Mẹo:** đường dẫn field trong lỗi của Backend (`lines[0].qty`) và của React Hook Form (`lines.0.qty`) khác nhau — chuẩn hoá một lần ở hàm map lỗi.

---

# 11. Client state

Phần lớn "state" của app thực ra là server state (TanStack Query lo). Phần còn lại:

| Phạm vi | Dùng |
|---|---|
| Trong một component | `useState`, `useReducer` |
| Filter/trang/sắp xếp | URL (`useSearchParams`) |
| Vài component gần nhau | Nâng state lên component cha chung |
| Toàn app, ít đổi (user, theme, ngôn ngữ) | Context |
| Toàn app, đổi nhiều (giỏ hàng, wizard nhiều bước) | **Zustand** (nhẹ) hoặc Redux Toolkit (team lớn, cần devtools/kỷ luật) |
| Giữ qua lần mở trình duyệt | `localStorage` (không lưu token/dữ liệu nhạy cảm) |

```ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

type CartState = {
  lines: { sku: string; qty: number }[];
  add: (sku: string) => void;
  clear: () => void;
};

export const useCart = create<CartState>()(persist((set) => ({
  lines: [],
  add: (sku) => set(s => {
    const found = s.lines.find(l => l.sku === sku);
    return {
      lines: found
        ? s.lines.map(l => l.sku === sku ? { ...l, qty: l.qty + 1 } : l)
        : [...s.lines, { sku, qty: 1 }],
    };
  }),
  clear: () => set({ lines: [] }),
}), { name: 'cart' }));

// Component chỉ render lại khi phần nó chọn thay đổi
const count = useCart(s => s.lines.reduce((n, l) => n + l.qty, 0));
```

> **Bẫy:** copy dữ liệu từ TanStack Query sang Zustand/Redux "cho tiện" → hai nguồn sự thật, lệch nhau ngay khi refetch. Server state để nguyên trong Query cache.

---

# 12. Styling và UI component

| Cách | Ưu | Nhược |
|---|---|---|
| CSS Modules (`Button.module.css`) | Có sẵn trong Vite, class được scope theo file | Tự viết nhiều CSS |
| Tailwind CSS | Rất nhanh, nhất quán theo design token | Class dài trong JSX |
| Thư viện component (MUI, Ant Design, Mantine) | Có ngay bảng, form, date picker | Khó tuỳ biến sâu, bundle lớn hơn |
| Headless + copy-paste (Radix UI, shadcn/ui) | Truy cập tốt, kiểm soát code | Phải tự ghép |

Gợi ý cho app nội bộ/admin của team Backend: **một thư viện component đầy đủ** (Mantine/Ant Design/MUI) để có ngay bảng, form, modal, thông báo — tập trung vào nghiệp vụ.

**Accessibility (a11y) tối thiểu:**

- Dùng đúng thẻ: `<button>` cho hành động, `<a href>` cho điều hướng, `<label>` gắn với input.
- Ảnh có `alt`; icon-only button có `aria-label`.
- Điều khiển được bằng bàn phím (Tab, Enter, Esc); focus hiển thị rõ.
- Thông báo lỗi có `role="alert"`.
- Kiểm tra bằng Lighthouse / axe DevTools.

---

# 13. Security phía Frontend

## 13.1 XSS

React **tự escape** mọi giá trị trong `{...}`. Lỗ hổng xuất hiện khi bỏ qua cơ chế này:

| Nguy hiểm | Thay bằng |
|---|---|
| `<div dangerouslySetInnerHTML={{ __html: comment }} />` | Render text thường; nếu buộc phải hiển thị HTML → sanitize bằng DOMPurify |
| `<a href={user.website}>` với giá trị `javascript:alert(1)` | Kiểm tra URL chỉ `http:`/`https:` |
| `eval`, `new Function`, `setTimeout("string")` | Không dùng |
| Chèn dữ liệu người dùng vào `<script>` / style | Không làm |

## 13.2 Content Security Policy

Header do nginx/Ingress trả về, giới hạn trình duyệt chỉ chạy script từ nguồn cho phép — lưới an toàn khi XSS lọt qua:

```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

Bắt đầu bằng `Content-Security-Policy-Report-Only` để xem cái gì bị chặn trước khi bật thật.

## 13.3 Bí mật trong bundle

**Mọi thứ trong bundle JS đều công khai.** Ai cũng mở DevTools đọc được.

- Không đặt API key bí mật, mật khẩu, khoá ký JWT trong code FE hoặc biến `VITE_*`.
- Key "public" (Google Maps browser key, Sentry DSN) phải được **giới hạn domain** ở phía nhà cung cấp.
- Cần gọi API bên thứ ba bằng key bí mật → gọi qua Backend.

## 13.4 Chuỗi cung ứng npm

- Commit lockfile; CI dùng `pnpm install --frozen-lockfile`.
- `pnpm audit` / Dependabot / Renovate; xem kỹ thư viện ít người dùng trước khi thêm.
- pnpm mặc định không chạy script `postinstall` của dependency trừ khi được cho phép — giữ hành vi này.
- Không thêm thư viện cho việc vài dòng code làm được.

---

# 14. Hiệu năng

## 14.1 Đo trước

| Chỉ số (Core Web Vitals) | Ý nghĩa | Tốt |
|---|---|---|
| **LCP** (Largest Contentful Paint) | Nội dung chính hiện ra sau bao lâu | ≤ 2.5s |
| **INP** (Interaction to Next Paint) | Bấm xong bao lâu thì giao diện phản hồi | ≤ 200ms |
| **CLS** (Cumulative Layout Shift) | Bố cục có nhảy lung tung không | ≤ 0.1 |

Công cụ: Chrome DevTools (Performance, Network, Lighthouse), React DevTools Profiler, thư viện `web-vitals` gửi số liệu thật về server.

## 14.2 Bundle

```bash
pnpm build                                  # Vite in kích thước từng chunk
pnpm dlx vite-bundle-visualizer             # xem thư viện nào chiếm chỗ
```

- **Code splitting theo route** bằng `lazy()` ([Chương 5](#5-routing)) — trang admin nặng không làm chậm trang chủ.
- Import đúng phần cần: `import { format } from 'date-fns'`, tránh thư viện "khổng lồ" cho việc nhỏ.
- Ảnh: định dạng hiện đại (WebP/AVIF), đúng kích thước, `loading="lazy"`, khai báo `width`/`height` để tránh CLS.

## 14.3 Render

- Danh sách hàng nghìn dòng → **virtualization** (TanStack Virtual) — chỉ render phần đang nhìn thấy.
- Ô tìm kiếm gọi API → debounce ([4.7](#47-custom-hook--tái-sử-dụng-logic)).
- Giữ state ở **gần nơi dùng** nhất; state đặt ở gốc app làm cả cây render lại.
- Bật React Compiler hoặc dùng `memo`/`useMemo` cho chỗ **đã đo** là chậm.

## 14.4 Mạng

- File có hash trong tên → `Cache-Control: immutable`, 1 năm; `index.html` → `no-cache` (xem Docker guide Chương 6).
- Nén gzip/brotli ở nginx/CDN.
- HTTP/2 hoặc HTTP/3 ở Ingress/CDN.
- `staleTime` hợp lý trong TanStack Query để không refetch thừa.
- Prefetch dữ liệu trang kế tiếp khi hover link: `queryClient.prefetchQuery(...)`.

---

# 15. Testing

## 15.1 Kim tự tháp

| Tầng | Công cụ | Kiểm tra gì | Tỉ lệ |
|---|---|---|---|
| Unit | Vitest | Hàm thuần: format tiền, map lỗi, reducer | Nhiều |
| Component/integration | Vitest + Testing Library + MSW | Màn hình hoạt động đúng với API giả | **Nhiều nhất, giá trị cao nhất** |
| E2E | Playwright | Luồng chính chạy trên trình duyệt thật với BE thật/staging | Ít, chỉ luồng quan trọng |

## 15.2 Cấu hình Vitest

```ts
// vite.config.ts (thêm)
/// <reference types="vitest/config" />
export default defineConfig({
  // ...
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    globals: true,
  },
});
```

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest';
import { server } from './server';
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

## 15.3 Mock API bằng MSW (như WireMock)

```ts
// src/test/server.ts
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/orders', () =>
    HttpResponse.json({ items: [{ id: 1, status: 'NEW', total: '100.00', createdAt: '2026-12-01T00:00:00Z' }], nextCursor: null }),
  ),
];
export const server = setupServer(...handlers);
```

## 15.4 Test component như người dùng

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('thanh toán đơn hàng mới', async () => {
  server.use(
    http.post('/api/orders/1/pay', () =>
      HttpResponse.json({ id: 1, status: 'PAID', total: '100.00', createdAt: '2026-12-01T00:00:00Z' })),
  );
  renderWithProviders(<OrderDetailPage />, { route: '/orders/1' });

  await userEvent.click(await screen.findByRole('button', { name: /thanh toán/i }));

  expect(await screen.findByText(/PAID/)).toBeInTheDocument();
});

test('hiển thị lỗi khi đơn không thể thanh toán', async () => {
  server.use(
    http.post('/api/orders/1/pay', () =>
      HttpResponse.json({ status: 409, code: 'ORDER_NOT_PAYABLE', detail: 'Order already cancelled' }, { status: 409 })),
  );
  renderWithProviders(<OrderDetailPage />, { route: '/orders/1' });
  await userEvent.click(await screen.findByRole('button', { name: /thanh toán/i }));
  expect(await screen.findByRole('alert')).toHaveTextContent(/already cancelled/i);
});
```

> **Quy tắc Testing Library:** tìm phần tử theo **vai trò và chữ người dùng thấy** (`getByRole('button', { name })`, `getByLabelText`), không theo class CSS hay cấu trúc DOM. Test bền khi đổi giao diện, và gián tiếp kiểm tra accessibility.

`renderWithProviders` là helper bọc component trong `QueryClientProvider` (mỗi test một `QueryClient` mới, `retry: false`) và router bộ nhớ (`createMemoryRouter`).

## 15.5 E2E với Playwright

```ts
// e2e/order.spec.ts
import { test, expect } from '@playwright/test';

test('tạo và thanh toán đơn', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('demo@shop.test');
  await page.getByLabel('Mật khẩu').fill(process.env.E2E_PASSWORD!);
  await page.getByRole('button', { name: 'Đăng nhập' }).click();

  await page.getByRole('link', { name: 'Tạo đơn' }).click();
  await page.getByPlaceholder('SKU').fill('SKU-001');
  await page.getByRole('button', { name: 'Tạo đơn' }).click();

  await expect(page.getByText(/Đơn #\d+/)).toBeVisible();
  await page.getByRole('button', { name: 'Thanh toán' }).click();
  await expect(page.getByText('PAID')).toBeVisible();
});
```

Chạy E2E trong CI với toàn bộ hệ thống bằng `docker compose up -d --wait` (Docker guide Chương 10), dữ liệu seed cố định, tài khoản test riêng.

---

# 16. Build và cấu hình theo môi trường

## 16.1 Biến môi trường của Vite được nhúng lúc build

```ts
// .env.development
VITE_APP_NAME=Shop (dev)

// code
const name = import.meta.env.VITE_APP_NAME;
```

- Chỉ biến bắt đầu bằng `VITE_` được đưa vào bundle.
- Giá trị bị **thay thế bằng chữ** lúc `pnpm build` → image build cho staging mang giá trị staging vĩnh viễn.

Điều này mâu thuẫn với nguyên tắc **"build một lần, deploy nhiều môi trường"** (Docker guide 11.1).

## 16.2 Ba cách giải quyết

| Cách | Mô tả | Khi nào |
|---|---|---|
| **Đường dẫn tương đối** | FE gọi `/api`, Ingress/nginx định tuyến | Phần lớn trường hợp — không cần cấu hình gì |
| **Runtime config file** | Container khởi động sinh `/config.json` từ biến môi trường; FE tải file này trước khi render | Cần URL/feature flag khác nhau theo môi trường (Sentry DSN, URL IdP) |
| Build riêng mỗi môi trường | `pnpm build --mode staging` | Chỉ khi chấp nhận image khác nhau |

Runtime config:

```ts
// src/config.ts
export type RuntimeConfig = { sentryDsn?: string; oidcIssuer?: string; features: Record<string, boolean> };

export async function loadConfig(): Promise<RuntimeConfig> {
  const res = await fetch('/config.json', { cache: 'no-store' });
  return res.json();
}

// main.tsx
loadConfig().then(cfg => {
  createRoot(document.getElementById('root')!).render(
    <ConfigContext.Provider value={cfg}><App /></ConfigContext.Provider>,
  );
});
```

Trong Kubernetes: mount `config.json` từ một `ConfigMap` vào `/usr/share/nginx/html/config.json` (nhớ `Cache-Control: no-cache` cho file này).

## 16.3 Script trong package.json

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "typecheck": "tsc -b --noEmit",
    "test": "vitest",
    "test:ci": "vitest run --coverage",
    "e2e": "playwright test",
    "api:gen": "openapi-typescript http://localhost:8080/v3/api-docs -o src/api/schema.d.ts"
  }
}
```

> **Bẫy:** `vite build` **không** kiểm tra kiểu TypeScript (chỉ bỏ kiểu đi). Phải chạy `tsc` trong `build` hoặc CI, nếu không lỗi kiểu vẫn lên production.

---

# 17. Deploy: Docker, Kubernetes, CDN

## 17.1 Image

Dockerfile multi-stage (Node build → nginx unprivileged) và `nginx.conf` có SPA fallback + cache header: xem `docker-container-guide.md` Chương 6. Thêm header bảo mật ở [13.2](#132-content-security-policy).

## 17.2 Kubernetes: cùng domain với API

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: shop
spec:
  replicas: 2
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      securityContext: { runAsNonRoot: true }
      containers:
        - name: web
          image: ghcr.io/acme/web:1.2.0
          ports: [{ containerPort: 8080 }]
          readinessProbe:
            httpGet: { path: /, port: 8080 }
          resources:
            requests: { cpu: 20m, memory: 32Mi }
            limits:   { memory: 128Mi }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
            - { name: runtime-config, mountPath: /usr/share/nginx/html/config.json, subPath: config.json }
      volumes:
        - { name: tmp, emptyDir: {} }
        - name: runtime-config
          configMap: { name: web-config }
---
apiVersion: v1
kind: Service
metadata: { name: web, namespace: shop }
spec:
  selector: { app: web }
  ports: [{ port: 80, targetPort: 8080 }]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  namespace: shop
spec:
  ingressClassName: nginx
  tls:
    - hosts: [shop.example.com]
      secretName: shop-tls
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend: { service: { name: order-service, port: { number: 80 } } }
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```

> **Lưu ý:** image `nginx-unprivileged` với `readOnlyRootFilesystem` cần thư mục ghi được cho cache/pid — mount `emptyDir` vào `/tmp` (và các đường dẫn mà cấu hình nginx dùng). Kiểm tra log nếu container không khởi động.

> **Lưu ý:** subPath mount ConfigMap **không** tự cập nhật khi ConfigMap đổi — cần rollout lại Deployment. Ingress NGINX của cộng đồng đã ngừng phát triển; nhiều cluster chuyển sang Gateway API — xem K8s guide Chương 11.

## 17.3 Rolling deploy và file JS cũ

```text
Người dùng mở trang lúc v1 -> index.html v1 -> tham chiếu /assets/index-AAA.js
Deploy v2 (pod mới chỉ có index-BBB.js)
Người dùng chuyển trang -> lazy-load /assets/OrderPage-AAA.js -> 404 -> màn hình lỗi
```

Cách xử lý:

- Bắt lỗi tải chunk (`vite:preloadError` / lỗi import động) → reload trang một lần.
- Hoặc lưu asset lên **object storage/CDN và giữ các phiên bản cũ** vài ngày, chỉ thay `index.html`.

## 17.4 CDN / object storage

SPA là file tĩnh → có thể không cần container: upload `dist/` lên S3/GCS + CloudFront/Cloud CDN (hoặc Cloudflare Pages, Netlify). Cấu hình:

- Lỗi 404/403 → trả `index.html` (SPA fallback).
- Đường dẫn `/api/*` → origin là Load Balancer của API (vẫn cùng domain).
- Cache header như [14.4](#144-mạng).

| | nginx trong K8s | CDN + object storage |
|---|---|---|
| Hạ tầng | Dùng chung cluster sẵn có | Thêm dịch vụ cloud |
| Hiệu năng toàn cầu | Phụ thuộc vị trí cluster | Tốt (edge) |
| Giữ asset cũ khi deploy | Khó | Dễ |
| Runtime config | ConfigMap | File riêng trên bucket |

## 17.5 CI cho FE

```yaml
# .github/workflows/web.yml (rút gọn)
jobs:
  web:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: web } }
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: web/.nvmrc, cache: pnpm, cache-dependency-path: web/pnpm-lock.yaml }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test:ci
      - run: pnpm build
      # build + push image: xem docker-container-guide.md Chương 15
```

---

# 18. Observability phía Frontend

Backend có log, metric, trace. FE chạy trên máy người dùng — nếu không thu thập thì **không biết** người dùng gặp lỗi gì.

| Cần | Công cụ |
|---|---|
| Lỗi JS + stack trace (đã map source map) | Sentry, hoặc OpenTelemetry + backend riêng |
| Core Web Vitals người dùng thật | `web-vitals` → endpoint thu thập / RUM của nhà cung cấp |
| Trace nối FE → BE | OpenTelemetry Web: tự thêm header `traceparent` vào `fetch` |
| Phiên làm việc | Session replay (cân nhắc quyền riêng tư, che dữ liệu nhạy cảm) |

```tsx
// Error boundary cho route — không để cả app trắng trang vì một component lỗi
function RouteError() {
  const error = useRouteError();
  useEffect(() => { reportError(error); }, [error]);
  return <ErrorPage error={error} />;
}
```

Nối trace end-to-end:

```text
Trình duyệt (span "click Thanh toán")
   -> fetch /api/orders/42/pay  [traceparent: 00-4bf92f...-01]
      -> order-service (Micrometer Tracing nhận traceparent) -> span DB, span Kafka
Một traceId đi suốt -> tra được trong Tempo/Jaeger từ cú bấm tới câu SQL
```

> **Production:** upload **source map** lên Sentry trong CI nhưng **không** public source map trên CDN nếu không muốn lộ mã nguồn. Che PII (email, số điện thoại) trước khi gửi sự kiện lỗi.

---

# 19. Lab

Mục tiêu chung: UI quản lý đơn hàng cho `order-service` (Spring Boot + Postgres) đã dựng ở Docker guide Lab 3.

## Lab 1 — Khởi tạo

1. `pnpm create vite web --template react-ts`, bật `strict`, thêm ESLint/Prettier.
2. Cấu hình proxy `/api` → `http://localhost:8080` ([8.2](#82-cách-tốt-nhất-cùng-origin-không-cần-cors)).
3. Trang `/orders` gọi `fetch('/api/orders')` bằng `useEffect` + `useState`. Ghi lại những gì phải tự xử lý (loading, error, huỷ request, race condition khi đổi filter nhanh).

## Lab 2 — TanStack Query và OpenAPI

1. Thêm springdoc vào BE, chạy `pnpm api:gen`.
2. Viết lại Lab 1 bằng `openapi-fetch` + `useQuery`. Bật React Query Devtools, quan sát cache khi chuyển trang qua lại.
3. Đổi tên một field ở BE, sinh lại schema → `tsc` báo lỗi ở đâu?

## Lab 3 — Danh sách có filter, phân trang

1. Filter theo trạng thái và khoảng ngày, lưu trên URL (`useSearchParams`).
2. BE trả phân trang cursor (keyset); FE dùng `useInfiniteQuery` + nút "Tải thêm".
3. Ô tìm kiếm theo email khách có debounce 300ms. Mở tab Network kiểm tra số request.

## Lab 4 — Form tạo đơn và lỗi từ Backend

1. Form nhiều dòng sản phẩm với React Hook Form + Zod.
2. BE bật Problem Details; trả lỗi validation có `errors[]`.
3. Tắt validation FE tạm thời → xác nhận lỗi từ BE hiện đúng dưới từng ô.
4. Gửi `Idempotency-Key`; bấm nút "Tạo đơn" thật nhanh hai lần (bỏ `disabled`) → BE có tạo trùng không?

## Lab 5 — Đăng nhập

1. Spring Security form login/session cookie (hoặc `oauth2Login` với Keycloak trong Docker Compose làm BFF).
2. `RequireAuth`, trang `/login` có `returnTo` (kiểm tra chống open redirect).
3. Bật CSRF bằng cookie; gửi header `X-XSRF-TOKEN` qua middleware. Thử gửi POST không có header → 403.
4. Ẩn nút "Huỷ đơn" khi thiếu quyền; gọi thẳng API bằng `curl` với cookie của user không có quyền → BE phải chặn.

## Lab 6 — Test

1. Unit test hàm `formatMoney` và hàm map lỗi `lines[0].qty` → `lines.0.qty`.
2. Component test trang chi tiết với MSW: thành công, 409, 500, 401.
3. Một test Playwright cho luồng đăng nhập → tạo đơn → thanh toán, chạy với `docker compose up --wait`.

## Lab 7 — Đóng gói và deploy

1. Dockerfile multi-stage + `nginx.conf` (Docker guide Chương 6), thêm CSP.
2. Chạy trên kind: Deployment + Service + Ingress cùng host với `order-service` ([17.2](#172-kubernetes-cùng-domain-với-api)).
3. Runtime config qua ConfigMap; đổi giá trị, rollout lại, kiểm tra.
4. Deploy phiên bản mới trong khi đang mở trang cũ → tái hiện lỗi tải chunk ([17.3](#173-rolling-deploy-và-file-js-cũ)) và xử lý bằng reload.
5. Chạy Lighthouse, ghi LCP/INP/CLS; thêm lazy route và so sánh kích thước bundle.

---

# 20. Troubleshooting playbook

| Triệu chứng | Nguyên nhân thường gặp | Kiểm tra | Xử lý |
|---|---|---|---|
| Console: `blocked by CORS policy` | Khác origin, BE thiếu cấu hình CORS; hoặc BE trả 401/500 không kèm header CORS | Tab Network: status thật của request/preflight | Dùng proxy/cùng origin; cấu hình CORS đúng; `http.cors()` trong Spring Security |
| Preflight `OPTIONS` trả 401/403 | Security filter chặn OPTIONS | Network | Bật CORS trong Spring Security |
| Đăng nhập xong vẫn 401 | Cookie không được gửi: thiếu `credentials: 'include'` khi khác origin; `SameSite`/`Secure` sai; domain cookie sai | DevTools → Application → Cookies | Cùng origin; `Secure` cần HTTPS (localhost được miễn) |
| POST trả 403, GET bình thường | Thiếu CSRF token | Header request có `X-XSRF-TOKEN`? | Middleware gửi token ([9.3](#93-csrf-khi-dùng-cookie)) |
| Refresh trang con → 404 | Server thiếu SPA fallback | | `try_files $uri /index.html` |
| Trắng trang sau deploy | `index.html` cũ bị cache trỏ tới JS đã xoá | Network: JS 404 | `no-cache` cho `index.html`; reload khi lỗi chunk |
| API gọi hai lần ở dev | `StrictMode` chạy effect hai lần | Chỉ ở dev? | Bình thường; dùng TanStack Query |
| `Cannot read properties of undefined` | Dữ liệu chưa tải xong, hoặc API trả khác kiểu | | Xử lý `isPending`; sinh kiểu từ OpenAPI; bật `strict` |
| Số tiền/ID sai lệch vài đơn vị | JSON number vượt 2^53 hoặc tính tiền bằng float | Response thô | Trả string từ BE ([7.3](#73-quy-ước-dữ-liệu)) |
| Giờ hiển thị lệch 7 tiếng | BE trả thời gian không có timezone (`LocalDateTime`) | Response thô có `Z`/offset? | BE trả `Instant`/`OffsetDateTime` ISO-8601 |
| Giao diện không cập nhật sau `setState` | Sửa object/array tại chỗ (mutation) | | Tạo object mới ([3.5](#35-bất-biến)) |
| Vòng lặp render vô hạn | `setState` trong thân component hoặc effect thiếu/sai dependency | React DevTools Profiler | Dẫn xuất thay vì state; sửa dependency |
| Danh sách cũ sau khi tạo/sửa | Quên invalidate query | React Query Devtools | `invalidateQueries`/`setQueryData` trong `onSuccess` |
| Biến `VITE_*` là `undefined` | Thiếu tiền tố `VITE_`, hoặc thêm sau khi build | | Đặt đúng tên; build lại; cân nhắc runtime config |
| Build CI xanh nhưng lỗi kiểu ở IDE | `vite build` không type-check | | Thêm `tsc -b` vào build/CI |
| Trang chậm khi gõ vào ô tìm kiếm | Render lại cả danh sách lớn mỗi phím | Profiler | Debounce, virtualization, đặt state gần ô input |

---

# 21. Cheat sheet, checklist, roadmap

## 21.1 Cheat sheet

```bash
pnpm create vite web --template react-ts
pnpm install                    # --frozen-lockfile trong CI
pnpm add <pkg> / pnpm add -D <pkg>
pnpm dev                        # dev server + HMR
pnpm build && pnpm preview      # build production và xem thử
pnpm typecheck && pnpm lint
pnpm test / pnpm test:ci
pnpm exec playwright test --ui
pnpm api:gen                    # sinh kiểu từ OpenAPI
pnpm outdated / pnpm audit
```

```tsx
// Hooks hay dùng
const [v, setV] = useState(init);
useEffect(() => { /* sync */ return () => { /* cleanup */ }; }, [deps]);
const ctx = useContext(Ctx);
const { orderId } = useParams();
const [params, setParams] = useSearchParams();
const navigate = useNavigate();
const q = useQuery({ queryKey, queryFn });
const m = useMutation({ mutationFn, onSuccess });
const qc = useQueryClient(); qc.invalidateQueries({ queryKey });
const form = useForm<T>({ resolver: zodResolver(schema) });
```

## 21.2 Checklist trước khi lên production

**Hợp đồng với Backend**

- [ ] Kiểu TS sinh từ OpenAPI; CI fail khi lệch.
- [ ] Lỗi theo Problem Details, có `code` và `traceId`.
- [ ] Tiền/ID lớn là string; thời gian ISO-8601 có timezone.
- [ ] Mutation quan trọng gửi `Idempotency-Key`; nút bị disable khi đang gửi.

**Security**

- [ ] Không có bí mật trong bundle hay biến `VITE_*`.
- [ ] Không có access token dài hạn trong `localStorage`; cookie `HttpOnly; Secure; SameSite`.
- [ ] CSRF token cho request thay đổi dữ liệu (khi dùng cookie).
- [ ] Không `dangerouslySetInnerHTML` với dữ liệu người dùng (hoặc đã sanitize).
- [ ] CSP và các header bảo mật.
- [ ] Mọi kiểm tra quyền đều có ở Backend.

**Chất lượng**

- [ ] `strict` TypeScript; `tsc` chạy trong CI.
- [ ] Mỗi màn hình có loading / error / empty.
- [ ] Error boundary; lỗi gửi về Sentry/OTel.
- [ ] Component test cho luồng chính; vài E2E cho luồng sống còn.
- [ ] Accessibility cơ bản đạt (Lighthouse/axe).

**Deploy**

- [ ] Cùng origin với API (hoặc CORS chặt chẽ).
- [ ] SPA fallback; `index.html` no-cache; asset immutable.
- [ ] Một image cho mọi môi trường; runtime config nếu cần.
- [ ] Xử lý lỗi tải chunk sau deploy.
- [ ] Container non-root, read-only root filesystem.

## 21.3 Roadmap

| Giai đoạn | Mục tiêu | Chương |
|---|---|---|
| Tuần 1 | TS cho dev Java, React cốt lõi | 0–4 |
| Tuần 2 | Routing, TanStack Query, OpenAPI client | 5–7, Lab 1–3 |
| Tuần 3 | CORS, auth, form | 8–10, Lab 4–5 |
| Tuần 4 | State, UI, security, hiệu năng | 11–14 |
| Tuần 5 | Test, build, deploy, observability | 15–18, Lab 6–7 |
| Sau đó | Meta-framework (SSR) nếu cần SEO; design system; micro-frontend chỉ khi tổ chức thật sự cần | — |

Tài liệu nên đọc tiếp: `react.dev` (đặc biệt bài *You Might Not Need an Effect*, *Thinking in React*), tài liệu TanStack Query, `web.dev` (Core Web Vitals), OWASP Cheat Sheet (XSS, CSRF, HTML5 Security).

---

# 22. Từ điển thuật ngữ

| Thuật ngữ | Giải thích |
|---|---|
| a11y | Accessibility — khả năng tiếp cận cho mọi người dùng. |
| BFF | Backend-for-Frontend — server đứng giữa FE và các service, giữ token, ghép dữ liệu. |
| Bundle | File JS/CSS đã gộp và tối ưu để gửi cho trình duyệt. |
| Code splitting | Chia bundle thành nhiều phần, tải khi cần. |
| Component | Hàm trả về UI, nhận props. |
| Context | Cơ chế truyền giá trị xuống cây component không qua props. |
| CORS | Cross-Origin Resource Sharing. |
| CSP | Content Security Policy — giới hạn nguồn script/style/kết nối. |
| CSRF | Cross-Site Request Forgery. |
| Core Web Vitals | LCP, INP, CLS. |
| Debounce | Chờ người dùng ngừng thao tác một khoảng rồi mới xử lý. |
| DOM | Cây đối tượng biểu diễn trang trong trình duyệt. |
| Effect | Code chạy sau render để đồng bộ với hệ thống bên ngoài. |
| Error boundary | Component bắt lỗi render của cây con, hiển thị UI dự phòng. |
| HMR | Hot Module Replacement — cập nhật code không tải lại trang. |
| Hook | Hàm `use*` cho component dùng tính năng React. |
| Hydration | Gắn JS vào HTML đã render từ server. |
| Idempotency key | Khoá giúp server nhận diện request lặp lại. |
| Invalidate | Đánh dấu dữ liệu cache là cũ để tải lại. |
| JSX/TSX | Cú pháp giống HTML trong JS/TS. |
| Lockfile | File chốt phiên bản dependency chính xác. |
| MSW | Mock Service Worker — giả lập API ở tầng mạng. |
| Mutation | Thao tác ghi dữ liệu (TanStack Query). |
| Optimistic update | Cập nhật UI trước khi server xác nhận. |
| Origin | Bộ ba scheme + host + port. |
| Preflight | Request `OPTIONS` trình duyệt gửi trước request CORS phức tạp. |
| Problem Details | Định dạng lỗi chuẩn RFC 9457. |
| Props | Tham số truyền vào component. |
| Query key | Khoá cache của một truy vấn trong TanStack Query. |
| Render | React gọi component để tính UI. |
| SameSite | Thuộc tính cookie hạn chế gửi kèm request cross-site. |
| Server state | Dữ liệu mà nguồn sự thật nằm ở server. |
| Source map | File ánh xạ code đã build về code gốc. |
| SPA | Single-Page Application. |
| SSR | Server-Side Rendering. |
| Stale time | Thời gian dữ liệu cache được coi là còn mới. |
| State | Dữ liệu bên trong component, đổi thì component render lại. |
| Tree shaking | Loại bỏ code không dùng khi build. |
| Virtualization | Chỉ render phần danh sách đang hiển thị. |
| Vite | Công cụ dev server + build cho FE. |
| XSS | Cross-Site Scripting. |
| Zod | Thư viện khai báo schema và validate dữ liệu lúc chạy. |
