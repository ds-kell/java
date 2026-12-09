# Mobile với Flutter và React Native — Giáo trình cho Backend Developer

> **Mục tiêu:** Backend Developer hiểu đủ để tự dựng một app mobile (Android + iOS) gọi API Spring Boot, đọc và tổ chức được **cấu trúc project** của Flutter lẫn React Native, build, ký và phát hành app. Đồng thời biết phía backend cần chuẩn bị gì cho mobile: phiên bản app cũ tồn tại lâu, token, push notification, offline.
>
> **Cách học:** mỗi chương gồm *mental model* → *code/cấu trúc thư mục* → *bẫy production*. Chương 4–6 đi từng thư mục và từng file cấu hình, vì đây là phần làm người mới bối rối nhất. Lab ở [Chương 19](#19-lab) dựng app xem đơn hàng cho `order-service` bằng cả hai framework.
>
> **Stack chọn sẵn:**
> - **Flutter:** Flutter 3.x, Dart 3, `dio`, `go_router`, `flutter_secure_storage`, `drift`/`sqflite`. State bằng `ChangeNotifier`, nâng cấp lên Riverpod hoặc Bloc khi app lớn.
> - **React Native:** Expo (SDK mới), `expo-router`, TypeScript, TanStack Query, `expo-secure-store`, `expo-sqlite`.
>
> **Ví dụ thật:** hai project trong workspace `kell-project`. `auto-click-mobile` là Flutter + Kotlin native. `toeic-app` là Expo + expo-router, có widget Android và GitHub Actions release. Các khung **"Ví dụ thực tế"** trích từ hai project này.
>
> **Tài liệu đi kèm:** `frontend-react-guide.md` (React, TypeScript, TanStack Query; React Native dùng lại gần hết), `java-advanced-backend-guide.md` (OAuth2, API design), `deploy-case-study-kell.md` (`X-Request-Id` làm idempotency key).

---

## Mục lục

0. [Nhập môn: app mobile khác web ở đâu](#0-nhập-môn-app-mobile-khác-web-ở-đâu)
1. [Chọn hướng: native, Flutter hay React Native](#1-chọn-hướng-native-flutter-hay-react-native)
2. [Bên trong Flutter và React Native](#2-bên-trong-flutter-và-react-native)
3. [Cài môi trường](#3-cài-môi-trường)
4. [Cấu trúc project Flutter](#4-cấu-trúc-project-flutter)
5. [Cấu trúc project React Native với Expo](#5-cấu-trúc-project-react-native-với-expo)
6. [Hai thư mục native: android và ios](#6-hai-thư-mục-native-android-và-ios)
7. [Flutter cốt lõi cho dev Java](#7-flutter-cốt-lõi-cho-dev-java)
8. [React Native cốt lõi cho dev React](#8-react-native-cốt-lõi-cho-dev-react)
9. [Gọi API Spring Boot từ mobile](#9-gọi-api-spring-boot-từ-mobile)
10. [Lưu trữ local và offline](#10-lưu-trữ-local-và-offline)
11. [Gọi code native](#11-gọi-code-native)
12. [Push notification](#12-push-notification)
13. [Build, ký và phát hành](#13-build-ký-và-phát-hành)
14. [CI/CD cho mobile](#14-cicd-cho-mobile)
15. [Cập nhật app và tương thích ngược](#15-cập-nhật-app-và-tương-thích-ngược)
16. [Testing](#16-testing)
17. [Hiệu năng và debug](#17-hiệu-năng-và-debug)
18. [Security](#18-security)
19. [Lab](#19-lab)
20. [Troubleshooting playbook](#20-troubleshooting-playbook)
21. [Cheat sheet, checklist, roadmap](#21-cheat-sheet-checklist-roadmap)
22. [Từ điển thuật ngữ](#22-từ-điển-thuật-ngữ)

---

# 0. Nhập môn: app mobile khác web ở đâu

Với web, bạn deploy một lần thì mọi người dùng có bản mới ở lần tải trang kế tiếp. Với mobile thì khác:

```text
WEB                                          MOBILE
deploy ──> mọi user có bản mới ngay          build ──> ký ──> nộp store ──> duyệt (vài giờ – vài ngày)
                                                     ──> user TỰ cập nhật (hoặc không bao giờ)
rollback = deploy lại bản cũ                 rollback = KHÔNG có; chỉ phát hành bản mới hơn
1 phiên bản FE đang chạy                     N phiên bản app cùng gọi API của bạn, kéo dài nhiều tháng
code chạy trên server/browser bạn kiểm soát  code nằm trên máy user, có thể bị giải nén, đọc, sửa
luôn online                                  mất mạng, chuyển 4G/Wi-Fi, app bị OS kill khi chạy nền
```

Năm hệ quả cho người làm backend:

1. **API phải tương thích ngược rất lâu.** Đổi tên một field JSON có thể làm crash app phiên bản tháng trước mà bạn không thể sửa từ server. Xem [Chương 15](#15-cập-nhật-app-và-tương-thích-ngược).
2. **Không có secret nào an toàn trong app.** API key, client secret nhúng trong app đều đọc được. Mọi kiểm tra quyền phải nằm ở server. Xem [Chương 18](#18-security).
3. **Mạng không tin cậy.** Request có thể gửi đi rồi mất response. Retry phải an toàn, nghĩa là cần idempotency key. Xem [Chương 10](#10-lưu-trữ-local-và-offline).
4. **Không có cookie session kiểu trình duyệt.** App dùng access token và refresh token, lưu trong kho bảo mật của OS. Xem [Chương 9](#9-gọi-api-spring-boot-từ-mobile).
5. **Server chủ động gọi tới user** qua push notification (FCM/APNs) chứ không qua WebSocket lúc app đã tắt. Xem [Chương 12](#12-push-notification).

**Vòng đời app.** OS có thể dừng hoặc giết app bất kỳ lúc nào khi app không ở foreground. Một màn hình có 4 trạng thái chính:

```text
           mở app                 user bấm Home / có cuộc gọi
(không chạy) ──> resumed (foreground) ───────────────────────────> paused/inactive (background)
                     ^                                                   │
                     └──────────── quay lại app ─────────────────────────┤
                                                                         │ OS thiếu RAM
                                                                         v
                                                              bị kill (state trong RAM mất)
```

Hệ quả: dữ liệu user đang nhập dở phải lưu lại khi app chuyển sang `paused`. Timer, kết nối socket của app sẽ không chạy ổn định trong nền.

---

# 1. Chọn hướng: native, Flutter hay React Native

| Tiêu chí | Native (Kotlin + Swift) | Flutter | React Native (Expo) |
|---|---|---|---|
| Số codebase | 2 | 1 (Dart) | 1 (TypeScript) |
| Cách vẽ UI | Widget gốc của OS | **Tự vẽ** mọi pixel bằng engine riêng (Impeller) | Dùng **view gốc** của OS, điều khiển bằng JS |
| Giao diện giống hệt giữa hai OS | Không | Có (pixel-perfect) | Gần giống, vẫn có khác biệt nhỏ |
| Ngôn ngữ | Kotlin, Swift | Dart (dễ với dev Java) | TypeScript (dễ với dev web) |
| Dùng lại kiến thức/code web | Không | Ít | Nhiều: React, TanStack Query, Zod, logic TS |
| Truy cập API mới của OS | Ngay | Qua plugin hoặc MethodChannel | Qua module Expo hoặc Turbo Module |
| Cập nhật code không qua store (OTA) | Không | Có dịch vụ bên thứ ba (Shorebird) | Có sẵn (`expo-updates`) |
| Kích thước app tối thiểu | Nhỏ nhất | Lớn hơn vài MB (engine) | Lớn hơn vài MB (Hermes + RN) |

**Chọn nhanh:**

- Team đã có React/TypeScript, muốn chia sẻ code với web → **React Native + Expo**.
- Cần UI tuỳ biến nhiều, animation phức tạp, giao diện giống hệt nhau trên mọi máy, team quen Java/OOP → **Flutter**.
- App bám sâu vào phần cứng/OS (Accessibility, widget, Bluetooth, background service liên tục), hoặc app rất nhạy về hiệu năng → **native**, hoặc cross-platform cho UI và native cho phần lõi.

> **Ví dụ thực tế — "cross-platform cho UI, native cho phần OS".** `auto-click-mobile` dùng Flutter cho toàn bộ màn hình cấu hình, nhưng phần chạm vào app khác bắt buộc viết bằng Kotlin (`AutoClickAccessibilityService.kt`). README của project ghi rõ: Flutter không tự gửi thao tác chạm vào app khác được, nên Accessibility Service vẫn là native. Hai bên nói chuyện qua `MethodChannel` ([Chương 11](#11-gọi-code-native)). Đây là mô hình rất phổ biến.

---

# 2. Bên trong Flutter và React Native

## 2.1 Flutter

```text
┌──────────────── App (Dart) ────────────────┐
│ Widget tree: MaterialApp > Scaffold > ...  │   code của bạn
├────────────── Flutter framework (Dart) ────┤
│ widgets / rendering / animation / gestures │
├────────────── Flutter engine (C++) ────────┤
│ Impeller (vẽ bằng GPU), Dart runtime, text │
├────────────── Embedder ────────────────────┤
│ Android (Kotlin/Java) | iOS (Swift/ObjC)   │   android/ và ios/ trong project
└────────────────────────────────────────────┘
```

- **Dart được biên dịch AOT ra mã máy** ở bản release, nên không có trình thông dịch lúc chạy. Ở bản debug, Dart chạy JIT, nhờ đó có **hot reload** (sửa code, thấy kết quả trong khoảng 1 giây, giữ nguyên state).
- Flutter **không dùng button hay text field của OS**. Engine tự vẽ mọi thứ lên một canvas. Ưu điểm: giống hệt nhau trên mọi máy. Nhược điểm: không tự có "cảm giác native", và mọi tính năng OS phải đi qua plugin.
- Ba chế độ build: `debug` (JIT, chậm, có hot reload), `profile` (AOT + công cụ đo), `release` (AOT, tối ưu). **Không bao giờ đo hiệu năng ở debug.**

## 2.2 React Native

```text
┌────────────── JS/TS (React) ───────────────┐
│ <View><Text/><FlatList/></View>            │   code của bạn
├────────────── Hermes (JS engine) ──────────┤   biên dịch JS ra bytecode lúc build
├────────────── JSI (C++) ───────────────────┤   JS gọi thẳng C++, không serialize JSON
│ Fabric (renderer) | Turbo Modules | Codegen│   "New Architecture"
├────────────── Native ──────────────────────┤
│ android.view.View      |  UIView           │   view THẬT của OS
└────────────────────────────────────────────┘
```

- Bạn viết React. Mỗi `<View>` trở thành một view gốc của Android hoặc iOS. `<Text>` là `TextView` hoặc `UILabel` thật.
- **New Architecture** (JSI + Fabric + Turbo Modules) là mặc định ở các bản RN mới. Bridge JSON bất đồng bộ của kiến trúc cũ đã bị thay thế. Thư viện cũ chưa hỗ trợ New Architecture là nguồn lỗi build hay gặp.
- **Expo** là framework xây trên RN, giống quan hệ Next.js – React hay Spring Boot – Spring. Expo cung cấp:
  - bộ module có sẵn (camera, notification, sqlite, secure-store...),
  - `expo-router` (routing theo file),
  - **prebuild/CNG**: sinh thư mục `android/` `ios/` từ `app.json`,
  - EAS: dịch vụ build và submit trên cloud.

  Tài liệu chính thức của React Native hiện khuyên bắt đầu bằng một framework như Expo.

## 2.3 Hot reload ở hai bên

| | Flutter | React Native |
|---|---|---|
| Sửa UI/logic | Hot reload, giữ state | Fast Refresh, giữ state của component |
| Sửa `main()`, global, `initState` | Hot restart (mất state) | Reload (phím `r`) |
| Sửa code native, thêm plugin native, sửa `AndroidManifest`/`Info.plist`/`app.json` | **Build lại app** | **Build lại app** (`expo run:android` hoặc tạo dev build mới) |

Quy tắc chung: đổi Dart/JS thì reload. Đổi bất cứ thứ gì trong `android/`, `ios/` hoặc thêm thư viện có code native thì phải build lại.

---

# 3. Cài môi trường

Cả hai framework đều cần bộ công cụ native bên dưới:

| Thành phần | Dùng cho | Ghi chú |
|---|---|---|
| **JDK 17** | Gradle build Android | Dùng Temurin bản thường. Gradle hay lỗi khó hiểu với GraalVM hoặc JDK quá mới |
| **Android Studio + Android SDK** | Build Android, emulator, `adb` | Cài platform, build-tools, emulator image qua SDK Manager |
| **Xcode** (chỉ macOS) | Build iOS, simulator | Build iOS **bắt buộc** cần máy Mac (hoặc runner macOS trên CI, hoặc EAS cloud) |
| **CocoaPods** | Dependency native iOS | Flutter đang chuyển dần sang Swift Package Manager |
| Flutter SDK | Flutter | Quản lý version bằng `fvm`, giống `sdkman` |
| Node LTS | React Native | Quản lý bằng `fnm`/`nvm` |

```bash
# Flutter: kiểm tra toàn bộ môi trường, sửa từng dòng [✗] trước khi làm gì khác
flutter doctor -v

# React Native + Expo: tạo project và chạy kiểm tra
npx create-expo-app@latest my-app
cd my-app && npx expo-doctor

# Android: liệt kê thiết bị/emulator đang kết nối
adb devices
```

**Chạy trên đâu khi phát triển:**

- **Emulator/Simulator** là nhanh nhất. iOS Simulator chỉ chạy trên Mac.
- **Máy thật qua USB:** cần bật Developer options + USB debugging trên Android. Bắt buộc để thử push notification trên iOS, camera, Bluetooth, hiệu năng thật.
- **Expo Go:** app quét QR để chạy project Expo không cần build. Chỉ dùng được khi project **không có code native riêng**. Project thật thường dùng **development build** (`npx expo run:android` hoặc `eas build --profile development`).

> **Mẹo cho máy ít dung lượng:** Android SDK + emulator image dễ chiếm 20–40GB. Có thể không cài SDK local mà build Android hoàn toàn trên CI (GitHub Actions runner `ubuntu-latest` có sẵn Android SDK), rồi cài APK artifact lên máy thật. Đổi lại vòng lặp chậm hơn nhiều.

---

# 4. Cấu trúc project Flutter

## 4.1 Thư mục gốc

`flutter create --org com.example order_app` sinh ra:

```text
order_app/
├── pubspec.yaml            # ≈ pom.xml: tên, version, dependency, asset, font
├── pubspec.lock            # version chính xác đã resolve; COMMIT với app (không commit với package/thư viện)
├── analysis_options.yaml   # luật lint/analyzer, ≈ checkstyle + compiler warning
├── lib/                    # TOÀN BỘ code Dart của app, ≈ src/main/java
│   └── main.dart           # điểm vào: void main() => runApp(...)
├── test/                   # unit test + widget test (flutter test), ≈ src/test/java
├── integration_test/       # (tự tạo) test chạy trên emulator/máy thật
├── assets/                 # (tự tạo) ảnh, font, json; PHẢI khai báo trong pubspec.yaml
├── android/                # project Gradle Android THẬT, mở được bằng Android Studio
├── ios/                    # project Xcode THẬT: Runner.xcworkspace, Podfile
├── web/ macos/ windows/ linux/   # chỉ có nếu bật các nền tảng này
├── build/                  # output build — gitignore
└── .dart_tool/             # cache của tool (package_config...) — gitignore
```

Điểm mấu chốt: **`android/` và `ios/` là project native đầy đủ, được commit vào Git** và bạn được phép sửa (quyền, icon, signing, code Kotlin/Swift). Flutter chỉ "nhúng" phần Dart vào đó lúc build. Khác với Expo ở [Chương 5](#5-cấu-trúc-project-react-native-với-expo), nơi hai thư mục này thường được sinh lại.

## 4.2 `pubspec.yaml` đọc từng dòng

```yaml
name: order_app                 # tên package, dùng trong import 'package:order_app/...'
description: App xem đơn hàng
publish_to: 'none'              # app riêng, không publish lên pub.dev

version: 1.4.0+12               # <versionName>+<versionCode>
                                # Android: versionName=1.4.0, versionCode=12
                                # iOS:     CFBundleShortVersionString=1.4.0, CFBundleVersion=12
                                # Ghi đè lúc build: --build-name 1.4.1 --build-number 13

environment:
  sdk: ^3.5.0                   # version Dart; ^3.5.0 nghĩa là >=3.5.0 <4.0.0

dependencies:                   # ≈ <scope>compile</scope>
  flutter:
    sdk: flutter
  dio: ^5.7.0
  go_router: ^14.0.0
  flutter_secure_storage: ^9.2.0

dev_dependencies:               # ≈ <scope>test</scope> + plugin build
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0
  build_runner: ^2.4.0          # sinh code (json_serializable, freezed, drift)
  json_serializable: ^6.8.0

flutter:
  uses-material-design: true
  assets:
    - assets/images/            # thêm cả thư mục (dấu / ở cuối)
    - assets/config/countries.json
  fonts:
    - family: Inter
      fonts:
        - asset: assets/fonts/Inter-Regular.ttf
```

| Lệnh | Tương đương Maven |
|---|---|
| `flutter pub get` | `mvn dependency:resolve` |
| `flutter pub add dio` | thêm `<dependency>` |
| `flutter pub outdated` | `versions:display-dependency-updates` |
| `dart run build_runner build --delete-conflicting-outputs` | annotation processing (Lombok/MapStruct) |

> **Bẫy:** thêm ảnh vào `assets/` mà quên khai báo trong `pubspec.yaml` sẽ báo lỗi `Unable to load asset` lúc chạy, không phải lúc build. Sau khi sửa `pubspec.yaml` phải hot **restart**, hot reload không đủ.

## 4.3 Tổ chức `lib/`

Flutter không ép cấu trúc. Có hai cách phổ biến.

**Theo tầng (layer-first)**, hợp app nhỏ, một vài màn hình:

```text
lib/
├── main.dart
├── app/            # MaterialApp, theme, router
├── domain/         # model bất biến + interface repository
├── data/           # implement repository: gọi API, MethodChannel, DB
└── presentation/   # controller (state) + màn hình/widget
```

> **Ví dụ thực tế — `auto-click-mobile/lib`:**
>
> ```text
> lib/
> ├── main.dart                               # WidgetsFlutterBinding.ensureInitialized(); runApp(...)
> ├── app/app.dart, app/theme.dart
> ├── domain/clicker_repository.dart          # abstract class: getState(), start(), stop(), changes (Stream)
> ├── domain/clicker_state.dart, tap_action.dart   # model bất biến + fromMap()
> ├── data/clicker_platform_repository.dart   # implements ClickerRepository bằng MethodChannel
> └── presentation/clicker_controller.dart, home/home_page.dart
> ```
>
> Với dev Java, đây đúng là Hexagonal/Clean Architecture thu nhỏ:
> - `domain/` là port (interface),
> - `data/` là adapter (giống `FeignClient` hay `JpaRepository` impl),
> - `presentation/` là controller + view.
>
> Nhờ `ClickerRepository` là interface, widget test có thể thay bằng bản giả mà không cần Android.

**Theo tính năng (feature-first)**, hợp app nhiều màn hình, nhiều người làm:

```text
lib/
├── main.dart                  # chung cho mọi môi trường, hoặc tách:
├── main_dev.dart              #   flutter run -t lib/main_dev.dart
├── main_prod.dart
├── app/
│   ├── app.dart               # MaterialApp.router
│   ├── router.dart            # go_router: định nghĩa route, redirect khi chưa đăng nhập
│   ├── theme.dart
│   └── di.dart                # khởi tạo dependency (Dio, repository...)
├── core/                      # dùng chung, KHÔNG phụ thuộc feature nào
│   ├── network/api_client.dart        # Dio + interceptor auth, X-Request-Id
│   ├── network/api_exception.dart     # map lỗi HTTP/ProblemDetail -> exception có nghĩa
│   ├── storage/secure_store.dart
│   └── widgets/                       # nút, loading, error view dùng chung
├── features/
│   ├── auth/
│   │   ├── data/  auth_api.dart, token_repository.dart
│   │   ├── domain/ user.dart
│   │   └── presentation/ login_page.dart, auth_controller.dart
│   └── orders/
│       ├── data/
│       │   ├── order_api.dart             # gọi /api/orders
│       │   ├── order_dto.dart             # @JsonSerializable — khớp JSON của backend
│       │   └── order_repository_impl.dart # DTO -> domain, cache
│       ├── domain/
│       │   ├── order.dart                 # model app dùng (không lệ thuộc JSON)
│       │   └── order_repository.dart      # interface
│       └── presentation/
│           ├── order_list_page.dart
│           ├── order_detail_page.dart
│           ├── order_list_controller.dart
│           └── widgets/order_tile.dart
└── l10n/                      # app_vi.arb, app_en.arb — đa ngôn ngữ
```

Quy tắc phụ thuộc: `features/x` được import `core/`, không import thẳng `features/y` (nếu cần thì đưa phần chung lên `core/`). `domain/` không import `package:flutter` hay `dio`, giống như domain trong Spring không phụ thuộc Spring MVC.

> **Bẫy:** `test/` nên phản chiếu `lib/`: `lib/features/orders/data/order_repository_impl.dart` ↔ `test/features/orders/data/order_repository_impl_test.dart`. File test phải kết thúc bằng `_test.dart` thì `flutter test` mới chạy.

## 4.4 `analysis_options.yaml`

```yaml
include: package:flutter_lints/flutter.yaml   # bộ luật khuyến nghị

analyzer:
  exclude:
    - build/**
    - "**/*.g.dart"          # file sinh bởi build_runner
    - "**/*.freezed.dart"
  language:
    strict-casts: true
    strict-raw-types: true

linter:
  rules:
    prefer_const_constructors: true
    avoid_print: true        # dùng logger, không print
```

`flutter analyze` nên chạy trong CI và chặn merge khi có lỗi, giống `mvn verify` với checkstyle.

---

# 5. Cấu trúc project React Native với Expo

## 5.1 Hai kiểu project

| | **Expo (CNG — Continuous Native Generation)** | **Bare / RN CLI** |
|---|---|---|
| `android/`, `ios/` | **Sinh ra** từ `app.json` bằng `npx expo prebuild`; thường gitignore | Viết tay, commit vào Git |
| Sửa cấu hình native | Qua `app.json` và **config plugin** | Sửa trực tiếp Gradle/Xcode |
| Nâng version RN | Đổi SDK Expo, prebuild lại | Diff thủ công từng file native (Upgrade Helper) |
| Khi nào | Mặc định cho project mới | Project cũ, hoặc tích hợp RN vào app native có sẵn |

Mental model của Expo CNG: **`app.json` + `plugins/` là nguồn sự thật; `android/` và `ios/` là output build**, giống `target/` của Maven. Sửa tay vào `android/` sẽ mất ở lần prebuild sau.

## 5.2 Thư mục gốc

> **Ví dụ thực tế — `toeic-app` (rút gọn):**
>
> ```text
> toeic-app/
> ├── package.json          # dependency + script; "main": "expo-router/entry" (điểm vào là router)
> ├── package-lock.json     # khoá version; CI dùng `npm ci`
> ├── app.json              # cấu hình APP: tên, bundle id, icon, splash, quyền, plugin
> ├── eas.json              # profile build trên EAS: development / preview (apk) / production
> ├── metro.config.js       # cấu hình bundler Metro (≈ vite.config.ts của RN)
> ├── tsconfig.json         # strict + alias "@/*" -> "./src/*"
> ├── eslint.config.js      # eslint-config-expo
> ├── expo-env.d.ts         # type do Expo sinh
> ├── plugins/              # config plugin tự viết: sửa project native mỗi lần prebuild
> │   ├── withAndroidReleaseSigning.js
> │   └── withAndroidWidgetsOnly.js
> ├── scripts/              # build-android.sh, build-ios.sh, script sinh dữ liệu (.mjs)
> ├── assets/               # images/ (icon, splash, adaptive icon), audio/, dict.db (SQLite có sẵn)
> ├── src/                  # TOÀN BỘ code TypeScript (xem 5.4)
> ├── android/              # SINH RA bởi `expo prebuild` — không sửa tay
> ├── ios/                  # SINH RA bởi `expo prebuild`
> ├── dist/                 # APK đã build (nên gitignore)
> ├── AGENTS.md, CLAUDE.md  # hướng dẫn cho AI agent làm việc trong repo
> └── .github/workflows/release.yml   # push tag v* -> build APK đã ký + IPA -> GitHub Release
> ```

## 5.3 Các file cấu hình

**`package.json`**: dependency của Expo **không ghi version bừa**. Dùng `npx expo install <pkg>` để Expo chọn bản tương thích với SDK hiện tại (giống Spring Boot BOM quản lý version).

```json
{
  "main": "expo-router/entry",
  "scripts": {
    "start": "expo start",            // chạy Metro dev server
    "android": "expo run:android",    // prebuild + build + cài development build
    "ios": "expo run:ios",
    "lint": "expo lint"
  }
}
```

**`app.json`**: mọi thứ thuộc "danh tính" của app.

```jsonc
{
  "expo": {
    "name": "TOEIC Mỗi Ngày",                 // tên hiển thị dưới icon
    "slug": "toeic-moi-ngay",                 // id trên Expo/EAS
    "version": "1.0.0",                       // versionName / CFBundleShortVersionString
    "scheme": "toeicmoingay",                 // deep link toeicmoingay://...
    "orientation": "portrait",
    "userInterfaceStyle": "automatic",        // theo dark mode của máy
    "ios": {
      "bundleIdentifier": "com.example.toeic", // ID duy nhất trên App Store, KHÔNG đổi sau khi phát hành
      "buildNumber": "1",
      "infoPlist": { "ITSAppUsesNonExemptEncryption": false }
    },
    "android": {
      "package": "com.example.toeic",         // applicationId, KHÔNG đổi sau khi phát hành
      "versionCode": 1,                       // số nguyên, mỗi bản lên store phải tăng
      "adaptiveIcon": { "foregroundImage": "./assets/images/android-icon-foreground.png", "backgroundColor": "#2563EB" }
    },
    "plugins": [
      "expo-router",
      ["expo-splash-screen", { "image": "./assets/images/splash-icon.png", "backgroundColor": "#2563EB" }],
      "expo-sqlite",
      ["expo-notifications", { "color": "#2563EB" }],
      "./plugins/withAndroidReleaseSigning"   // plugin cục bộ
    ],
    "experiments": { "typedRoutes": true, "reactCompiler": true }
  }
}
```

Khi cần giá trị động theo môi trường (bundle id dev/prod, URL API), đổi `app.json` thành `app.config.ts` và đọc `process.env`.

**`eas.json`**: profile build, giống Maven profile.

```json
{
  "build": {
    "development": { "developmentClient": true, "distribution": "internal" },
    "preview":     { "distribution": "internal", "android": { "buildType": "apk" } },
    "production":  {}
  }
}
```

- `development` là app chứa dev menu, kết nối Metro, dùng hằng ngày.
- `preview` ra APK cài thẳng để test nội bộ.
- `production` ra AAB/IPA nộp store.

**`metro.config.js`**: bundler. Chỉ sửa khi cần thêm loại asset hoặc header.

> **Ví dụ thực tế:** `toeic-app` thêm `config.resolver.assetExts.push('db', 'wasm')` để Metro coi file từ điển `dict.db` và SQLite wasm (bản web) là asset. Nó cũng gắn header `Cross-Origin-Embedder-Policy`/`Opener-Policy` cho dev server, vì SQLite trên web cần `SharedArrayBuffer`.

**Config plugin**: hàm JS chạy lúc `prebuild` để sửa file native. Đây là cách "sửa Gradle" mà không mất khi sinh lại.

> **Ví dụ thực tế — `plugins/withAndroidReleaseSigning.js`:** dùng `withAppBuildGradle` của `expo/config-plugins` để chèn `signingConfigs.release` vào `android/app/build.gradle`. Mật khẩu keystore đọc từ Gradle property (`~/.gradle/gradle.properties`, `-P...` hoặc biến `ORG_GRADLE_PROJECT_...` trên CI), không bao giờ ghi vào repo. Thiếu khoá thì plugin rơi về khoá debug và **in cảnh báo**. Chuỗi đánh dấu `// [toeic] release signing` giúp plugin không chèn trùng khi chạy nhiều lần, tức là idempotent.

## 5.4 `src/` và routing theo file (expo-router)

expo-router biến **cây thư mục thành cây màn hình**, giống Next.js App Router:

```text
src/app/
├── _layout.tsx              # layout GỐC: provider (QueryClient, theme, auth), <Stack/>
├── index.tsx                # "/"  — thường redirect sang onboarding hoặc tab
├── onboarding.tsx           # "/onboarding"
├── (tabs)/                  # (group): KHÔNG thành đoạn URL, chỉ để gom màn hình dùng chung layout
│   ├── _layout.tsx          # <Tabs> — thanh tab dưới đáy
│   ├── _layout.web.tsx      # bản riêng khi chạy web (đuôi .web)
│   ├── home/index.tsx       # "/home"
│   ├── vocab/index.tsx      # "/vocab"
│   └── profile/index.tsx    # "/profile"
├── learn/
│   ├── quiz.tsx             # "/learn/quiz" — push lên trên tab, có nút back
│   └── lesson.tsx           # "/learn/lesson"
├── orders/[id].tsx          # route động "/orders/42" -> useLocalSearchParams().id
└── +not-found.tsx           # 404
```

```text
src/
├── app/          # CHỈ màn hình + layout (giữ mỏng)
├── components/   # UI dùng lại: ui.tsx, Icon.tsx, WordLookup.tsx...
├── lib/          # logic không UI: store, srs (lặp lại ngắt quãng), backup, reminders, dictionary
├── data/         # dữ liệu tĩnh JSON/TS đóng gói kèm app
├── theme/        # màu, spacing, typography
└── widgets/      # widget màn hình chính Android (expo-widgets)
```

**File theo nền tảng.** Metro tự chọn file theo đuôi, không cần `if (Platform.OS === ...)` rải khắp nơi:

```text
lib/widgetSync.android.ts   # dùng khi build Android
lib/widgetSync.ts           # mọi nền tảng khác (iOS, web) — thường là no-op
(tabs)/_layout.web.tsx      # dùng khi chạy web
```

`import { syncWidget } from '@/lib/widgetSync'` giữ nguyên ở nơi gọi. Hai file phải export **cùng chữ ký**.

> **Bẫy:** đặt component hoặc helper vào `src/app/` thì expo-router sẽ coi file đó là một route. Chỉ để màn hình trong `app/`, phần còn lại để ở `components/` và `lib/`.

## 5.5 Bare React Native (để đọc project cũ)

```text
MyApp/
├── index.js            # AppRegistry.registerComponent('MyApp', () => App)
├── App.tsx
├── app.json            # chỉ có name/displayName (KHÁC app.json của Expo)
├── metro.config.js, babel.config.js, react-native.config.js
├── android/  ios/      # commit vào Git, sửa trực tiếp
└── src/                # tự tổ chức; navigation bằng @react-navigation
```

---

# 6. Hai thư mục native: android và ios

Dù dùng Flutter hay RN, khi build, debug signing, thêm quyền hay đọc log lỗi, bạn đều phải đọc hai thư mục này.

## 6.1 `android/` — một project Gradle

```text
android/
├── settings.gradle(.kts)        # khai báo module; Flutter/RN plugin loader
├── build.gradle(.kts)           # cấu hình cấp project (repositories)
├── gradle.properties            # org.gradle.jvmargs, android.useAndroidX, newArchEnabled (RN)...
├── local.properties             # sdk.dir=..., flutter.sdk=... — ĐƯỜNG DẪN MÁY BẠN, gitignore
├── gradlew, gradlew.bat         # Gradle wrapper — luôn dùng ./gradlew, không dùng gradle cài máy
├── gradle/wrapper/gradle-wrapper.properties   # version Gradle
└── app/
    ├── build.gradle(.kts)       # QUAN TRỌNG NHẤT: applicationId, minSdk, targetSdk, versionCode, signing
    ├── proguard-rules.pro       # luật R8 (thu gọn/obfuscate) cho bản release
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml   # quyền, Activity, Service, intent-filter (deep link)
        │   ├── kotlin/<package>/MainActivity.kt
        │   └── res/                  # icon (mipmap-*), màu, styles, strings, xml/
        ├── debug/AndroidManifest.xml     # gộp vào main khi build debug
        └── profile/AndroidManifest.xml
```

`app/build.gradle.kts` của một app Flutter:

```kotlin
android {
    namespace = "com.example.order_app"
    compileSdk = flutter.compileSdkVersion

    defaultConfig {
        applicationId = "com.example.order_app"   // ID trên Google Play, không đổi được sau khi phát hành
        minSdk = 24                                // máy cũ nhất được cài
        targetSdk = flutter.targetSdkVersion       // Google Play bắt buộc nâng hằng năm
        versionCode = flutter.versionCode          // lấy từ pubspec: 1.4.0+12 -> 12
        versionName = flutter.versionName          //                         -> 1.4.0
    }

    signingConfigs {
        create("release") {
            // đọc từ key.properties (gitignore) hoặc biến môi trường CI
        }
    }
    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true
        }
    }
}
```

> **Bẫy kinh điển của Flutter:** template mặc định chỉ khai báo `<uses-permission android:name="android.permission.INTERNET"/>` trong `src/debug/` và `src/profile/` mà **không có trong `src/main/`**. Bản debug gọi API bình thường, bản release thì mọi request đều lỗi. Luôn thêm quyền INTERNET vào `src/main/AndroidManifest.xml`.

> **Ví dụ thực tế — `auto-click-mobile/android/app/src/main`:**
> - `kotlin/.../MainActivity.kt`: adapter MethodChannel, giữ thật mỏng.
> - `AutoClickAccessibilityService.kt`: overlay + gửi gesture.
> - `ClickerRuntime.kt`: lưu cấu hình native.
> - `res/xml/autoclick_accessibility_service.xml`: khai báo khả năng của Accessibility Service.
> - `AndroidManifest.xml`: đăng ký service với quyền `BIND_ACCESSIBILITY_SERVICE`.
>
> Phần native chỉ lo việc Flutter không làm được.

## 6.2 `ios/` — một project Xcode

```text
ios/
├── Runner.xcworkspace/        # MỞ FILE NÀY trong Xcode (khi dùng CocoaPods), không mở .xcodeproj
├── Runner.xcodeproj/          # project: target, build setting, signing team
├── Podfile, Podfile.lock      # dependency native iOS (≈ pom của phía iOS); commit Podfile.lock
├── Pods/                      # gitignore
├── Flutter/                   # (Flutter) Debug.xcconfig, Release.xcconfig, Generated.xcconfig
└── Runner/
    ├── AppDelegate.swift      # điểm vào native; đăng ký plugin, MethodChannel phía iOS
    ├── Info.plist             # tên hiển thị, URL scheme, CHUỖI GIẢI THÍCH QUYỀN
    ├── Runner.entitlements    # push notification, associated domains, keychain sharing
    └── Assets.xcassets/       # icon, launch image
```

`Info.plist` bắt buộc có chuỗi giải thích cho mỗi quyền nhạy cảm. Thiếu thì app **crash ngay** khi xin quyền, và Apple từ chối khi duyệt:

```xml
<key>NSCameraUsageDescription</key>
<string>Chụp ảnh hoá đơn để đính kèm vào đơn hàng</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>Gợi ý cửa hàng gần bạn</string>
```

Với Expo, khai báo các chuỗi này trong `app.json` → `ios.infoPlist` hoặc qua option của plugin (ví dụ `expo-audio` nhận `microphonePermission`). Đặt `false` cho quyền không dùng để không bị Apple hỏi.

## 6.3 Định danh và phiên bản — bảng tra

| Khái niệm | Android | iOS | Flutter | Expo |
|---|---|---|---|---|
| ID duy nhất của app | `applicationId` | Bundle Identifier | `android/app/build.gradle`, Xcode | `android.package`, `ios.bundleIdentifier` |
| Version hiển thị | `versionName` | `CFBundleShortVersionString` | `version: 1.4.0+12` (phần trước `+`) | `version` |
| Số build (phải tăng) | `versionCode` (int) | `CFBundleVersion` | phần sau `+` | `android.versionCode`, `ios.buildNumber` |
| Tên hiển thị | `android:label` | `CFBundleDisplayName` | manifest / Info.plist | `name` |

---

# 7. Flutter cốt lõi cho dev Java

## 7.1 Dart cho người viết Java

| Java | Dart |
|---|---|
| `final String name = "a";` | `final name = 'a';` (gán 1 lần lúc chạy) |
| `static final` hằng số | `const pi = 3.14;` (hằng lúc **biên dịch**) |
| `@Nullable String s` | `String? s` — null safety có trong hệ thống kiểu |
| `Objects.requireNonNull(s)` | `s!` (ném lỗi nếu null) · `s ?? 'mặc định'` · `s?.length` |
| Constructor + field | `Order(this.id, this.total);` (gán thẳng field) |
| Builder pattern | Named param: `Order({required this.id, this.note})` |
| `private` | Tiền tố `_`: `_cache` — riêng tư **trong file (library)**, không phải trong class |
| `interface` | Mọi class đều là interface ngầm: `class Fake implements OrderRepository` |
| `record` | `(int, String)` hoặc `({int id, String name})` |
| `sealed interface` + `switch` pattern | `sealed class Result` + `switch (r) { Ok(:final v) => ..., Err() => ... }` |
| `CompletableFuture<T>` | `Future<T>` + `async`/`await` |
| `Flux<T>` / `Stream` reactive | `Stream<T>` + `await for`, `listen` |
| Thread pool | **Isolate**. Dart đơn luồng cho mỗi isolate; việc nặng (parse JSON lớn) đẩy sang `Isolate.run(...)` |
| Lombok `@Value` + Jackson | `freezed` + `json_serializable` (sinh code bằng `build_runner`) |

```dart
sealed class OrderStatus {}
class Pending extends OrderStatus {}
class Paid extends OrderStatus { Paid(this.paidAt); final DateTime paidAt; }
class Cancelled extends OrderStatus { Cancelled(this.reason); final String reason; }

String label(OrderStatus s) => switch (s) {
  Pending()                => 'Chờ thanh toán',
  Paid(:final paidAt)      => 'Đã thanh toán lúc $paidAt',
  Cancelled(:final reason) => 'Đã huỷ: $reason',
};   // thiếu một nhánh → lỗi biên dịch, giống sealed + switch của Java 21
```

## 7.2 Mọi thứ là widget

```dart
class OrderTile extends StatelessWidget {              // không có state riêng
  const OrderTile({super.key, required this.order, this.onTap});
  final Order order;
  final VoidCallback? onTap;

  @override
  Widget build(BuildContext context) {                  // gọi lại mỗi khi cần vẽ lại → phải RẺ
    return ListTile(
      title: Text('#${order.id}'),
      subtitle: Text(order.statusLabel),
      trailing: Text(formatVnd(order.total)),
      onTap: onTap,
    );
  }
}
```

- `build()` chỉ **mô tả** giao diện. Flutter tự so sánh cây mới với cây cũ để vẽ phần thay đổi, cùng ý tưởng với React.
- Dùng `const` constructor ở mọi chỗ có thể, để Flutter bỏ qua cả nhánh widget khi build lại.
- Layout cơ bản: `Column`/`Row` (flex dọc/ngang), `Expanded`, `Padding`, `SizedBox`, `Stack`. Danh sách dài **luôn** dùng `ListView.builder`, vì nó chỉ dựng phần đang hiển thị.

## 7.3 State

| Mức | Công cụ | Khi nào |
|---|---|---|
| Trong một widget | `StatefulWidget` + `setState` | Ô checkbox, tab đang chọn |
| Một màn hình / tính năng | `ChangeNotifier` + `ListenableBuilder` | App nhỏ–vừa, không cần thư viện |
| Toàn app, nhiều nguồn dữ liệu | **Riverpod** hoặc **Bloc** | App lớn, cần DI, cache, test dễ |

> **Ví dụ thực tế — `ClickerController` trong `auto-click-mobile`:** một `ChangeNotifier` giữ `state`, `loading`, `error`. Mọi hành động đi qua một hàm `_run()` chung: bật loading → gọi repository → gán state hoặc lỗi → `notifyListeners()`. Controller còn `listen` vào `Stream` của repository để nhận trạng thái do phía native **đẩy lên**, và huỷ subscription trong `dispose()` để tránh rò rỉ. Một mẫu nhỏ nhưng đủ dùng cho nhiều màn hình.

```dart
class OrderListController extends ChangeNotifier {
  OrderListController(this._repo);
  final OrderRepository _repo;

  List<Order> orders = const [];
  bool loading = false;
  String? error;

  Future<void> load() async {
    loading = true; error = null; notifyListeners();
    try {
      orders = await _repo.list();
    } on ApiException catch (e) {
      error = e.userMessage;
    } finally {
      loading = false; notifyListeners();
    }
  }
}

// Trong màn hình
ListenableBuilder(
  listenable: controller,
  builder: (context, _) {
    if (controller.loading && controller.orders.isEmpty) return const Center(child: CircularProgressIndicator());
    if (controller.error != null) return ErrorView(message: controller.error!, onRetry: controller.load);
    return RefreshIndicator(
      onRefresh: controller.load,
      child: ListView.builder(
        itemCount: controller.orders.length,
        itemBuilder: (_, i) => OrderTile(order: controller.orders[i]),
      ),
    );
  },
);
```

## 7.4 Điều hướng với go_router

```dart
final router = GoRouter(
  initialLocation: '/orders',
  refreshListenable: authController,                     // đăng nhập/đăng xuất → tính lại redirect
  redirect: (context, state) {
    final loggedIn = authController.isLoggedIn;
    final goingToLogin = state.matchedLocation == '/login';
    if (!loggedIn && !goingToLogin) return '/login';
    if (loggedIn && goingToLogin) return '/orders';
    return null;
  },
  routes: [
    GoRoute(path: '/login', builder: (_, __) => const LoginPage()),
    GoRoute(
      path: '/orders',
      builder: (_, __) => const OrderListPage(),
      routes: [
        GoRoute(path: ':id', builder: (_, s) => OrderDetailPage(id: s.pathParameters['id']!)),
      ],
    ),
  ],
);
// context.go('/orders/42');   context.push('/orders/42');   context.pop();
```

---

# 8. React Native cốt lõi cho dev React

Nếu đã đọc `frontend-react-guide.md`, bạn biết 80% React Native: component, hook, props, TanStack Query, React Hook Form, Zod đều giữ nguyên. Khác biệt nằm ở **không có DOM và CSS**.

## 8.1 Bảng đổi từ web sang RN

| Web | React Native | Ghi chú |
|---|---|---|
| `<div>` | `<View>` | |
| `<p>`, `<span>` | `<Text>` | **Mọi chữ phải nằm trong `<Text>`**, nếu không sẽ lỗi lúc chạy |
| `<button>` | `<Pressable>` | Tự style; `Button` có sẵn rất hạn chế |
| `<img>` | `<Image>` / `expo-image` | Ảnh mạng phải có kích thước |
| `<input>` | `<TextInput>` | `onChangeText` thay vì `onChange` |
| `<ul>` + `.map()` | `<FlatList>` (hoặc FlashList) | Ảo hoá; **không** `.map()` cho danh sách dài |
| CSS / Tailwind | `StyleSheet.create({...})` (hoặc NativeWind) | Không cascade, không selector; đơn vị là dp, không có `px`/`rem` |
| Flexbox mặc định `row` | Flexbox mặc định **`column`** | |
| `window`, `document`, `localStorage` | Không có | Dùng `Dimensions`, `AsyncStorage`, `expo-secure-store` |
| `<a href>` | `<Link href="/orders/1">` của expo-router | |

```tsx
import { FlatList, Pressable, StyleSheet, Text, View, ActivityIndicator, RefreshControl } from 'react-native';
import { Link } from 'expo-router';
import { useQuery } from '@tanstack/react-query';
import { listOrders } from '@/lib/api/orders';

export default function OrdersScreen() {
  const { data, isPending, error, refetch, isRefetching } = useQuery({ queryKey: ['orders'], queryFn: listOrders });

  if (isPending) return <ActivityIndicator style={{ flex: 1 }} />;
  if (error) return <Text style={styles.error}>Không tải được đơn hàng</Text>;

  return (
    <FlatList
      data={data.items}
      keyExtractor={(o) => String(o.id)}
      refreshControl={<RefreshControl refreshing={isRefetching} onRefresh={refetch} />}
      renderItem={({ item }) => (
        <Link href={`/orders/${item.id}`} asChild>
          <Pressable style={({ pressed }) => [styles.row, pressed && { opacity: 0.6 }]}>
            <Text style={styles.title}>#{item.id}</Text>
            <Text>{item.status}</Text>
          </Pressable>
        </Link>
      )}
    />
  );
}

const styles = StyleSheet.create({
  row: { padding: 16, borderBottomWidth: StyleSheet.hairlineWidth, flexDirection: 'row', justifyContent: 'space-between' },
  title: { fontWeight: '600' },
  error: { padding: 16, color: 'crimson' },
});
```

## 8.2 Layout gốc

```tsx
// src/app/_layout.tsx
import { Stack } from 'expo-router';
import { QueryClient, QueryClientProvider, focusManager } from '@tanstack/react-query';
import { AppState } from 'react-native';
import { useEffect } from 'react';

const queryClient = new QueryClient({ defaultOptions: { queries: { staleTime: 30_000, retry: 2 } } });

export default function RootLayout() {
  // Trên mobile không có "window focus": refetch khi app quay lại foreground
  useEffect(() => {
    const sub = AppState.addEventListener('change', (s) => focusManager.setFocused(s === 'active'));
    return () => sub.remove();
  }, []);

  return (
    <QueryClientProvider client={queryClient}>
      <Stack screenOptions={{ headerShown: true }} />
    </QueryClientProvider>
  );
}
```

## 8.3 Platform và khác biệt Android/iOS

- `Platform.OS === 'ios'`, `Platform.select({ ios: 8, android: 4 })` cho khác biệt nhỏ. Với khác biệt lớn, tách file `.ios.tsx`/`.android.tsx`.
- **Safe area:** tai thỏ, thanh home. Bọc màn hình bằng `SafeAreaView` từ `react-native-safe-area-context`.
- **Bàn phím** che ô nhập: dùng `KeyboardAvoidingView`. Hành vi khác nhau giữa hai OS, nên thử cả hai.
- **Nút back Android:** expo-router và react-navigation đã xử lý. Chỉ can thiệp bằng `BackHandler` khi cần chặn (ví dụ form chưa lưu).

---

# 9. Gọi API Spring Boot từ mobile

## 9.1 Địa chỉ backend khi phát triển

```text
Thiết bị chạy app            Gọi backend trên máy dev (Spring Boot :8080)
Android Emulator      ->     http://10.0.2.2:8080        (10.0.2.2 = localhost của máy host)
iOS Simulator         ->     http://localhost:8080       (simulator dùng chung mạng với Mac)
Máy thật (cùng Wi-Fi) ->     http://192.168.x.y:8080     (IP LAN của máy dev; Spring phải bind 0.0.0.0)
Máy thật (khác mạng)  ->     tunnel HTTPS (cloudflared, ngrok) hoặc môi trường staging
Android qua USB       ->     adb reverse tcp:8080 tcp:8080   rồi dùng http://localhost:8080
```

> **Bẫy:** `localhost` bên trong Android Emulator là **chính emulator**, không phải máy của bạn. Đây là lỗi số một của người mới: `Connection refused` dù `curl localhost:8080` trên máy chạy tốt.

**HTTP thường (cleartext) bị chặn mặc định:**

- Android 9+ chặn `http://`. iOS có App Transport Security (ATS).
- Production chỉ dùng HTTPS. Khi dev với `http://10.0.2.2`, chỉ mở cleartext cho **bản debug** và cho đúng domain dev:

```xml
<!-- android/app/src/debug/res/xml/network_security_config.xml — chỉ nằm trong source set debug -->
<network-security-config>
  <domain-config cleartextTrafficPermitted="true">
    <domain includeSubdomains="false">10.0.2.2</domain>
    <domain includeSubdomains="false">localhost</domain>
  </domain-config>
</network-security-config>
```

**CORS không áp dụng cho app native.** CORS là cơ chế của trình duyệt. Request từ Flutter/RN chạy native không gửi preflight, nên đừng mất công cấu hình CORS cho app mobile. Ngoại lệ: Flutter Web, Expo Web, hoặc app chạy trong WebView.

## 9.2 URL backend theo môi trường

| | Flutter | Expo |
|---|---|---|
| Truyền lúc build | `flutter run --dart-define=API_BASE_URL=https://api.dev.example.com` hoặc `--dart-define-from-file=env/dev.json` | Biến `EXPO_PUBLIC_API_URL` trong `.env` hoặc biến môi trường của EAS profile |
| Đọc trong code | `const String.fromEnvironment('API_BASE_URL')` | `process.env.EXPO_PUBLIC_API_URL` |
| Bản chất | **Nhúng vào binary lúc build** | **Nhúng vào bundle JS lúc build** (giống `VITE_*`) |

Hệ quả: mỗi môi trường (dev, staging, prod) là **một bản build riêng**. Kết hợp với **flavor** (Flutter) hoặc `app.config.ts` (Expo) để mỗi môi trường có `applicationId`/bundle id riêng, ví dụ `com.example.orders.dev`. Nhờ vậy có thể cài cả ba bản trên cùng một máy mà không ghi đè nhau.

> **Bẫy:** biến `EXPO_PUBLIC_*` và `--dart-define` **ai cũng đọc được** sau khi giải nén app. Chỉ đặt URL và cờ tính năng ở đây, không đặt secret.

## 9.3 Client HTTP có interceptor

**Flutter + Dio:**

```dart
// lib/core/network/api_client.dart
Dio buildDio(TokenStore tokens, {required String baseUrl}) {
  final dio = Dio(BaseOptions(
    baseUrl: baseUrl,
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 20),
    headers: {'Accept': 'application/json'},
  ));

  dio.interceptors.add(InterceptorsWrapper(
    onRequest: (options, handler) async {
      final access = await tokens.accessToken();
      if (access != null) options.headers['Authorization'] = 'Bearer $access';
      options.headers['X-Request-Id'] ??= const Uuid().v4();   // trace + idempotency
      options.headers['X-App-Version'] = AppInfo.version;      // backend biết client nào đang gọi
      handler.next(options);
    },
  ));
  dio.interceptors.add(RefreshTokenInterceptor(dio, tokens)); // xem 9.4
  return dio;
}
```

**React Native + fetch:**

```ts
// src/lib/api/client.ts
const BASE = process.env.EXPO_PUBLIC_API_URL!;

export async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
  const token = await getAccessToken();                      // expo-secure-store
  const res = await fetch(`${BASE}${path}`, {
    ...init,
    headers: {
      Accept: 'application/json',
      'Content-Type': 'application/json',
      'X-Request-Id': (init.headers as any)?.['X-Request-Id'] ?? Crypto.randomUUID(),
      'X-App-Version': Application.nativeApplicationVersion ?? 'unknown',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...init.headers,
    },
    signal: init.signal ?? AbortSignal.timeout(15_000),
  });
  if (res.status === 401) return refreshAndRetry<T>(path, init);   // xem 9.4
  if (!res.ok) throw await ApiError.from(res);                     // đọc ProblemDetail của Spring
  return res.status === 204 ? (undefined as T) : res.json();
}
```

Hợp đồng API nên sinh code từ OpenAPI của Spring Boot giống web. Xem [Hợp đồng API giữa BE và FE](frontend-react-guide.md#7-hợp-đồng-api-giữa-be-và-fe). Với Dart, dùng `openapi-generator` (generator `dart-dio`).

## 9.4 Xác thực

Mobile **không** dùng cookie session + CSRF như SPA. Chuẩn hiện nay:

```text
1. App mở trình duyệt hệ thống (Custom Tabs / ASWebAuthenticationSession) tới trang login của Authorization Server
   — KHÔNG tự vẽ form nhập mật khẩu của Google/Keycloak trong WebView
2. OAuth2 Authorization Code + PKCE (app là "public client", không có client_secret)
3. Redirect về app qua deep link: com.example.orders:/oauth/callback?code=...
4. App đổi code -> access token (ngắn, 5–15 phút) + refresh token (dài, xoay vòng mỗi lần dùng)
5. Lưu token trong Keychain (iOS) / Keystore-backed storage (Android)
6. Access token hết hạn -> gọi /token với refresh token -> nhận cặp mới
```

| | Flutter | Expo |
|---|---|---|
| OAuth + PKCE | `flutter_appauth` | `expo-auth-session` |
| Lưu token an toàn | `flutter_secure_storage` | `expo-secure-store` |
| **Không** dùng để lưu token | `shared_preferences` | `AsyncStorage` (file thường, đọc được trên máy root) |

Nếu backend tự cấp token (form login gửi tới `POST /api/auth/login`), các nguyên tắc vẫn giữ nguyên: token ngắn hạn, refresh token xoay vòng và thu hồi được, lưu trong secure storage.

**Refresh một lần cho nhiều request (single-flight).** Năm request cùng nhận 401 thì chỉ được gọi refresh **một lần**, bốn request còn lại chờ kết quả. Nếu cả năm cùng refresh với refresh token xoay vòng, bốn request sau dùng token đã bị thu hồi. Server phát hiện "reuse" và đăng xuất user.

```ts
let refreshing: Promise<string> | null = null;

async function refreshOnce(): Promise<string> {
  refreshing ??= doRefresh().finally(() => { refreshing = null; });
  return refreshing;
}
```

Phía Spring Boot (Resource Server) giữ nguyên như với web: verify JWT, kiểm tra quyền. Xem phần security trong `java-advanced-backend-guide.md`.

---

# 10. Lưu trữ local và offline

| Nhu cầu | Flutter | React Native / Expo |
|---|---|---|
| Cờ, cài đặt nhỏ (key-value) | `shared_preferences` | `AsyncStorage`, MMKV |
| Token, secret | `flutter_secure_storage` | `expo-secure-store` |
| Dữ liệu có cấu trúc, truy vấn | `drift` (SQLite có type, migration) / `sqflite` | `expo-sqlite` (+ Drizzle ORM) |
| Cache response API | Repository tự cache / `dio_cache_interceptor` | TanStack Query + persister |
| File (ảnh, PDF) | `path_provider` + `dart:io` | `expo-file-system` |

> **Ví dụ thực tế — từ điển offline trong `toeic-app`:**
> - File SQLite `assets/dict.db` được sinh sẵn bởi `scripts/build-dict.mjs` và đóng gói như asset.
> - Lúc chạy app, `expo-sqlite` mở file này để tra từ không cần mạng.
> - Dữ liệu học (từ khó, lịch ôn kiểu SRS) lưu local, có chức năng `backup` xuất/nhập file (`expo-document-picker`, `expo-sharing`), vì app không có backend.
>
> Bài học: với dữ liệu tĩnh lớn, **sinh sẵn file DB lúc build** thay vì tải và parse JSON mỗi lần mở app.

**Ghi khi offline: Outbox pattern phía client.**

```text
User bấm "Đặt hàng" khi mất mạng
 1. Ghi vào bảng outbox local: {id: uuid, method: POST, path: /api/orders, body, createdAt}
 2. Cập nhật UI lạc quan ("Đang chờ gửi")
 3. Có mạng lại / app mở lại -> gửi lần lượt, header X-Request-Id = outbox.id
 4. 2xx hoặc 409 "đã xử lý" -> xoá khỏi outbox; 4xx khác -> báo lỗi cho user; 5xx/timeout -> giữ lại, thử sau (backoff)
```

Chìa khoá là **cùng một `X-Request-Id` cho mọi lần gửi lại**. Backend dùng nó làm idempotency key để không tạo hai đơn. Đây chính là cách hệ thống Kell dùng `X-Request-Id`, xem [case study 8.4](deploy-case-study-kell.md#84-x-request-id-trace-id-kiêm-idempotency-key). Nếu không có key này, một request đã tới server nhưng mất response sẽ thành hai đơn hàng khi app gửi lại.

**Migration DB local.** Bảng SQLite trong app cũng cần migration có version (drift có `schemaVersion` + `onUpgrade`), giống Flyway. User có thể nhảy từ bản 1.2 lên thẳng 1.9, nên mỗi bước migration phải chạy được nối tiếp.

---

# 11. Gọi code native

Khi không có plugin sẵn, hoặc cần API OS rất riêng (Accessibility, widget, SDK thanh toán của bên thứ ba), bạn viết một lớp mỏng bằng Kotlin/Swift.

## 11.1 Flutter: MethodChannel

```text
Dart                                   Kotlin (Android) / Swift (iOS)
MethodChannel('com.x/control')  <====> MethodChannel cùng tên, đăng ký trong MainActivity / AppDelegate
invokeMethod('start', args)      ───>  setMethodCallHandler { call, result -> ... result.success(map) }
setMethodCallHandler(...)        <───  channel.invokeMethod("stateChanged", map)   (native đẩy sự kiện lên)
```

> **Ví dụ thực tế — `auto-click-mobile`:**
>
> ```dart
> // lib/data/clicker_platform_repository.dart
> class ClickerPlatformRepository implements ClickerRepository {
>   ClickerPlatformRepository() {
>     _channel.setMethodCallHandler((call) async {             // native -> Dart
>       if (call.method == 'stateChanged' && call.arguments is Map) {
>         _changes.add(ClickerState.fromMap(call.arguments as Map<Object?, Object?>));
>       }
>     });
>   }
>   static const _channel = MethodChannel('com.kell.auto_clicker/control');
>   final _changes = StreamController<ClickerState>.broadcast();
>
>   Future<ClickerState> _invoke(String method, [Map<String, Object?>? args]) async {
>     final result = await _channel.invokeMapMethod<Object?, Object?>(method, args);  // Dart -> native
>     if (result == null) {
>       throw PlatformException(code: 'EMPTY_STATE', message: 'Không nhận được trạng thái từ Android');
>     }
>     return ClickerState.fromMap(result);
>   }
>
>   @override Future<ClickerState> start() => _invoke('start');
>   @override Stream<ClickerState> get changes => _changes.stream;
> }
> ```
>
> Ba điểm đáng học:
> 1. Tên channel có tiền tố package để không trùng.
> 2. Dữ liệu qua channel chỉ là kiểu cơ bản (`Map`, `List`, `String`, số), nên domain tự `fromMap`.
> 3. Cả hai chiều đều có: Dart gọi lệnh, native đẩy sự kiện. Phía Dart, mọi chi tiết channel bị giấu sau interface `ClickerRepository`.

Phía Kotlin (rút gọn):

```kotlin
class MainActivity : FlutterActivity() {
    override fun configureFlutterEngine(engine: FlutterEngine) {
        super.configureFlutterEngine(engine)
        val channel = MethodChannel(engine.dartExecutor.binaryMessenger, "com.kell.auto_clicker/control")
        channel.setMethodCallHandler { call, result ->
            when (call.method) {
                "getState" -> result.success(ClickerRuntime.state(this).toMap())
                "start"    -> result.success(ClickerRuntime.start(this).toMap())
                else       -> result.notImplemented()
            }
        }
    }
}
```

Khi API native lớn, dùng **Pigeon**. Pigeon sinh code channel có kiểu từ một file định nghĩa Dart, tránh gõ sai tên method hay key của `Map`. Với luồng sự kiện liên tục (cảm biến, tiến độ tải), dùng `EventChannel`.

## 11.2 React Native: Expo Modules và Turbo Modules

- **Expo Modules API** (khuyên dùng với Expo): `npx create-expo-module --local` tạo module trong `modules/` với Kotlin + Swift, khai báo bằng DSL gọn. Module tự đăng ký khi prebuild.
- **Turbo Modules** (RN thuần): định nghĩa spec TypeScript, Codegen sinh interface C++/Java/ObjC, bạn implement phía native.

```kotlin
// modules/battery/android/src/main/java/.../BatteryModule.kt (Expo Modules API)
class BatteryModule : Module() {
  override fun definition() = ModuleDefinition {
    Name("Battery")
    Function("level") {
      val bm = appContext.reactContext!!.getSystemService(Context.BATTERY_SERVICE) as BatteryManager
      bm.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
    }
  }
}
```

```ts
import { requireNativeModule } from 'expo-modules-core';
const Battery = requireNativeModule('Battery');
Battery.level();   // 87
```

> **Ví dụ thực tế:** widget màn hình chính trong `toeic-app` (`src/widgets/HardWordsWidget.tsx`) dùng `expo-widgets`. Plugin `withAndroidWidgetsOnly` chỉ sinh widget phía Android. Còn `lib/widgetSync.android.ts` đẩy dữ liệu "từ khó" sang widget mỗi khi user học xong; trên nền tảng khác thì `widgetSync.ts` không làm gì.

## 11.3 Quyền lúc chạy (runtime permission)

Khai báo quyền trong manifest/Info.plist là **chưa đủ**. Quyền nguy hiểm (camera, vị trí, thông báo trên Android 13+) phải **xin lúc chạy**, đúng thời điểm user cần, kèm giải thích:

```text
kiểm tra trạng thái -> granted: dùng
                    -> chưa hỏi: giải thích ngắn -> xin quyền
                    -> bị từ chối vĩnh viễn: hướng dẫn mở Cài đặt (openAppSettings / Linking.openSettings)
```

Flutter dùng `permission_handler`. Expo: mỗi module có `requestPermissionsAsync()`.

---

# 12. Push notification

```text
             ┌──────────── 1. xin quyền + lấy device token ────────────┐
  App ───────┤                                                          ├──> FCM (Android) / APNs (iOS)
             └── 2. POST /api/devices {token, platform, appVersion} ──> Backend lưu (user_id, token)
  Backend ── 3. sự kiện "đơn đã giao" ──> FCM HTTP v1 API (service account) ──> FCM/APNs ──> thiết bị
  Backend <── 4. FCM trả UNREGISTERED/INVALID ──> xoá token đó
```

Việc của backend:

- Bảng `device_tokens(user_id, token UNIQUE, platform, app_version, last_seen_at)`. Một user có nhiều thiết bị; một token có thể "đổi chủ" khi đăng xuất và đăng nhập tài khoản khác, nên upsert theo `token`.
- Gửi bằng **FCM HTTP v1** (OAuth2 service account; API legacy server key đã ngừng). FCM có thể gửi tới cả iOS nếu cấu hình APNs key trong Firebase.
- **Dọn token chết** khi FCM báo lỗi. Gửi qua outbox/Kafka consumer, có retry, không gửi trong transaction nghiệp vụ.
- Payload **không chứa dữ liệu nhạy cảm**: chỉ "Đơn #123 đã giao". App mở ra rồi gọi API để lấy chi tiết có kiểm tra quyền.

Việc của app:

| | Flutter | Expo |
|---|---|---|
| Thư viện | `firebase_messaging` (+ `flutter_local_notifications` để hiển thị khi app đang mở) | `expo-notifications` (Expo push service, hoặc lấy native FCM/APNs token) |
| Quyền | Android 13+ cần `POST_NOTIFICATIONS`; iOS luôn phải xin | như bên trái |
| Bấm vào thông báo | Đọc `data` → điều hướng `context.go('/orders/123')` | `addNotificationResponseReceivedListener` → `router.push(...)` |

**Bẫy thực tế:**

- **iOS Simulator** nhận push hạn chế. Luôn thử trên máy thật trước khi phát hành.
- **Các hãng Android (Xiaomi/HyperOS, Oppo, Vivo, Huawei...) tự giết app chạy nền và chặn tự khởi động.** Push "data-only" hoặc thông báo lên lịch có thể không tới. Cách xử lý:
  - dùng notification message có `priority: high` cho thông báo quan trọng,
  - hướng dẫn user bật "Tự khởi động" và tắt tối ưu pin cho app,
  - đừng dựa vào push cho luồng bắt buộc (OTP, thanh toán).
- **Thông báo local** (nhắc học mỗi tối, như `src/lib/reminders.ts` của `toeic-app`) không cần server, nhưng cũng chịu ảnh hưởng của chế độ tiết kiệm pin. Trên Android 12+, báo thức chính xác còn cần quyền riêng.

---

# 13. Build, ký và phát hành

## 13.1 Định dạng output

| File | Nền tảng | Dùng cho |
|---|---|---|
| `.apk` | Android | Cài trực tiếp (test, phát hành ngoài store). Chứa mã máy cho nhiều kiến trúc CPU nên to |
| `.aab` (App Bundle) | Android | **Bắt buộc khi nộp Google Play**. Play tự cắt APK theo từng máy |
| `.ipa` | iOS | TestFlight / App Store / phân phối nội bộ |

```bash
# Flutter
flutter build apk --release --split-per-abi           # 3 APK nhỏ theo ABI (arm64-v8a, armeabi-v7a, x86_64)
flutter build appbundle --release                     # AAB cho Play
flutter build ipa --release                           # cần Mac + signing
flutter build apk --release --obfuscate --split-debug-info=build/symbols   # giữ symbols để đọc crash

# Expo
npx expo prebuild -p android && cd android && ./gradlew assembleRelease   # build local
eas build -p android --profile production             # build trên cloud EAS
eas build -p ios --profile production
```

## 13.2 Ký app

**Android:**

- Mỗi bản release được ký bằng **upload key** (file `.jks` + alias + 2 mật khẩu).
- Bật **Play App Signing**: Google giữ **app signing key** thật, bạn chỉ giữ upload key. Mất upload key thì có thể xin Google reset.
- Nếu phát hành APK ngoài store mà **mất keystore**, bạn **không bao giờ cập nhật được app nữa**, vì Android từ chối cài đè bản ký khác khoá. User phải gỡ app (mất dữ liệu) rồi cài lại.
- Keystore và mật khẩu **không commit**. Lưu ở password manager, và trên CI để dưới dạng secret base64.

**iOS** (phức tạp hơn):

```text
Apple Developer Program (trả phí hằng năm)
 ├── Certificate (Development / Distribution) — khoá riêng nằm trong Keychain máy build
 ├── App ID (= bundle identifier) + Capabilities (Push, Sign in with Apple...)
 ├── Provisioning Profile = Certificate + App ID (+ danh sách thiết bị nếu là Ad Hoc/Development)
 └── App Store Connect: tạo app, TestFlight, metadata, ảnh chụp, gửi duyệt
```

EAS Build và fastlane `match` tự quản lý certificate/profile. Đây là lý do lớn để không làm tay.

> **Ví dụ thực tế — `toeic-app/.github/workflows/release.yml`:** push tag `v*` sẽ build song song APK Android (đã ký) và IPA iOS **chưa ký** (cài bằng công cụ sideload), rồi tạo GitHub Release. Các bước Android đáng học:
>
> ```yaml
> - name: Kiểm tra secret ký app            # thiếu secret thì FAIL NGAY, không ra APK ký khoá debug
>   run: |
>     for v in KS SP KA KP; do
>       if [ -z "${!v}" ]; then echo "::error::Thiếu secret ký app ($v)"; exit 1; fi
>     done
> - name: Đặt version theo tag
>   run: node scripts/set-version.mjs "$TAG"    # version lấy từ tag Git, không sửa tay
> - name: Giải mã keystore                     # keystore lưu dạng base64 trong GitHub Secret
>   run: |
>     echo "${{ secrets.ANDROID_KEYSTORE_BASE64 }}" | base64 -d > "$RUNNER_TEMP/release.jks"
>     echo "ORG_GRADLE_PROJECT_TOEIC_UPLOAD_STORE_FILE=$RUNNER_TEMP/release.jks" >> "$GITHUB_ENV"
> - name: Build APK
>   run: |
>     npx expo prebuild -p android --no-install
>     cd android && ./gradlew assembleRelease -PreactNativeArchitectures=armeabi-v7a,arm64-v8a
> - name: Kiểm tra chữ ký                      # chặn tai nạn "release ký bằng khoá debug"
>   run: |
>     apksigner verify --print-certs app-release.apk | tee sig.txt
>     if grep -q "CN=Android Debug" sig.txt; then echo "::error::APK đang ký bằng khoá debug"; exit 1; fi
> ```
>
> Thêm hai chi tiết:
> - Chỉ build hai ABI ARM để giảm thời gian và kích thước, vì emulator x86 không cần bản release.
> - Không dùng action cài Android SDK, vì runner `ubuntu-latest` đã có sẵn và action cũ từng lỗi khi gói `tools` bị gỡ khỏi SDK.

## 13.3 Phát hành lên store

| Bước | Google Play | App Store |
|---|---|---|
| Kênh thử | Internal testing (có ngay) → Closed → Open testing | TestFlight (nội bộ có ngay; tester ngoài cần duyệt nhẹ) |
| Duyệt | Thường vài giờ – vài ngày; tài khoản mới có thể bị yêu cầu chạy closed test trước | Thường 1–2 ngày |
| Phát hành dần | **Staged rollout** 1% → 10% → 100%, có thể dừng | Phased release 7 ngày, có thể tạm dừng |
| Rollback | **Không có**. Dừng rollout + phát hành bản mới với `versionCode` cao hơn | Như bên trái |
| Bắt buộc | `targetSdk` gần mới (nâng hằng năm), Data safety form, chính sách quyền | Privacy manifest, nhãn quyền riêng tư, chuỗi giải thích quyền |

---

# 14. CI/CD cho mobile

```text
PR:    lint (flutter analyze / eslint + tsc) -> unit/widget test -> build debug (bắt lỗi native sớm)
main:  build bản nội bộ (APK/TestFlight) -> phân phối cho tester
tag:   set version theo tag -> build release đã ký -> kiểm tra chữ ký -> upload store / GitHub Release
```

**Flutter trên GitHub Actions:**

```yaml
# .github/workflows/flutter.yml
name: flutter
on: [pull_request, push]
jobs:
  android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<commit-sha>
      - uses: actions/setup-java@<commit-sha>
        with: { distribution: temurin, java-version: '17' }
      - uses: subosito/flutter-action@<commit-sha>
        with: { channel: stable, cache: true }
      - run: flutter pub get
      - run: dart format --output=none --set-exit-if-changed .
      - run: flutter analyze
      - run: flutter test --coverage
      - run: flutter build apk --debug
      - uses: actions/upload-artifact@<commit-sha>
        with: { name: app-debug, path: build/app/outputs/flutter-apk/app-debug.apk }
  ios:
    runs-on: macos-latest           # iOS bắt buộc macOS — phút chạy đắt hơn Linux nhiều lần
    if: startsWith(github.ref, 'refs/tags/v')
    steps:
      - uses: actions/checkout@<commit-sha>
      - uses: subosito/flutter-action@<commit-sha>
        with: { channel: stable }
      - run: flutter build ipa --release --export-options-plist=ios/ExportOptions.plist
```

**Lựa chọn khác:**

- **EAS Build/Submit** (Expo): build trên cloud của Expo, tự quản lý credential iOS, `eas submit` đẩy lên store.
- **fastlane**: tự động hoá chụp ảnh, ký, upload, chạy được ở mọi CI.
- **Codemagic, Bitrise**: CI chuyên cho mobile.

> **Mẹo:** dù máy dev không có Android SDK, mọi push vẫn có APK debug trong Artifacts của CI để cài thử. Đổi lại, mỗi vòng sửa → thử mất vài phút thay vì vài giây.

---

# 15. Cập nhật app và tương thích ngược

**Sự thật khó chịu:** một tháng sau khi phát hành 2.0, có thể vẫn còn 30% user ở 1.x. Có người không bao giờ cập nhật.

**Quy tắc cho API phục vụ mobile:**

1. **Chỉ thêm, không đổi, không xoá.** Thêm field mới là an toàn. Đổi tên, đổi kiểu, xoá field hay đổi nghĩa enum là breaking change.
2. **Client phải bỏ qua field lạ** và có nhánh mặc định cho enum lạ. Dart `switch` trên chuỗi phải có `_ =>`; TypeScript cần fallback. Nếu không, thêm trạng thái `REFUNDED` ở server sẽ làm crash app cũ.
3. Cần đổi thật thì làm **version API** (`/api/v2/orders`) và giữ v1 cho tới khi số user bản cũ đủ nhỏ.
4. Ghi `X-App-Version` + platform vào log và metric, để biết khi nào tắt được API cũ.

**Bắt buộc cập nhật (force update):**

```text
GET /api/app-config?platform=android
{ "minSupportedVersion": "1.6.0", "latestVersion": "2.1.0", "storeUrl": "..." }

App mở lên -> version < minSupported -> màn hình chặn "Vui lòng cập nhật" + nút mở store
           -> version < latest       -> banner gợi ý, bỏ qua được
```

Endpoint này phải **có từ bản đầu tiên**. Thêm vào ở bản 2.0 thì không chặn được các bản 1.x.

**Cập nhật không qua store (OTA):**

- **Expo:** `expo-updates` (EAS Update) tải bundle JS/asset mới lúc mở app. Chỉ thay được JS và asset, **không** thay được code native.
- **Flutter:** Shorebird (dịch vụ bên thứ ba) patch code Dart.
- Chính sách store cho phép sửa lỗi và chỉnh nội dung qua OTA, nhưng không cho thay đổi bản chất app để né duyệt. Phải gắn OTA với `runtimeVersion`, để bundle JS mới không chạy trên binary native cũ không tương thích.

---

# 16. Testing

| Loại | Flutter | React Native |
|---|---|---|
| Unit (logic thuần) | `test` (`flutter test`) | Jest |
| Component/Widget | `flutter_test`: `testWidgets`, `pumpWidget`, `find`, `tap` (không cần emulator) | `@testing-library/react-native` |
| Ảnh chụp giao diện | Golden test (`matchesGoldenFile`) | Snapshot (ít giá trị, dễ vỡ) |
| End-to-end trên thiết bị | `integration_test`, Patrol | **Maestro** (YAML, dùng chung cho cả Flutter), Detox |
| Mock API | Fake repository / `http_mock_adapter` | MSW (`msw/native`), mock module |

```dart
// test/features/orders/presentation/order_list_page_test.dart
class FakeOrderRepository implements OrderRepository {
  @override
  Future<List<Order>> list() async => [Order(id: 1, total: 150000, status: Pending())];
}

void main() {
  testWidgets('hiển thị đơn hàng từ repository', (tester) async {
    final controller = OrderListController(FakeOrderRepository());
    await tester.pumpWidget(MaterialApp(home: OrderListPage(controller: controller)));
    await controller.load();
    await tester.pump();                       // vẽ lại sau khi state đổi

    expect(find.text('#1'), findsOneWidget);
    expect(find.text('Chờ thanh toán'), findsOneWidget);
  });
}
```

```yaml
# .maestro/order_flow.yaml — chạy: maestro test .maestro/
appId: com.example.orders.dev
---
- launchApp: { clearState: true }
- tapOn: "Đăng nhập"
- inputText: "demo@example.com"
- tapOn: "Đơn hàng"
- assertVisible: "#1"
- tapOn: "#1"
- assertVisible: "Chi tiết đơn"
```

Thiết kế giống phần [Chương 4.3](#43-tổ-chức-lib): tách logic sau interface (repository) thì phần lớn test chạy bằng `flutter test`/Jest ngay trên máy dev, nhanh, không cần emulator.

---

# 17. Hiệu năng và debug

## 17.1 Mục tiêu

- Màn hình 60Hz có **16ms mỗi frame**, màn hình 120Hz có 8ms. Một frame vượt ngưỡng sẽ thành giật (jank).
- Thời gian khởi động lạnh: dưới 2 giây là tốt.

| Vấn đề | Flutter | React Native |
|---|---|---|
| Đo đúng | Chạy `flutter run --profile` trên **máy thật** | Bản release, máy thật |
| Công cụ | Flutter DevTools: Performance, Widget rebuild, Memory, Network | React Native DevTools (mở bằng phím `j` trong Metro), Perf Monitor |
| Danh sách dài | `ListView.builder`, `itemExtent` cố định | `FlatList` với `keyExtractor`, `getItemLayout`; hoặc FlashList |
| Build lại thừa | `const` widget, tách widget nhỏ, `select` trong Riverpod | `React.memo`, React Compiler (toeic-app bật `reactCompiler`), tránh tạo object/hàm mới trong props |
| Việc nặng CPU | `Isolate.run(() => jsonDecode(big))` | Chuyển sang native, hoặc worklet (Reanimated) |
| Animation | Implicit/explicit animation chạy trên engine | Reanimated: chạy trên UI thread, không chờ JS |
| Ảnh | `cacheWidth` để decode đúng kích thước | `expo-image` (cache, đổi kích thước) |

## 17.2 Đọc log và lỗi

```bash
adb logcat | grep -iE "flutter|ReactNativeJS|AndroidRuntime"   # log app + crash Java/Kotlin
adb logcat -b crash                                             # chỉ crash
adb shell am start -W -n com.example.orders/.MainActivity      # đo thời gian khởi động
flutter logs                                                    # log Dart từ thiết bị
npx react-native log-android
```

- iOS: Xcode → Window → Devices and Simulators → Open Console, hoặc chạy từ Xcode để thấy crash native.
- Crash trên máy user: tích hợp **Firebase Crashlytics** hoặc **Sentry** ngay từ bản đầu. Nhớ upload symbol: `--split-debug-info` của Flutter, source map của Hermes, dSYM của iOS. Nếu không, stack trace chỉ là địa chỉ vô nghĩa.
- Gắn `X-Request-Id` của request lỗi vào báo cáo crash, để tra ngược sang log backend (Loki) trong cùng một lần debug.

---

# 18. Security

**Nguyên tắc nền: coi app như trình duyệt của kẻ tấn công.** File APK giải nén được bằng `apktool`/`jadx`. Bundle Hermes và Dart AOT khó đọc hơn nhưng không phải bất khả. Request bắt được bằng proxy trên máy đã root/jailbreak.

| Rủi ro | Biện pháp |
|---|---|
| Secret nhúng trong app (API key trả phí, client secret) | **Không nhúng.** Gọi qua backend của bạn; key công khai (Maps, Firebase) phải giới hạn theo package name + chữ ký SHA |
| Token bị đọc từ bộ nhớ | `flutter_secure_storage` / `expo-secure-store` (Keychain/Keystore); xoá khi đăng xuất |
| Token rơi vào log | Không log header `Authorization`; tắt log mạng chi tiết ở release |
| Server tin dữ liệu từ app (giá, quyền, user id) | Server tự tính và kiểm tra. App chỉ là UI |
| Man-in-the-middle | Chỉ HTTPS. **Certificate pinning** khi rủi ro cao (ngân hàng), kèm kế hoạch xoay certificate, vì pin sai thì mọi user mất kết nối tới khi cập nhật app |
| App bị sửa đổi, bot giả app | Play Integrity API (Android), App Attest (iOS); server xác minh token |
| Deep link độc hại `myapp://transfer?to=...` | Coi tham số deep link là input không tin cậy; App Links/Universal Links (đã xác minh domain) cho link quan trọng |
| WebView chạy JS lạ | Tắt JS nếu không cần; không expose bridge cho domain lạ |
| Dịch ngược logic | Flutter `--obfuscate`; Android R8 `isMinifyEnabled = true`. Chỉ làm khó thêm, không thay được kiểm tra ở server |

---

# 19. Lab

Mục tiêu chung: app "Đơn hàng" gọi `order-service` (Spring Boot) chạy trên máy dev, làm bằng Flutter và lặp lại bằng Expo để so sánh.

## Lab 1 — Môi trường

1. `flutter doctor -v` và `npx expo-doctor` không còn dòng lỗi.
2. Tạo một Android Emulator (API 34+) và, nếu có Mac, một iOS Simulator.
3. Chạy `flutter create hello && cd hello && flutter run`. Sửa chữ trong `lib/main.dart`, lưu file, quan sát hot reload giữ nguyên số đếm.

## Lab 2 — Cấu trúc project Flutter

1. `flutter create --org com.example order_app`.
2. Mở từng file trong [Chương 4](#4-cấu-trúc-project-flutter) và [Chương 6](#6-hai-thư-mục-native-android-và-ios). Tìm `applicationId`, `minSdk`, chỗ khai báo quyền INTERNET; chứng minh nó **không** có trong `src/main`.
3. Đổi `version` trong `pubspec.yaml` thành `1.0.0+5`, build `flutter build apk --debug`, kiểm tra bằng `aapt dump badging` (hoặc `apkanalyzer`) rằng `versionCode=5`.
4. Sắp xếp lại `lib/` theo feature-first: `core/`, `features/orders/{data,domain,presentation}`.

## Lab 3 — Cấu trúc project Expo

1. `npx create-expo-app@latest order-app-rn`, đọc `app.json`, `package.json`, `src/app/`.
2. Thêm nhóm `(tabs)` với hai tab "Đơn hàng" và "Tài khoản", và route `orders/[id].tsx`.
3. Chạy `npx expo prebuild -p android`, xem `android/app/build.gradle` và `AndroidManifest.xml` được sinh ra. Đổi `android.package` trong `app.json`, prebuild lại (`--clean`), quan sát file sinh ra đổi theo.
4. Viết config plugin nhỏ thêm một dòng `<meta-data>` vào manifest bằng `withAndroidManifest`; chạy prebuild hai lần và chứng minh plugin không chèn trùng.

## Lab 4 — Gọi `order-service`

1. Chạy `order-service` trên máy (cổng 8080).
2. Từ app trên Android Emulator, gọi `http://localhost:8080/api/orders` và quan sát lỗi. Đổi sang `10.0.2.2`, quan sát lỗi cleartext, rồi thêm `network_security_config` **chỉ cho debug**.
3. Thêm interceptor gắn `X-Request-Id` và `X-App-Version`. Tìm đúng request đó trong log của Spring Boot.
4. Hiển thị danh sách có kéo để làm mới, trạng thái loading, lỗi, rỗng.

## Lab 5 — Đăng nhập và token

1. Dựng Keycloak (Docker, xem `docker-container-guide.md`) và tạo public client với PKCE, redirect `com.example.orders:/oauth/callback`.
2. Đăng nhập bằng `flutter_appauth` / `expo-auth-session`, lưu token vào secure storage.
3. Đặt access token sống 1 phút. Bắn 5 request song song sau khi hết hạn và chứng minh refresh chỉ được gọi **một lần**.

## Lab 6 — Offline và idempotency

1. Tắt mạng emulator, tạo đơn, lưu vào outbox, UI hiện "Đang chờ gửi".
2. Bật mạng, outbox tự gửi. Giả lập mất response (cho server ngủ quá timeout của client) và chứng minh gửi lại **không** tạo đơn thứ hai nhờ `X-Request-Id`.

## Lab 7 — Gọi native

1. Flutter: tạo `MethodChannel('com.example.orders/device')` trả về mức pin (Kotlin), bọc sau interface `DeviceInfoRepository`, viết widget test với bản fake.
2. Expo: làm lại bằng `npx create-expo-module --local`.

## Lab 8 — Release và CI

1. Tạo keystore (`keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000`), cấu hình signing **không** commit mật khẩu.
2. `flutter build apk --release`, kiểm tra bằng `apksigner verify --print-certs`, và chứng minh **không** phải `CN=Android Debug`.
3. Viết workflow GitHub Actions: analyze + test + build APK debug cho mọi push; build release đã ký khi push tag `v*`, keystore lấy từ secret base64.
4. Thêm endpoint `/api/app-config` vào `order-service` và màn hình force update trong app.

---

# 20. Troubleshooting playbook

| Triệu chứng | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| `Connection refused` khi gọi `localhost` từ Android Emulator | `localhost` là emulator | Dùng `10.0.2.2` hoặc `adb reverse tcp:8080 tcp:8080` |
| Máy thật không gọi được API trên máy dev | Spring bind `127.0.0.1`; firewall; khác mạng Wi-Fi | `server.address=0.0.0.0`, mở firewall, cùng mạng, hoặc dùng tunnel |
| `CLEARTEXT communication not permitted` | Android 9+ chặn HTTP | HTTPS; dev thì `network_security_config` trong source set debug |
| Debug gọi API được, **release thì không** (Flutter) | Thiếu quyền INTERNET trong `src/main/AndroidManifest.xml` | Thêm `<uses-permission android:name="android.permission.INTERNET"/>` |
| Release crash/lỗi JSON, debug thì không | R8 xoá/đổi tên class dùng reflection | Thêm luật `-keep` trong `proguard-rules.pro`; với Flutter thường do plugin native |
| `Unable to load asset` | Chưa khai báo trong `pubspec.yaml` / sai đường dẫn | Khai báo, rồi hot **restart** |
| Thêm thư viện xong app crash `MissingPluginException` / `Native module ... not found` | Thư viện có code native, app chưa build lại | Dừng app, build lại (`flutter run`, `npx expo run:android`, dev build mới). Expo Go không chạy được module native riêng |
| Sửa `android/` trong project Expo, prebuild xong mất hết | CNG sinh lại thư mục native | Chuyển thay đổi sang `app.json` hoặc config plugin |
| Gradle lỗi `Unsupported class file major version` / lỗi lạ ở plugin | Sai JDK (quá mới, GraalVM) | Dùng JDK 17 Temurin; đặt `JAVA_HOME`/`org.gradle.java.home` |
| iOS build lỗi sau khi thêm package | Pods chưa cập nhật | `cd ios && pod install --repo-update`; Flutter thì `flutter clean && flutter pub get` |
| App crash ngay khi xin quyền camera trên iOS | Thiếu `NSCameraUsageDescription` | Thêm vào `Info.plist` / `app.json` |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Bản cài sẵn ký bằng khoá khác (debug vs release) | Gỡ bản cũ (mất dữ liệu); về lâu dài giữ cố định keystore |
| Play Console từ chối: "versionCode đã dùng" | Không tăng build number | Tăng phần sau `+` / `versionCode`; lấy từ số build CI |
| User báo lỗi sau khi backend deploy, app không đổi | Breaking change API với bản app cũ | Khôi phục tương thích; xem `X-App-Version` trong log; [Chương 15](#15-cập-nhật-app-và-tương-thích-ngược) |
| Push không tới trên Xiaomi/Oppo khi app tắt | OEM giết app nền | Notification message priority high, hướng dẫn bật tự khởi động/tắt tối ưu pin |
| Đăng xuất ngẫu nhiên khi mạng chập chờn | Nhiều request refresh đồng thời với refresh token xoay vòng | Single-flight refresh ([9.4](#94-xác-thực)) |
| UI giật khi cuộn danh sách | Dựng toàn bộ list, ảnh to, build lại thừa | `ListView.builder`/`FlatList`, giảm kích thước ảnh, `const`/`memo`; đo bằng profile mode |

---

# 21. Cheat sheet, checklist, roadmap

## 21.1 Cheat sheet

```bash
# ---------- Flutter ----------
flutter doctor -v
flutter create --org com.example --platforms android,ios my_app
flutter pub get | flutter pub add dio | flutter pub outdated
flutter run                                   # debug, hot reload: r, hot restart: R
flutter run --profile                         # đo hiệu năng
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8080
flutter analyze && flutter test
dart run build_runner build --delete-conflicting-outputs
flutter build apk --release --split-per-abi
flutter build appbundle --release
flutter build ipa --release
flutter clean                                 # khi build lạ

# ---------- Expo / React Native ----------
npx create-expo-app@latest my-app
npx expo start                                # Metro; a = Android, i = iOS, j = DevTools, r = reload
npx expo install expo-secure-store            # cài đúng version theo SDK
npx expo-doctor
npx expo prebuild -p android --clean          # sinh lại android/
npx expo run:android                          # build + cài development build
eas build -p android --profile preview        # APK nội bộ trên cloud
eas update --branch production                # OTA cập nhật JS

# ---------- Android ----------
adb devices
adb reverse tcp:8080 tcp:8080
adb install -r app-release.apk
adb logcat -b crash
adb shell pm clear com.example.orders         # xoá dữ liệu app
cd android && ./gradlew assembleRelease
apksigner verify --print-certs app-release.apk
keytool -list -v -keystore upload.jks         # xem SHA-1/SHA-256 (cấu hình Firebase, Maps)
```

## 21.2 Checklist trước khi phát hành

- [ ] `applicationId`/bundle id đúng, **không đổi** so với bản đã phát hành.
- [ ] Version name và build number đã tăng, lấy tự động từ tag/CI.
- [ ] Ký bằng khoá release (đã kiểm tra `apksigner`); keystore có bản sao an toàn.
- [ ] Quyền INTERNET có trong `src/main`; chỉ xin quyền thật sự dùng; đủ chuỗi giải thích quyền iOS.
- [ ] Không có cleartext HTTP và không có secret trong bản release; URL API trỏ production.
- [ ] Đã thử bản **release** trên máy thật Android và iPhone (không chỉ debug/emulator).
- [ ] Crash reporting bật, symbol/source map/dSYM đã upload.
- [ ] Endpoint force update hoạt động; API backend tương thích với bản app cũ đang chạy.
- [ ] Push thử trên máy thật; deep link từ thông báo mở đúng màn hình.
- [ ] Staged rollout, theo dõi crash-free rate trước khi lên 100%.

## 21.3 Roadmap

```text
Tuần 1  Dart/TS cơ bản -> cấu trúc project (Ch.4–6) -> widget/component, layout, danh sách
Tuần 2  Điều hướng, state, gọi API order-service (Ch.7–9), xử lý loading/lỗi/rỗng
Tuần 3  Đăng nhập PKCE + secure storage, offline/outbox, push notification
Tuần 4  Test (unit, widget, Maestro), build release, ký, CI, TestFlight/internal testing
Sau đó  MethodChannel/Expo Modules, hiệu năng với DevTools, OTA, bảo mật nâng cao
```

---

# 22. Từ điển thuật ngữ

| Thuật ngữ | Giải thích |
|---|---|
| **AAB (Android App Bundle)** | Định dạng nộp Google Play; Play tự sinh APK tối ưu cho từng máy |
| **ABI** | Kiến trúc CPU (`arm64-v8a`, `armeabi-v7a`, `x86_64`); mã máy phải khớp |
| **AOT / JIT** | Biên dịch trước ra mã máy (release) / biên dịch lúc chạy (debug Flutter, hot reload) |
| **APNs** | Apple Push Notification service |
| **App Links / Universal Links** | Link `https://` mở thẳng vào app, đã xác minh sở hữu domain |
| **applicationId / Bundle ID** | Định danh duy nhất của app trên store; không đổi được sau phát hành |
| **ATS** | App Transport Security: iOS chặn HTTP không mã hoá |
| **CNG** | Continuous Native Generation: Expo sinh `android/` `ios/` từ cấu hình |
| **CocoaPods / Podfile** | Trình quản lý dependency native của iOS |
| **Config plugin** | Hàm JS sửa project native mỗi lần `expo prebuild` |
| **Development build** | Bản app chứa dev tool + module native của project, thay Expo Go |
| **Dart define** | Hằng số truyền lúc build Flutter (`--dart-define`) |
| **EAS** | Expo Application Services: build, submit, update trên cloud |
| **Expo Go** | App sandbox chạy project Expo không cần build; không có module native riêng |
| **Fabric** | Renderer của New Architecture React Native |
| **FCM** | Firebase Cloud Messaging: dịch vụ push của Google (gửi được cả iOS qua APNs) |
| **Flavor** | Biến thể build (dev/staging/prod) với id, icon, cấu hình riêng |
| **Hermes** | JS engine tối ưu cho React Native, biên dịch JS ra bytecode lúc build |
| **Hot reload / Fast Refresh** | Nạp code mới vào app đang chạy, giữ nguyên state |
| **Impeller** | Engine vẽ GPU của Flutter (thay Skia) |
| **Isolate** | Đơn vị chạy song song trong Dart, không chia sẻ bộ nhớ |
| **JSI** | JavaScript Interface: JS gọi trực tiếp C++ trong RN |
| **Keystore (.jks)** | File chứa khoá ký app Android |
| **MethodChannel / EventChannel** | Kênh gọi hàm / luồng sự kiện giữa Dart và native |
| **Metro** | Bundler JS của React Native |
| **minSdk / targetSdk / compileSdk** | Android cũ nhất được cài / phiên bản hành vi app nhắm tới / SDK dùng để biên dịch |
| **OTA update** | Cập nhật code JS/Dart không qua store (`expo-updates`, Shorebird) |
| **Pigeon** | Công cụ sinh code MethodChannel có kiểu cho Flutter |
| **PKCE** | Mở rộng OAuth2 cho public client (app mobile), chống đánh cắp authorization code |
| **Play App Signing** | Google giữ khoá ký thật; dev chỉ giữ upload key |
| **Provisioning profile** | File gắn certificate + App ID (+ thiết bị) cho phép cài/ký app iOS |
| **pubspec.yaml** | File khai báo project Dart/Flutter (≈ `pom.xml`) |
| **R8** | Công cụ thu gọn + obfuscate bytecode Android ở bản release |
| **Safe area** | Vùng màn hình không bị tai thỏ/thanh hệ thống che |
| **Staged rollout** | Phát hành dần theo % user, dừng được nếu lỗi |
| **TestFlight** | Kênh phát bản thử iOS của Apple |
| **Turbo Module** | Module native kiểu mới của RN, gọi qua JSI, có Codegen |
| **versionCode / build number** | Số nguyên tăng dần cho mỗi bản build gửi store |
| **Widget (Flutter)** | Khối dựng UI bất biến; mọi thứ trong Flutter đều là widget |
