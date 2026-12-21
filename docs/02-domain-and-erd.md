# 02 — Domain Model & ERD: BerthTrack B2B

> **Tài liệu Thiết kế Miền nghiệp vụ & Dữ liệu (Domain Model & Entity-Relationship Diagram)** cho dự án **BerthTrack B2B**.  
> Bám sát tuyệt đối phạm vi tại [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md) và quy tắc kỹ thuật trong [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md).

| Thuộc tính | Thông tin |
| :--- | :--- |
| **Dự án** | **BerthTrack B2B** — Quản lý Hành trình Xe tải (`動態管理`) & Đặt lịch Bến kho (`バース予約`) |
| **Kiến trúc mục tiêu** | Backend **Java (Spring Boot) — Modular Monolith** · Database **PostgreSQL** · Frontend **SPA (React + TypeScript)** |
| **Quy mô** | 1 Solo Developer — 12 tuần (MVP 1 chặng → Scale-up đa chặng) |
| **Số lượng bảng** | **15 bảng** (4 module ghi + 1 module đọc `reporting`) |
| **Tài liệu liên quan** | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md) · [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) · [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md) |
| **Trạng thái** | **Reviewed v1.1** — Đã vá toàn bộ điểm Logic (L3, L5, L6) & Nợ kỹ thuật (T1–T5) |

---

## 1. Kiến trúc Bounded Context & Phân chia Module (Modular Monolith)

Hệ thống được triển khai theo mô hình **Modular Monolith** trên một ứng dụng Spring Boot duy nhất (`com.berthtrack`) và một cơ sở dữ liệu PostgreSQL duy nhất (không dùng Microservices hay Kafka). Các module giao tiếp nội bộ qua Service/Facade Interface công khai hoặc Spring Domain Event (`ApplicationEventPublisher`) để giữ ranh giới nghiệp vụ sạch nhưng vẫn gọn nhẹ cho 1 lập trình viên trong 12 tuần.

| Module (`package`) | Vai trò nghiệp vụ | Các bảng sở hữu (Table Ownership — 15 bảng) | Ghi chú phạm vi |
| :--- | :--- | :--- | :--- |
| **`shared`** *(gồm `auth` & danh mục lõi)* | Quản lý tổ chức B2B, người dùng, danh mục kho bãi gốc, xác thực JWT, phân quyền RBAC, xử lý lỗi chuẩn hóa, tiện ích múi giờ UTC. | `organizations`, `users`, `warehouses` *(3 bảng)* | Khách tra cứu công khai (*Guest*) không có bản ghi `users`, dùng `public_tracking_token`. `warehouses` nằm ở `shared` vì cả `journey` và `berth` đều tham chiếu. |
| **`journey`** *(`動態管理`)* | Lõi hành trình mở rộng `Shipment ➔ Legs ➔ Milestones`, tiếp nhận tọa độ GPS Simulator / Driver, trạng thái GPS/ETA trực tiếp (`leg_live_tracking`), lưu chứng từ `ePOD`. | `shipments`, `shipment_legs`, `leg_live_tracking`, `journey_milestones`, `gps_telemetry_logs`, `epod_attachments` *(6 bảng)* | Hỗ trợ 1 chặng ở MVP (Phase 2) và N chặng ở Scale-up (Phase 3) mà không đổi schema. Tách `leg_live_tracking` để GPS tick không gây xung đột `@Version`. |
| **`berth`** *(`バース予約`)* | Quản lý cửa bến, khung giờ & sức chứa, đặt/dời/hủy slot chống đặt trùng, vòng đời 6 mốc tại bến kho (`DockSession`). | `berths`, `berth_time_slots`, `berth_reservations`, `dock_sessions` *(4 bảng)* | Tách bạch 6 mốc thời gian để đo riêng `荷待ち時間` và `荷役時間`. Không quản lý tồn kho SKU (WMS). |
| **`exception`** | Ghi nhận ngoại lệ vận hành (trễ ETA, No-show, đổi cửa, vượt ngưỡng 60p/120p) và nhật ký thông báo giả lập. | `logistics_exceptions`, `notification_logs` *(2 bảng)* | Thay thế SMS/LINE trả phí bằng `IN_APP`, `MOCK_EMAIL`, `MOCK_WEBHOOK`. Ghi log & gửi thông báo chạy sau khi commit (`AFTER_COMMIT`). |
| **`reporting`** | Cung cấp Dashboard điều phối, thống kê tỷ lệ đúng hẹn, KPI `荷待ち`/`荷役` và xuất CSV báo cáo tuân thủ. | *(Read-only Query / Projection từ `dock_sessions`, `berth_reservations`, `shipments`, `shipment_legs`)* | Không tạo bảng giao dịch riêng ở MVP để tránh trùng lặp dữ liệu; truy vấn trực tiếp qua index chuyên biệt. |

### Quy tắc Ranh giới Module & Giao tiếp JPA (Module Boundary Rules)
1. **Quyền ghi (Write Ownership):** Mỗi bảng chỉ được ghi (`INSERT`/`UPDATE`) bởi Repository/Service thuộc đúng module sở hữu bảng đó.
2. **Liên kết khóa ngoại & Cấm `@ManyToOne` xuyên module:**
   * Ở tầng **Database (PostgreSQL):** Vẫn khai báo đầy đủ ràng buộc `FOREIGN KEY` giữa các bảng xuyên module (VD: `berth_reservations.leg_id → shipment_legs.id`) để đảm bảo toàn vẹn tham chiếu tuyệt đối.
   * Ở tầng **JPA Entity (Java):** Các Entity thuộc module khác nhau **CHỈ lưu cột khóa ngoại kiểu `UUID`** (VD: `private UUID legId;`), **KHÔNG khai báo `@ManyToOne` / `@OneToMany` xuyên module** nhằm tránh kéo theo graph Hibernate phức tạp, lỗi N+1 và phá vỡ ranh giới đóng gói.
   * Mọi thao tác đọc/ghi xuyên module đi qua **Service/Facade Interface** công khai hoặc **Domain Event** (Spring `ApplicationEventPublisher`).
