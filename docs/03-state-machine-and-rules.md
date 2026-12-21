# 03 — State Machine & Business Rules: BerthTrack B2B

> **Tài liệu đặc tả Vòng đời Trạng thái & Quy tắc Nghiệp vụ (State Machine & Core Business Rules)** cho dự án **BerthTrack B2B**.  
> Tài liệu này đồng bộ 100% tên 15 bảng, cột và enum với [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md) và tuân thủ nghiêm ngặt phạm vi trong [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md).

| Thuộc tính | Thông tin |
| :--- | :--- |
| **Dự án** | **BerthTrack B2B** — Hệ thống Quản lý Hành trình Xe tải (`動態管理`) & Đặt lịch Bến kho (`バース予約`) |
| **Phạm vi tài liệu** | Vòng đời trạng thái (`状態遷移図` & `状態遷移表`), Quy tắc nghiệp vụ lõi (`BR-01` ~ `BR-04`), Ma trận Kiểm thử (`正常系` & `異常系`) |
| **Tài liệu phụ thuộc** | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md), [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md), [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md) |
| **Kiến trúc đích** | Java Spring Boot (Modular Monolith: `shared`, `journey`, `berth`, `exception`, `reporting`) + REST API (OpenAPI) |
| **Trạng thái tài liệu** | **Reviewed v1.1** — Đã cập nhật đầy đủ các bản vá logic (`L1`–`L6`) & kỹ thuật (`T1`–`T5`) |

---

## 1. Quy ước Chung, Giao dịch & Chuẩn Xử lý Lỗi (Global Conventions & Error Contract)

### 1.1. Quy ước Thời gian & Múi giờ
* **Lưu trữ & Truyền tải (DB / API):** Toàn bộ mốc thời gian lưu trữ và trao đổi qua REST API sử dụng chuẩn **UTC ISO-8601** (`TIMESTAMPTZ` ở PostgreSQL / `java.time.Instant` ở Java Spring Boot).
* **Hiển thị nghiệp vụ:** Quy đổi theo cột `warehouses.timezone` (mặc định `Asia/Tokyo`, hoặc `Asia/Ho_Chi_Minh` theo cấu hình từng kho) ở tầng trình diễn (Frontend / báo cáo CSV).
* **Dữ liệu giả lập:** Mọi ví dụ trong tài liệu này sử dụng 100% dữ liệu giả lập (`BT-20260401-0001`, `WH-MOCK-01`, `51C-000.00`, `driver_mock_01@example.com`), không chứa PII hay dữ liệu production thật.

### 1.2. Chuẩn Mã lỗi Nghiệp vụ (Error Contract)
Mọi vi phạm quy tắc chuyển trạng thái hoặc nghiệp vụ đều bị chặn tại tầng Service/Domain và trả về cấu trúc lỗi thống nhất qua Global Exception Handler:

| HTTP Status | Mã lỗi (`errorCode`) | Ý nghĩa nghiệp vụ |
| :--- | :--- | :--- |
| `400 Bad Request` | `VALIDATION_ERROR` | Dữ liệu đầu vào thiếu, sai định dạng, hoặc vi phạm `@Valid`. |
| `403 Forbidden` | `ACCESS_DENIED` | Vai trò (`users.role`) hoặc tổ chức (`organizations`) không có quyền thực hiện thao tác. |
| `404 Not Found` | `RESOURCE_NOT_FOUND` | Không tìm thấy `Shipment`, `ShipmentLeg`, `BerthReservation`, `DockSession` hoặc `public_tracking_token` không hợp lệ. |
| `409 Conflict` | `INVALID_STATE_TRANSITION` | Yêu cầu chuyển trạng thái không có trong bảng `状態遷移表`, đang ở trạng thái kết thúc (terminal), hoặc bị chặn do có `dock_sessions` chưa hoàn tất (`status != DEPARTED`). |
| `409 Conflict` | `SLOT_CAPACITY_EXCEEDED` | Khung giờ (`berth_time_slots`) đã đạt giới hạn `reserved_count >= capacity` hoặc ở trạng thái `FULL` / `CLOSED`. |
| `409 Conflict` | `DUPLICATE_ACTIVE_BOOKING` | Vi phạm ràng buộc duy nhất `(leg_id, operation_type) WHERE status = 'BOOKED'`. |
| `409 Conflict` | `BERTH_PHYSICALLY_OCCUPIED` | Cửa bến (`assigned_berth_id`) đang có 1 `dock_sessions` khác ở trạng thái chiếm cửa vật lý (`DOCKED`, `LOADING_STARTED`, `LOADING_ENDED`). |
| `409 Conflict` | `OPTIMISTIC_LOCK_CONFLICT` | Xung đột phiên bản (`version` / header `If-Match`) khi hai tác nhân cập nhật đồng thời cùng một bản ghi. |
| `422 Unprocessable Entity` | `BOOKING_CUTOFF_PASSED` | Thời điểm đặt/dời lịch vượt quá hạn chót `booking_cutoff_minutes` của kho. |
| `422 Unprocessable Entity` | `BERTH_INCOMPATIBLE` | Không tương thích kho theo chiều `operation_type` (`timeSlot.warehouseId` không khớp `origin_warehouse_id` khi `LOADING` hoặc `destination_warehouse_id` khi `UNLOADING`), hoặc loại nhiệt độ (`temperature_type`), kích cỡ xe (`vehicle_type`), trọng lượng (`total_weight_kg`) không tương thích với cửa bến (`berths`). |
| `422 Unprocessable Entity` | `TIMESTAMP_ORDER_INVALID` | Mốc thời gian mới nhỏ hơn mốc thời gian liền trước trong chuỗi 6 mốc của `dock_sessions`, hoặc cấu hình `noshow_grace_minutes >= slotDuration`. |
| `422 Unprocessable Entity` | `PREREQUISITE_NOT_MET` | Chưa đáp ứng điều kiện tiên quyết nghiệp vụ (VD: chặng trước chưa `COMPLETED`, `DockSession` `LOADING` tại kho đi chưa `DEPARTED`, thiếu ePOD khi chốt chặng cuối). |

### 1.3. Quy ước Giao dịch, Khóa Đồng thời & Sự kiện Xuyên Module (`T2`, `T4`)
* **Ranh giới Modular Monolith:** Entity JPA xuyên module chỉ lưu cột khóa ngoại kiểu `UUID` (không dùng `@ManyToOne` xuyên module; vẫn giữ ràng buộc FK ở PostgreSQL). Giao tiếp xuyên module thực hiện qua **Module Facade** (trong cùng `@Transactional` khi cần nhất quán ngay như cập nhật trạng thái/KPI) hoặc **Spring Domain Event**.
* **Tách bạch Trong Transaction vs Sau Commit (`AFTER_COMMIT`):** Mọi thao tác tạo bản ghi `notification_logs` và gửi thông báo giả lập (`IN_APP`, `MOCK_EMAIL`, `MOCK_WEBHOOK`) **bắt buộc** chạy trong `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` (với transaction mới `REQUIRES_NEW` khi ghi `notification_logs`). Nhờ đó, lỗi gửi thông báo **KHÔNG** làm rollback giao dịch nghiệp vụ cốt lõi.
* **Phân vai Khóa Đồng thời (`T4`):**
  * `berth_time_slots`: sử dụng **`PESSIMISTIC_WRITE`** (`SELECT ... FOR UPDATE`) cho mọi thao tác tăng/giảm `reserved_count` (và kết hợp `@Version` cho thao tác quản trị sửa/đóng slot).
  * `shipments`, `shipment_legs`, `berth_reservations`, `dock_sessions`: sử dụng **Optimistic Lock (`@Version`)**. Mọi API cập nhật hoặc chuyển trạng thái các thực thể này bắt buộc client gửi kèm `version` trong request payload (hoặc HTTP header `If-Match`) — áp dụng đồng bộ trong `04-api-spec.md`; nếu sai lệch phiên bản trả về `409 OPTIMISTIC_LOCK_CONFLICT`.
  * `leg_live_tracking`: **KHÔNG dùng `@Version`** (last-write-wins theo `last_recorded_at` đơn điệu) để luồng GPS tần suất cao không gây xung đột khóa với thao tác điều phối trên `shipment_legs`.

---

## 2. Vòng đời Trạng thái (State Machines & 状態遷移表)

### 2.1. Vòng đời `Shipment` (`shipments.status`)

`Shipment` đại diện cho toàn bộ chuyến hàng B2B (gồm `1` chặng ở MVP hoặc `N` chặng ở Phase scale-up). Trạng thái của `Shipment` được dẫn xuất và đồng bộ theo tiến độ thực tế của các `shipment_legs` và các sự cố mức chuyến trong `logistics_exceptions`.

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Create Shipment
    DRAFT --> PLANNED : Confirm Plan and Legs
    DRAFT --> CANCELLED : Cancel Shipment

    PLANNED --> IN_TRANSIT : First Leg Started Transit
    PLANNED --> EXCEPTION : Pre-departure Exception
    PLANNED --> CANCELLED : Cancel Before Dispatch

    IN_TRANSIT --> AT_WAREHOUSE : Active Leg Arrived
    IN_TRANSIT --> EXCEPTION : Critical Exception Raised
    IN_TRANSIT --> CANCELLED : Force Cancel by Admin

    AT_WAREHOUSE --> IN_TRANSIT : Next Leg Started Transit (Multi-leg)
    AT_WAREHOUSE --> COMPLETED : Final Leg Completed
    AT_WAREHOUSE --> EXCEPTION : Dock or No-Show Exception
    AT_WAREHOUSE --> CANCELLED : Force Cancel by Admin

    EXCEPTION --> PLANNED : Resolve Before Transit
    EXCEPTION --> IN_TRANSIT : Resolve and Resume Transit
    EXCEPTION --> AT_WAREHOUSE : Resolve at Warehouse
    EXCEPTION --> CANCELLED : Force Cancel by Admin

    COMPLETED --> [*]
    CANCELLED --> [*]
