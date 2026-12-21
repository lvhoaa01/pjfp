# 05 — Architecture & Technical Setup: BerthTrack B2B

> **Tài liệu Thiết kế Kỹ thuật & Môi trường Phát triển (`方式設計・環境構築`)** cho dự án **BerthTrack B2B**.  
> Tài liệu này chốt kiến trúc **Modular Monolith**, cấu trúc mã nguồn Monorepo, thư viện tiêu chuẩn, cấu hình cơ sở dữ liệu/bảo mật, chiến lược kiểm thử và quy trình khởi chạy thực tế cho giai đoạn triển khai Code (Phase 2–4).  
> Đồng bộ 100% với [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md), [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md) *(Reviewed v1.1)*, [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) *(Reviewed v1.1)*, [04-api-spec.md](file:///home/lvhoaa01/Projects/pjfp/docs/04-api-spec.md) *(Reviewed v1.1)* và [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md).

| Thuộc tính | Thông tin |
| :--- | :--- |
| **Dự án** | **BerthTrack B2B** — Quản lý Hành trình Xe tải (`動態管理`) & Đặt lịch Bến kho (`バース予約`) |
| **Backend Stack** | **Java 21 LTS** · **Spring Boot 3.4.x** · **Maven Wrapper (`./mvnw`)** · Kiến trúc **Modular Monolith** |
| **Frontend Stack** | **React 19** · **TypeScript** · **Vite** (SPA tách riêng, giao tiếp qua REST API `/api/v1`) |
| **Database & Infra** | **PostgreSQL 16** · **Flyway** · **Docker Compose** (PostgreSQL + Mailpit cho `MOCK_EMAIL`) |
| **Tài liệu liên quan** | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md) · [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md) · [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) · [04-api-spec.md](file:///home/lvhoaa01/Projects/pjfp/docs/04-api-spec.md) · [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) |
| **Trạng thái** | **Reviewed v1.1** — Đã đồng bộ kiến trúc DAG không phụ thuộc vòng, quyền sở hữu `warehouses`/`berths`, chốt React 19 và cấu hình môi trường |

---

## 1. Kiến trúc Tổng thể (System & Modular Monolith Architecture)

Hệ thống vận hành theo mô hình **SPA + Modular Monolith** trên một ứng dụng Spring Boot duy nhất (`com.berthtrack`) và một cơ sở dữ liệu PostgreSQL 16 duy nhất (tuân thủ Out-of-Scope: **không** dùng Microservices, **không** dùng Kafka).

```mermaid
flowchart LR
    SPA["React + TypeScript SPA (Vite)"] -->|"REST JSON + JWT (/api/v1)"| API["Spring Boot Modular Monolith"]

    subgraph API_MOD["com.berthtrack Modules"]
        SH["shared (Auth, Org, Warehouse, Error)"]
        JN["journey (Shipments, Legs, GPS, ePOD)"]
        BR["berth (Berths, Slots, Reservations, DockSessions)"]
        EX["exception (Exceptions, AFTER_COMMIT Notify)"]
        RP["reporting (Read-Only KPI & CSV)"]
    end

    API --> SH
    API --> JN
    API --> BR
    API --> EX
    API --> RP

    EX -->|"Shared Auth & Error"| SH
    JN -->|"Facade / UUID FK"| SH
    JN -->|"ExceptionFacade / Events"| EX
    BR -->|"Facade & WarehouseSettingsValidator SPI"| SH
    BR -->|"ExceptionFacade / Events"| EX
    BR -->|"JourneyFacade & BerthQueryPort SPI"| JN
    RP -->|"Shared Auth & Timezone"| SH

    JN --> PG[("PostgreSQL 16 (UTC)")]
    BR --> PG
    SH --> PG
    EX --> PG
    RP -->|"Read-Only Indexed Queries"| PG

    JN -->|"storage_key"| FS["Local Storage (EPOD_STORAGE_ROOT)"]
    EX -->|"MOCK_EMAIL (dev)"| MP["Mailpit SMTP"]
```

### 1.1. Ma trận Phụ thuộc 1 chiều giữa 5 Module (Strict DAG — **Cấm Phụ thuộc vòng `T2`**)

Để đảm bảo 100% **không tồn tại phụ thuộc vòng** (vượt qua kiểm tra `Spring Modulith` / `ArchUnit`), đồ thị phụ thuộc compile-time đi theo 1 chiều duy nhất: **`berth` → `journey` → `exception` → `shared`** (và `reporting` → `shared`):

| Module | Phụ thuộc compile-time cho phép | Bảng sở hữu (15 bảng) & Quy tắc giao tiếp (DIP / Event) |
| :--- | :--- | :--- |
| **`shared`** | *(Không phụ thuộc module nghiệp vụ nào)* | Sở hữu `organizations`, `users`, `warehouses` *(3 bảng)*; cấu hình JWT, `GlobalExceptionHandler`, DTO phân trang, tiện ích UTC. Định nghĩa SPI **`WarehouseSettingsValidator`** (do `berth` triển khai) để kiểm tra `noshow_grace_minutes < slotDuration` mà không import `berth`. |
| **`exception`** | `shared` | Sở hữu `logistics_exceptions`, `notification_logs` *(2 bảng)*. Cung cấp `ExceptionFacade` cho `journey`/`berth`; phát Domain Event đồng bộ (`CriticalExceptionRaisedEvent` / `ExceptionResolvedEvent`) để `journey` lắng nghe cập nhật trạng thái `Shipment`; mọi thao tác ghi `notification_logs` và gửi `MOCK_EMAIL`/`MOCK_WEBHOOK` **bắt buộc** chạy trong `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` + `REQUIRES_NEW`. |
| **`journey`** | `shared`, `exception` | Sở hữu `shipments`, `shipment_legs`, `leg_live_tracking`, `journey_milestones`, `gps_telemetry_logs`, `epod_attachments` *(6 bảng)*. Định nghĩa SPI đọc **`BerthQueryPort`** (kiểm tra booking/dock session) và phát `ShipmentCancelledEvent` đồng bộ trong cùng TX để `berth` triển khai/lắng nghe — **tuyệt đối không import package `berth`**. |
| **`berth`** | `shared`, `exception`, `journey` | Sở hữu `berths`, `berth_time_slots`, `berth_reservations`, `dock_sessions` *(4 bảng)*. Gọi `JourneyFacade` trong cùng TX khi `CheckIn`/`CallToBerth`/`DepartWarehouse`/`MarkNoShow` cần cập nhật trạng thái hoặc cộng dồn KPI lên `shipments`; đồng thời **triển khai** `BerthQueryPort` (`journey`), `WarehouseSettingsValidator` (`shared`) và listener hủy booking khi nhận `ShipmentCancelledEvent`. |
| **`reporting`** | `shared`, đọc DB trực tiếp | *(Read-only Query / Projection)* trên `dock_sessions`, `berth_reservations`, `shipments`, `shipment_legs` phục vụ Dashboard KPI & CSV Export; tuyệt đối không ghi dữ liệu. |

* **Nguyên tắc Entity JPA xuyên module:** Ở tầng PostgreSQL vẫn tạo đầy đủ `FOREIGN KEY` để đảm bảo toàn vẹn tham chiếu; nhưng ở tầng **JPA Entity**, các thực thể khác module **CHỈ giữ cột khóa ngoại kiểu `UUID`** (VD: `private UUID legId;`), **TUYỆT ĐỐI KHÔNG** dùng `@ManyToOne` / `@OneToMany` xuyên module.
* **Kiểm chứng kiến trúc tự động (Khuyến nghị Phase 3):** Có thể bổ sung bài test **Spring Modulith** (`ApplicationModules.of(BerthTrackApplication.class).verify()`) hoặc **ArchUnit** gọn nhẹ ở tầng test để khóa cứng ranh giới package trên CI/local (tùy chọn ở Phase 3, không chặn MVP).

---

## 2. Cấu trúc Thư mục Monorepo & Package Java

Tổ chức Monorepo đơn giản, tách bạch Backend, Frontend, Docker và Tài liệu theo đúng quy định của [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 3:

```text
pjfp/
├── AGENTS.md                        # Quy tắc làm việc & Git governance
├── README.md                        # Giới thiệu tổng quan repo
├── .env.example                     # Mẫu biến môi trường (chỉ chứa placeholder)
├── .gitignore                       # Loại trừ .env, target/, node_modules/, local-data/, *.docx tạm
├── docker/
│   └── docker-compose.yml           # PostgreSQL 16 + Mailpit (dev)
├── docs/                            # Nguồn chân lý duy nhất (Single Source of Truth)
│   ├── 01-problem-statement.md
│   ├── 02-domain-and-erd.md
│   ├── 03-state-machine-and-rules.md
│   ├── 04-api-spec.md
│   ├── 05-architecture-and-setup.md
│   ├── plans/                       # Kế hoạch triển khai từng tuần/Phase
│   ├── adr/                         # Architecture Decision Records
│   └── evidence/                    # Bằng chứng kiểm thử
├── backend/                         # Java 21 + Spring Boot 3.4.x + Maven
│   ├── mvnw / mvnw.cmd / .mvn/      # Maven Wrapper chuẩn hóa version
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/berthtrack/
│       │   │   ├── BerthTrackApplication.java
│       │   │   ├── shared/          # auth, org, warehouse, exception handler, pagination, time
│       │   │   ├── journey/         # shipments, legs, live tracking, milestones, gps, epod, public
│       │   │   ├── berth/           # berths, time slots, reservations, dock sessions, noshow job
│       │   │   ├── exception/       # logistics_exceptions, notification_logs, AFTER_COMMIT listener
│       │   │   └── reporting/       # kpi summary, compliance sessions, CSV UTF-8 BOM exporter
│       │   └── resources/
│       │       ├── application.yml
│       │       ├── application-dev.yml
│       │       ├── application-test.yml
│       │       ├── application-prod.yml
│       │       ├── db/migration/    # Flyway DDL (V1..V4)
│       │       └── db/seed/         # Flyway mock seed (V5 - chỉ chạy ở profile dev)
│       └── test/java/com/berthtrack/
│           ├── unit/                # JUnit 5 + Mockito (State Machine, BR-01..BR-04, KPI)
│           └── integration/         # SpringBootTest + Testcontainers PostgreSQL (Concurrency & API)
└── frontend/                        # React + TypeScript + Vite
    ├── package.json
    ├── tsconfig.json
    ├── vite.config.ts
    └── src/
        ├── api/                     # Axios client + 5 typed modules (auth, journey, berth, exception, reporting)
        ├── components/              # UI dùng chung (StatusBadge, Loading/Empty/Error, RouteMap)
        ├── features/
        │   ├── auth/                # Đăng nhập & AuthContext
        │   ├── journey/             # Danh sách chuyến, chi tiết đa chặng, Timeline, GPS Simulator, ePOD
        │   ├── berth/               # Bảng lịch bến kho, Booking/Reschedule modal, Calling Queue, 6-step Dock UI
        │   ├── exceptions/          # Bảng ngoại lệ & thông báo
        │   ├── reporting/           # Dashboard KPI (荷待ち/荷役) & Export CSV
        │   └── public-tracking/     # Trang tra cứu Public không cần đăng nhập (Fallback map)
        ├── hooks/
        └── utils/
            └── timezone.ts          # Quy đổi UTC ISO-8601 <-> warehouseTimezone (Asia/Tokyo)
```

### 2.1. Quy ước Tầng Nội bộ trong Mỗi Module Backend
Mỗi domain module (`shared`, `journey`, `berth`, `exception`) chia đều thành **4 gói con** rõ trách nhiệm ([AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 5.1):
1. **`api/`**: REST Controller (`@RestController`), Request/Response DTO (`record` hoặc class kèm `@Valid`), tuyệt đối **không** trả JPA Entity trực tiếp.
2. **`application/`**: Service / UseCase (`@Service`, `@Transactional`), Public Facade Interface/Impl cho module khác gọi, thực hiện kiểm tra RBAC/Organization Scoping và chuyển đổi sang DTO bằng **manual mapper (KISS)** (tránh MapStruct/Lombok ẩn logic không cần thiết).
3. **`domain/`**: JPA Entity, Enum trạng thái, **State Machine Transition Guard** (chặn chuyển trạng thái không hợp lệ bằng `409 INVALID_STATE_TRANSITION`), và các bộ tính toán thuần túy (công thức `荷待ち時間`/`荷役時間`, tương thích cửa bến).
4. **`infrastructure/`**: Spring Data `JpaRepository`, Adapter lưu trữ tệp ePOD cục bộ, Mock Email/Webhook adapter.

---

## 3. Ngăn xếp Thư viện & Quyết định Kỹ thuật (Tech Stack — KISS)

### 3.1. Backend (Java 21 LTS + Spring Boot 3.4.x + Maven)

| Thư viện / Starter | Vai trò trong dự án | Ghi chú kiểm soát phạm vi |
| :--- | :--- | :--- |
| `spring-boot-starter-web` | REST API Controllers, Jackson ISO-8601 UTC serialization | Chuẩn Spring MVC, không dùng WebFlux. |
| `spring-boot-starter-data-jpa` | Hibernate ORM, `@Version`, `@Lock(PESSIMISTIC_WRITE)` | Tắt `open-in-view` để chống N+1 ngoài transaction. |
| `spring-boot-starter-validation` | Jakarta Bean Validation (`@Valid`, `@NotNull`, `@Min`) | Chuẩn hóa `fieldErrors` trong `GlobalExceptionHandler`. |
| `spring-boot-starter-security` + `spring-boot-starter-oauth2-resource-server` | Bảo vệ endpoint theo RBAC (`@PreAuthorize`) + ký/xác thực JWT HMAC-SHA256 | Dùng sẵn `NimbusJwtEncoder` / `NimbusJwtDecoder` của Spring Security (TTL **12 giờ / `43200s`**, không thêm thư viện `jjwt` bên ngoài, không làm Refresh Token ở MVP). |
| `flyway-core` + `flyway-database-postgresql` | Quản lý version schema SQL & seed mock theo profile | Không để Hibernate tự tạo bảng (`ddl-auto=validate`). |
| `postgresql` | JDBC Driver cho PostgreSQL 16 | Hỗ trợ `TIMESTAMPTZ`, `JSONB`, Partial Unique Index. |
| `spring-boot-starter-mail` | Gửi `MOCK_EMAIL` qua Mailpit SMTP ở môi trường `dev` | Chỉ log/gửi local qua Docker Mailpit, không dùng dịch vụ trả phí. |
| `springdoc-openapi-starter-webmvc-ui` | Sinh tự động Swagger UI từ code Java khớp [04-api-spec.md](file:///home/lvhoaa01/Projects/pjfp/docs/04-api-spec.md) | Bật ở `dev`, **tắt hoàn toàn ở `prod`**. |
| `spring-boot-starter-test` + `org.testcontainers:postgresql` *(test scope)* | Unit test (JUnit 5 + Mockito) & Integration/Concurrency test | Chạy trực tiếp trên PostgreSQL thật trong Docker. |

### 3.2. Frontend (React + TypeScript + Vite)

| Thư viện | Vai trò trong dự án | Ghi chú thiết kế |
| :--- | :--- | :--- |
| `react` + `react-dom` + `typescript` | Xây dựng SPA typed an toàn | Khớp 100% interface DTO trong `04-api-spec.md`. |
| `react-router-dom` | Định tuyến portal B2B (đã đăng nhập) và `/tracking/:token` (Public) | Bảo vệ route nội bộ theo `user.role`. |
| `@tanstack/react-query` | Gọi API, cache, tự động quản lý **4 trạng thái UI (`Loading · Empty · Success · Error`)** | Hỗ trợ polling nhẹ cho màn hình Calling Queue / Live Tracking. |
| `axios` | HTTP client tập trung | Tự đính kèm `Authorization: Bearer`, map `401` (logout), `409` (báo xung đột `version` / hết slot), `422`. |
| `leaflet` + `react-leaflet` | Hiển thị bản đồ hành trình bằng dữ liệu mở **OpenStreetMap** | **Miễn phí, 0 API key trả phí** (không lo lộ key Google Maps/Mapbox); có fallback tĩnh khi `liveLocation == null`. |
| `dayjs` *(plugin `utc`, `timezone`)* | Quy đổi `UTC ISO-8601` từ API sang `warehouseTimezone` (`Asia/Tokyo`) | Đảm bảo hiển thị giờ lịch bến kho không lệch ngày qua 00:00 UTC. |
| `tailwindcss` | Styling nhanh, nhất quán cho B2B dashboard & Web Mobile tài xế | Gọn nhẹ, responsive tốt trên màn hình điện thoại cho tài xế. |

---

## 4. Quy ước Cơ sở dữ liệu, Flyway & Concurrency trong Spring Boot

### 4.1. Flyway Migration & Tách Seed theo Môi trường
* **Thư mục `classpath:db/migration/` (chạy trên mọi môi trường `dev`, `test`, `prod`):**
  * `V1__init_shared_and_warehouse.sql`: `organizations`, `users`, `warehouses`, `berths` + các index.
  * `V2__init_journey_and_tracking.sql`: `shipments`, `shipment_legs`, `leg_live_tracking`, `journey_milestones`, `gps_telemetry_logs`, `epod_attachments` + các index.
  * `V3__init_berth_and_dock_sessions.sql`: `berth_time_slots`, `berth_reservations`, `dock_sessions`, ràng buộc `CHECK`, Partial Unique Index `uq_active_reservation_per_leg_op` và `uq_active_physical_berth_occupancy`.
  * `V4__init_exceptions_and_notifications.sql`: `logistics_exceptions`, `notification_logs` + các index.
* **Thư mục `classpath:db/seed/` (CHỈ chạy ở profile `dev`):**
  * `V5__seed_mock_dev_data.sql`: Nạp sẵn tổ chức giả (`ORG-SHIP-01`, `ORG-CAR-01`, `ORG-WH-01`), tài khoản mẫu cho 5 role (`driver_mock_01@example.com`...), kho giả `WH-MOCK-01` / `WH-MOCK-02`, cửa bến `B-01..B-04` và khung giờ mẫu. Tách thư mục riêng để Integration Test (`test`) luôn chạy trên DB sạch và `prod` không bao giờ dính dữ liệu giả.

### 4.2. Cấu hình JPA / Hibernate & Timezone Bắt buộc (`application.yml`)
```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
    open-in-view: false
    properties:
      hibernate:
        jdbc:
          time_zone: UTC
  jackson:
    time-zone: UTC
    serialization:
      write-dates-as-timestamps: false
```

### 4.3. Hiện thực 4 Cơ chế Concurrency & Transaction Trọng tâm (`02` & `03` v1.1)
1. **Khóa Bi quan đặt Slot (`PESSIMISTIC_WRITE`):** Repository `BerthTimeSlotRepository` cung cấp `@Lock(LockModeType.PESSIMISTIC_WRITE) findByIdForUpdate(UUID id)` và `findAllByIdInOrderByIdAscForUpdate(List<UUID> ids)`. Mọi thao tác tăng/giảm `reserved_count` (`BookSlot`, `RescheduleSlot`, `CancelReservation`, `MarkNoShow`) đều khóa dòng slot trước khi kiểm tra sức chứa.
2. **Thứ tự Flush khi `RescheduleSlot` (`L6`):** Trong `@Transactional`, bắt buộc thực hiện theo đúng trình tự:
   1. Khóa 2 slot theo `ORDER BY id ASC FOR UPDATE`.
   2. Đổi phiếu cũ sang `RESCHEDULED` và gọi **`berthReservationRepository.saveAndFlush(oldReservation)`** để Hibernate phát lệnh `UPDATE` xuống PostgreSQL ngay lập tức.
   3. Sau đó mới tạo và `save()` phiếu mới `BOOKED` — loại trừ hoàn toàn lỗi vi phạm `uq_active_reservation_per_leg_op` do Hibernate tự sắp xếp `INSERT` trước `UPDATE`.
3. **Khóa Lạc quan (`@Version` + `If-Match` — `T4`):** Kiểm tra phiên bản request (`version` body hoặc header `If-Match`) khớp với `@Version` trước khi chuyển trạng thái `shipments`, `shipment_legs`, `berth_reservations`, `dock_sessions`; nếu lệch hoặc Hibernate ném `ObjectOptimisticLockingFailureException` → `GlobalExceptionHandler` trả `409 OPTIMISTIC_LOCK_CONFLICT`.
4. **Cập nhật GPS không gây xung đột (`T1`) & Job No-Show:**
   * `POST /api/v1/legs/{legId}/telemetry` ghi `gps_telemetry_logs` và upsert `leg_live_tracking` (không `@Version`) với điều kiện `recorded_at >= last_recorded_at`, chỉ chuyển `shipment_legs.status` khi `IN_TRANSIT → DELAYED`.
   * Job `@Scheduled(fixedDelayString = "PT5M")` quét booking quá hạn `start_at + noshow_grace_minutes` ở **từng giao dịch độc lập (`REQUIRES_NEW`)** cho mỗi `reservationId` để 1 bản ghi lỗi không làm hỏng cả batch.

---

## 5. Bảo mật, Biến Môi trường & Quản lý Profile (`dev` / `test` / `prod`)

### 5.1. Ma trận Cấu hình theo Spring Profile

| Tham số / Hành vi | `dev` (Phát triển & Demo) | `test` (Integration / CI) | `prod` (Triển khai thực tế) |
| :--- | :--- | :--- | :--- |
| **PostgreSQL** | Docker `localhost:5432` (`berthtrack_dev`) | **Testcontainers PostgreSQL 16** | Biến môi trường `DB_URL` |
| **Flyway Locations** | `db/migration, db/seed` *(tự seed mock)* | `db/migration` *(DB sạch cho test)* | `db/migration` *(không seed mock)* |
| **Swagger UI (`springdoc`)** | **Bật** (`/swagger-ui.html`) | Tắt | **Tắt** |
| **Override `occurredAt` (6 mốc `DockSession`)** | Cho phép *(phục vụ simulator/demo)* | Cho phép *(phục vụ unit/integration test)* | **Chỉ `ADMIN`** (`DRIVER` / `WAREHOUSE_OPERATOR` bị chặn `403`, luôn dùng `Instant.now()`) |
| **Kênh `MOCK_EMAIL`** | Gửi qua Mailpit (`localhost:1025`) | Ghi `notification_logs` (`SENT_MOCK`) | Chỉ ghi log / webhook giả lập |

### 5.2. Quy tắc Biến Môi trường (`.env.example` — An toàn Thông tin `AGENTS.md` Mục 4)
* Tuyệt đối **không** commit `.env`, `application-local.yml`, mật khẩu thật hay khóa bí mật thật lên Git.
* Chỉ commit file mẫu **`.env.example`** ở thư mục gốc với các biến placeholder:
  * `DB_URL=jdbc:postgresql://localhost:5432/berthtrack_dev`
  * `DB_USERNAME=berthtrack_mock_user`
  * `DB_PASSWORD=change_me_local_only`
  * `JWT_SECRET=replace_with_at_least_32_bytes_random_base64_secret`
  * `JWT_TTL_SECONDS=43200`
  * `EPOD_STORAGE_ROOT=./local-data/epods`
  * `MAIL_HOST=localhost` · `MAIL_PORT=1025`
  * `CORS_ALLOWED_ORIGINS=http://localhost:5173`
  * `VITE_API_BASE_URL=http://localhost:8080/api/v1`

### 5.3. Quy tắc Lưu trữ Chứng từ ePOD Cục bộ (`T5`)
* Tệp upload từ `POST /api/v1/legs/{legId}/epods` chỉ chấp nhận `image/jpeg`, `image/png`, `application/pdf` và dung lượng **≤ 10MB** (`spring.servlet.multipart.max-file-size=10MB`).
* Backend lưu tệp vào thư mục ngoài webroot (`EPOD_STORAGE_ROOT`) theo khóa tương đối `epod/YYYY/MM/<uuid>.<ext>` (`storage_key`), chuẩn hóa đường dẫn bằng `Path.normalize()` và xác minh `resolvedPath.startsWith(rootPath)` để chống **Path Traversal**.
* Chỉ phục vụ tải tệp qua `GET /api/v1/epods/{epodId}/download` sau khi kiểm tra **JWT + Organization Scoping**.

---

## 6. Chiến lược Kiểm thử (`正常系` & `異常系`) & Cổng Chất lượng

Tuân thủ tiêu chuẩn kiểm thử trong [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 5.4 và ma trận 22 test case trong [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) Mục 4:

| Lớp Kiểm thử | Công nghệ & Công cụ | Phạm vi bắt buộc (`正常系` & `異常系`) |
| :--- | :--- | :--- |
| **1. Unit Test (Backend)** | **JUnit 5 + Mockito** *(không khởi động DB, chạy < 5 giây)* | - Toàn bộ **State Machine Guard** (`Shipment`, `ShipmentLeg`, `BerthReservation`, `DockSession` — chặn nhảy cóc, đi lùi, `ForceCancel` khi còn `DockSession != DEPARTED`).<br>- **Công thức `BR-02`**: `早着` (`effective_wait_start_at`), bốc sớm trước giờ hẹn (`waiting = 0`), làm tròn `ROUND_HALF_UP`, ngưỡng 60p/120p.<br>- **Rule `BR-01`**: tương thích nhiệt độ/xe/tải trọng, `booking_cutoff_minutes`, `noshow_grace_minutes < slotDuration`. |
| **2. Integration & Concurrency Test (Backend)** | **Spring Boot Test + Testcontainers (PostgreSQL 16 thật)** — **KHÔNG dùng H2** *(vì H2 không mô phỏng chính xác Partial Unique Index & `SELECT ... FOR UPDATE` của PostgreSQL)* | - **Concurrency (`ExecutorService` + `CountDownLatch`):** `TC-BK-02` (2 thread tranh 1 slot cuối → 1 thành công `201`, 1 trả `409 SLOT_CAPACITY_EXCEEDED`), `TC-BK-06` (2 thread `RescheduleSlot` đảo chiều `A↔B` → không Deadlock, không lỗi Partial Unique Index).<br>- **DB Partial Unique Index:** `TC-BK-03` (`uq_active_reservation_per_leg_op`) & `TC-BK-07` (`uq_active_physical_berth_occupancy`).<br>- **E2E & Security:** `TC-ETA-01` (GPS tick không tăng `shipment_legs.version`), `TC-ETA-02` (No-Show nhả slot), `TC-SEC-01/02` (Public Tracking whitelist & chặn UUID nội bộ), `AFTER_COMMIT` notification. |
| **3. Frontend Verification** | **TypeScript (`tsc --noEmit`) + Vite Build + Vitest** | - Không lỗi kiểu dữ liệu với DTO từ `04-api-spec.md`.<br>- Unit test hàm quy đổi `UTC -> warehouseTimezone` và logic xử lý 4 trạng thái UI / lỗi `409`/`422`. |

---

## 7. Yêu cầu Môi trường Local & Quy trình Khởi chạy (Setup Guide)

### 7.1. Hiện trạng Máy Phát triển & Yêu cầu Chuẩn bị trước Phase 2
Qua kiểm tra thực tế môi trường hiện tại:
* **Đã có sẵn:** `Docker 29.10.2`, `OpenJDK` (hệ thống hiện có OpenJDK 25; khuyến nghị dùng **JDK 21 LTS** hoặc cấu hình toolchain Java 21 chuẩn cho Spring Boot 3.4 để tránh lỗi tương thích annotation processor/bytecode).
* **Chưa có trong `PATH` mặc định:** `mvn` và `node`/`npm`.
  * Với Maven: repo sẽ đóng gói sẵn **Maven Wrapper (`./mvnw`)** nên **không bắt buộc** cài `mvn` toàn cục.
  * Với Frontend: cần cài **Node.js 22 LTS** (kèm `npm`) trước khi bước vào Phase 2 xây dựng React SPA.

### 7.2. Quy trình Khởi chạy Chuẩn khi Bắt đầu Phase 2 (5 Bước)
1. **Chuẩn bị biến môi trường cục bộ:** Sao chép `.env.example` thành `.env` (chỉ dùng giá trị mock cục bộ, không đưa `.env` lên Git).
2. **Khởi động hạ tầng Docker (PostgreSQL 16 + Mailpit):**
   ```bash
   docker compose -f docker/docker-compose.yml up -d
   ```
3. **Chạy Backend Spring Boot (profile `dev` — tự chạy Flyway V1–V5 & mở Swagger UI):**
   ```bash
   cd backend && ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
   ```
4. **Chạy Frontend React SPA (Vite):**
   ```bash
   cd frontend && npm install && npm run dev
   ```
5. **Chạy toàn bộ Unit Test + Integration/Concurrency Test (cần Docker đang chạy cho Testcontainers):**
   ```bash
   cd backend && ./mvnw test
   ```

---

## 8. Truy vết Nguồn & Phân tách Thiết kế (Source Traceability)

### 8.1. Căn cứ từ Tài liệu Nội bộ & Tài liệu Kỹ thuật Chính thống
| Hạng mục kiến trúc | Nguồn đối chiếu |
| :--- | :--- |
| Phạm vi Modular Monolith (Java Spring Boot + SPA tách riêng, không Microservices/Kafka), quy định lưu UTC, 6 mốc thời gian và tiêu chuẩn test `正常系`/`異常系` | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md) & [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 5. |
| Schema 15 bảng, ranh giới 5 module, 3 lớp khóa đồng thời, `leg_live_tracking`, `AFTER_COMMIT`, `storage_key`, và Ma trận 22 test case | [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md) *(Reviewed v1.1)* & [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) *(Reviewed v1.1)*. |
| Hợp đồng 50 REST endpoints, `version`/`If-Match`, TTL JWT 12h, giới hạn ePOD 10MB, quy tắc `occurredAt` và tích hợp Frontend 4 trạng thái | [04-api-spec.md](file:///home/lvhoaa01/Projects/pjfp/docs/04-api-spec.md) *(Reviewed v1.1)* |
| Tài liệu tham chiếu chuẩn kỹ thuật chính thức của Spring Boot, Flyway, Testcontainers PostgreSQL, Leaflet/OpenStreetMap | Spring Boot Reference (`spring.io/projects/spring-boot`), Flyway Documentation (`documentation.red-gate.com/fd`), Testcontainers PostgreSQL (`java.testcontainers.org`), Leaflet (`leafletjs.com`). |

### 8.2. Quyết định Kỹ thuật Tự đặt cho Dự án BerthTrack B2B
* Lựa chọn **Java 21 LTS + Spring Boot 3.4.x + Maven Wrapper (`./mvnw`)** và **React 19 + TypeScript + Vite**.
* Lựa chọn **PostgreSQL 16 + Testcontainers PostgreSQL thật** cho Integration Test (loại bỏ H2), dùng **Flyway** tách riêng `db/migration` và `db/seed` theo profile `dev`.
* Sử dụng **Spring Security OAuth2 Resource Server** (HMAC-SHA256 JWT) thay cho thư viện JWT ngoài, **manual DTO mapper** (KISS), **OpenStreetMap + Leaflet** miễn phí cho bản đồ, và **Mailpit** trong Docker Compose cho `MOCK_EMAIL`.
* Toàn bộ cấu trúc thư mục Monorepo (`backend/`, `frontend/`, `docker/`, `docs/`) và ma trận cấu hình 3 profile (`dev`/`test`/`prod`) là thiết kế riêng cho dự án 1 người / 12 tuần.