3. **Tách biệt Transaction nghiệp vụ và Thông báo (`AFTER_COMMIT`):**
   * Việc ghi `notification_logs` và gọi kênh giả lập (`MOCK_EMAIL`, `MOCK_WEBHOOK`, `IN_APP`) bắt buộc thực thi trong listener gắn **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`** kết hợp `@Transactional(propagation = Propagation.REQUIRES_NEW)`.
   * Nhờ đó, lỗi ở tầng thông báo (như timeout webhook giả lập hoặc lỗi serialize payload) **không bao giờ làm rollback** transaction nghiệp vụ cốt lõi (`BookSlot`, `DepartWarehouse`, `MarkNoShow`, `RaiseException`).
4. **Out-of-Scope Enforcement:** Tuyệt đối không đưa vào ERD các bảng tính cước/hóa đơn (*Billing/Invoicing*), tồn kho chi tiết SKU (*WMS Inventory*), hay cấu hình phần cứng IoT/Camera biển số.

---

## 2. Sơ đồ Thực thể — Quan hệ Tổng thể (Full ERD — 15 Bảng)

```mermaid
erDiagram
    organizations ||--o{ users : "has_members"
    organizations ||--o{ warehouses : "operates"
    organizations ||--o{ shipments : "ships_as_shipper"
    organizations ||--o{ shipments : "carries_as_carrier"

    users ||--o{ shipments : "creates"
    users ||--o{ shipment_legs : "assigned_as_driver"
    users ||--o{ journey_milestones : "triggers_event"
    users ||--o{ gps_telemetry_logs : "reports_gps"
    users ||--o{ epod_attachments : "uploads_epod"
    users ||--o{ berth_reservations : "books_slot"
    users ||--o{ logistics_exceptions : "resolves"
    users ||--o{ notification_logs : "receives"

    shipments ||--|{ shipment_legs : "contains_legs"
    shipments ||--o{ journey_milestones : "records_timeline"
    shipments ||--o{ epod_attachments : "attaches_epod"
    shipments ||--o{ logistics_exceptions : "raises_exception"
    shipments ||--o{ notification_logs : "triggers_notice"

    shipment_legs ||--o| leg_live_tracking : "has_live_position"
    shipment_legs ||--o{ journey_milestones : "records_leg_event"
    shipment_legs ||--o{ gps_telemetry_logs : "tracks_gps"
    shipment_legs ||--o{ epod_attachments : "proves_delivery"
    shipment_legs ||--o{ berth_reservations : "reserves_berth"
    shipment_legs ||--o{ dock_sessions : "executes_docking"
    shipment_legs ||--o{ logistics_exceptions : "has_exception"

    warehouses ||--o{ berths : "owns_berths"
    warehouses ||--o{ berth_time_slots : "defines_slots"
    warehouses ||--o{ shipment_legs : "origin_of"
    warehouses ||--o{ shipment_legs : "destination_of"
    warehouses ||--o{ berth_reservations : "hosts_reservation"
    warehouses ||--o{ dock_sessions : "hosts_session"

    berths ||--o{ berth_time_slots : "schedules_slots"
    berths ||--o{ berth_reservations : "booked_on"
    berths ||--o{ dock_sessions : "assigned_actual_berth"

    berth_time_slots ||--o{ berth_reservations : "allocates_capacity"

    berth_reservations ||--o| dock_sessions : "starts_session"
    berth_reservations ||--o| berth_reservations : "rescheduled_from"
    berth_reservations ||--o{ logistics_exceptions : "triggers_exception"
    berth_reservations ||--o{ notification_logs : "triggers_notice"

    dock_sessions ||--o{ epod_attachments : "links_epod"
    dock_sessions ||--o{ logistics_exceptions : "triggers_threshold_alert"

    logistics_exceptions ||--o{ notification_logs : "dispatches_alert"

    organizations {
        uuid id PK
        varchar code UK
        varchar name
        varchar org_type
        varchar timezone
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    users {
        uuid id PK
        uuid organization_id FK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar role
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    shipments {
        uuid id PK
        varchar tracking_code UK
        varchar public_tracking_token UK
        uuid shipper_org_id FK
        uuid carrier_org_id FK
        varchar cargo_summary
        varchar temperature_type
        numeric total_weight_kg
        varchar status
        timestamptz planned_departure_at
        timestamptz planned_arrival_at
        timestamptz actual_completed_at
        int total_waiting_minutes
        int total_handling_minutes
        varchar compliance_flag
        bigint version
        uuid created_by FK
        timestamptz created_at
        timestamptz updated_at
    }

    shipment_legs {
        uuid id PK
        uuid shipment_id FK
        int sequence_no
        uuid origin_warehouse_id FK
        uuid destination_warehouse_id FK
        uuid assigned_driver_id FK
        varchar vehicle_plate
        varchar vehicle_type
        varchar status
        timestamptz planned_departure_at
        timestamptz planned_arrival_at
        timestamptz actual_departure_at
        timestamptz actual_arrival_at
        timestamptz completed_at
        bigint version
        timestamptz created_at
        timestamptz updated_at
    }

    leg_live_tracking {
        uuid leg_id PK,FK
        numeric last_latitude
        numeric last_longitude
        timestamptz last_recorded_at
        timestamptz current_eta_at
        timestamptz updated_at
    }

    journey_milestones {
        uuid id PK
        uuid shipment_id FK
        uuid leg_id FK
        varchar milestone_type
        timestamptz occurred_at
        varchar location_label
        text note
        boolean is_public_visible
        uuid actor_user_id FK
        timestamptz created_at
    }

    gps_telemetry_logs {
        uuid id PK
        uuid leg_id FK
        uuid driver_id FK
        numeric latitude
        numeric longitude
        numeric speed_kmh
        numeric heading_deg
        timestamptz calculated_eta_at
        varchar source
        timestamptz recorded_at
        timestamptz created_at
    }

    epod_attachments {
        uuid id PK
        uuid shipment_id FK
        uuid leg_id FK
        uuid dock_session_id FK
        varchar file_name
        varchar storage_key
        varchar content_type
        bigint file_size_bytes
        varchar signer_name
        timestamptz signed_at
        uuid uploaded_by FK
        timestamptz created_at
    }

    warehouses {
        uuid id PK
        uuid organization_id FK
        varchar code UK
        varchar name
        varchar address
        numeric latitude
        numeric longitude
        varchar timezone
        int booking_cutoff_minutes
        int noshow_grace_minutes
        int eta_delay_threshold_minutes
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    berths {
        uuid id PK
        uuid warehouse_id FK
        varchar code
        varchar name
        varchar berth_type
        varchar max_vehicle_type
        numeric max_weight_kg
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    berth_time_slots {
        uuid id PK
        uuid warehouse_id FK
        uuid berth_id FK
        date slot_date
        timestamptz start_at
        timestamptz end_at
        int capacity
        int reserved_count
        varchar status
        bigint version
        timestamptz created_at
        timestamptz updated_at
    }

    berth_reservations {
        uuid id PK
        varchar reservation_code UK
        uuid leg_id FK
        uuid warehouse_id FK
        uuid berth_id FK
        uuid time_slot_id FK
        varchar operation_type
        varchar status
        uuid rescheduled_from_id FK
        varchar cancel_reason
        uuid booked_by FK
        timestamptz booked_at
        bigint version
        timestamptz created_at
        timestamptz updated_at
    }

    dock_sessions {
        uuid id PK
        uuid reservation_id UK
        uuid leg_id FK
        uuid warehouse_id FK
        uuid assigned_berth_id FK
        varchar status
        timestamptz arrived_at
        timestamptz called_at
        timestamptz docked_at
        timestamptz loading_started_at
        timestamptz loading_ended_at
        timestamptz departed_at
        int waiting_minutes
        int handling_minutes
        int total_stay_minutes
        boolean is_stop_threshold_exceeded
        bigint version
        timestamptz created_at
        timestamptz updated_at
    }

    logistics_exceptions {
        uuid id PK
        uuid shipment_id FK
        uuid leg_id FK
        uuid reservation_id FK
        uuid dock_session_id FK
        varchar exception_type
        varchar severity
        varchar status
        text description
        text resolution_note
        timestamptz detected_at
        timestamptz resolved_at
        uuid resolved_by FK
        timestamptz created_at
        timestamptz updated_at
    }

    notification_logs {
        uuid id PK
        uuid exception_id FK
        uuid shipment_id FK
        uuid reservation_id FK
        uuid recipient_user_id FK
        varchar recipient_address
        varchar channel
        varchar event_type
        jsonb payload_json
        varchar delivery_status
        timestamptz sent_at
        timestamptz created_at
    }
```

---

## 3. Đặc tả Chi tiết Bảng & Thực thể (Entity & Table Specification — 15 Bảng)

> **Quy ước chung:**
> * Khóa chính (`id`) dùng `UUID` (sinh bởi ứng dụng hoặc `gen_random_uuid()`) để tránh lộ quy mô nghiệp vụ qua ID tuần tự trên URL/API.
> * Mọi cột kiểu `ENUM` được lưu dạng `VARCHAR` có `CHECK` constraint ở DB (map `@Enumerated(EnumType.STRING)` trong JPA) để dễ mở rộng migration mà không bị khóa kiểu enum cứng của PostgreSQL.
> * 100% ví dụ minh họa bên dưới là dữ liệu giả lập (mock data), tuân thủ chính sách an toàn thông tin trong [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md).

### 3.1. Module `shared` (Tổ chức, Người dùng & Danh mục Kho bãi)

#### 1) `organizations` — Tổ chức B2B
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh tổ chức |
| `code` | `VARCHAR(32)` | `UNIQUE, NOT NULL` | Mã tổ chức giả lập (VD: `ORG-SHIP-01`, `ORG-WH-01`) |
| `name` | `VARCHAR(150)` | `NOT NULL` | Tên doanh nghiệp (VD: `Mock Logistics Co., Ltd.`) |
| `org_type` | `VARCHAR(32)` | `NOT NULL` | Enum `OrganizationType`: `SHIPPER`, `CARRIER`, `WAREHOUSE_OPERATOR` |
| `timezone` | `VARCHAR(64)` | `NOT NULL, DEFAULT 'Asia/Tokyo'` | Múi giờ nghiệp vụ mặc định khi hiển thị UI/báo cáo |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Trạng thái hoạt động |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

#### 2) `users` — Người dùng hệ thống
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh người dùng |
| `organization_id` | `UUID` | `FK → organizations(id), NOT NULL` | Tổ chức trực thuộc |
| `email` | `VARCHAR(255)` | `UNIQUE, NOT NULL` | Email đăng nhập (mock: `driver_mock_01@example.com`) |
| `password_hash` | `VARCHAR(255)` | `NOT NULL` | Mật khẩu băm (`BCrypt`) — không lưu plain-text |
| `full_name` | `VARCHAR(120)` | `NOT NULL` | Tên hiển thị (mock) |
| `role` | `VARCHAR(32)` | `NOT NULL` | Enum `UserRole`: `ADMIN`, `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `DRIVER` |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Trạng thái tài khoản |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

#### 3) `warehouses` — Danh mục Kho bãi (Master Data dùng chung)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh kho |
| `organization_id` | `UUID` | `FK → organizations(id), NOT NULL` | Đơn vị vận hành kho |
| `code` | `VARCHAR(32)` | `UNIQUE, NOT NULL` | Mã kho (VD: `WH-MOCK-01`) |
| `name` | `VARCHAR(150)` | `NOT NULL` | Tên kho (VD: `Kho Trung tâm Yokohama Mock`) |
| `address` | `VARCHAR(255)` | `NOT NULL` | Địa chỉ giả lập |
| `latitude` / `longitude` | `NUMERIC(9,6)` | `NOT NULL` | Tọa độ kho (dùng để vẽ bản đồ & tính khoảng cách ETA) |
| `timezone` | `VARCHAR(64)` | `NOT NULL, DEFAULT 'Asia/Tokyo'` | Múi giờ vận hành của kho (tính `slot_date` và hiển thị bảng lịch) |
| `booking_cutoff_minutes` | `INTEGER` | `NOT NULL, DEFAULT 60, CHECK >= 0` | Hạn chót đặt/hủy slot trước `slot.start_at` (phút) |
| `noshow_grace_minutes` | `INTEGER` | `NOT NULL, DEFAULT 30, CHECK >= 0` | Thời gian ân hạn sau `slot.start_at` trước khi đánh dấu `NO_SHOW` |
| `eta_delay_threshold_minutes` | `INTEGER` | `NOT NULL, DEFAULT 15, CHECK >= 0` | Ngưỡng chênh lệch ETA vượt `slot.start_at` để phát cảnh báo trễ |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Trạng thái hoạt động |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

*Ràng buộc nghiệp vụ tầng Service (L3):* Giá trị `noshow_grace_minutes` bắt buộc nhỏ hơn độ dài khung giờ slot (`noshow_grace_minutes < (end_at - start_at)` tính bằng phút) để có ý nghĩa giải phóng slot trong khung giờ đó. Vì PostgreSQL **không hỗ trợ `CHECK` constraint tham chiếu chéo bảng** giữa `warehouses` và `berth_time_slots`, quy tắc này được kiểm tra bắt buộc ở tầng **Service** (qua SPI `WarehouseSettingsValidator` do `berth` triển khai) khi tạo/cập nhật `berth_time_slots` hoặc thay đổi `warehouses.noshow_grace_minutes` (trả HTTP `422 TIMESTAMP_ORDER_INVALID` nếu vi phạm).

---

### 3.2. Module `journey` (Lõi Hành trình — `動態管理`)

Thiết kế theo lõi mở rộng **`Shipment ➔ ShipmentLeg (1..N) ➔ JourneyMilestone`**:
* **Giai đoạn MVP (Phase 2):** Mỗi `Shipment` có đúng 1 `ShipmentLeg` (`sequence_no = 1`, Kho đi → Kho đích).
* **Giai đoạn Scale-up (Phase 3):** Mở rộng tự nhiên sang N chặng (`sequence_no = 1, 2, ...`, VD: Kho đi → Kho trung chuyển → Kho đích) mà **không cần sửa đổi schema**.

#### 4) `shipments` — Chuyến hàng B2B (`1運行`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh chuyến hàng |
| `tracking_code` | `VARCHAR(32)` | `UNIQUE, NOT NULL` | Mã vận đơn hiển thị (VD: `BT-20260401-0001`) |
| `public_tracking_token` | `VARCHAR(64)` | `UNIQUE, NOT NULL` | Token ngẫu nhiên bảo mật dùng cho Public Tracking URL |
| `shipper_org_id` | `UUID` | `FK → organizations(id), NOT NULL` | Tổ chức Chủ hàng (`荷主`) |
| `carrier_org_id` | `UUID` | `FK → organizations(id), NOT NULL` | Tổ chức Nhà vận tải (`運送事業者`) |
| `cargo_summary` | `VARCHAR(255)` | `NOT NULL` | Mô tả ngắn lô hàng (không quản lý tồn kho SKU) |
| `temperature_type` | `VARCHAR(24)` | `NOT NULL` | Enum `TemperatureType`: `AMBIENT`, `CHILLED`, `FROZEN` |
| `total_weight_kg` | `NUMERIC(10,2)` | `NULL, CHECK >= 0` | Tổng trọng lượng ước tính (kg) để đối chiếu tải trọng cửa kho |
| `status` | `VARCHAR(32)` | `NOT NULL` | Enum `ShipmentStatus`: `DRAFT`, `PLANNED`, `IN_TRANSIT`, `AT_WAREHOUSE`, `COMPLETED`, `EXCEPTION`, `CANCELLED` |
| `planned_departure_at` | `TIMESTAMPTZ` | `NULL` | Thời điểm khởi hành dự kiến chặng đầu (UTC) |
| `planned_arrival_at` | `TIMESTAMPTZ` | `NULL` | Thời điểm hoàn tất dự kiến chặng cuối (UTC) |
| `actual_completed_at` | `TIMESTAMPTZ` | `NULL` | Thời điểm hoàn tất thực tế (UTC) |
| `total_waiting_minutes` | `INTEGER` | `NOT NULL, DEFAULT 0` | Tổng `荷待ち時間` cộng dồn từ tất cả `dock_sessions` thuộc chuyến |
| `total_handling_minutes` | `INTEGER` | `NOT NULL, DEFAULT 0` | Tổng `荷役時間` cộng dồn từ tất cả `dock_sessions` thuộc chuyến |
| `compliance_flag` | `VARCHAR(32)` | `NOT NULL, DEFAULT 'NORMAL'` | Enum `ComplianceFlag`: `NORMAL`, `WARNING_STOP_60M`, `EXCEEDED_TRIP_120M` |
| `version` | `BIGINT` | `NOT NULL, DEFAULT 0` | Optimistic Lock (`@Version`) — client gửi qua `version`/`If-Match` |
| `created_by` | `UUID` | `FK → users(id), NOT NULL` | Người tạo chuyến |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

#### 5) `shipment_legs` — Chặng vận chuyển
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh chặng |
| `shipment_id` | `UUID` | `FK → shipments(id), NOT NULL` | Chuyến hàng cha |
| `sequence_no` | `INTEGER` | `NOT NULL, CHECK >= 1` | Thứ tự chặng (`1, 2, ...`). Ràng buộc `UNIQUE(shipment_id, sequence_no)` |
| `origin_warehouse_id` | `UUID` | `FK → warehouses(id), NOT NULL` | Kho xuất phát của chặng |
| `destination_warehouse_id` | `UUID` | `FK → warehouses(id), NOT NULL` | Kho đích của chặng (`CHECK origin_warehouse_id <> destination_warehouse_id`) |
| `assigned_driver_id` | `UUID` | `FK → users(id), NULL` | Tài xế phụ trách chặng (có thể gán sau khi lập kế hoạch) |
| `vehicle_plate` | `VARCHAR(32)` | `NULL` | Biển số xe giả lập (VD: `51C-000.00`) |
| `vehicle_type` | `VARCHAR(24)` | `NOT NULL` | Enum `VehicleType`: `TRUCK_2T`, `TRUCK_4T`, `TRUCK_10T`, `TRAILER` |
| `status` | `VARCHAR(32)` | `NOT NULL` | Enum `LegStatus`: `PENDING`, `DISPATCHED`, `IN_TRANSIT`, `ARRIVED`, `DOCK_PROCESSING`, `COMPLETED`, `DELAYED`, `CANCELLED` |
| `planned_departure_at` | `TIMESTAMPTZ` | `NOT NULL` | Giờ khởi hành dự kiến của chặng (UTC) |
| `planned_arrival_at` | `TIMESTAMPTZ` | `NOT NULL` | Giờ đến kho đích dự kiến (UTC, `CHECK planned_arrival_at > planned_departure_at`) |
| `actual_departure_at` | `TIMESTAMPTZ` | `NULL` | Giờ xuất phát thực tế khi `StartTransit` (UTC) |
| `actual_arrival_at` | `TIMESTAMPTZ` | `NULL` | Giờ đến kho đích thực tế (UTC) |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | Giờ hoàn tất chặng (UTC) |
| `version` | `BIGINT` | `NOT NULL, DEFAULT 0` | Optimistic Lock (`@Version`) — **KHÔNG** bị tăng bởi GPS tick |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

> **Thiết kế tách rời GPS/ETA (v1.1):** Cột `current_eta_at` đã được tách khỏi `shipment_legs` sang bảng `leg_live_tracking` (bảng số 6 bên dưới) để các bản tin GPS gửi định kỳ không làm tăng `shipment_legs.version` và không gây xung đột `OptimisticLockException` với thao tác điều phối/bến kho.

#### 6) `leg_live_tracking` — Vị trí & ETA trực tiếp của Chặng (Tách riêng để chống xung đột `@Version`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `leg_id` | `UUID` | `PK, FK → shipment_legs(id)` | Quan hệ 1:1 với chặng đang chạy |
| `last_latitude` | `NUMERIC(9,6)` | `NOT NULL, CHECK BETWEEN -90 AND 90` | Vĩ độ mới nhất nhận được |
| `last_longitude` | `NUMERIC(9,6)` | `NOT NULL, CHECK BETWEEN -180 AND 180` | Kinh độ mới nhất nhận được |
| `last_recorded_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm thiết bị/simulator ghi nhận điểm mới nhất (UTC) |
| `current_eta_at` | `TIMESTAMPTZ` | `NULL` | ETA cập nhật động mới nhất cho chặng (UTC) — nguồn duy nhất cho `BR-03` & UI Tracking |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm server cập nhật gần nhất (UTC) |

*Lưu ý kỹ thuật:* Bảng `leg_live_tracking` **KHÔNG dùng `@Version`**. Khi nhận GPS tick mới, Service chỉ cập nhật nếu `incoming.recorded_at >= existing.last_recorded_at` (chống gói tin đến trễ ghi đè ngược thời gian).

#### 7) `journey_milestones` — Nhật ký mốc hành trình (Append-Only Audit Trail)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh sự kiện |
| `shipment_id` | `UUID` | `FK → shipments(id), NOT NULL` | Chuyến hàng liên quan |
| `leg_id` | `UUID` | `FK → shipment_legs(id), NULL` | Chặng liên quan (`NULL` nếu sự kiện cấp toàn chuyến) |
| `milestone_type` | `VARCHAR(40)` | `NOT NULL` | Enum `MilestoneType`: `SHIPMENT_CREATED`, `SLOT_BOOKED`, `SLOT_RESCHEDULED`, `DISPATCHED`, `IN_TRANSIT_UPDATE`, `ETA_DELAY_DETECTED`, `ARRIVED_AT_WAREHOUSE`, `CALLED_TO_BERTH`, `DOCKED`, `LOADING_STARTED`, `LOADING_ENDED`, `DEPARTED_WAREHOUSE`, `EPOD_UPLOADED`, `LEG_COMPLETED`, `SHIPMENT_COMPLETED`, `EXCEPTION_RAISED`, `EXCEPTION_RESOLVED`, `CANCELLED` |
| `occurred_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm phát sinh nghiệp vụ (UTC) |
| `location_label` | `VARCHAR(150)` | `NULL` | Nhãn vị trí rút gọn (VD: `WH-MOCK-01 — Cửa B-02`) |
| `note` | `TEXT` | `NULL` | Ghi chú chi tiết / lý do |
| `is_public_visible` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Cho phép hiển thị trên màn hình Public Tracking hay không |
| `actor_user_id` | `UUID` | `FK → users(id), NULL` | Người thao tác (`NULL` nếu do hệ thống tự động sinh) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm ghi bản ghi (UTC, bất biến — không `UPDATE`) |

#### 8) `gps_telemetry_logs` — Lịch sử tọa độ GPS Simulator / Driver
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh điểm tọa độ |
| `leg_id` | `UUID` | `FK → shipment_legs(id), NOT NULL` | Chặng đang di chuyển |
| `driver_id` | `UUID` | `FK → users(id), NULL` | Tài xế gửi tọa độ |
| `latitude` | `NUMERIC(9,6)` | `NOT NULL, CHECK BETWEEN -90 AND 90` | Vĩ độ giả lập |
| `longitude` | `NUMERIC(9,6)` | `NOT NULL, CHECK BETWEEN -180 AND 180` | Kinh độ giả lập |
| `speed_kmh` | `NUMERIC(5,2)` | `NULL, CHECK >= 0` | Tốc độ tức thời (km/h) |
| `heading_deg` | `NUMERIC(5,2)` | `NULL, CHECK BETWEEN 0 AND 360` | Hướng di chuyển (độ) |
| `calculated_eta_at` | `TIMESTAMPTZ` | `NULL` | ETA tính toán tại thời điểm nhận tọa độ (UTC) |
| `source` | `VARCHAR(24)` | `NOT NULL` | Enum `TelemetrySource`: `GPS_SIMULATOR`, `DRIVER_WEB` |
| `recorded_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm ghi nhận trên thiết bị/simulator (UTC) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm server tiếp nhận (UTC) |

*Tần suất vận hành MVP:* GPS Simulator gửi định kỳ **10–30 giây/tick** nhằm cân bằng giữa trải nghiệm bản đồ trực quan và dung lượng lưu trữ PostgreSQL trên môi trường dự án cá nhân.

#### 9) `epod_attachments` — Chứng từ & Ảnh ePOD
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh tệp ePOD |
| `shipment_id` | `UUID` | `FK → shipments(id), NOT NULL` | Chuyến hàng *(server tự gán từ `shipment_legs.shipment_id`)* |
| `leg_id` | `UUID` | `FK → shipment_legs(id), NOT NULL` | Chặng được xác nhận giao nhận |
| `dock_session_id` | `UUID` | `FK → dock_sessions(id), NULL` | Phiên bến kho liên kết (nếu tải lên tại kho) |
| `file_name` | `VARCHAR(255)` | `NOT NULL` | Tên tệp gốc |
| `storage_key` | `VARCHAR(500)` | `NOT NULL` | Đường dẫn tương đối nội bộ trong local storage / MinIO mock (VD: `epod/2026/04/<uuid>.jpg`) — **KHÔNG** lưu public URL |
| `content_type` | `VARCHAR(100)` | `NOT NULL` | MIME type (`image/jpeg`, `image/png`, `application/pdf`) |
| `file_size_bytes` | `BIGINT` | `NOT NULL, CHECK > 0` | Dung lượng tệp (byte) |
| `signer_name` | `VARCHAR(120)` | `NULL` | Tên người ký nhận (mock) |
| `signed_at` | `TIMESTAMPTZ` | `NULL` | Thời điểm ký xác nhận (UTC) |
| `uploaded_by` | `UUID` | `FK → users(id), NOT NULL` | Người tải lên (thường là `DRIVER` hoặc `WAREHOUSE_OPERATOR`) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm lưu trữ (UTC) |

*Quy tắc truy cập tệp (Security):* Không mở đường dẫn tĩnh công khai cho thư mục lưu trữ `epod_attachments`. Mọi yêu cầu tải tệp phải đi qua API có xác thực **JWT + kiểm tra quyền sở hữu `organization_id`** (chỉ `ADMIN`, hoặc Shipper/Carrier/Warehouse liên quan đến `shipment_id` mới được tải).

---

### 3.3. Module `berth` (Đặt lịch Bến kho — `バース予約` & Vòng đời tại kho)

#### 10) `berths` — Cửa bến kho (`バース`)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh cửa bến |
| `warehouse_id` | `UUID` | `FK → warehouses(id), NOT NULL` | Kho sở hữu |
| `code` | `VARCHAR(32)` | `NOT NULL` | Mã cửa (VD: `B-01`). Ràng buộc `UNIQUE(warehouse_id, code)` |
| `name` | `VARCHAR(100)` | `NOT NULL` | Tên cửa bến (VD: `Cửa lạnh số 01`) |
| `berth_type` | `VARCHAR(24)` | `NOT NULL` | Enum `BerthType`: `AMBIENT`, `CHILLED`, `FROZEN`, `GENERAL` |
| `max_vehicle_type` | `VARCHAR(24)` | `NOT NULL` | Enum `VehicleType`: `TRUCK_2T`, `TRUCK_4T`, `TRUCK_10T`, `TRAILER` |
| `max_weight_kg` | `NUMERIC(10,2)` | `NULL, CHECK >= 0` | Tải trọng tối đa cho phép tại cửa |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT true` | Trạng thái sẵn sàng phục vụ |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

#### 11) `berth_time_slots` — Khung giờ & Sức chứa bến kho
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh khung giờ |
| `warehouse_id` | `UUID` | `FK → warehouses(id), NOT NULL` | Kho sở hữu *(denormalized, server tự gán từ `berths.warehouse_id`)* |
| `berth_id` | `UUID` | `FK → berths(id), NOT NULL` | Cửa bến áp dụng |
| `slot_date` | `DATE` | `NOT NULL` | Ngày nghiệp vụ theo `warehouses.timezone` |
| `start_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm bắt đầu slot (UTC) |
| `end_at` | `TIMESTAMPTZ` | `NOT NULL, CHECK (end_at > start_at)` | Thời điểm kết thúc slot (UTC) |
| `capacity` | `INTEGER` | `NOT NULL, DEFAULT 1, CHECK (capacity >= 1)` | **Số lượt xe được xếp luân phiên** trong khung giờ trên 1 cửa bến (VD: khung 2 giờ có `capacity = 2` cho 2 lượt xe vào nối tiếp nhau, **KHÔNG** có nghĩa 2 xe đậu cùng lúc tại 1 cửa) |
| `reserved_count` | `INTEGER` | `NOT NULL, DEFAULT 0, CHECK (reserved_count >= 0 AND reserved_count <= capacity)` | Số lượt đang được giữ chỗ (`BOOKED`) |
| `status` | `VARCHAR(24)` | `NOT NULL` | Enum `SlotStatus`: `OPEN`, `FULL`, `CLOSED` |
| `version` | `BIGINT` | `NOT NULL, DEFAULT 0` | Optimistic Lock (`@Version`) cho thao tác quản trị sửa/đóng slot |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

*Ràng buộc duy nhất & mở lại slot:*
* `UNIQUE(berth_id, start_at, end_at)` ngăn tạo trùng khung giờ trên cùng một cửa bến.
* Khi giảm `reserved_count` (do Hủy / Dời lịch / `NO_SHOW`), `status` chỉ được mở lại thành `OPEN` nếu `status == 'FULL'` **VÀ** `now_utc < end_at` (nếu slot đã quá `end_at` hoặc bị quản lý kho đóng `CLOSED` thì không tự mở lại).

#### 12) `berth_reservations` — Phiếu đặt lịch Bến kho
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh phiếu đặt lịch |
| `reservation_code` | `VARCHAR(32)` | `UNIQUE, NOT NULL` | Mã đặt lịch (VD: `RSV-20260401-0001`) |
| `leg_id` | `UUID` | `FK → shipment_legs(id), NOT NULL` | Chặng vận chuyển sử dụng slot |
| `warehouse_id` | `UUID` | `FK → warehouses(id), NOT NULL` | Kho được đặt lịch *(denormalized, server tự gán từ `berth_time_slots.warehouse_id`)* |
| `berth_id` | `UUID` | `FK → berths(id), NOT NULL` | Cửa bến dự kiến *(denormalized, server tự gán từ `berth_time_slots.berth_id`)* |
| `time_slot_id` | `UUID` | `FK → berth_time_slots(id), NOT NULL` | Khung giờ đã đặt |
| `operation_type` | `VARCHAR(24)` | `NOT NULL` | Enum `OperationType`: `LOADING` (bốc hàng), `UNLOADING` (dỡ hàng) |
| `status` | `VARCHAR(24)` | `NOT NULL` | Enum `ReservationStatus`: `BOOKED`, `RESCHEDULED`, `CANCELLED`, `NO_SHOW`, `COMPLETED` |
| `rescheduled_from_id` | `UUID` | `FK → berth_reservations(id), NULL` | Tham chiếu phiếu cũ khi thực hiện dời lịch/đổi cửa (giữ Audit Trail đầy đủ) |
| `cancel_reason` | `VARCHAR(255)` | `NULL` | Lý do hủy / dời lịch |
| `booked_by` | `UUID` | `FK → users(id), NOT NULL` | Người đặt lịch |
| `booked_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm đặt thành công (UTC) |
| `version` | `BIGINT` | `NOT NULL, DEFAULT 0` | Optimistic Lock (`@Version`) — client gửi qua `version`/`If-Match` |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

*Ràng buộc chống đặt trùng ở cấp chặng (PostgreSQL Partial Unique Index):*
```sql
CREATE UNIQUE INDEX uq_active_reservation_per_leg_op
    ON berth_reservations (leg_id, operation_type)
    WHERE status = 'BOOKED';
```
*(Một chặng tại một chiều `LOADING` hoặc `UNLOADING` chỉ có tối đa 1 phiếu đặt lịch ở trạng thái `BOOKED` tại cùng thời điểm. Khi thực hiện `RescheduleSlot` trong JPA/Hibernate, **bắt buộc** `UPDATE` phiếu cũ → `RESCHEDULED` + gọi `flush()` TRƯỚC, rồi mới `INSERT` phiếu mới `BOOKED` — chi tiết xem Mục 4.2.)*

#### 13) `dock_sessions` — Phiên vận hành thực tế tại Bến kho (6 Mốc thời gian bắt buộc)
> **Lưu ý nghiệp vụ Nhật Bản:** Như đã kiểm chứng tại [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md), dữ liệu GPS/Geofence thuần túy chỉ đo được tổng thời gian lưu trú (`滞在時間`). Bảng `dock_sessions` bắt buộc tách bạch **6 mốc thời gian độc lập** để tính chính xác riêng `荷待ち時間` (thời gian chờ) và `荷役時間` (thời gian bốc dỡ).

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh phiên làm việc tại kho |
| `reservation_id` | `UUID` | `FK → berth_reservations(id), UNIQUE, NOT NULL` | 1 phiếu đặt lịch có tối đa 1 phiên vận hành thực tế |
| `leg_id` | `UUID` | `FK → shipment_legs(id), NOT NULL` | Chặng liên kết *(server tự gán từ `berth_reservations.leg_id`)* |
| `warehouse_id` | `UUID` | `FK → warehouses(id), NOT NULL` | Kho thực hiện *(server tự gán từ `berth_reservations.warehouse_id`)* |
| `assigned_berth_id` | `UUID` | `FK → berths(id), NOT NULL` | Cửa bến thực tế được gọi vào (thuộc cùng `warehouse_id`, cho phép khác `reservation.berth_id` khi điều phối đổi cửa) |
| `status` | `VARCHAR(24)` | `NOT NULL` | Enum `DockSessionStatus`: `ARRIVED`, `CALLED`, `DOCKED`, `LOADING_STARTED`, `LOADING_ENDED`, `DEPARTED` |
| `arrived_at` | `TIMESTAMPTZ` | `NOT NULL` | **Mốc 1:** Tài xế Check-in khi xe đến bãi kho (UTC) |
| `called_at` | `TIMESTAMPTZ` | `NULL` | **Mốc 2:** Điều phối kho phát lệnh gọi xe vào cửa (*Calling*, UTC) |
| `docked_at` | `TIMESTAMPTZ` | `NULL` | **Mốc 3:** Xe lùi vào cập cửa bến kho (UTC) |
| `loading_started_at` | `TIMESTAMPTZ` | `NULL` | **Mốc 4:** Bắt đầu bốc/dỡ hàng hóa (UTC) |
| `loading_ended_at` | `TIMESTAMPTZ` | `NULL` | **Mốc 5:** Kết thúc bốc/dỡ hàng hóa (UTC) |
| `departed_at` | `TIMESTAMPTZ` | `NULL` | **Mốc 6:** Xe rời cửa/bãi kho, kết thúc phiên (UTC) |
| `waiting_minutes` | `INTEGER` | `NULL, CHECK >= 0` | `荷待ち時間` (phút) — tính khi có `loading_started_at` theo công thức chuẩn ở `03-state-machine-and-rules.md` |
| `handling_minutes` | `INTEGER` | `NULL, CHECK >= 0` | `荷役時間` (phút) — tính khi có `loading_ended_at` (`loading_ended_at - loading_started_at`) |
| `total_stay_minutes` | `INTEGER` | `NULL, CHECK >= 0` | `滞在時間` (phút) — tính khi có `departed_at` (`departed_at - arrived_at`) |
| `is_stop_threshold_exceeded` | `BOOLEAN` | `NOT NULL, DEFAULT false` | Cờ cảnh báo khi `(waiting_minutes + handling_minutes) > 60` phút cho 1 lần ghé kho |
| `version` | `BIGINT` | `NOT NULL, DEFAULT 0` | Optimistic Lock (`@Version`) — client gửi qua `version`/`If-Match` |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

*Ràng buộc thứ tự thời gian & chiếm cửa vật lý (L5):*
* **Thứ tự mốc:** `arrived_at <= called_at <= docked_at <= loading_started_at <= loading_ended_at <= departed_at` (áp dụng với các mốc khác `NULL`).
* **Chiếm cửa vật lý duy nhất (PostgreSQL Partial Unique Index):** Tại bất kỳ thời điểm nào, trên 1 cửa bến (`assigned_berth_id`) chỉ được phép có tối đa **1 `dock_sessions`** đang chiếm cửa vật lý (`DOCKED`, `LOADING_STARTED`, `LOADING_ENDED`):
```sql
CREATE UNIQUE INDEX uq_active_physical_berth_occupancy
    ON dock_sessions (assigned_berth_id)
    WHERE status IN ('DOCKED', 'LOADING_STARTED', 'LOADING_ENDED');
```

---

### 3.4. Module `exception` (Ngoại lệ & Thông báo)

#### 14) `logistics_exceptions` — Sự cố & Ngoại lệ vận hành
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh ngoại lệ |
| `shipment_id` | `UUID` | `FK → shipments(id), NOT NULL` | Chuyến hàng bị ảnh hưởng |
| `leg_id` | `UUID` | `FK → shipment_legs(id), NULL` | Chặng bị ảnh hưởng |
| `reservation_id` | `UUID` | `FK → berth_reservations(id), NULL` | Phiếu đặt lịch bị ảnh hưởng |
| `dock_session_id` | `UUID` | `FK → dock_sessions(id), NULL` | Phiên bến kho liên quan (khi vượt ngưỡng 60p/120p) |
| `exception_type` | `VARCHAR(32)` | `NOT NULL` | Enum `ExceptionType`: `ETA_DELAY`, `NO_SHOW`, `BERTH_REASSIGNED`, `WAITING_THRESHOLD_60M`, `TRIP_THRESHOLD_120M`, `OTHER` |
| `severity` | `VARCHAR(16)` | `NOT NULL` | Enum `ExceptionSeverity`: `INFO`, `WARNING`, `CRITICAL` |
| `status` | `VARCHAR(24)` | `NOT NULL` | Enum `ExceptionStatus`: `OPEN`, `ACKNOWLEDGED`, `RESOLVED`, `DISMISSED` |
| `description` | `TEXT` | `NOT NULL` | Mô tả nguyên nhân / chỉ số vượt ngưỡng |
| `resolution_note` | `TEXT` | `NULL` | Ghi chú hướng xử lý (VD: đã dời sang slot 14:00) |
| `detected_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm phát hiện (UTC) |
| `resolved_at` | `TIMESTAMPTZ` | `NULL` | Thời điểm đóng ngoại lệ (UTC) |
| `resolved_by` | `UUID` | `FK → users(id), NULL` | Người xử lý |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo / cập nhật (UTC) |

#### 15) `notification_logs` — Nhật ký Thông báo (Mock Notification / Webhook)
| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Định danh log thông báo |
| `exception_id` | `UUID` | `FK → logistics_exceptions(id), NULL` | Ngoại lệ kích hoạt (nếu có) |
| `shipment_id` | `UUID` | `FK → shipments(id), NULL` | Chuyến hàng liên quan |
| `reservation_id` | `UUID` | `FK → berth_reservations(id), NULL` | Phiếu đặt lịch liên quan |
| `recipient_user_id` | `UUID` | `FK → users(id), NULL` | Người nhận nội bộ |
| `recipient_address` | `VARCHAR(255)` | `NOT NULL` | Email mock hoặc Webhook URL giả lập |
| `channel` | `VARCHAR(24)` | `NOT NULL` | Enum `NotificationChannel`: `IN_APP`, `MOCK_EMAIL`, `MOCK_WEBHOOK` |
| `event_type` | `VARCHAR(64)` | `NOT NULL` | Loại sự kiện (VD: `ETA_DELAY_ALERT`, `CALLING_DRIVER`, `SLOT_RESCHEDULED`, `NOSHOW_ALERT`) |
| `payload_json` | `JSONB` | `NOT NULL` | Nội dung JSON gửi đi (đã lọc bỏ dữ liệu nhạy cảm) |
| `delivery_status` | `VARCHAR(24)` | `NOT NULL` | Enum `DeliveryStatus`: `PENDING`, `SENT_MOCK`, `FAILED` |
| `sent_at` | `TIMESTAMPTZ` | `NULL` | Thời điểm ghi nhận gửi giả lập (UTC) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Thời điểm tạo bản ghi (UTC) |

---

## 4. Toàn vẹn Dữ liệu, Múi giờ, Kiểm soát Đồng thời & Chiến lược Đánh chỉ mục

### 4.1. Kỷ luật Thời gian & Múi giờ (Timezone Policy)
* **Lưu trữ DB:** 100% cột thời điểm sử dụng kiểu `TIMESTAMPTZ` (PostgreSQL) lưu theo chuẩn **UTC**.
* **Tầng Java / REST API:** Sử dụng `java.time.Instant` (hoặc `OffsetDateTime` chuẩn hóa về UTC), serialize theo chuẩn **ISO-8601** (VD: `2026-04-01T01:00:00Z`).
* **Hiển thị nghiệp vụ:** Frontend quy đổi hiển thị theo múi giờ của kho (`warehouses.timezone`, mặc định `Asia/Tokyo` — `UTC+09:00`, hoặc `Asia/Ho_Chi_Minh` theo cấu hình tổ chức). Cột `berth_time_slots.slot_date` được tính từ `start_at` quy đổi về `warehouses.timezone` ngay khi tạo slot để truy vấn lịch ngày chính xác mà không lệch ngày qua mốc 00:00 UTC.

### 4.2. Kiểm soát Đồng thời & Phân vai Khóa (Concurrency Control — T4, L6)
Hệ thống phân vai khóa rõ ràng theo đặc thù xung đột của từng bảng, kết hợp **phòng thủ 3 lớp (Defense-in-Depth)**:

| Nhóm bảng | Cơ chế khóa chính | Cách áp dụng & Ghi chú cho `04-api-spec.md` |
| :--- | :--- | :--- |
| **`berth_time_slots`** | **Pessimistic Write Lock** (`SELECT ... FOR UPDATE`) | Bắt buộc dùng `@Lock(LockModeType.PESSIMISTIC_WRITE)` cho **mọi thao tác tăng/giảm `reserved_count`** (`BookSlot`, `RescheduleSlot`, `CancelReservation`, `MarkNoShow`). Khi `RescheduleSlot` chạm 2 slot (`old_slot_id` & `new_slot_id`), luôn khóa theo **thứ tự tăng dần của `id` (`ORDER BY id ASC`)** để loại trừ Deadlock. Cột `version` giữ vai trò phụ bảo vệ thao tác quản trị sửa/đóng slot. |
| **`shipments`, `shipment_legs`, `berth_reservations`, `dock_sessions`** | **Optimistic Lock (`@Version`)** | Bắt buộc client gửi `version` (trong request body hoặc HTTP Header `If-Match`) cho mọi API thay đổi trạng thái/dữ liệu — **đặc tả chi tiết ở `docs/04-api-spec.md`**. Nếu phát sinh `OptimisticLockException` → trả HTTP `409 Conflict`. |
| **`leg_live_tracking`** | **Không dùng `@Version`** | Chỉ nhận GPS tick (`10–30s/tick`), cập nhật theo điều kiện `incoming.recorded_at >= existing.last_recorded_at` để không bao giờ gây xung đột phiên bản với thao tác điều phối. |

**Quy tắc thứ tự Flush cho `RescheduleSlot` (L6 — Hibernate/JPA Guard):**
* Mặc định Hibernate sắp xếp lệnh SQL `INSERT` chạy trước `UPDATE` trong cùng Persistence Context. Nếu chỉ gọi `save(old)` và `save(new)`, Hibernate sẽ chèn phiếu `BOOKED` mới trước khi cập nhật phiếu cũ sang `RESCHEDULED`, gây vi phạm `uq_active_reservation_per_leg_op`.
* **Bắt buộc triển khai:** Trong cùng transaction, sau khi khóa 2 slot theo `ORDER BY id ASC`, phải cập nhật `oldReservation.status = RESCHEDULED` → gọi **`reservationRepository.saveAndFlush(oldReservation)`** (đẩy `UPDATE` xuống DB trước) → sau đó mới `INSERT` bản ghi `newReservation` (`status = BOOKED`, `rescheduled_from_id = oldReservation.id`).

**Lớp ràng buộc cứng ở Database (DB Constraints):**
* `CHECK (reserved_count >= 0 AND reserved_count <= capacity)` và `UNIQUE(berth_id, start_at, end_at)` trên `berth_time_slots`.
* Partial Unique Index `uq_active_reservation_per_leg_op` trên `berth_reservations (leg_id, operation_type) WHERE status = 'BOOKED'`.
* `UNIQUE(reservation_id)` và Partial Unique Index `uq_active_physical_berth_occupancy` trên `dock_sessions (assigned_berth_id) WHERE status IN ('DOCKED', 'LOADING_STARTED', 'LOADING_ENDED')`.

### 4.3. Chính sách Giảm Denormalization & Invariant Nhất quán (T3)
Để giữ truy vấn Dashboard/Calling Queue đơn giản trong Modular Monolith mà không gây sai lệch dữ liệu:

* **Các cột denormalized có chủ đích (được giữ lại):**
  * `berth_time_slots.warehouse_id` — lọc nhanh bảng lịch ngày theo kho không cần join `berths`.
  * `berth_reservations.warehouse_id`, `berth_reservations.berth_id` — lọc màn hình Điều phối kho & batch `NO_SHOW`.
  * `dock_sessions.warehouse_id`, `dock_sessions.leg_id` — phục vụ Calling Queue và truy vấn KPI theo kho/chặng.
  * `epod_attachments.shipment_id` — lấy nhanh toàn bộ chứng từ ePOD của 1 chuyến hàng đa chặng.
* **Quy tắc nguồn dữ liệu (Server-Derived Only):** 100% các cột denormalized trên **KHÔNG BAO GIỜ được nhận từ request payload của client**. Tầng Service bắt buộc tự suy diễn và gán từ thực thể cha trong DB trước khi lưu.
* **Bất biến nhất quán (Consistency Invariants):**
  1. `berth_time_slots.warehouse_id == berths.warehouse_id` (với `berths.id = berth_time_slots.berth_id`).
  2. `berth_reservations.warehouse_id == berth_time_slots.warehouse_id` và `berth_reservations.berth_id == berth_time_slots.berth_id`.
  3. `dock_sessions.warehouse_id == berth_reservations.warehouse_id` và `dock_sessions.leg_id == berth_reservations.leg_id`.
  4. `dock_sessions.assigned_berth_id` phải thuộc đúng `dock_sessions.warehouse_id` (kể cả khi điều phối đổi cửa đột xuất).
  5. `epod_attachments.shipment_id == shipment_legs.shipment_id` (với `shipment_legs.id = epod_attachments.leg_id`).

### 4.4. Chiến lược Đánh chỉ mục (Indexing Strategy)
Tối ưu các truy vấn tần suất cao trong MVP & Control Tower (Phase 2–4):

| Bảng | Chỉ mục (Index) | Mục đích truy vấn |
| :--- | :--- | :--- |
| `berth_time_slots` | `idx_slots_wh_date_status (warehouse_id, slot_date, status)` | Hiển thị bảng lịch bến kho theo ngày & lọc slot còn trống |
| `berth_reservations` | `uq_active_reservation_per_leg_op (leg_id, operation_type) WHERE status = 'BOOKED'` | Chống đặt trùng ở cấp chặng & tra cứu nhanh lịch đang hiệu lực |
| `berth_reservations` | `idx_rsv_wh_status_slot (warehouse_id, status, time_slot_id)` | Màn hình Điều phối kho & batch job quét `NO_SHOW` |
| `dock_sessions` | `uq_active_physical_berth_occupancy (assigned_berth_id) WHERE status IN ('DOCKED', 'LOADING_STARTED', 'LOADING_ENDED')` | Đảm bảo 1 cửa bến chỉ có tối đa 1 xe đang chiếm cửa vật lý |
| `dock_sessions` | `idx_dock_wh_arrived (warehouse_id, arrived_at DESC)` | Dashboard KPI `荷待ち`/`荷役` & Export CSV theo khoảng thời gian |
| `dock_sessions` | `idx_dock_wh_status (warehouse_id, status)` | Hàng đợi xe đang chờ gọi vào cửa (*Calling Queue*) |
| `shipments` | `idx_shipments_shipper_status (shipper_org_id, status, created_at DESC)` | Portal B2B danh sách chuyến của Chủ hàng |
| `shipments` | `idx_shipments_carrier_status (carrier_org_id, status, created_at DESC)` | Portal B2B danh sách chuyến của Nhà vận tải |
| `shipment_legs` | `idx_legs_driver_status (assigned_driver_id, status)` | Màn hình Web Mobile của Tài xế xem chuyến được giao |
| `journey_milestones` | `idx_milestones_shipment_time (shipment_id, occurred_at ASC)` | Dựng Timeline theo dõi hành trình & Public Tracking |
| `gps_telemetry_logs` | `idx_gps_leg_recorded (leg_id, recorded_at DESC)` | Vẽ lại lộ trình lịch sử trên bản đồ (tọa độ mới nhất đọc từ PK `leg_live_tracking.leg_id`) |
| `logistics_exceptions` | `idx_exc_status_detected (status, detected_at DESC)` | Danh sách ngoại lệ đang mở (`OPEN`) trên Control Tower |

---

## 5. Nợ kỹ thuật Chấp nhận có Chủ đích (MVP — Intentional Technical Debt)

Để giữ dự án khả thi cho **1 Solo Developer trong 12 tuần** mà không đánh đổi tính đúng đắn nghiệp vụ, 3 khoản nợ kỹ thuật sau được ghi nhận minh bạch và kiểm soát chặt:

| Khoản nợ kỹ thuật (MVP) | Cách triển khai trong 12 tuần | Rủi ro & Hướng nâng cấp sau MVP |
| :--- | :--- | :--- |
| **1. Batch quét `NO_SHOW` bằng `@Scheduled` đơn node** | Chạy `@Scheduled` mỗi 5 phút trên 1 instance Spring Boot; mỗi `reservation` đủ điều kiện quá `slot.start_at + noshow_grace_minutes` được xử lý trong **1 transaction riêng (`REQUIRES_NEW`)** và kiểm tra idempotent (`status == BOOKED`). | Nếu mở rộng chạy nhiều instance Backend song song, cần bổ sung khóa phân tán (VD: ShedLock hoặc `SELECT ... FOR UPDATE SKIP LOCKED`) để tránh 2 node quét trùng. |
| **2. Seed danh mục gốc qua Flyway thay vì Full CRUD UI ở Phase 2** | Khởi tạo dữ liệu giả lập cho `organizations`, `users`, `warehouses`, `berths` bằng script migration Flyway để tập trung thời gian vào luồng lõi Đặt lịch & Hành trình ở MVP. | Phase 3–4 bổ sung dần màn hình cấu hình Kho/Cửa bến/Khung giờ cho `WAREHOUSE_OPERATOR` / `ADMIN`. |
| **3. Module `reporting` truy vấn trực tiếp bảng giao dịch** | Dashboard KPI `荷待ち`/`荷役` và Export CSV đọc trực tiếp từ `dock_sessions`, `berth_reservations`, `shipments` nhờ các composite index (`idx_dock_wh_arrived`, `idx_rsv_wh_status_slot`). | Khi dữ liệu lịch sử tăng lớn (hàng triệu phiên bến kho), nâng cấp sang PostgreSQL Materialized View hoặc bảng tổng hợp theo ngày (daily rollup) mà không đổi API contract. |

---

## 6. Truy vết Nguồn & Phân tách Thiết kế Tự đặt (Source Traceability)

Nhằm tuân thủ nghiêm ngặt nguyên tắc chống suy đoán và minh bạch nguồn gốc trong [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md), phần dưới tách bạch rõ ràng giữa **yêu cầu từ nguồn chính thống** và **quyết định kỹ thuật tự thiết kế cho dự án**.

### 6.1. Nguồn chính thống đã kiểm chứng (Official Verified Sources)
| Yêu cầu Nghiệp vụ trong ERD | Nguồn gốc & URL kiểm chứng |
| :--- | :--- |
| **Bối cảnh giới hạn 960 giờ làm thêm/năm & `拘束時間` (3.300/3.400h/năm, 284/310h/tháng, 13/15h/ngày)** | Bộ Y tế, Lao động & Phúc lợi Nhật Bản (MHLW) — *Cáo thị chuẩn cải thiện (`改善基準告示`)*: https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/koyou_roudou/roudoukijun/jikan/kaizen/index.html (đối chiếu tại [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md#L10)). |
| **Mục tiêu giảm `荷待ち` + `荷役` (≤ 1 giờ/lần giao nhận, ≤ 2 giờ/chuyến `1運行`) & nghĩa vụ báo cáo của `特定荷主` (2025–2026)** | Bộ Đất đai, Hạ tầng, Giao thông & Du lịch Nhật Bản (MLIT) — *Luật Cải thiện Lưu thông Hàng hóa sửa đổi (`改正物流効率化法`)*: https://www.revised-logistics-act-portal.mlit.go.jp/ và https://www.mlit.go.jp/seisakutokatsu/freight/ryutsu03_hh_00097.html (đối chiếu tại [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md#L11-L12)). |
| **Tách bạch 2 miền nghiệp vụ: Đặt lịch trong kho (`berth`) & Quản lý hành trình trên đường (`journey`), GPS thuần túy chỉ đo tổng `滞在時間` chứ không tự tách `荷待ち`/`荷役`** | Tham chiếu mô hình [Hacobu MOVO Berth](https://hacobu.jp/movo-berth) & [Hacobu MOVO Fleet](https://hacobu.jp/movo-fleet) (đối chiếu kiểm chứng tại [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md#L13-L14)). |
| **Phạm vi In-Scope / Out-of-Scope (Modular Monolith Java + SPA, 1 chặng MVP → N chặng, không Billing/WMS SKU/SMS trả phí/IoT thật)** | Tài liệu gốc nội bộ dự án: [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md#L36-L78) và [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md). |

### 6.2. Thiết kế & Giả định Tự đặt cho Dự án (Project-Specific Design Decisions)
> Các hạng mục sau là **quyết định kiến trúc & kỹ thuật do nhóm dự án BerthTrack B2B tự thiết kế**, **KHÔNG** phải quy định bắt buộc từ MLIT, MHLW hay đặc tả API công khai của Hacobu:

* **Cấu trúc 15 bảng PostgreSQL**, đặt tên bảng/cột/enum (`ShipmentStatus`, `LegStatus`, `ReservationStatus`, `DockSessionStatus`, `ComplianceFlag`, `ExceptionType`, ...), dùng khóa chính `UUID` và tách bảng `leg_live_tracking` không có `@Version`.
* **Tách 6 cột mốc timestamp cụ thể** (`arrived_at`, `called_at`, `docked_at`, `loading_started_at`, `loading_ended_at`, `departed_at`) — là giải pháp mô hình hóa dữ liệu nội bộ để đáp ứng yêu cầu tách `荷待ち` và `荷役` (đã chốt trong [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 5.2).
* **Các giá trị mặc định cấu hình kho:** `booking_cutoff_minutes = 60`, `noshow_grace_minutes = 30`, `eta_delay_threshold_minutes = 15`, tần suất GPS Simulator `10–30 giây/tick`, và chu kỳ batch `NO_SHOW` `5 phút`.
* **Kiến trúc kỹ thuật triển khai:** Phòng thủ đồng thời 3 lớp (`PESSIMISTIC_WRITE` + `ORDER BY id ASC`, `@Version` / `If-Match`, DB Partial Unique Index `uq_active_reservation_per_leg_op` & `uq_active_physical_berth_occupancy`), lưu `epod_attachments.storage_key` nội bộ thay vì public URL, và gửi `notification_logs` qua `@TransactionalEventListener(AFTER_COMMIT)`.