```

#### Bảng Chuyển trạng thái `Shipment` (`状態遷移表`)

| From | Event / Actor | To | Guard Condition (Điều kiện kiểm tra) | Side Effect & Audit (Trong TX vs Sau Commit) | Lỗi nếu vi phạm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `(Initial)` | `CreateShipment` (`SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN`) | `DRAFT` | Tối thiểu 1 `shipment_legs` hợp lệ (`sequence_no` liên tục từ `1..N`); sinh `tracking_code` & `public_tracking_token`. | **Trong TX:** Tạo `shipments` & `shipment_legs`; ghi `journey_milestones` (`SHIPMENT_CREATED`, `is_public_visible=true`). | `400 VALIDATION_ERROR` |
| `DRAFT` | `ConfirmShipment` (`SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN`) | `PLANNED` | Tất cả chặng ở trạng thái `PENDING`; thông tin kho đi/đích và `vehicle_type` hợp lệ; khớp `version`. | **Trong TX:** Khóa cấu trúc danh sách chặng cơ bản; cho phép đặt slot bến kho. | `422 PREREQUISITE_NOT_MET` / `409 OPTIMISTIC_LOCK_CONFLICT` |
| `DRAFT` / `PLANNED` | `CancelShipment` (`SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN`) | `CANCELLED` | Chưa có chặng nào `IN_TRANSIT`, `ARRIVED`, `DOCK_PROCESSING`, hoặc `COMPLETED`; không có `dock_sessions` đang hoạt động. | **Trong TX:** Cascade hủy toàn bộ `shipment_legs` sang `CANCELLED` và hủy các `berth_reservations` đang `BOOKED` (khóa `PESSIMISTIC_WRITE` slot để giải phóng `reserved_count`); ghi milestone `CANCELLED`. **AFTER_COMMIT:** Ghi `notification_logs`. | `409 INVALID_STATE_TRANSITION` |
| `PLANNED` | `LegStartedTransit` (System — khi chặng `sequence_no = 1` chuyển `DISPATCHED` → `IN_TRANSIT`) | `IN_TRANSIT` | Chặng 1 đã `DISPATCHED`, đã hoàn tất `dock_sessions` `LOADING` tại kho đi nếu có (`DEPARTED`), và thực sự bắt đầu di chuyển (`StartTransit`). **Lưu ý (`L1`):** `Shipment` KHÔNG chuyển sang `IN_TRANSIT` ở bước `DispatchLeg`. | **Trong TX:** Đồng bộ `shipments.status = IN_TRANSIT`; ghi milestone `IN_TRANSIT_UPDATE` (`is_public_visible=true`). | `409 INVALID_STATE_TRANSITION` / `422 PREREQUISITE_NOT_MET` |
| `IN_TRANSIT` | `LegArrived` (System — khi chặng hiện tại chuyển `ARRIVED` tại kho đích) | `AT_WAREHOUSE` | Chặng đang hoạt động đã check-in `UNLOADING` tại `destination_warehouse_id` (`dock_sessions` tạo mới). | **Trong TX:** Đồng bộ trạng thái chuyến đang xử lý tại kho. | `409 INVALID_STATE_TRANSITION` |
| `AT_WAREHOUSE` | `NextLegStartedTransit` (System — **Multi-leg**: chặng `k < N` đã `COMPLETED` và chặng `k+1` chuyển `DISPATCHED` → `IN_TRANSIT`) | `IN_TRANSIT` | Tồn tại chặng tiếp theo `sequence_no = k + 1`, chặng `k` đã `COMPLETED`, chặng `k+1` đã hoàn tất `dock_sessions` `LOADING` tại kho trung chuyển nếu có (`DEPARTED`) và thực hiện `StartTransit`. | **Trong TX:** Đồng bộ `shipments.status = IN_TRANSIT`; ghi milestone `IN_TRANSIT_UPDATE` cho chặng `k+1`. | `422 PREREQUISITE_NOT_MET` |
| `AT_WAREHOUSE` | `FinalLegCompleted` (System — khi chặng cuối `sequence_no = N` chuyển `COMPLETED`) | `COMPLETED` | Mọi `shipment_legs` đều `COMPLETED`; đã tổng hợp `total_waiting_minutes`, `total_handling_minutes` và đánh giá `compliance_flag`. | **Trong TX:** Ghi milestone `SHIPMENT_COMPLETED` (`is_public_visible=true`); khóa chỉnh sửa chuyến. **AFTER_COMMIT:** Gửi thông báo hoàn tất chuyến (`notification_logs`). | `422 PREREQUISITE_NOT_MET` |
| `PLANNED` / `IN_TRANSIT` / `AT_WAREHOUSE` | `RaiseCriticalException` (System / `WAREHOUSE_OPERATOR` / `CARRIER_DISPATCHER` / `ADMIN`) | `EXCEPTION` | Phát sinh sự cố mức nghiêm trọng (`NO_SHOW`, hỏng xe/tai nạn `OTHER` mức `CRITICAL`, hoặc sự cố làm gián đoạn 1 chặng trong chuyến đa chặng). | **Trong TX:** Tạo `logistics_exceptions` (`status=OPEN`, `severity=CRITICAL`); ghi milestone `EXCEPTION_RAISED`. **AFTER_COMMIT:** Ghi & gửi `notification_logs`. | `409 INVALID_STATE_TRANSITION` |
| `EXCEPTION` | `ResolveException` (`WAREHOUSE_OPERATOR`, `CARRIER_DISPATCHER`, `ADMIN`) | `PLANNED` / `IN_TRANSIT` / `AT_WAREHOUSE` | Tất cả `logistics_exceptions` mức `CRITICAL` đang `OPEN` của chuyến đã chuyển `RESOLVED` (VD: đã đặt slot mới sau `NO_SHOW`, hoặc thay tài xế/phương tiện cho chặng gặp sự cố). Trạng thái đích khớp trạng thái thực tế của chặng hiện tại. | **Trong TX:** Ghi milestone `EXCEPTION_RESOLVED`; khôi phục luồng vận hành bình thường. **AFTER_COMMIT:** Gửi `notification_logs`. | `422 PREREQUISITE_NOT_MET` |
| `IN_TRANSIT` / `AT_WAREHOUSE` / `EXCEPTION` | `ForceCancel` (`ADMIN`) | `CANCELLED` | Bắt buộc có `cancel_reason` trong request payload; **chặn nếu bất kỳ chặng nào có `dock_sessions` chưa hoàn tất (`status != DEPARTED`, tức `ARRIVED`, `CALLED`, `DOCKED`, `LOADING_STARTED`, `LOADING_ENDED`)** để tránh để treo phiên trong hàng đợi gọi xe (`Calling Queue`) hoặc kẹt cửa kho vật lý. *(Ở `AT_WAREHOUSE`, `ForceCancel` hợp lệ trong khoảng nghỉ giữa các chặng đa chặng sau khi chặng `k` đã `DEPARTED`/`COMPLETED` và trước khi chặng `k+1` check-in.)* | **Trong TX:** Cascade hủy mọi `shipment_legs` chưa `COMPLETED` sang `CANCELLED`; hủy mọi `berth_reservations` đang `BOOKED` (giải phóng `reserved_count` nếu `now_utc < end_at`, truyền `cancel_reason` xuống `berth_reservations.cancel_reason`); lưu `cancel_reason` vào `journey_milestones.note` (mốc `CANCELLED`). **AFTER_COMMIT:** Gửi `notification_logs`. | `403 ACCESS_DENIED` / `400 VALIDATION_ERROR` / `409 INVALID_STATE_TRANSITION` |
| `COMPLETED` / `CANCELLED` | *(Mọi Event chuyển trạng thái)* | *(Từ chối)* | Trạng thái kết thúc (Terminal State). | Không thay đổi dữ liệu. | `409 INVALID_STATE_TRANSITION` |

> **Lưu ý về 1 chặng (MVP) vs Đa chặng (Scale-up):**
> * **MVP (1 chặng, `N = 1`):** `DRAFT` → `PLANNED` → *(chặng 1 `DispatchLeg` + `LOADING` nếu có)* → `IN_TRANSIT` *(khi chặng 1 `StartTransit`)* → `AT_WAREHOUSE` → `COMPLETED`.
> * **Scale-up (Đa chặng, `N >= 2`):** Sau khi chặng `k` (`k < N`) hoàn tất tại kho trung chuyển, `Shipment` giữ trạng thái `AT_WAREHOUSE` trong lúc chặng `k+1` được `DispatchLeg` (và bốc hàng `LOADING` nếu có), rồi chỉ quay lại `IN_TRANSIT` khi chặng `k+1` thực sự rời kho (`StartTransit`).

---

### 2.2. Vòng đời `ShipmentLeg` (`shipment_legs.status`)

`ShipmentLeg` đại diện cho từng chặng di chuyển cụ thể (từ `origin_warehouse_id` đến `destination_warehouse_id`), gắn trực tiếp với GPS Telemetry (`gps_telemetry_logs` + `leg_live_tracking`) và lịch đặt bến (`berth_reservations`).

> **Quy tắc khép kín hủy chặng (`L2`):** Hệ thống **KHÔNG cho phép hủy đơn lẻ 1 chặng (`CancelLeg` độc lập)** để tránh làm đứt chuỗi `sequence_no`.
> * Với chuyến 1 chặng (`N = 1`): hủy chặng đồng nghĩa với gọi `CancelShipment` (hoặc `ForceCancel`) trên `Shipment`.
> * Với chuyến đa chặng (`N >= 2`): khi 1 chặng gặp sự cố không thể tiếp tục, chuyển `Shipment` sang `EXCEPTION` để `ADMIN` xử lý (đổi phương tiện/tài xế tiếp tục chặng đó, hoặc gọi `ForceCancel` hủy toàn bộ các chặng chưa `COMPLETED`).

```mermaid
stateDiagram-v2
    [*] --> PENDING : Create Leg
    PENDING --> DISPATCHED : Assign Driver and Dispatch
    PENDING --> CANCELLED : Cascade from Shipment Cancel

    DISPATCHED --> IN_TRANSIT : Start Transit (After Origin Loading)
    DISPATCHED --> CANCELLED : Cascade from Shipment Cancel

    IN_TRANSIT --> DELAYED : ETA Delay or No-Show
    IN_TRANSIT --> ARRIVED : Driver Check-in at Destination
    IN_TRANSIT --> CANCELLED : Cascade from ForceCancel

    DELAYED --> IN_TRANSIT : Rescheduled or ETA Recovered
    DELAYED --> ARRIVED : Driver Check-in Late
    DELAYED --> CANCELLED : Cascade from ForceCancel

    ARRIVED --> DOCK_PROCESSING : Called to Destination Berth

    DOCK_PROCESSING --> COMPLETED : Departed and ePOD Verified

    COMPLETED --> [*]
    CANCELLED --> [*]
```

#### Bảng Chuyển trạng thái `ShipmentLeg` (`状態遷移表`)

| From | Event / Actor | To | Guard Condition (Điều kiện kiểm tra) | Side Effect & Audit (Trong TX vs Sau Commit) | Lỗi nếu vi phạm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `(Initial)` | `CreateLeg` (trong luồng tạo `Shipment`) | `PENDING` | `sequence_no >= 1`, không trùng `sequence_no` trong cùng `shipment_id`. | **Trong TX:** Khởi tạo chặng với `planned_arrival_at`. | `400 VALIDATION_ERROR` |
| `PENDING` | `DispatchLeg` (`CARRIER_DISPATCHER`, `ADMIN`) | `DISPATCHED` | `Shipment` đang ở `PLANNED` hoặc `AT_WAREHOUSE`; nếu `sequence_no > 1` thì chặng `sequence_no - 1` **bắt buộc** ở trạng thái `COMPLETED`; đã gán tài xế & phương tiện; đã có `berth_reservations` trạng thái `BOOKED` cho kho đích (`UNLOADING`) nếu kho áp dụng đặt lịch. | **Trong TX:** Ghi milestone `DISPATCHED`. **Lưu ý (`L1`):** Giữ nguyên `shipments.status` (`PLANNED` hoặc `AT_WAREHOUSE`) cho đến khi xe thực sự rời kho (`StartTransit`). | `422 PREREQUISITE_NOT_MET` / `409 INVALID_STATE_TRANSITION` |
| `DISPATCHED` | `StartTransit` (`DRIVER`, `ADMIN` / GPS Simulator gửi tọa độ đầu tiên) | `IN_TRANSIT` | Tọa độ GPS hợp lệ hoặc tài xế xác nhận rời kho đi; nếu chặng có `berth_reservations` loại `LOADING` tại `origin_warehouse_id` thì phiên `dock_sessions` của `LOADING` đó **bắt buộc đã đạt `DEPARTED`**. | **Trong TX:** Upsert `leg_live_tracking` (`last_latitude`, `last_longitude`, `last_recorded_at`, `current_eta_at`, `updated_at`); đồng bộ `shipments.status = IN_TRANSIT` (`LegStartedTransit` / `NextLegStartedTransit`); ghi milestone `IN_TRANSIT_UPDATE`. | `422 PREREQUISITE_NOT_MET` / `409 INVALID_STATE_TRANSITION` |
| `IN_TRANSIT` | `DetectEtaDelay` (System — `BR-03`) | `DELAYED` | `leg_live_tracking.current_eta_at > (berth_time_slots.start_at + warehouses.eta_delay_threshold_minutes)` với booking `UNLOADING` đang `BOOKED`. | **Trong TX:** Tạo/cập nhật `logistics_exceptions` (`ETA_DELAY`, `WARNING`/`CRITICAL`); ghi milestone `ETA_DELAY_DETECTED`. **AFTER_COMMIT:** Gửi `notification_logs`. | *(Idempotent nếu đã `DELAYED`)* |
| `IN_TRANSIT` / `DELAYED` | `MarkLegNoShow` (System — kích hoạt bởi `MarkNoShow` trên booking `UNLOADING`) | `DELAYED` | `berth_reservations` (`UNLOADING`) chuyển `BOOKED` → `NO_SHOW` (`L3`). | **Trong TX:** Chuyển/giữ `shipment_legs.status = DELAYED` cho đến khi đặt slot `BOOKED` mới và resolve exception `NO_SHOW`. | `409 INVALID_STATE_TRANSITION` |
| `DELAYED` | `RecoverEtaOrReschedule` (System / `WAREHOUSE_OPERATOR` / `ADMIN`) | `IN_TRANSIT` | Đã có booking `UNLOADING` trạng thái `BOOKED` hợp lệ (sau khi Reschedule hoặc đặt slot mới hậu `NO_SHOW`), không còn exception `NO_SHOW` đang `OPEN`, và (`leg_live_tracking.current_eta_at == NULL` ở chế độ thủ công HOẶC `leg_live_tracking.current_eta_at <= (slot.start_at + eta_delay_threshold_minutes)`). | **Trong TX:** Chuyển `logistics_exceptions` (`ETA_DELAY`) sang `RESOLVED`; ghi milestone `EXCEPTION_RESOLVED`. | `409 INVALID_STATE_TRANSITION` / `422 PREREQUISITE_NOT_MET` |
| `IN_TRANSIT` / `DELAYED` | `CheckInAtWarehouse` (`DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `ARRIVED` | Chặng có `berth_reservations` với `operation_type = UNLOADING` (tại `destination_warehouse_id`) ở trạng thái `BOOKED` (chưa `NO_SHOW` hoặc `CANCELLED`). | **Trong TX:** Tạo `dock_sessions` với `status = ARRIVED` và `arrived_at = now_utc`; đồng bộ `shipments.status = AT_WAREHOUSE`; ghi milestone `ARRIVED_AT_WAREHOUSE`. | `409 INVALID_STATE_TRANSITION` / `422 PREREQUISITE_NOT_MET` |
| `ARRIVED` | `StartDockProcessing` (System — khi `dock_sessions` của `UNLOADING` chuyển `CALLED`) | `DOCK_PROCESSING` | `dock_sessions` tương ứng (tại kho đích) đã chuyển từ `ARRIVED` → `CALLED` và có `assigned_berth_id`. | **Trong TX:** Cập nhật trạng thái chặng đang làm hàng tại bến. | `409 INVALID_STATE_TRANSITION` |
| `DOCK_PROCESSING` | `CompleteLeg` (System / `DRIVER` / `WAREHOUSE_OPERATOR` / `ADMIN`) | `COMPLETED` | `dock_sessions.status == DEPARTED`; với chặng cuối (`sequence_no == N`) yêu cầu có ít nhất 1 bản ghi `epod_attachments` hợp lệ (hoặc xác nhận miễn ePOD của `ADMIN` nếu cấu hình cho phép). | **Trong TX:** Ghi milestone `LEG_COMPLETED`; nếu `sequence_no == N` tự động kích hoạt `FinalLegCompleted` trên `Shipment`. | `422 PREREQUISITE_NOT_MET` / `409 INVALID_STATE_TRANSITION` |
| `PENDING` / `DISPATCHED` / `IN_TRANSIT` / `DELAYED` | `CascadeCancelFromShipment` (System — từ `CancelShipment` hoặc `ForceCancel`) | `CANCELLED` | Chỉ kích hoạt cascade từ `Shipment`; không có `dock_sessions` nào của chặng đang chưa hoàn tất (`status != DEPARTED`). | **Trong TX:** Hủy các `berth_reservations` đang `BOOKED` của chặng (giải phóng slot nếu `now_utc < end_at`). | `409 INVALID_STATE_TRANSITION` |
| `COMPLETED` / `CANCELLED` | *(Mọi Event)* | *(Từ chối)* | Trạng thái kết thúc (Terminal State). | Không thay đổi dữ liệu. | `409 INVALID_STATE_TRANSITION` |

> **Lưu ý về `operation_type = LOADING` tại kho đi (`origin_warehouse_id` — `L1`):**  
> Vì mỗi chặng cho phép tối đa 1 booking `BOOKED` cho mỗi `(leg_id, operation_type)`, nếu chặng có đặt lịch lấy hàng (`LOADING`) tại `origin_warehouse_id`, phiên `dock_sessions` tương ứng diễn ra trong lúc chặng ở trạng thái `DISPATCHED` (và `Shipment` vẫn ở `PLANNED` hoặc `AT_WAREHOUSE`). Phiên `LOADING` này **không** chuyển `shipment_legs.status` sang `ARRIVED`/`DOCK_PROCESSING` của kho đích; chỉ **sau khi `dock_sessions` `LOADING` đạt `DEPARTED`**, chặng mới được phép thực hiện `StartTransit` để chuyển `DISPATCHED` → `IN_TRANSIT` và đưa `Shipment` sang `IN_TRANSIT`. Mọi `waiting_minutes` và `handling_minutes` của phiên `LOADING` đều được cộng dồn vào tổng chuyến (`shipments`) theo `BR-02` (`1運行`).

---

### 2.3. Vòng đời `BerthReservation` (`berth_reservations.status`)

`BerthReservation` quản lý quyền giữ chỗ khung giờ bến kho cho một `(leg_id, operation_type)`. Mọi trạng thái ngoại trừ `BOOKED` đều là trạng thái kết thúc nhằm bảo toàn lịch sử kiểm toán (*Audit Trail*).

```mermaid
stateDiagram-v2
    [*] --> BOOKED : Reserve Time Slot
    BOOKED --> RESCHEDULED : Reschedule to New Slot
    BOOKED --> CANCELLED : Cancel Reservation
    BOOKED --> NO_SHOW : Grace Period Expired Without Check-in
    BOOKED --> COMPLETED : Dock Session Departed

    RESCHEDULED --> [*]
    CANCELLED --> [*]
    NO_SHOW --> [*]
    COMPLETED --> [*]
```

#### Bảng Chuyển trạng thái `BerthReservation` (`状態遷移表`)

| From | Event / Actor | To | Guard Condition (Điều kiện kiểm tra) | Side Effect & Audit (Trong TX vs Sau Commit) | Lỗi nếu vi phạm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `(Initial)` | `BookSlot` (`SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `BOOKED` | Thỏa toàn bộ điều kiện `BR-01`: slot `OPEN`, `reserved_count < capacity`, chưa quá `booking_cutoff_minutes`, tương thích `berth_type`, `max_vehicle_type` & `max_weight_kg`, chưa có booking `BOOKED` khác cho cùng `(leg_id, operation_type)`. | **Trong TX:** Khóa `PESSIMISTIC_WRITE` dòng `berth_time_slots`; tăng `reserved_count += 1` (nếu bằng `capacity` đổi slot sang `FULL`); tạo `berth_reservations` (`warehouse_id` gán từ slot cha, không nhận từ client); ghi milestone `SLOT_BOOKED`. **AFTER_COMMIT:** Gửi `notification_logs`. | `409 SLOT_CAPACITY_EXCEEDED` / `409 DUPLICATE_ACTIVE_BOOKING` / `422 BOOKING_CUTOFF_PASSED` / `422 BERTH_INCOMPATIBLE` |
| `BOOKED` | `RescheduleSlot` (`SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `RESCHEDULED` *(phiếu cũ)* + `BOOKED` *(phiếu mới)* | Khớp `version` phiếu cũ; chưa có `dock_sessions` phát sinh (xe chưa `ARRIVED`); slot đích khác slot cũ và còn sức chứa (`OPEN`); Dispatcher phải thao tác trước cutoff (Warehouse Operator/Admin được override khi xử lý `ETA_DELAY`). | **Trong TX (`L6`):** Khóa `PESSIMISTIC_WRITE` 2 dòng `berth_time_slots` theo `id ASC`; giảm `reserved_count` slot cũ (chỉ mở lại `OPEN` nếu đang `FULL` và `now_utc < old_slot.end_at`); **UPDATE phiếu cũ sang `RESCHEDULED` và gọi `entityManager.flush()` TRƯỚC**; sau đó **INSERT phiếu mới `BOOKED`** với `rescheduled_from_id = old.id` và tăng `reserved_count` slot mới; ghi milestone `SLOT_RESCHEDULED`. **AFTER_COMMIT:** Gửi `notification_logs`. | `409 SLOT_CAPACITY_EXCEEDED` / `409 INVALID_STATE_TRANSITION` / `409 OPTIMISTIC_LOCK_CONFLICT` / `422 BOOKING_CUTOFF_PASSED` |
| `BOOKED` | `CancelReservation` (`SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `CANCELLED` | Khớp `version`; chưa có `dock_sessions` phát sinh; Dispatcher chỉ hủy trước cutoff (Warehouse Operator/Admin hủy bất kỳ lúc nào trước khi xe `ARRIVED`). | **Trong TX:** Khóa `PESSIMISTIC_WRITE` slot; giảm `reserved_count -= 1` (chỉ mở lại `OPEN` nếu đang `FULL` và `now_utc < end_at`). **AFTER_COMMIT:** Ghi & gửi `notification_logs`. | `409 INVALID_STATE_TRANSITION` / `409 OPTIMISTIC_LOCK_CONFLICT` / `422 BOOKING_CUTOFF_PASSED` |
| `BOOKED` | `MarkNoShow` (System `@Scheduled` — 1 TX riêng/phiếu / `WAREHOUSE_OPERATOR` / `ADMIN`) | `NO_SHOW` | Chưa có `dock_sessions` nào cho reservation này VÀ `now_utc > (berth_time_slots.start_at + warehouses.noshow_grace_minutes)`. | **Trong TX (`L3`):** Khóa `PESSIMISTIC_WRITE` slot; giảm `reserved_count -= 1` (chỉ mở lại `OPEN` nếu đang `FULL` và `now_utc < end_at`); tạo `logistics_exceptions` (`NO_SHOW`, `CRITICAL`); chuyển `shipments.status = EXCEPTION`; nếu `operation_type == UNLOADING` thì chuyển/giữ `shipment_legs.status = DELAYED`. **AFTER_COMMIT:** Ghi & gửi `notification_logs`. | `409 INVALID_STATE_TRANSITION` / `422 PREREQUISITE_NOT_MET` |
| `BOOKED` | `CompleteReservation` (System — khi `dock_sessions` chuyển `DEPARTED`) | `COMPLETED` | `dock_sessions` liên kết đã hoàn tất ở trạng thái `DEPARTED`. | **Trong TX:** Khóa kết quả đặt lịch; không giảm `reserved_count` (slot đã được sử dụng thực tế). | `409 INVALID_STATE_TRANSITION` |
| `RESCHEDULED` / `CANCELLED` / `NO_SHOW` / `COMPLETED` | *(Mọi Event)* | *(Từ chối)* | Trạng thái kết thúc (Terminal State). | Không thay đổi dữ liệu. | `409 INVALID_STATE_TRANSITION` |

---

### 2.4. Vòng đời `DockSession` (`dock_sessions.status`)

`DockSession` ghi nhận toàn bộ quy trình tác nghiệp vật lý tại kho và tách bạch bắt buộc **6 mốc thời gian UTC** (`arrived_at`, `called_at`, `docked_at`, `loading_started_at`, `loading_ended_at`, `departed_at`) để tính chính xác `荷待ち時間` và `荷役時間`. Chuyển đổi là **tuyến tính nghiêm ngặt (strictly sequential)** — cấm nhảy cóc và cấm đi lùi.

```mermaid
stateDiagram-v2
    [*] --> ARRIVED : Check-in (arrived_at)
    ARRIVED --> CALLED : Call to Berth (called_at)
    CALLED --> DOCKED : Truck Docked (docked_at)
    DOCKED --> LOADING_STARTED : Start Handling (loading_started_at)
    LOADING_STARTED --> LOADING_ENDED : End Handling (loading_ended_at)
    LOADING_ENDED --> DEPARTED : Depart Warehouse (departed_at)
    DEPARTED --> [*]
```

#### Bảng Chuyển trạng thái `DockSession` (`状態遷移表`)

| From | Event / Actor | To | Guard Condition (Điều kiện kiểm tra) | Side Effect & Audit (Trong TX vs Sau Commit) | Lỗi nếu vi phạm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `(Initial)` | `CheckIn` (`DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `ARRIVED` | Khớp `version` của `BerthReservation`; `berth_reservations.status == BOOKED`; chưa tồn tại `dock_sessions` khác cho `reservation_id` này; **Leg-Status Guard:** `operation_type == UNLOADING` yêu cầu `leg.status` thuộc `IN_TRANSIT`/`DELAYED`, `operation_type == LOADING` yêu cầu `leg.status == DISPATCHED`. | **Trong TX:** Ghi `arrived_at = now_utc` (`warehouse_id` gán từ reservation cha); nếu `operation_type == UNLOADING` (tại kho đích) thì chuyển `shipment_legs.status = ARRIVED` và `shipments.status = AT_WAREHOUSE` (nếu `LOADING` tại kho đi thì giữ chặng ở `DISPATCHED`); ghi milestone `ARRIVED_AT_WAREHOUSE`. | `409 INVALID_STATE_TRANSITION` / `409 DUPLICATE_ACTIVE_BOOKING` / `409 OPTIMISTIC_LOCK_CONFLICT` |
| `ARRIVED` | `CallToBerth` (`WAREHOUSE_OPERATOR`, `ADMIN`) | `CALLED` | Khớp `version`; `assigned_berth_id` thuộc đúng `warehouse_id`, đang hoạt động, tương thích `berth_type`, `max_vehicle_type` & `max_weight_kg`, và không có `dock_sessions` khác đang chiếm giữ vật lý cửa đó (`DOCKED` / `LOADING_STARTED` / `LOADING_ENDED`); `called_at >= arrived_at`. | **Trong TX:** Ghi `called_at = now_utc`, gán `assigned_berth_id`; nếu `operation_type == UNLOADING` thì chuyển `shipment_legs.status = DOCK_PROCESSING`; ghi milestone `CALLED_TO_BERTH`. **AFTER_COMMIT:** Gửi thông báo gọi xe (`notification_logs`). | `409 INVALID_STATE_TRANSITION` / `409 BERTH_PHYSICALLY_OCCUPIED` / `422 BERTH_INCOMPATIBLE` / `422 TIMESTAMP_ORDER_INVALID` |
| `CALLED` | `ConfirmDocked` (`DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `DOCKED` | Khớp `version`; đã có `assigned_berth_id`; `docked_at >= called_at`; thỏa Partial Unique Index `uq_active_physical_berth_occupancy` (`L5`: tối đa 1 xe vật lý/cửa). | **Trong TX:** Ghi `docked_at = now_utc`; ghi milestone `DOCKED`. | `409 INVALID_STATE_TRANSITION` / `409 BERTH_PHYSICALLY_OCCUPIED` / `422 TIMESTAMP_ORDER_INVALID` |
| `DOCKED` | `StartLoading` (`DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `LOADING_STARTED` | Khớp `version`; `loading_started_at >= docked_at`. | **Trong TX:** Ghi `loading_started_at = now_utc`; tính tạm `waiting_minutes` theo `BR-02`; ghi milestone `LOADING_STARTED`. | `409 INVALID_STATE_TRANSITION` / `422 TIMESTAMP_ORDER_INVALID` |
| `LOADING_STARTED` | `EndLoading` (`DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `LOADING_ENDED` | Khớp `version`; `loading_ended_at >= loading_started_at`. | **Trong TX:** Ghi `loading_ended_at = now_utc`; tính `handling_minutes` theo `BR-02`; ghi milestone `LOADING_ENDED`. | `409 INVALID_STATE_TRANSITION` / `422 TIMESTAMP_ORDER_INVALID` |
| `LOADING_ENDED` | `DepartWarehouse` (`DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN`) | `DEPARTED` | Khớp `version`; `departed_at >= loading_ended_at`. | **Trong TX:** Ghi `departed_at = now_utc`; chốt `waiting_minutes`, `handling_minutes`, `total_stay_minutes`, `is_stop_threshold_exceeded`; cộng dồn lên `shipments` & đánh giá ngưỡng 60p/120p (`BR-02`, tạo `logistics_exceptions` nếu vượt); chuyển `berth_reservations.status = COMPLETED`; ghi milestone `DEPARTED_WAREHOUSE`. **AFTER_COMMIT:** Ghi & gửi `notification_logs` cảnh báo (nếu vượt ngưỡng). | `409 INVALID_STATE_TRANSITION` / `422 TIMESTAMP_ORDER_INVALID` |
| `ARRIVED` / `CALLED` | `ReassignBerth` (`WAREHOUSE_OPERATOR`, `ADMIN`) | *(Giữ nguyên trạng thái)* | Khớp `version`; chỉ cho phép đổi `assigned_berth_id` **trước khi `DOCKED`**; cửa mới phải hợp lệ, tương thích và không bị chiếm vật lý. | **Trong TX:** Cập nhật `assigned_berth_id`; ghi `logistics_exceptions` (`BERTH_REASSIGNED`, `severity=INFO`, `status=RESOLVED`). **AFTER_COMMIT:** Gửi `notification_logs` cho tài xế. | `409 INVALID_STATE_TRANSITION` / `409 BERTH_PHYSICALLY_OCCUPIED` / `422 BERTH_INCOMPATIBLE` |
| *(Bất kỳ trạng thái nào)* | *(Nhảy cóc bước hoặc đi lùi, VD: `ARRIVED` → `LOADING_STARTED` hoặc `DOCKED` → `CALLED`)* | *(Từ chối)* | Vi phạm chuỗi tuyến tính 6 bước hoặc `DEPARTED` là terminal state. | Không thay đổi dữ liệu. | `409 INVALID_STATE_TRANSITION` |

---

## 3. Quy tắc Nghiệp vụ Lõi (Core Business Rules)

### 3.1. `BR-01`: Đặt lịch Bến kho, Sức chứa, Cutoff Time & Chống đặt trùng (Concurrency Control)

1. **Điều kiện tương thích cửa bến (`Berth Compatibility`):**
   * Nhiệt độ: `berths.berth_type` phải trùng `shipments.temperature_type`, ngoại trừ trường hợp `shipments.temperature_type == AMBIENT` có thể sử dụng cửa `GENERAL`. Hàng `CHILLED` hoặc `FROZEN` bắt buộc vào cửa cùng loại nhiệt độ.
   * Kích cỡ xe: Thứ tự cấp tải trọng là `TRUCK_2T (1) < TRUCK_4T (2) < TRUCK_10T (3) < TRAILER (4)`. Điều kiện hợp lệ: `rank(shipment_legs.vehicle_type) <= rank(berths.max_vehicle_type)`.
   * Trọng lượng hàng hóa: Khi cả `shipments.total_weight_kg` và `berths.max_weight_kg` đều khác `NULL`, bắt buộc thỏa `shipments.total_weight_kg <= berths.max_weight_kg` (vi phạm trả `422 BERTH_INCOMPATIBLE`).
2. **Quy tắc Hạn chót (`Booking Cutoff Time`):**
   * Thời điểm yêu cầu đặt/dời/hủy của `SHIPPER_DISPATCHER` / `CARRIER_DISPATCHER` phải thỏa:
     $$\text{now\_utc} \le \text{berth\_time\_slots.start\_at} - \text{warehouses.booking\_cutoff\_minutes}$$
   * Giá trị mặc định (tự thiết kế cho dự án): `booking_cutoff_minutes = 60` phút (cấu hình theo từng kho).
   * Ngoại lệ: `WAREHOUSE_OPERATOR` và `ADMIN` có quyền override cutoff khi dời slot xử lý ngoại lệ `ETA_DELAY` hoặc hủy lịch trước khi xe `ARRIVED`.
3. **Định nghĩa Sức chứa (`L5`) & Chống đặt trùng (`Double-Booking Prevention` — `L6`, `T4`):**
   * **Phân biệt Sức chứa Khung giờ vs Chiếm cửa Vật lý (`L5`):**
     * `berth_time_slots.capacity` là **số lượt xe tối đa được xếp lịch luân phiên trong cùng khung giờ** trên cửa bến đó (VD: khung giờ 120 phút có thể có `capacity = 2` nếu trung bình mỗi lượt bốc dỡ ~45–50 phút).
     * Tại **một thời điểm vật lý bất kỳ**, 1 cửa bến (`assigned_berth_id`) chỉ cho phép **tối đa 1 `dock_sessions`** ở các trạng thái chiếm cửa vật lý (`DOCKED`, `LOADING_STARTED`, `LOADING_ENDED`) — được cưỡng chế bằng DB Partial Unique Index `uq_active_physical_berth_occupancy` (vi phạm trả `409 BERTH_PHYSICALLY_OCCUPIED`).
   * **Phòng thủ 3 lớp (Defense-in-Depth):**
     1. **Pessimistic Write Lock (`PESSIMISTIC_WRITE`):** Mọi thao tác tăng/giảm `berth_time_slots.reserved_count` bắt buộc chạy trong `@Transactional` với `SELECT ... FROM berth_time_slots WHERE id = :slotId FOR UPDATE` trước khi kiểm tra `status == 'OPEN'` và `reserved_count < capacity`.
     2. **Optimistic Lock (`@Version`):** Áp dụng cho `shipments`, `shipment_legs`, `berth_reservations`, `dock_sessions` (client gửi `version` / `If-Match`) để chống ghi đè ngầm (*lost update*).
     3. **DB Constraints:**
        * Check constraint: `reserved_count >= 0 AND reserved_count <= capacity`.
        * Partial Unique Index trên `berth_reservations`: `UNIQUE (leg_id, operation_type) WHERE status = 'BOOKED'`.
   * **Thứ tự Flush khi Reschedule (`L6`):** Trong transaction `RescheduleSlot`, bắt buộc thực hiện **`UPDATE` phiếu cũ sang `RESCHEDULED` + `entityManager.flush()` TRƯỚC**, sau đó mới **`INSERT` phiếu mới `BOOKED`** — tránh Hibernate mặc định chạy `INSERT` trước `UPDATE` gây lỗi vi phạm Partial Unique Index.
   * **Cập nhật trạng thái Slot tự động:**
     * Khi tăng `reserved_count` và `reserved_count == capacity` → đổi `berth_time_slots.status` từ `OPEN` sang `FULL`.
     * Khi giảm `reserved_count` (do `CANCELLED`, `RESCHEDULED`, `NO_SHOW`) và `reserved_count < capacity` và `status == 'FULL'` và **`now_utc < end_at`** → mở lại `OPEN` (nếu đã quá `end_at` thì không mở lại).
   * **Chống Deadlock khi Reschedule:** Khi dời từ `old_slot_id` sang `new_slot_id`, luôn khóa 2 dòng `berth_time_slots` theo **thứ tự `id` tăng dần** (`ORDER BY id ASC FOR UPDATE`).
   * **Phản hồi khi tranh chấp đồng thời:** Khi 2 request đồng thời tranh 1 chỗ cuối cùng (`capacity - reserved_count == 1`), giao dịch khóa trước thành công (`201 Created`), giao dịch sau đọc lại thấy `reserved_count == capacity` và trả về **`409 Conflict` (`SLOT_CAPACITY_EXCEEDED`)**.

---

### 3.2. `BR-02`: Công thức `荷待ち時間` (Waiting Time), `荷役時間` (Handling Time) & Ngưỡng Tuân thủ MLIT

> **Cơ sở nghiệp vụ (xem [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md) mục 3 & mục 5):**  
> Thuần GPS/Geofence chỉ đo được tổng thời gian lưu trú tại khuôn viên kho (`滞在時間`), không thể tự tách bạch thời gian chờ (`荷待ち時間`) và thời gian bốc dỡ (`荷役時間`). Do đó, hệ thống bắt buộc tính toán dựa trên **6 mốc thời gian UTC tách biệt** của `dock_sessions`.

#### A. Bất biến thứ tự 6 mốc thời gian
$$\text{arrived\_at} \le \text{called\_at} \le \text{docked\_at} \le \text{loading\_started\_at} \le \text{loading\_ended\_at} \le \text{departed\_at}$$

#### B. Quy tắc làm tròn phút
Mọi khoảng thời gian tính theo đơn vị phút nguyên (`INT >= 0`) bằng quy tắc làm tròn chuẩn `ROUND_HALF_UP` (quy ước thiết kế của dự án):
$$\text{minutes}(t_1, t_2) = \max\left(0,\; \text{round}\left(\frac{\text{epochSeconds}(t_2) - \text{epochSeconds}(t_1)}{60.0}\right)\right)$$

#### C. Trường hợp biên: Xe đến sớm (`早着`) & Xe đến muộn (`遅着` — `L4`)
* **Xe đến sớm (`早着` — `arrived_at < berth_time_slots.start_at`):**
  * Khớp hướng dẫn đo `荷待ち時間` của MLIT (`https://www.revised-logistics-act-portal.mlit.go.jp/`): khi xe đến trước khung giờ chỉ định, mốc khởi điểm tính chờ (`起点`) là **giờ bắt đầu khung chỉ định (`berth_time_slots.start_at`)**. Khoảng đến sớm (`早着待機`) **KHÔNG** tính vào `荷待ち時間` (`waiting_minutes`), nhưng **VẪN** được tính vào `total_stay_minutes` (`滞在時間`).
  * Nếu kho chủ động gọi và bắt đầu bốc dỡ sớm hơn cả `slot.start_at` (`loading_started_at < slot.start_at`), thời gian chờ được chặn dưới bằng `0` (không âm).
  * **Mốc bắt đầu tính thời gian chờ hiệu lực (`effective_wait_start_at`):**
    $$\text{effective\_wait\_start\_at} = \min\Big(\max(\text{arrived\_at},\; \text{berth\_time\_slots.start\_at}),\; \text{loading\_started\_at}\Big)$$
* **Ghi chú trung thực về Xe đến muộn do lỗi nhà xe (`遅着` — `L4`):**
  * Theo hướng dẫn đo `荷待ち時間` của MLIT (`https://www.revised-logistics-act-portal.mlit.go.jp/`), thời gian chờ phát sinh do xe **đến muộn vì lỗi của nhà xe (`遅着`)** không được tính vào trách nhiệm `荷待ち時間` của chủ hàng/kho.
  * **Giới hạn có chủ đích ở MVP v1.1:** Hệ thống hiện **đo thô từ `arrived_at`** cho mọi trường hợp `arrived_at >= slot.start_at` (chưa phân loại lỗi nguyên nhân trễ và chưa thêm cột cờ mới ở schema v1.1 để giữ phạm vi 12 tuần gọn nhẹ). Hướng mở rộng sau MVP là bổ sung cờ phân loại nguyên nhân đến muộn (VD: `is_carrier_fault_late_arrival`) để loại trừ chính xác khi xuất báo cáo `特定荷主`.

#### D. Các công thức chuẩn trên từng `DockSession` (1 lần ghé kho)

| Chỉ số | Tên cột DB (`dock_sessions`) | Công thức chính xác | Ý nghĩa nghiệp vụ |
| :--- | :--- | :--- | :--- |
| **Thời gian chờ (`荷待ち時間`)** | `waiting_minutes` | $\text{minutes}(\text{effective\_wait\_start\_at},\; \text{loading\_started\_at})$ | Thời gian chờ gọi vào cửa, di chuyển vào bến và chờ bắt đầu bốc dỡ tính từ `effective_wait_start_at`. |
| **Thời gian bốc dỡ (`荷役時間`)** | `handling_minutes` | $\text{minutes}(\text{loading\_started\_at},\; \text{loading\_ended\_at})$ | Thời gian thao tác bốc/dỡ hàng thực tế tại cửa bến. |
| **Tổng thời gian lưu trú (`滞在時間`)** | `total_stay_minutes` | $\text{minutes}(\text{arrived\_at},\; \text{departed\_at})$ | Toàn bộ thời gian từ lúc xe check-in đến khi rời khuôn viên kho (gồm cả `早着待機` và thủ tục rời bãi). |
| **Tổng chờ + bốc dỡ 1 lần ghé** | *(Derived: `stop_compliance_minutes`)* | $\text{waiting\_minutes} + \text{handling\_minutes}$ | Cơ sở đối chiếu mục tiêu ≤ 60 phút / lần giao nhận của MLIT. |

*(Ví dụ minh họa — Xe đặt slot `10:00–11:00`, đến sớm lúc `09:30` (`arrived_at`), được gọi lúc `10:15`, vào cửa `10:20`, bắt đầu dỡ `10:25`, xong `11:05`, rời kho `11:15`: `effective_wait_start_at = 10:00`, `waiting_minutes = 25`, `handling_minutes = 40`, `stop_compliance_minutes = 65` (> 60 phút → cảnh báo), `total_stay_minutes = 105` phút.)*

#### E. Tổng hợp Đa chặng (`Multi-leg Aggregation`) trên `Shipment`
Mỗi khi một `dock_sessions` (cả `LOADING` tại kho đi lẫn `UNLOADING` tại kho trung chuyển/kho đích) thuộc bất kỳ chặng nào của `Shipment` chuyển sang `DEPARTED`, hệ thống tính lại tổng cho `shipments`:
* `shipments.total_waiting_minutes` $= \sum \text{dock\_sessions.waiting\_minutes}$ (tất cả phiên `DEPARTED` thuộc `shipment_id`).
* `shipments.total_handling_minutes` $= \sum \text{dock\_sessions.handling\_minutes}$ (tất cả phiên `DEPARTED` thuộc `shipment_id`).
* $\text{trip\_compliance\_minutes} = \text{shipments.total\_waiting\_minutes} + \text{shipments.total\_handling\_minutes}$.

#### F. Ngưỡng Cảnh báo & Tuân thủ MLIT (60 phút / 120 phút)

| Ngưỡng | Phạm vi áp dụng | Điều kiện kích hoạt | Hành động của hệ thống |
| :--- | :--- | :--- | :--- |
| **≤ 60 phút / lần ghé** *(Mục tiêu mỗi điểm giao nhận)* | 1 `dock_sessions` | `waiting_minutes + handling_minutes > 60` | **Trong TX:** Đặt `dock_sessions.is_stop_threshold_exceeded = true`; tạo `logistics_exceptions` (`WAITING_THRESHOLD_60M`, `severity = WARNING`); cập nhật `shipments.compliance_flag = WARNING_STOP_60M` (nếu hiện tại là `NORMAL`). **AFTER_COMMIT:** Ghi & gửi `notification_logs`. |
| **≤ 120 phút / chuyến** *(Giới hạn tuân thủ 1 vận trình — `1運行`)* | Toàn bộ `shipments` (cộng dồn 1 hoặc nhiều chặng) | `total_waiting_minutes + total_handling_minutes > 120` | **Trong TX:** Tạo `logistics_exceptions` (`TRIP_THRESHOLD_120M`, `severity = CRITICAL`); cập nhật `shipments.compliance_flag = EXCEEDED_TRIP_120M`. **AFTER_COMMIT:** Ghi & gửi `notification_logs` tới `WAREHOUSE_OPERATOR` & `SHIPPER_DISPATCHER`. |

> **Lưu ý tuân thủ sự thật pháp lý (theo [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md) mục 3):**  
> Ngưỡng **120 phút** theo Phương châm cơ bản của MLIT là tổng `(荷待ち + 荷役)` của **1 chuyến (`1運行`)**, với mục tiêu **≤ 60 phút** cho mỗi lần giao nhận. Chế tài pháp lý thực tế đi theo lộ trình nấc thang (*Khuyến nghị `勧告` → Công bố tên doanh nghiệp → Lệnh khắc phục `命令` → Xử phạt*), **KHÔNG** có cơ chế phạt tiền tự động tức thì; hệ thống BerthTrack chỉ ghi nhận, cảnh báo sớm và xuất dữ liệu báo cáo tuân thủ.

---

### 3.3. `BR-03`: Phát hiện Trễ ETA (`ETA Delay Detection`), Dời lịch & No-Show

1. **Cập nhật GPS (`T1`) & Phát hiện Trễ ETA:**
   * **Tần suất GPS Simulator (MVP):** Phát tín hiệu định kỳ **10–30 giây/tick** (`source = GPS_SIMULATOR` hoặc `DRIVER_WEB`).
   * **Tách ghi vị trí mới nhất (`leg_live_tracking`):** Mỗi tick GPS được ghi lịch sử vào `gps_telemetry_logs` và upsert vị trí/ETA mới nhất vào bảng **`leg_live_tracking`** (`leg_id`, `last_latitude`, `last_longitude`, `last_recorded_at`, `current_eta_at`, `updated_at` — **không `@Version`**, chỉ nhận bản ghi có `recorded_at >= last_recorded_at`). Nhờ đó, luồng GPS không bao giờ làm tăng `shipment_legs.version`.
   * **Đánh giá trễ ETA (chỉ áp dụng khi chặng đang `IN_TRANSIT` hoặc `DELAYED`):**
     * Lấy `berth_reservations` đang `BOOKED` với `operation_type = UNLOADING` (tại `destination_warehouse_id`) của chặng và `berth_time_slots` tương ứng.
     * Tính độ lệch: $\Delta_{\text{delay}} = \text{leg\_live\_tracking.current\_eta\_at} - \text{berth\_time\_slots.start\_at}$.
     * **Điều kiện trễ:** Nếu $\Delta_{\text{delay}} > \text{warehouses.eta\_delay\_threshold\_minutes}$ (mặc định `15` phút):
       * Nếu chặng đang `IN_TRANSIT` → chuyển `shipment_legs.status = DELAYED`.
       * Xác định mức độ nghiêm trọng: `WARNING` nếu `leg_live_tracking.current_eta_at <= berth_time_slots.end_at`; `CRITICAL` nếu `leg_live_tracking.current_eta_at > berth_time_slots.end_at` (nguy cơ lỡ hoàn toàn khung giờ).
       * **Tính lũy đẳng (Idempotency):** Nếu đã tồn tại `logistics_exceptions` loại `ETA_DELAY` ở trạng thái `OPEN` cho `leg_id` này, chỉ cập nhật `severity` (nếu tăng từ `WARNING` lên `CRITICAL`) và nội dung mới nhất — **không tạo bản ghi trùng lặp**.
       * **Trong TX:** Ghi `journey_milestones` (`ETA_DELAY_DETECTED`) khi chuyển từ bình thường sang trễ. **AFTER_COMMIT:** Ghi & gửi `notification_logs` (`IN_APP`, `MOCK_EMAIL`).
2. **Quy tắc Dời lịch chủ động (Rescheduling):**
   * Sau khi nhận cảnh báo `ETA_DELAY`, `WAREHOUSE_OPERATOR` (hoặc Dispatcher nếu còn trước cutoff) chọn slot trống mới và gọi `RescheduleSlot` (tuân theo **Mục 2.3 (`BerthReservation`)**, khóa 2 slot theo `id ASC` của `BR-01`, và `UPDATE -> flush() -> INSERT` của `L6`).
   * Cập nhật `shipment_legs.planned_arrival_at = new_slot.start_at`.
   * Nếu `leg_live_tracking.current_eta_at == NULL` (chế độ thủ công không bật GPS) HOẶC `leg_live_tracking.current_eta_at <= new_slot.start_at + eta_delay_threshold_minutes` → tự động chuyển `logistics_exceptions` (`ETA_DELAY`) sang `RESOLVED` và khôi phục `shipment_legs.status` từ `DELAYED` về `IN_TRANSIT`.
3. **Quy tắc Không đến (`No-Show` — `L3`):**
   * **Ràng buộc cấu hình:** `warehouses.noshow_grace_minutes` bắt buộc **nhỏ hơn** độ dài khung giờ (`duration(berth_time_slots.start_at, end_at)`) — kiểm tra tại tầng Service khi tạo slot hoặc cập nhật cấu hình kho (không thể viết DB `CHECK` constraint chéo bảng). Giá trị mặc định: `noshow_grace_minutes = 30` phút.
   * **Điều kiện xác định No-Show:** Chưa có `dock_sessions` cho `berth_reservations` đang `BOOKED` VÀ:
     $$\text{now\_utc} > \text{berth\_time\_slots.start\_at} + \text{warehouses.noshow\_grace\_minutes}$$
   * **Thực thi:** Tác vụ nền (`@Scheduled` đơn node ở MVP, xử lý **mỗi reservation trong 1 transaction riêng**, idempotent) hoặc `WAREHOUSE_OPERATOR` xác nhận thủ công:
     * **Trong TX:** Chuyển `berth_reservations.status` từ `BOOKED` → `NO_SHOW`; khóa `PESSIMISTIC_WRITE` slot và giảm `reserved_count -= 1` (chỉ mở lại `OPEN` nếu đang `FULL` và `now_utc < end_at`); tạo `logistics_exceptions` (`NO_SHOW`, `CRITICAL`); chuyển `shipments.status = EXCEPTION`; với `operation_type == UNLOADING`, chuyển/giữ `shipment_legs.status = DELAYED`.
     * **AFTER_COMMIT:** Ghi & gửi `notification_logs`.
   * **Phục hồi sau No-Show:** `WAREHOUSE_OPERATOR` hoặc `ADMIN` đặt một `berth_reservations` mới (`BOOKED`) ở khung giờ tiếp theo (hợp lệ vì phiếu cũ đã ở `NO_SHOW`, không còn chiếm partial unique index `WHERE status = 'BOOKED'`), sau đó resolve exception `NO_SHOW` để đưa `Shipment` về `IN_TRANSIT` và `ShipmentLeg` về `IN_TRANSIT` (hoặc check-in trực tiếp).

---

### 3.4. `BR-04`: Bảo mật & Quyền riêng tư cho Public Tracking Link (`Guest`) & Chứng từ ePOD (`T5`)

1. **Cơ chế Truy cập & Chống Dò quét (Anti-Enumeration):**
   * Đường dẫn công khai sử dụng `shipments.public_tracking_token` (sinh bằng CSPRNG — UUIDv4 hoặc 256-bit Base64URL, duy nhất toàn hệ thống và có thể thu hồi/xoay vòng độc lập), **TUYỆT ĐỐI KHÔNG** dùng khóa chính nội bộ `shipments.id` (UUID nội bộ của bản ghi).
   * Endpoint công khai chỉ cho phép phương thức **Read-Only (`GET`)**; mọi yêu cầu ghi/sửa trên endpoint công khai đều không tồn tại hoặc trả `405 Method Not Allowed`.
2. **Chính sách Lọc Dữ liệu (Whitelist & Field Masking):**
   * **Được phép hiển thị (Public Whitelist):**
     * `shipments.tracking_code`, `shipments.status`, `shipments.temperature_type`.
     * Danh sách `shipment_legs`: `sequence_no`, tên kho tổng quát/tỉnh-thành, `status`, `planned_arrival_at`, và `leg_live_tracking.current_eta_at`.
     * Danh sách `journey_milestones` **chỉ lấy bản ghi có `is_public_visible = true`** (ẩn các mốc xử lý nội bộ).
     * Tọa độ GPS gần nhất từ `leg_live_tracking` (`last_latitude`, `last_longitude`, `last_recorded_at`) phục vụ hiển thị bản đồ (kèm fallback rõ ràng trên Frontend khi chưa có dữ liệu GPS).
   * **Bắt buộc ẩn / che (Sensitive B2B & PII Blacklist):**
     * Thông tin cá nhân tài xế và nhân sự (họ tên thật, email, SĐT, `user_id`).
     * Biển số xe đầy đủ (nếu cần hiển thị cho mục đích đối chiếu thì bắt buộc mask, VD: `51C-***.00`).
     * Thông tin nội bộ tổ chức (`organizations.id`, chi tiết `logistics_exceptions` nội bộ, thông báo `notification_logs`).
     * Chứng từ giao nhận nội bộ (`epod_attachments.storage_key`, `epod_attachments.signer_name`) — chỉ hiển thị cờ boolean `epod_uploaded: true/false` hoặc mốc `EPOD_UPLOADED`, **TUYỆT ĐỐI KHÔNG** lộ đường dẫn lưu trữ hay ảnh chữ ký ra công khai.
3. **Quy tắc Tải Chứng từ ePOD Nội bộ (`T5`):**
   * Bảng `epod_attachments` chỉ lưu `storage_key` (đường dẫn tương đối trên local/object storage, không lưu URL công khai).
   * Việc tải ảnh/chứng từ ePOD chỉ được thực hiện qua API có xác thực **JWT** và kiểm tra quyền sở hữu `organization_id` (thuộc `Shipper`, `Carrier`, hoặc `Warehouse Operator` liên quan đến `Shipment`, hoặc `ADMIN`).

---

## 4. Ma trận Kiểm thử (`テストケースマトリクス` — `正常系` & `異常系`)

Ma trận dưới đây là đầu vào trực tiếp cho bộ kiểm thử JUnit 5 (Unit Test) và Spring Boot Test / Testcontainers (Integration Test).

| Mã TC | Phân loại | Nghiệp vụ | Kịch bản đầu vào (Input & Precondition) | Kết quả kỳ vọng (Expected Output / DB / HTTP) | Loại Test |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **TC-SM-01** | `正常系` | `Shipment` 1-leg MVP (`L1`) | Tạo `Shipment` (1 leg) → `PLANNED` → `DispatchLeg` (chặng `DISPATCHED`, `Shipment` vẫn `PLANNED`) → `StartTransit` (chặng & `Shipment` cùng sang `IN_TRANSIT`) → `ARRIVED` → `DOCK_PROCESSING` → `DEPARTED` + ePOD → `COMPLETED`. | Toàn bộ chuyển trạng thái thành công (`200`/`201`); `Shipment` chỉ đổi sang `IN_TRANSIT` tại `StartTransit`; cuối luồng `shipments.status = COMPLETED`. | Integration |
| **TC-SM-02** | `正常系` | `Shipment` Multi-leg (`L1`) | Tạo `Shipment` 2 chặng (`sequence_no=1, 2`). Chặng 1 `COMPLETED` (`Shipment` ở `AT_WAREHOUSE`), `DispatchLeg` chặng 2 (`Shipment` vẫn `AT_WAREHOUSE`), sau đó chặng 2 `StartTransit`. | `Shipment` chỉ chuyển `AT_WAREHOUSE` → `IN_TRANSIT` khi chặng 2 `StartTransit`, và chỉ `COMPLETED` khi chặng 2 hoàn tất. | Integration |
| **TC-SM-03** | `異常系` | Multi-leg & Origin Loading Guard (`L1`) | (a) Chặng 1 đang `IN_TRANSIT`, gọi `DispatchLeg` chặng 2; (b) Chặng 1 có booking `LOADING` tại kho đi chưa `DEPARTED`, gọi `StartTransit`. | Cả 2 kịch bản đều bị từ chối **`422 Unprocessable Entity`** (`PREREQUISITE_NOT_MET`). | Unit |
| **TC-SM-04** | `異常系` | `DockSession` Skip Step | `dock_sessions.status = ARRIVED`, gọi API `StartLoading` (nhảy qua `CALLED` và `DOCKED`). | Từ chối **`409 Conflict`** (`INVALID_STATE_TRANSITION`); không ghi `loading_started_at`. | Unit / Integration |
| **TC-SM-05** | `異常系` | `DockSession` Rollback / Terminal | `dock_sessions.status = DEPARTED` (hoặc `berth_reservations.status = CANCELLED`), gửi yêu cầu cập nhật trạng thái. | Từ chối **`409 Conflict`** (`INVALID_STATE_TRANSITION`); dữ liệu DB không đổi. | Unit |
| **TC-SM-06** | `異常系` | Timestamp Monotonicity | `dock_sessions` có `called_at = 10:15:00Z`, gửi sự kiện `ConfirmDocked` với `docked_at = 10:10:00Z`. | Từ chối **`422 Unprocessable Entity`** (`TIMESTAMP_ORDER_INVALID`). | Unit |
| **TC-SM-07** | `異常系` | `ForceCancel` While Active `DockSession` (`L2`) | `Shipment` có `dock_sessions` chưa hoàn tất (`status != DEPARTED`, VD: `ARRIVED`, `CALLED`, hoặc `LOADING_STARTED`); `ADMIN` gọi `ForceCancel`. | Từ chối **`409 Conflict`** (`INVALID_STATE_TRANSITION`) để không để treo phiên trong hàng đợi gọi xe hoặc kẹt cửa kho; yêu cầu hoàn tất `DEPARTED` trước. | Unit / Integration |
| **TC-BK-01** | `正常系` | Slot Booking & Capacity | Slot `OPEN` (`capacity=2, reserved_count=1`), xe `TRUCK_4T` hàng `CHILLED` đặt cửa `CHILLED` (`max_vehicle_type=TRUCK_10T`) trước cutoff 90 phút. | Trả **`201 Created`**; `berth_reservations.status = BOOKED`; `reserved_count` tăng lên `2` và `berth_time_slots.status` đổi thành `FULL`. | Integration |
| **TC-BK-02** | `異常系` | Double-Booking Race Condition | Slot có `capacity=1, reserved_count=0`. Bắn 2 request đồng thời (2 thread song song) đặt cùng slot cho 2 chặng khác nhau. | Đúng **1 request** thành công (`201 Created`), **1 request** bị chặn **`409 Conflict`** (`SLOT_CAPACITY_EXCEEDED`); DB có `reserved_count = 1`. | Integration (Concurrency) |
| **TC-BK-03** | `異常系` | Duplicate Active Booking | Chặng `leg_id=00000000-0000-4000-8000-000000000010` đã có booking `BOOKED` cho `UNLOADING`; gửi thêm request đặt slot khác cho cùng `(leg_id, UNLOADING)`. | Từ chối **`409 Conflict`** (`DUPLICATE_ACTIVE_BOOKING`); `reserved_count` slot mới không tăng. | Integration |
| **TC-BK-04** | `異常系` | Booking Cutoff Violation | `warehouse.booking_cutoff_minutes = 60`, `slot.start_at = 10:00Z`, `SHIPPER_DISPATCHER` đặt lịch lúc `09:15Z` (còn 45 phút). | Từ chối **`422 Unprocessable Entity`** (`BOOKING_CUTOFF_PASSED`). | Unit |
| **TC-BK-05** | `異常系` | Berth Incompatibility | Hàng `FROZEN` trên xe `TRAILER` (hoặc `total_weight_kg > max_weight_kg`) đặt vào cửa `AMBIENT` (`max_vehicle_type = TRUCK_4T`). | Từ chối **`422 Unprocessable Entity`** (`BERTH_INCOMPATIBLE`). | Unit |
| **TC-BK-06** | `正常系` | Atomic Reschedule, Flush Order & Deadlock Safety (`L6`) | Dời lịch từ `slot_A` (`FULL`) sang `slot_B` (`OPEN`), đồng thời 1 thread khác dời ngược từ `slot_B` sang `slot_A`. | Không Deadlock (khóa `id ASC`), không lỗi Partial Unique Index (nhờ `UPDATE -> flush() -> INSERT`); phiếu cũ `RESCHEDULED`, phiếu mới `BOOKED` có `rescheduled_from_id`; `reserved_count` 2 slot khớp tuyệt đối. | Integration (Concurrency) |
| **TC-BK-07** | `異常系` | Physical Berth Occupancy (`L5`) | Cửa `berth_id=B01` đang có `dock_sessions` #1 ở `DOCKED`; gọi `ConfirmDocked` cho `dock_sessions` #2 vào cùng `B01`. | Từ chối **`409 Conflict`** (`BERTH_PHYSICALLY_OCCUPIED` / `uq_active_physical_berth_occupancy`). | Integration |
| **TC-KPI-01** | `正常系` | Early Arrival Waiting Formula (`L4`) | Slot `10:00–11:00Z`. Xe đến sớm `arrived_at=09:30Z`, `loading_started_at=10:25Z`, `loading_ended_at=11:05Z`, `departed_at=11:15Z`. | `waiting_minutes = 25` (tính từ `10:00Z`), `handling_minutes = 40`, `total_stay_minutes = 105`, `is_stop_threshold_exceeded = true` (65 > 60p), tạo `WAITING_THRESHOLD_60M` (`WARNING`). | Unit |
| **TC-KPI-02** | `正常系` | Early Loading Edge Case | Slot `10:00–11:00Z`. Xe đến sớm `09:30Z`, kho cho vào bốc sớm `loading_started_at=09:45Z`, `loading_ended_at=10:15Z`, `departed_at=10:20Z`. | `waiting_minutes = 0` (không âm), `handling_minutes = 30`, `total_stay_minutes = 50`, `is_stop_threshold_exceeded = false`. | Unit |
| **TC-KPI-03** | `正常系` | Multi-leg 120m Compliance | Chuyến 2 chặng: Chặng 1 (`waiting=25, handling=30` → 55p ≤ 60p), Chặng 2 (`waiting=35, handling=40` → 75p > 60p). Tổng chuyến = 130p > 120p. | Chặng 1 bình thường; Chặng 2 sinh `WAITING_THRESHOLD_60M`; `Shipment` có `total_waiting_minutes=60`, `total_handling_minutes=70`, `compliance_flag=EXCEEDED_TRIP_120M`, sinh `TRIP_THRESHOLD_120M` (`CRITICAL`). | Integration |
| **TC-ETA-01** | `正常系` | ETA Delay, `leg_live_tracking` & Idempotency (`T1`) | Slot `10:00–11:00Z`, ngưỡng trễ `15p`. Gửi 2 tick GPS liên tiếp có `calculated_eta_at = 10:25Z` và `10:30Z`. | `leg_live_tracking.current_eta_at` cập nhật mà **không tăng `shipment_legs.version`**; chặng chuyển `DELAYED`; chỉ tạo **duy nhất 1** `logistics_exceptions` (`ETA_DELAY`, `OPEN`, `WARNING`). | Integration |
| **TC-ETA-02** | `正常系` | No-Show, Leg Delayed & Slot Release (`L3`) | Slot `10:00–11:00Z` (`FULL`), `noshow_grace_minutes=30`. Tại `10:35Z` (`< end_at`) xe chưa `ARRIVED`, chạy Job No-Show. | `berth_reservations.status = NO_SHOW`; `reserved_count` giảm 1 và mở lại `OPEN`; `shipments.status = EXCEPTION`; `shipment_legs.status = DELAYED`; tạo exception `NO_SHOW` (`CRITICAL`). | Integration |
| **TC-ETA-03** | `異常系` | Check-in After No-Show | Reservation đã chuyển `NO_SHOW`, tài xế cố bấm Check-in vào reservation cũ. | Từ chối **`409 Conflict`** (`INVALID_STATE_TRANSITION`); yêu cầu đặt lịch slot mới. | Unit |
| **TC-SEC-01** | `正常系` | Public Tracking Whitelist & `storage_key` (`T5`) | `Guest` gọi `GET /api/v1/public/tracking/{valid_token}` không kèm JWT. | Trả **`200 OK`** với `tracking_code`, `status`, các mốc `is_public_visible=true`, vị trí/ETA từ `leg_live_tracking`; **không chứa** email/SĐT tài xế, `epod_attachments.storage_key`, `signer_name`, hay `logistics_exceptions` nội bộ. | Integration |
| **TC-SEC-02** | `異常系` | Public Tracking Invalid Token / Internal UUID | `Guest` gọi bằng khóa chính nội bộ `shipments.id` (UUID nội bộ) hoặc token sai. | Trả **`404 Not Found`** (`RESOURCE_NOT_FOUND`), không lộ thông tin tồn tại của bản ghi. | Integration |

---

## 5. Truy vết Nguồn (Source Traceability)

Để đảm bảo minh bạch tuyệt đối giữa **quy định/tài liệu bên ngoài** và **quyết định thiết kế nội bộ của dự án**, mục này tách bạch rõ 2 nhóm nguồn:

### 5.1. Quy tắc đối chiếu từ Nguồn chính thống (External Authoritative Sources & Repo Baseline)

| Quy tắc / Bối cảnh nghiệp vụ | Nguồn nội bộ trong Repo | Nguồn chính thống bên ngoài (URL) |
| :--- | :--- | :--- |
| Phạm vi hệ thống, 4 vai trò người dùng, lõi `Shipment -> Legs -> Milestones`, In-Scope/Out-of-Scope | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md#L34-L78) | — |
| Giới hạn làm thêm 960h/năm & thời gian ràng buộc `拘束時間` (bối cảnh Vấn đề Logistics 2024) | [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md#L10) | MHLW — *改善基準告示*: https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/koyou_roudou/roudoukijun/jikan/kaizen/index.html |
| Mục tiêu `荷待ち + 荷役` ≤ 60 phút / lần ghé, ≤ 120 phút / chuyến (`1運行`), lộ trình 2025–2026 & chế tài theo nấc (`勧告` → `公表` → `命令` → xử phạt, không phạt tiền tức thì) | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md#L30), [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md#L11-L12) | MLIT — *改正物流効率化法 Portal*: https://www.revised-logistics-act-portal.mlit.go.jp/ & https://www.mlit.go.jp/seisakutokatsu/freight/ryutsu03_hh_00097.html |
| Nguyên tắc đo `荷待ち時間` khi xe đến sớm (`早着`: mốc khởi điểm `起点` là giờ bắt đầu khung chỉ định) & nguyên tắc đến muộn do lỗi nhà xe (`遅着`: không tính vào `荷待ち` của chủ hàng) | `BR-02` (Mục 3.2.C) | MLIT — *Hướng dẫn đo lường thời gian chờ trên Cổng Luật Cải thiện Lưu thông Hàng hóa*: https://www.revised-logistics-act-portal.mlit.go.jp/ |
| Bắt buộc tách 6 mốc timestamp tại bến kho (vì thuần GPS/Geofence chỉ đo được `滞在時間`) & liên kết lịch bến với ETA | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md#L38-L39), [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md#L13-L14) | Hacobu — *MOVO Berth*: https://hacobu.jp/movo-berth & *MOVO Fleet*: https://hacobu.jp/movo-fleet |
| Kỷ luật an toàn thông tin (0 secret, 0 PII thật, dữ liệu giả lập) & tiêu chuẩn kiểm thử `正常系`/`異常系` | [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md#L56-L108) | — |

### 5.2. Thiết kế & Giả định Tự đặt cho Dự án BerthTrack B2B (Project-Specific Design Decisions)

Các hạng mục dưới đây là **quyết định thiết kế kỹ thuật & tham số mặc định tự đặt** cho dự án 12 tuần (KHÔNG phải điều khoản luật MLIT/MHLW hay đặc tả công khai của Hacobu):

* **Mô hình dữ liệu & Schema 15 bảng:** Tách bảng `leg_live_tracking` (không `@Version`), cấu trúc 15 bảng đồng bộ với [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md), toàn bộ PK dùng `UUID`, không `@ManyToOne` xuyên module.
* **Tham số mặc định nghiệp vụ:** `booking_cutoff_minutes = 60`, `noshow_grace_minutes = 30`, `eta_delay_threshold_minutes = 15`, tần suất GPS Simulator MVP `10–30 giây/tick`, quy tắc làm tròn phút `ROUND_HALF_UP`.
* **Giới hạn MVP có chủ đích cho `遅着` (`L4`):** Đo thô từ `arrived_at` khi đến muộn (chưa thêm cột phân loại lỗi nhà xe ở v1.1).
* **Tên Enum, State Machine & Error Contract:** Toàn bộ tên trạng thái (`DRAFT`..`CANCELLED`, `BOOKED`..`COMPLETED`, `ARRIVED`..`DEPARTED`), quy tắc khép kín hủy (`L2`), mã lỗi HTTP (`409` / `422` / `BERTH_PHYSICALLY_OCCUPIED`, `SLOT_CAPACITY_EXCEEDED`, ...).
* **Cơ chế Kỹ thuật Spring Boot / PostgreSQL:** Phòng thủ khóa 3 lớp (`PESSIMISTIC_WRITE` cho `berth_time_slots`, `@Version` + `If-Match` cho các aggregate chính, Partial Unique Index), thứ tự `UPDATE -> flush() -> INSERT` khi Reschedule (`L6`), khóa `id ASC` chống Deadlock, `@TransactionalEventListener(AFTER_COMMIT)` cho `notification_logs` (`T2`), CSPRNG `public_tracking_token` và `epod_attachments.storage_key` bảo vệ bằng JWT + `organization_id` (`T5`).
