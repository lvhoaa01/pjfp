# 04 — REST API Specification: BerthTrack B2B

> **Tài liệu Đặc tả Giao diện Bên ngoài (External Interface Design / `外部インターフェース設計`)** cho dự án **BerthTrack B2B**.  
> Đây là hợp đồng giao tiếp duy nhất giữa **Backend Java (Spring Boot — Modular Monolith)** và **Frontend SPA (React + TypeScript)**.  
> Đồng bộ 100% thực thể, cột, enum, quy tắc khóa và mã lỗi với [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md) *(Reviewed v1.1 — 15 bảng)* và [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) *(Reviewed v1.1 — `L1`–`L6`, `T1`–`T5`)*.

| Thuộc tính | Thông tin |
| :--- | :--- |
| **Dự án** | **BerthTrack B2B** — Quản lý Hành trình Xe tải (`動態管理`) & Đặt lịch Bến kho (`バース予約`) |
| **Chuẩn API** | RESTful JSON over HTTPS · OpenAPI 3.1 (`springdoc-openapi` bật trên môi trường dev) |
| **Base Path** | `/api/v1` |
| **Xác thực** | JWT Bearer Token (`Authorization: Bearer <token>`), ngoại trừ `POST /auth/login` và `GET /public/tracking/{publicTrackingToken}` |
| **Tài liệu phụ thuộc** | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md) · [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md) · [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) · [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) |
| **Trạng thái** | **Reviewed v1.1** — Đã hoàn tất 9 bản vá bảo mật, logic guard, concurrency và đồng bộ toàn diện với `02` & `03` (v1.1) |

---

## 1. Quy ước Chung & Hợp đồng Giao tiếp (API Conventions)

### 1.1. Định dạng Dữ liệu, Múi giờ & DTO
* **Naming Convention:** JSON payload sử dụng **`camelCase`** (ánh xạ 1-1 với `snake_case` của PostgreSQL trong [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md)); giá trị enum giữ nguyên chữ hoa **`UPPER_SNAKE_CASE`**.
* **Cấm trả JPA Entity trực tiếp ([AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 5.1):** Mọi endpoint bắt buộc dùng Request/Response DTO tường minh và kiểm tra đầu vào bằng Jakarta Bean Validation (`@Valid`).
* **Thời gian & Múi giờ:**
  * 100% trường thời điểm gửi/nhận qua JSON sử dụng chuẩn **UTC ISO-8601** (VD: `"2026-04-01T01:00:00Z"` — ánh xạ `java.time.Instant`).
  * Các response gắn với kho bãi trả kèm `warehouseTimezone` (VD: `"Asia/Tokyo"`) để Frontend quy đổi hiển thị nhất quán.
  * Trường ngày lịch bến kho `slotDate` dùng định dạng `YYYY-MM-DD` tính theo `warehouses.timezone`.
* **Media Types:** Mặc định `application/json`; riêng upload ePOD dùng `multipart/form-data`; download ePOD trả binary stream đúng `contentType`; xuất báo cáo trả `text/csv; charset=UTF-8` (có UTF-8 BOM để hiển thị đúng tiếng Nhật/tiếng Việt trên Excel).
* **Server-Derived Fields (`T3`):** Client **KHÔNG** truyền các trường suy dẫn từ thực thể cha (VD: `BookSlot` chỉ gửi `legId`, `timeSlotId`, `operationType` — server tự suy dẫn `warehouseId`, `berthId` từ `timeSlotId`; upload ePOD tự suy dẫn `shipmentId` từ `legId`). Mọi trường suy dẫn dư thừa nếu client cố gửi sẽ bị bỏ qua hoặc từ chối.

### 1.2. Phân quyền (RBAC) & Cô lập Tổ chức (Organization Scoping)
* **5 Vai trò nội bộ (`users.role`):** `ADMIN`, `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `DRIVER`.
* **Khách công khai (`PUBLIC` / `Guest`):** Không dùng JWT, chỉ truy cập duy nhất `GET /api/v1/public/tracking/{publicTrackingToken}`.
* **Nguyên tắc Organization Scoping:** Ngoài `ADMIN`, mọi user chỉ được truy cập tài nguyên mà `user.organizationId` có liên quan hợp lệ:
  * `SHIPPER_DISPATCHER`: các `shipments` có `shipperOrgId == user.organizationId` (và các thực thể con liên quan). Khi tạo chuyến mới (`POST /api/v1/shipments`), `shipperOrgId` bắt buộc khớp `user.organizationId` (hoặc server tự điền từ JWT).
  * `CARRIER_DISPATCHER`: các `shipments` có `carrierOrgId == user.organizationId` (và các thực thể con liên quan), cùng danh sách người dùng nội bộ (`GET /api/v1/users`) thuộc `user.organizationId`. Khi tạo chuyến mới (`POST /api/v1/shipments`), `carrierOrgId` bắt buộc khớp `user.organizationId` (hoặc server tự điền từ JWT).
  * `WAREHOUSE_OPERATOR`: các `warehouses`, `berths`, `berth_time_slots`, `berth_reservations`, `dock_sessions` thuộc `warehouses.organizationId == user.organizationId`, cùng các `shipments`/`legs` có ghé kho của tổ chức mình.
  * `DRIVER`: chỉ các `shipment_legs` có `assignedDriverId == user.id` (và `berth_reservations`, `dock_sessions`, `epod_attachments` gắn với chặng đó).
  * `ADMIN`: có toàn quyền truy cập và là vai trò duy nhất được truyền tự do cả `shipperOrgId` lẫn `carrierOrgId` khi tạo chuyến hàng.
  * Vi phạm phạm vi tổ chức hoặc vai trò trả `403 ACCESS_DENIED` (riêng endpoint công khai trả `404 RESOURCE_NOT_FOUND` nếu token không hợp lệ để tránh lộ sự tồn tại bản ghi).

### 1.3. Hợp đồng Khóa Lạc quan (`Optimistic Locking — T4`)
* Mọi Response DTO của `Shipment`, `ShipmentLeg`, `BerthReservation`, `DockSession`, và `BerthTimeSlot` đều trả trường `version` (`long`) và HTTP header `ETag: "<version>"`.
* Mọi endpoint **cập nhật hoặc chuyển trạng thái** đối với `shipments`, `shipment_legs`, `berth_reservations`, `dock_sessions` (và admin sửa `berth_time_slots`) **bắt buộc** client gửi kèm phiên bản hiện tại qua **trường `version` trong JSON request body** hoặc **HTTP header `If-Match: "<version>"`** (nếu gửi cả hai thì giá trị phải khớp nhau):
  * Thiếu cả `version` và `If-Match` → `400 VALIDATION_ERROR`.
  * `version` không khớp bản ghi hiện tại trong DB → `409 OPTIMISTIC_LOCK_CONFLICT`.
* **Ngoại lệ có chủ đích (`T1`):** Endpoint nhận tọa độ GPS (`POST /api/v1/legs/{legId}/telemetry`) chỉ ghi vào `gps_telemetry_logs` + `leg_live_tracking` (không `@Version`) nên **không yêu cầu `version`**.

### 1.4. Phân trang & Sắp xếp Chuẩn (`Pagination`)
Mọi endpoint danh sách hỗ trợ query params `?page=0&size=20&sort=createdAt,desc` (`size` tối đa `100`):
```json
{
  "items": [],
  "page": 0,
  "size": 20,
  "totalElements": 42,
  "totalPages": 3
}
```

### 1.5. Chuẩn Cấu trúc Lỗi (`Unified Error Contract`)
Đồng bộ tuyệt đối 12 mã lỗi nghiệp vụ tại [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md#L26-L39), bổ sung `401 UNAUTHORIZED`, `405 METHOD_NOT_ALLOWED` (khớp `BR-04`) và `500 INTERNAL_SERVER_ERROR`:

```json
{
  "timestamp": "2026-04-01T01:15:00Z",
  "status": 409,
  "errorCode": "SLOT_CAPACITY_EXCEEDED",
  "message": "Khung gio ben kho da dat suc chua toi da.",
  "path": "/api/v1/berth-reservations",
  "traceId": "req-01960a4b-mock",
  "fieldErrors": []
}
```

| HTTP Status | `errorCode` | Khi nào trả về |
| :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Thiếu trường bắt buộc, sai định dạng, thiếu `version`/`If-Match`, vi phạm `@Valid` (`fieldErrors` liệt kê từng trường). |
| `401` | `UNAUTHORIZED` | Thiếu JWT, token hết hạn hoặc chữ ký không hợp lệ. |
| `403` | `ACCESS_DENIED` | Sai vai trò RBAC hoặc truy cập tài nguyên ngoài `organizationId`. |
| `404` | `RESOURCE_NOT_FOUND` | Không tìm thấy tài nguyên hoặc `publicTrackingToken` không hợp lệ / truyền nhầm `shipments.id`. |
| `405` | `METHOD_NOT_ALLOWED` | Phương thức HTTP không được phép trên endpoint (VD: gọi `POST`/`PUT`/`PATCH`/`DELETE` vào endpoint công khai chỉ đọc `/api/v1/public/tracking/{publicTrackingToken}` theo `BR-04`). |
| `409` | `INVALID_STATE_TRANSITION` | Sai bảng `状態遷移表`, trạng thái terminal, đặt/dời slot khi `Shipment`/`Leg` ở trạng thái không hợp lệ, `CheckIn` sai trạng thái chặng, hoặc `ForceCancel` khi còn `dock_sessions.status != DEPARTED`. |
| `409` | `SLOT_CAPACITY_EXCEEDED` | Slot `FULL`/`CLOSED`, `reserved_count >= capacity` khi tranh chấp đồng thời, hoặc cố mở lại slot `CLOSED → OPEN` khi `reserved_count >= capacity`. |
| `409` | `DUPLICATE_ACTIVE_BOOKING` | Trùng booking `BOOKED` trên `(leg_id, operation_type)` hoặc trùng `dock_sessions` trên `reservation_id`. |
| `409` | `BERTH_PHYSICALLY_OCCUPIED` | Cửa bến vật lý đang có xe khác ở `DOCKED`/`LOADING_STARTED`/`LOADING_ENDED`. |
| `409` | `OPTIMISTIC_LOCK_CONFLICT` | Sai lệch `version` / `If-Match`. |
| `422` | `BOOKING_CUTOFF_PASSED` | Thao tác đặt/dời/hủy vượt quá `booking_cutoff_minutes`. |
| `422` | `BERTH_INCOMPATIBLE` | Không tương thích kho theo chiều `operationType` (`timeSlot.warehouseId` không khớp `leg.originWarehouseId` khi `LOADING` hoặc `leg.destinationWarehouseId` khi `UNLOADING`), hoặc không tương thích nhiệt độ (`temperatureType`), cỡ xe (`vehicleType`), tải trọng (`totalWeightKg > maxWeightKg`). |
| `422` | `TIMESTAMP_ORDER_INVALID` | Mốc thời gian mới nhỏ hơn mốc liền trước trong chuỗi 6 mốc `dock_sessions`, hoặc cấu hình `noshowGraceMinutes >= slotDuration`. |
| `422` | `PREREQUISITE_NOT_MET` | Chặng trước chưa `COMPLETED`, `LOADING` tại kho đi chưa `DEPARTED`, thiếu ePOD chặng cuối, hoặc còn ngoại lệ `CRITICAL` chưa đóng. |
| `500` | `INTERNAL_SERVER_ERROR` | Lỗi hệ thống không mong muốn (không lộ stack trace ra client). |

---

## 2. Danh mục Endpoint theo Module (Endpoint Catalog)

> **Phân kỳ triển khai (12 tuần):** Nhãn **`P2`** làm ở Phase 2 (Tuần 3–6, MVP 1 chặng end-to-end); nhãn **`P3`** làm ở Phase 3 (Tuần 7–9, đa chặng & ngoại lệ); nhãn **`P4`** làm ở Phase 4 (Tuần 10–12, Control Tower & Reporting).

### 2.1. Module `shared` — Xác thực & Danh mục Tổ chức / Kho bãi

| Method | Path | Quyền truy cập | Phase | Mô tả & Quy tắc chính |
| :--- | :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/auth/login` | `PUBLIC` | `P2` | Đăng nhập bằng email/password mock → trả `accessToken` (JWT, TTL cố định **12 giờ** / `expiresInSeconds: 43200`), thông tin user (`id`, `role`, `organizationId`). *(MVP chỉ dùng JWT Access Token, không triển khai Refresh Token — đơn giản hóa có chủ đích cho phạm vi 12 tuần.)* |
| `GET` | `/api/v1/auth/me` | Authenticated | `P2` | Trả thông tin hồ sơ người dùng hiện tại, tổ chức và `timezone` mặc định. |
| `GET` | `/api/v1/organizations` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | Danh sách tổ chức B2B đang hoạt động (`isActive=true`) dạng DTO tối giản (`id`, `code`, `name`, `orgType`) phục vụ dropdown chọn đối tác (`shipperOrgId` / `carrierOrgId`) khi tạo chuyến `POST /api/v1/shipments`. Hỗ trợ lọc `orgType` (`SHIPPER`, `CARRIER`, `WAREHOUSE_OPERATOR`). |
| `GET` | `/api/v1/users` | `CARRIER_DISPATCHER`, `ADMIN` | `P2` | Danh sách người dùng tối giản (`id`, `fullName`, `role`, `organizationId`, `isActive` — tuyệt đối **không** trả `passwordHash`) để nạp dropdown chọn tài xế cho `POST /api/v1/legs/{legId}/dispatch`. Hỗ trợ lọc `role` (VD: `role=DRIVER`), `isActive=true`; tự động cô lập theo `user.organizationId` của người gọi (riêng `ADMIN` được lọc theo `organizationId` tùy chọn). |
| `GET` | `/api/v1/warehouses` | Authenticated | `P2` | Danh sách kho đang hoạt động (`isActive=true`) kèm tọa độ & ngưỡng cấu hình (`bookingCutoffMinutes`, `noshowGraceMinutes`, `etaDelayThresholdMinutes`). *(Dữ liệu seed Flyway ở P2.)* |
| `PATCH` | `/api/v1/warehouses/{warehouseId}/settings` | `WAREHOUSE_OPERATOR`, `ADMIN` | `P3` | Cập nhật ngưỡng `bookingCutoffMinutes`, `noshowGraceMinutes`, `etaDelayThresholdMinutes`. Kiểm tra `noshowGraceMinutes < min(activeSlotDuration)` qua SPI `WarehouseSettingsValidator` (triển khai ở `berth`) → `422 TIMESTAMP_ORDER_INVALID` nếu vi phạm (`L3`). |

### 2.2. Module `journey` (`動態管理`) — Chuyến hàng, Chặng, GPS, ePOD & Public Tracking

| Method | Path | Quyền truy cập | Phase | Mô tả & Quy tắc chính |
| :--- | :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/shipments` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN` | `P2` | Tạo `Shipment` (`DRAFT`) kèm `1..N` chặng `shipment_legs` (`sequenceNo` liên tục từ `1`). **Chống IDOR Organization Scoping:** nếu là `SHIPPER_DISPATCHER` thì `shipperOrgId` bắt buộc khớp `user.organizationId` (hoặc server tự điền từ JWT); nếu là `CARRIER_DISPATCHER` thì `carrierOrgId` bắt buộc khớp `user.organizationId` (hoặc server tự điền từ JWT); chỉ `ADMIN` được truyền tự do cả hai (vi phạm → `403 ACCESS_DENIED`). Sinh `trackingCode` & `publicTrackingToken` (CSPRNG). Trả `201 Created`. |
| `GET` | `/api/v1/shipments` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | Danh sách chuyến (phân trang, Organization Scoping). Lọc: `status`, `complianceFlag`, `trackingCode`, `from`, `to`. |
| `GET` | `/api/v1/shipments/{shipmentId}` | Authenticated (có quyền với chuyến) | `P2` | Chi tiết chuyến hàng, danh sách `legs` (kèm `liveTracking` từ `leg_live_tracking`), `totalWaitingMinutes`, `totalHandlingMinutes`, `complianceFlag`, `version`. |
| `POST` | `/api/v1/shipments/{shipmentId}/confirm` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN` | `P2` | Chuyển `DRAFT → PLANNED` (yêu cầu `version`). Khóa cấu trúc danh sách chặng cơ bản để bắt đầu đặt slot. |
| `POST` | `/api/v1/shipments/{shipmentId}/cancel` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN` | `P2` | Hủy chuyến trước khi xuất phát (`DRAFT`/`PLANNED → CANCELLED`, yêu cầu `version` + `cancelReason`). Cascade hủy toàn bộ chặng & booking `BOOKED`. |
| `POST` | `/api/v1/shipments/{shipmentId}/force-cancel` | `ADMIN` | `P3` | Hủy cưỡng bức từ `IN_TRANSIT`/`AT_WAREHOUSE`/`EXCEPTION` (yêu cầu `version` + `cancelReason`). Chặn `409 INVALID_STATE_TRANSITION` nếu bất kỳ `dock_sessions` nào của chuyến có `status != DEPARTED` (`L2`). |
| `GET` | `/api/v1/shipments/{shipmentId}/milestones` | Authenticated (có quyền với chuyến) | `P2` | Trả danh sách `journey_milestones` tăng dần theo `occurredAt` (đầy đủ cả mốc nội bộ và mốc công khai). |
| `GET` | `/api/v1/driver/legs` | `DRIVER` | `P2` | Danh sách chặng được gán cho tài xế đang đăng nhập (lọc theo `status`, mặc định các chặng đang mở). |
| `POST` | `/api/v1/legs/{legId}/dispatch` | `CARRIER_DISPATCHER`, `ADMIN` | `P2` | `PENDING → DISPATCHED` (yêu cầu `version`, `assignedDriverId`, `vehiclePlate`). Kiểm tra chặng `k-1 == COMPLETED` (nếu `k > 1`) và booking `UNLOADING`. **Không** đổi `shipments.status` (`L1`). |
| `PATCH` | `/api/v1/legs/{legId}/assignment` | `CARRIER_DISPATCHER`, `ADMIN` | `P3` | Đổi phân công `assignedDriverId` / `vehiclePlate` (yêu cầu `version` và `reason`) để phục hồi chặng khi `Shipment` ở `EXCEPTION` hoặc cần thay xe/tài xế trước khi đến kho (khớp [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md#L97) & [L113](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md#L113)). Chỉ cho phép khi `leg.status` thuộc `DISPATCHED`/`IN_TRANSIT`/`DELAYED` (từ chối `409 INVALID_STATE_TRANSITION` nếu đã `ARRIVED`/`DOCK_PROCESSING`/`COMPLETED`/`CANCELLED`). `assignedDriverId` phải là `DRIVER` đang hoạt động thuộc cùng `carrierOrgId` (`403 ACCESS_DENIED` / `422 PREREQUISITE_NOT_MET`). |
| `POST` | `/api/v1/legs/{legId}/start-transit` | `DRIVER`, `ADMIN` | `P2` | `DISPATCHED → IN_TRANSIT` (yêu cầu `version`, tọa độ khởi hành tùy chọn). Nếu có booking `LOADING` tại kho đi, kiểm tra `dock_sessions` của `LOADING` đã `DEPARTED` (`422 PREREQUISITE_NOT_MET`). Đồng bộ `shipments.status = IN_TRANSIT` (`L1`). |
| `POST` | `/api/v1/legs/{legId}/telemetry` | `DRIVER`, `ADMIN` *(gồm GPS Simulator)* | `P2` | Tiếp nhận tọa độ GPS (`10–30s/tick`). Ghi `gps_telemetry_logs` + upsert `leg_live_tracking` (guard `recordedAt >= lastRecordedAt`, **không tăng `shipment_legs.version` — `T1`**). Nếu chặng `IN_TRANSIT`/`DELAYED`, tự động đánh giá `BR-03` (`ETA_DELAY`). Luôn trả **`200 OK`**. |
| `GET` | `/api/v1/legs/{legId}/telemetry` | Authenticated (có quyền với chuyến) | `P2` | Lấy danh sách điểm GPS của chặng (tham số `since`, `limit`, mặc định 200 điểm gần nhất) để vẽ lộ trình bản đồ. |
| `POST` | `/api/v1/legs/{legId}/complete` | `DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | `DOCK_PROCESSING → COMPLETED` (yêu cầu `version`). Kiểm tra `dock_sessions.status == DEPARTED`; nếu `sequenceNo == N` yêu cầu có ít nhất 1 `epod_attachments` (hoặc cờ miễn ePOD bởi `ADMIN`). Tự động chốt `shipments.status = COMPLETED` khi xong chặng cuối. |
| `POST` | `/api/v1/legs/{legId}/epods` | `DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | Upload tệp ảnh/PDF chứng từ giao nhận (`multipart/form-data`: `file`, `signerName`, `signedAt`, `dockSessionId` tùy chọn). Giới hạn kích thước (≤ 10MB) & MIME (`image/jpeg`, `image/png`, `application/pdf`). Lưu `storage_key` nội bộ (`T5`), ghi milestone `EPOD_UPLOADED`. |
| `GET` | `/api/v1/legs/{legId}/epods` | Authenticated (có quyền với chuyến) | `P2` | Trả danh sách metadata chứng từ ePOD (`id`, `fileName`, `contentType`, `fileSizeBytes`, `signerName`, `signedAt`). Không lộ `storage_key` vật lý. |
| `GET` | `/api/v1/epods/{epodId}/download` | Authenticated (có quyền với chuyến) | `P2` | Tải tệp ePOD dạng stream nhị phân sau khi kiểm tra **JWT + `organizationId`** (`T5`). |
| `GET` | `/api/v1/public/tracking/{publicTrackingToken}` | `PUBLIC` (`Guest`) | `P2` | **Trang theo dõi công khai (Read-Only, `BR-04`).** Chỉ nhận `publicTrackingToken` (truyền UUID `shipments.id` trả `404`). Trả dữ liệu whitelist: `trackingCode`, `status`, chặng + `liveTracking`, mốc `isPublicVisible=true`, `epodUploaded` (boolean), mask `vehiclePlate`. Tuyệt đối không lộ PII, `storage_key`, `logistics_exceptions` nội bộ. |

### 2.3. Module `berth` (`バース予約`) — Cửa bến, Khung giờ, Đặt lịch & Vòng đời 6 mốc `DockSession`

> **Chính sách Toàn vẹn Mốc thời gian MLIT (Timestamp Integrity — áp dụng cho cả 6 endpoint `DockSession`):**  
> Trong vận hành chuẩn (`prod`), server **bắt buộc ghi nhận các mốc `arrived_at` .. `departed_at` bằng `Instant.now()` (UTC)** và **KHÔNG** cho phép `DRIVER` hay `WAREHOUSE_OPERATOR` truyền trường `occurredAt` tùy chỉnh (nhằm chống giả mạo chỉ số `荷待ち時間`/`荷役時間` theo MLIT; nếu role thường cố gửi `occurredAt` trong môi trường chuẩn sẽ bị từ chối `403 ACCESS_DENIED`). Tham số `occurredAt` tùy chọn **chỉ được bật cho vai trò `ADMIN` và/hoặc profile `dev`/`test`** phục vụ simulator và kiểm thử tự động, đồng thời vẫn luôn kiểm tra bất biến đơn điệu 6 mốc (`422 TIMESTAMP_ORDER_INVALID`).

| Method | Path | Quyền truy cập | Phase | Mô tả & Quy tắc chính |
| :--- | :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/warehouses/{warehouseId}/berths` | Authenticated | `P2` | Danh sách cửa bến của kho (`berthType`, `maxVehicleType`, `maxWeightKg`, `isActive`). |
| `GET` | `/api/v1/warehouses/{warehouseId}/time-slots` | Authenticated | `P2` | Xem bảng lịch khung giờ theo `slotDate` (bắt buộc), lọc tùy chọn theo `berthId`, `berthType`, `status`. Trả `capacity`, `reservedCount`, `availableCount`, `status`, `version`. |
| `POST` | `/api/v1/warehouses/{warehouseId}/time-slots` | `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | Tạo khung giờ mới (hỗ trợ tạo đơn hoặc theo lô ngày). Kiểm tra `endAt > startAt`, `noshowGraceMinutes < duration` (`422` — `L3`), không trùng `(berthId, startAt, endAt)` (`409`). |
| `PATCH` | `/api/v1/time-slots/{slotId}` | `WAREHOUSE_OPERATOR`, `ADMIN` | `P3` | Cập nhật `capacity` (phải `>= reservedCount`, vi phạm trả `422 PREREQUISITE_NOT_MET`) hoặc đóng/mở slot (`CLOSED`/`OPEN`), yêu cầu `version` + khóa `PESSIMISTIC_WRITE`. **Quy tắc chuyển trạng thái slot:** cấm mở lại `CLOSED → OPEN` nếu `now_utc >= end_at` (`422 PREREQUISITE_NOT_MET`) hoặc `reserved_count >= capacity` (`409 SLOT_CAPACITY_EXCEEDED`); chuyển `OPEN`/`FULL → CLOSED` giữ nguyên các phiếu `BOOKED` hiện có và chỉ chặn đặt mới. |
| `POST` | `/api/v1/berth-reservations` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`BookSlot` (`BR-01`).** Khóa `PESSIMISTIC_WRITE` dòng `berth_time_slots`. **Logic Guard:** (1) Từ chối nếu `shipments.status` thuộc `DRAFT`/`COMPLETED`/`CANCELLED` hoặc `leg.status` thuộc `COMPLETED`/`CANCELLED` (`409 INVALID_STATE_TRANSITION`); (2) Kiểm tra khớp kho theo chiều tác nghiệp: `operationType == LOADING` yêu cầu `timeSlot.warehouseId == leg.originWarehouseId`, `operationType == UNLOADING` yêu cầu `timeSlot.warehouseId == leg.destinationWarehouseId` (`422 BERTH_INCOMPATIBLE`); (3) Kiểm tra sức chứa, cutoff, tương thích nhiệt độ/cỡ xe/tải trọng, không trùng `(legId, operationType) BOOKED`. Trả `201 Created` hoặc `409`/`422`. |
| `GET` | `/api/v1/berth-reservations` | Authenticated (Organization Scoping) | `P2` | Danh sách phiếu đặt lịch lọc theo `warehouseId`, `slotDate`, `status`, `legId`, `operationType`. |
| `POST` | `/api/v1/berth-reservations/{reservationId}/reschedule` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P3` | **`RescheduleSlot` (`L6`, `BR-01`).** Yêu cầu `version`, `newTimeSlotId`, `reason`. Áp dụng cùng **Logic Guard** như `BookSlot`: từ chối nếu `shipments.status` thuộc `DRAFT`/`COMPLETED`/`CANCELLED` hoặc `leg.status` thuộc `COMPLETED`/`CANCELLED` (`409 INVALID_STATE_TRANSITION`), và bắt buộc `newTimeSlot.warehouseId` khớp `leg.originWarehouseId` (`LOADING`) hoặc `leg.destinationWarehouseId` (`UNLOADING`) (`422 BERTH_INCOMPATIBLE`). Khóa 2 slot theo `id ASC FOR UPDATE`, `UPDATE old → RESCHEDULED` + `flush()` trước, rồi `INSERT new BOOKED`. Tự động kiểm tra khôi phục `DELAYED → IN_TRANSIT` (xử lý được cả khi `current_eta_at == NULL` ở chế độ thủ công). Trả `200 OK` kèm `ETag: "0"` của phiếu mới. |
| `POST` | `/api/v1/berth-reservations/{reservationId}/cancel` | `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`CancelReservation`.** Yêu cầu `version`, `cancelReason`. Chặn nếu đã có `dock_sessions` hoặc vượt cutoff (với Dispatcher). Giảm `reservedCount`, mở lại `OPEN` nếu `now_utc < end_at`. |
| `POST` | `/api/v1/berth-reservations/{reservationId}/no-show` | `WAREHOUSE_OPERATOR`, `ADMIN` | `P3` | **`MarkNoShow` thủ công** (song song với `@Scheduled` job). Yêu cầu `version`, thỏa `now_utc > start_at + noshow_grace_minutes` và chưa có `dock_sessions`. |
| `POST` | `/api/v1/berth-reservations/{reservationId}/check-in` | `DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`CheckIn` (Mốc 1: `arrived_at`).** Yêu cầu **`version` / `If-Match` của `BerthReservation`** (khớp Mục 1.3 chống race condition với `cancel`/`no-show`, lệch trả `409 OPTIMISTIC_LOCK_CONFLICT`). **Leg-Status Guard:** `berth_reservations.status == BOOKED`; `operationType == UNLOADING` yêu cầu `leg.status` thuộc `IN_TRANSIT`/`DELAYED` (sau đó chuyển leg `ARRIVED`, shipment `AT_WAREHOUSE`); `operationType == LOADING` yêu cầu `leg.status == DISPATCHED` (giữ leg `DISPATCHED`). Vi phạm trả `409 INVALID_STATE_TRANSITION`. Tạo `dock_sessions` trạng thái `ARRIVED` với `arrived_at = Instant.now()` (UTC). Trả `201 Created`. |
| `GET` | `/api/v1/warehouses/{warehouseId}/dock-sessions` | `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | Danh sách phiên làm việc tại kho (lọc theo `status` để dựng **Calling Queue** `ARRIVED`/`CALLED` hoặc màn hình giám sát bến). |
| `GET` | `/api/v1/dock-sessions/{sessionId}` | Authenticated (có quyền với chuyến/kho) | `P2` | Chi tiết phiên bến kho gồm đủ **6 mốc timestamp**, `assignedBerthId`, `waitingMinutes`, `handlingMinutes`, `totalStayMinutes`, `isStopThresholdExceeded`, `version`. |
| `POST` | `/api/v1/dock-sessions/{sessionId}/call` | `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`CallToBerth` (Mốc 2: `called_at`).** `ARRIVED → CALLED`, yêu cầu `version`, `assignedBerthId`. Kiểm tra cửa tương thích và không bị chiếm vật lý (`409 BERTH_PHYSICALLY_OCCUPIED`). Bắn thông báo gọi xe `AFTER_COMMIT`. |
| `POST` | `/api/v1/dock-sessions/{sessionId}/reassign-berth` | `WAREHOUSE_OPERATOR`, `ADMIN` | `P3` | **`ReassignBerth`.** Chỉ cho phép khi `ARRIVED`/`CALLED` (trước `DOCKED`), yêu cầu `version`, `newBerthId`, `reason`. Ghi exception `BERTH_REASSIGNED` (`INFO`, `RESOLVED`). |
| `POST` | `/api/v1/dock-sessions/{sessionId}/dock` | `DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`ConfirmDocked` (Mốc 3: `docked_at`).** `CALLED → DOCKED`, yêu cầu `version`. Cưỡng chế Partial Unique Index `uq_active_physical_berth_occupancy` (`L5`). |
| `POST` | `/api/v1/dock-sessions/{sessionId}/loading-start` | `DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`StartLoading` (Mốc 4: `loading_started_at`).** `DOCKED → LOADING_STARTED`, yêu cầu `version`. Tính tạm `waitingMinutes` theo `BR-02`. |
| `POST` | `/api/v1/dock-sessions/{sessionId}/loading-end` | `DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`EndLoading` (Mốc 5: `loading_ended_at`).** `LOADING_STARTED → LOADING_ENDED`, yêu cầu `version`. Tính `handlingMinutes`. |
| `POST` | `/api/v1/dock-sessions/{sessionId}/depart` | `DRIVER`, `WAREHOUSE_OPERATOR`, `ADMIN` | `P2` | **`DepartWarehouse` (Mốc 6: `departed_at`).** `LOADING_ENDED → DEPARTED`, yêu cầu `version`. Chốt `waitingMinutes`, `handlingMinutes`, `totalStayMinutes`, `isStopThresholdExceeded`; cộng dồn lên `shipments` & kiểm tra ngưỡng 60p/120p; `berth_reservations → COMPLETED`; bắn thông báo `AFTER_COMMIT`. |

### 2.4. Module `exception` — Ngoại lệ & Thông báo Giả lập

| Method | Path | Quyền truy cập | Phase | Mô tả & Quy tắc chính |
| :--- | :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/exceptions` | `WAREHOUSE_OPERATOR`, `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN` | `P3` | Danh sách ngoại lệ (Control Tower). Lọc theo `status`, `severity`, `exceptionType`, `shipmentId`, `warehouseId`. |
| `POST` | `/api/v1/exceptions` | `WAREHOUSE_OPERATOR`, `CARRIER_DISPATCHER`, `ADMIN` | `P3` | Khai báo ngoại lệ thủ công (`exceptionType = OTHER`, `severity`, `description`). Nếu `severity == CRITICAL` chuyển `shipments.status = EXCEPTION`. |
| `POST` | `/api/v1/exceptions/{exceptionId}/acknowledge` | `WAREHOUSE_OPERATOR`, `CARRIER_DISPATCHER`, `ADMIN` | `P3` | Xác nhận đã tiếp nhận sự cố (`OPEN → ACKNOWLEDGED`). |
| `POST` | `/api/v1/exceptions/{exceptionId}/resolve` | `WAREHOUSE_OPERATOR`, `CARRIER_DISPATCHER`, `ADMIN` | `P3` | Đóng ngoại lệ (`OPEN`/`ACKNOWLEDGED → RESOLVED`, bắt buộc `resolutionNote`). Nếu toàn bộ ngoại lệ `CRITICAL` của chuyến đã đóng, tự động khôi phục trạng thái `Shipment` (và `ShipmentLeg` hậu `NO_SHOW` nếu đã có slot `BOOKED` mới). |
| `GET` | `/api/v1/notifications` | Authenticated (lọc theo quyền/tổ chức) | `P3` | Xem nhật ký `notification_logs` (`IN_APP`, `MOCK_EMAIL`, `MOCK_WEBHOOK`) để kiểm chứng luồng `AFTER_COMMIT` và hiển thị chuông thông báo trên SPA. |

### 2.5. Module `reporting` — Dashboard KPI & Báo cáo Tuân thủ MLIT

| Method | Path | Quyền truy cập | Phase | Mô tả & Quy tắc chính |
| :--- | :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/reports/kpi-summary` | `WAREHOUSE_OPERATOR`, `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN` | `P4` | Tổng hợp KPI theo khoảng `from`–`to` (UTC) & `warehouseId` tùy chọn: `totalTrips`, `totalDockSessions`, `avgWaitingMinutes`, `avgHandlingMinutes`, `onTimeArrivalRatePercent`, `exceeded60mStopCount`, `exceeded120mTripCount`. |
| `GET` | `/api/v1/reports/compliance-sessions` | `WAREHOUSE_OPERATOR`, `SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `ADMIN` | `P4` | Bảng chi tiết từng phiên `DEPARTED` kèm đủ 6 mốc timestamp, `waitingMinutes`, `handlingMinutes`, `totalStayMinutes`, `stopComplianceMinutes`, `isStopThresholdExceeded`, `shipmentComplianceFlag`. |
| `GET` | `/api/v1/reports/compliance-sessions/export` | `WAREHOUSE_OPERATOR`, `SHIPPER_DISPATCHER`, `ADMIN` | `P4` | Xuất file CSV (`text/csv; charset=UTF-8` có UTF-8 BOM) báo cáo `荷待ち時間`/`荷役時間` theo `from`, `to`, `warehouseId`. Các cột thời gian được định dạng kèm múi giờ kho (`warehouses.timezone`) để đọc trực tiếp trên Excel. |

---

## 3. Đặc tả Chi tiết Payload Mẫu cho Các Endpoint Cốt lõi

> 100% dữ liệu minh họa dưới đây là **dữ liệu giả lập (mock data)**.

### 3.1. Tạo Chuyến hàng (`POST /api/v1/shipments`)
*(Lưu ý Organization Scoping: `SHIPPER_DISPATCHER` chỉ được truyền `shipperOrgId == user.organizationId` hoặc để trống để server tự điền từ JWT; `CARRIER_DISPATCHER` tương tự với `carrierOrgId`; chỉ `ADMIN` được truyền tự do cả hai — vi phạm trả `403 ACCESS_DENIED`.)*

**Request (`201 Created`):**
```json
{
  "shipperOrgId": "11111111-1111-4111-8111-111111111111",
  "carrierOrgId": "22222222-2222-4222-8222-222222222222",
  "cargoSummary": "Thuc pham lanh dong goi (Mock Pallet x 12)",
  "temperatureType": "CHILLED",
  "totalWeightKg": 4500.00,
  "legs": [
    {
      "sequenceNo": 1,
      "originWarehouseId": "33333333-3333-4333-8333-333333333331",
      "destinationWarehouseId": "33333333-3333-4333-8333-333333333332",
      "vehicleType": "TRUCK_10T",
      "plannedDepartureAt": "2026-04-01T00:00:00Z",
      "plannedArrivalAt": "2026-04-01T01:00:00Z"
    }
  ]
}
```
**Response (`201 Created`, Header `ETag: "0"`):**
```json
{
  "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "trackingCode": "BT-20260401-0001",
  "publicTrackingToken": "pTrk_9f8e7d6c5b4a3210mockTokenSecure001",
  "status": "DRAFT",
  "temperatureType": "CHILLED",
  "totalWeightKg": 4500.00,
  "totalWaitingMinutes": 0,
  "totalHandlingMinutes": 0,
  "complianceFlag": "NORMAL",
  "version": 0,
  "legs": [
    {
      "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
      "sequenceNo": 1,
      "originWarehouseId": "33333333-3333-4333-8333-333333333331",
      "destinationWarehouseId": "33333333-3333-4333-8333-333333333332",
      "vehicleType": "TRUCK_10T",
      "status": "PENDING",
      "plannedDepartureAt": "2026-04-01T00:00:00Z",
      "plannedArrivalAt": "2026-04-01T01:00:00Z",
      "liveTracking": null,
      "version": 0
    }
  ]
}
```

### 3.2. Đặt Slot Bến kho (`POST /api/v1/berth-reservations`) & Dời Slot (`.../reschedule`)
**Request `BookSlot` (không gửi `warehouseId`/`berthId` — server tự suy dẫn từ `timeSlotId` và kiểm tra khớp `destinationWarehouseId` với `UNLOADING` / `originWarehouseId` với `LOADING`):**
```json
{
  "legId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "timeSlotId": "44444444-4444-4444-8444-444444444441",
  "operationType": "UNLOADING"
}
```
**Response `BookSlot` (`201 Created`, Header `ETag: "0"`):**
```json
{
  "id": "55555555-5555-4555-8555-555555555551",
  "reservationCode": "RSV-20260401-0001",
  "legId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "warehouseId": "33333333-3333-4333-8333-333333333332",
  "warehouseTimezone": "Asia/Tokyo",
  "berthId": "66666666-6666-4666-8666-666666666661",
  "timeSlotId": "44444444-4444-4444-8444-444444444441",
  "slotStartAt": "2026-04-01T01:00:00Z",
  "slotEndAt": "2026-04-01T02:00:00Z",
  "operationType": "UNLOADING",
  "status": "BOOKED",
  "rescheduledFromId": null,
  "version": 0
}
```
**Request `RescheduleSlot` (`POST /api/v1/berth-reservations/{reservationId}/reschedule`):**
```json
{
  "version": 0,
  "newTimeSlotId": "44444444-4444-4444-8444-444444444442",
  "reason": "Xe tre ETA 25 phut do un tac cao toc (Mock)"
}
```
**Response `RescheduleSlot` (`200 OK`, Header `ETag: "0"` — phiên bản khởi tạo của phiếu đặt lịch mới):**
```json
{
  "id": "55555555-5555-4555-8555-555555555552",
  "reservationCode": "RSV-20260401-0002",
  "legId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "warehouseId": "33333333-3333-4333-8333-333333333332",
  "warehouseTimezone": "Asia/Tokyo",
  "berthId": "66666666-6666-4666-8666-666666666661",
  "timeSlotId": "44444444-4444-4444-8444-444444444442",
  "slotStartAt": "2026-04-01T02:00:00Z",
  "slotEndAt": "2026-04-01T03:00:00Z",
  "operationType": "UNLOADING",
  "status": "BOOKED",
  "rescheduledFromId": "55555555-5555-4555-8555-555555555551",
  "etaDelayResolved": true,
  "version": 0
}
```
*(Ghi chú: Phiếu cũ `55555555-...-5551` chuyển sang `RESCHEDULED`; `shipment_legs.planned_arrival_at` cập nhật thành `newSlot.startAt = "2026-04-01T02:00:00Z"`; vì `currentEtaAt ("01:25:00Z") <= "02:00:00Z" + 15m` nên `etaDelayResolved = true` và chặng khôi phục `IN_TRANSIT`.)*

### 3.3. Gửi Tọa độ GPS Simulator (`POST /api/v1/legs/{legId}/telemetry`)
**Request (không yêu cầu `version` — `T1`):**
```json
{
  "latitude": 35.443708,
  "longitude": 139.638026,
  "speedKmh": 42.5,
  "headingDeg": 125.0,
  "calculatedEtaAt": "2026-04-01T01:25:00Z",
  "source": "GPS_SIMULATOR",
  "recordedAt": "2026-04-01T00:35:00Z"
}
```
**Response (`200 OK`):**
```json
{
  "legId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "liveTrackingUpdated": true,
  "currentEtaAt": "2026-04-01T01:25:00Z",
  "legStatus": "DELAYED",
  "etaDelayDetected": true,
  "delayMinutes": 25,
  "exceptionSeverity": "WARNING"
}
```
*(Nhất quán thời gian: `slotStartAt = plannedArrivalAt = "2026-04-01T01:00:00Z"`, `slotEndAt = "2026-04-01T02:00:00Z"`, `currentEtaAt = "2026-04-01T01:25:00Z"` → `delayMinutes = 25` > ngưỡng `15` phút và `<= slotEndAt` → mức `WARNING`.)*

### 3.4. Hoàn tất Rời kho (`POST /api/v1/dock-sessions/{sessionId}/depart`)
**Request (Vận hành chuẩn — `DRIVER` / `WAREHOUSE_OPERATOR`):**
```json
{
  "version": 4
}
```
*(Toàn vẹn thời gian MLIT: trong vận hành chuẩn trên `prod`, server **luôn dùng `Instant.now()` (UTC)** và cấm `DRIVER`/`WAREHOUSE_OPERATOR` gửi `occurredAt` để chống sửa số liệu `荷待ち`/`荷役` — cố gửi trả `403 ACCESS_DENIED`. Trường `"occurredAt"` tùy chọn chỉ được phép với vai trò `ADMIN` và/hoặc profile `dev`/`test` simulator, và vẫn luôn kiểm tra bất biến đơn điệu 6 mốc `422 TIMESTAMP_ORDER_INVALID`. Ví dụ response dưới đây minh họa kịch bản xe đến sớm `早着` cho slot `01:00:00Z–02:00:00Z` = `10:00–11:00 JST`, khớp `BR-02` / `TC-KPI-01`.)*

**Response (`200 OK`, Header `ETag: "5"`):**
```json
{
  "id": "77777777-7777-4777-8777-777777777771",
  "reservationId": "55555555-5555-4555-8555-555555555551",
  "legId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "warehouseId": "33333333-3333-4333-8333-333333333332",
  "warehouseTimezone": "Asia/Tokyo",
  "assignedBerthId": "66666666-6666-4666-8666-666666666661",
  "status": "DEPARTED",
  "arrivedAt": "2026-04-01T00:30:00Z",
  "calledAt": "2026-04-01T01:15:00Z",
  "dockedAt": "2026-04-01T01:20:00Z",
  "loadingStartedAt": "2026-04-01T01:25:00Z",
  "loadingEndedAt": "2026-04-01T02:05:00Z",
  "departedAt": "2026-04-01T02:15:00Z",
  "waitingMinutes": 25,
  "handlingMinutes": 40,
  "stopComplianceMinutes": 65,
  "totalStayMinutes": 105,
  "isStopThresholdExceeded": true,
  "shipmentComplianceFlag": "WARNING_STOP_60M",
  "version": 5
}
```

### 3.5. Tra cứu Công khai (`GET /api/v1/public/tracking/{publicTrackingToken}` — `BR-04`)
**Response (`200 OK` — Đã lọc Whitelist & Masking):**
```json
{
  "trackingCode": "BT-20260401-0001",
  "status": "IN_TRANSIT",
  "temperatureType": "CHILLED",
  "legs": [
    {
      "sequenceNo": 1,
      "originLabel": "Kho Mock Tokyo East",
      "destinationLabel": "Kho Mock Yokohama Hub",
      "destinationTimezone": "Asia/Tokyo",
      "maskedVehiclePlate": "51C-***.00",
      "status": "DELAYED",
      "plannedArrivalAt": "2026-04-01T01:00:00Z",
      "currentEtaAt": "2026-04-01T01:25:00Z",
      "liveLocation": {
        "latitude": 35.443708,
        "longitude": 139.638026,
        "recordedAt": "2026-04-01T00:35:00Z"
      },
      "epodUploaded": false
    }
  ],
  "milestones": [
    {
      "milestoneType": "SHIPMENT_CREATED",
      "occurredAt": "2026-03-31T08:00:00Z",
      "locationLabel": "Kho Mock Tokyo East"
    },
    {
      "milestoneType": "IN_TRANSIT_UPDATE",
      "occurredAt": "2026-04-01T00:05:00Z",
      "locationLabel": "Kho Mock Tokyo East"
    },
    {
      "milestoneType": "ETA_DELAY_DETECTED",
      "occurredAt": "2026-04-01T00:35:00Z",
      "locationLabel": "Tuyen Tokyo - Yokohama"
    }
  ]
}
```
*(Chú ý: Tuyệt đối **không** có `shipments.id`, email/tên/SĐT tài xế, `storage_key`, `signerName`, `organizations.id` hay chi tiết `logistics_exceptions` nội bộ.)*

---

## 4. Luồng Tương tác API End-to-End (Sequence Diagram)

```mermaid
sequenceDiagram
    actor Dispatcher as Shipper or Carrier
    actor Driver as Driver or GPS Sim
    actor WhOp as Warehouse Operator
    participant API as BerthTrack REST API
    participant DB as PostgreSQL
    participant Notif as AFTER_COMMIT Listener

    Dispatcher->>API: POST /shipments + POST /shipments/{id}/confirm
    API->>DB: Save Shipment (PLANNED) and Legs (PENDING)
    Dispatcher->>API: POST /berth-reservations (legId, timeSlotId, UNLOADING)
    API->>DB: SELECT slot FOR UPDATE and BookSlot (BOOKED)
    API-->>Dispatcher: 201 Created (reservation, version=0)

    Dispatcher->>API: POST /legs/{legId}/dispatch (driver, plate, version)
    API->>DB: Leg -> DISPATCHED (Shipment stays PLANNED)
    Driver->>API: POST /legs/{legId}/start-transit (version)
    API->>DB: Leg -> IN_TRANSIT, Shipment -> IN_TRANSIT

    Driver->>API: POST /legs/{legId}/telemetry (GPS tick, ETA delay 25m)
    API->>DB: Upsert leg_live_tracking (no version bump) + Leg -> DELAYED + ETA_DELAY
    API-->>Notif: Publish EtaDelayEvent (AFTER_COMMIT)
    Notif->>DB: Insert notification_logs (MOCK_EMAIL / IN_APP)

    WhOp->>API: POST /berth-reservations/{id}/reschedule (version, newSlotId)
    API->>DB: Lock 2 slots ORDER BY id ASC, UPDATE old RESCHEDULED, flush, INSERT new BOOKED
    API->>DB: Resolve ETA_DELAY and Leg -> IN_TRANSIT

    Driver->>API: POST /berth-reservations/{newId}/check-in (version)
    API->>DB: Create DockSession (ARRIVED, arrived_at) + Leg -> ARRIVED + Shipment -> AT_WAREHOUSE
    WhOp->>API: POST /dock-sessions/{sid}/call (assignedBerthId, version)
    API->>DB: DockSession -> CALLED (called_at) + Leg -> DOCK_PROCESSING
    Driver->>API: POST /dock-sessions/{sid}/dock -> /loading-start -> /loading-end -> /depart (version)
    API->>DB: Save 6 timestamps, calc waiting/handling, aggregate Shipment, Reservation -> COMPLETED
    API-->>Notif: Publish ComplianceThresholdEvent if over 60m or 120m (AFTER_COMMIT)

    Driver->>API: POST /legs/{legId}/epods + POST /legs/{legId}/complete (version)
    API->>DB: Save storage_key, Leg -> COMPLETED, Shipment -> COMPLETED
```

---

## 5. Quy ước Tích hợp cho Frontend SPA (React + TypeScript)

Tuân thủ [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 5.3:
1. **Lớp API Client tách biệt:** Định nghĩa typed client (TypeScript interfaces khớp JSON DTO ở Mục 3) cho 5 nhóm (`authApi`, `journeyApi`, `berthApi`, `exceptionApi`, `reportingApi`).
2. **Quản lý 4 trạng thái giao diện bắt buộc:** Mọi màn hình (Bảng lịch bến kho, Danh sách chuyến, Tracking Public, Calling Queue, Dashboard KPI) phải xử lý đủ **Loading · Empty · Success · Error**.
3. **Fallback Bản đồ:** Khi `liveLocation == null` (chưa có GPS tick), ẩn marker động và hiển thị sơ đồ tuyến tĩnh từ `originLabel` → `destinationLabel` kèm thông báo *"Chưa có tín hiệu GPS trực tiếp"*.
4. **Xử lý Lỗi Nghiệp vụ thân thiện:**
   * `401 UNAUTHORIZED`: xóa token và điều hướng về trang đăng nhập.
   * `409 OPTIMISTIC_LOCK_CONFLICT`: thông báo *"Dữ liệu vừa được cập nhật bởi người khác, vui lòng tải lại"* kèm nút Refresh lấy `version` mới nhất.
   * `409 SLOT_CAPACITY_EXCEEDED`: thông báo slot vừa đầy và tự động reload `GET /warehouses/{id}/time-slots`.
   * `422`: hiển thị rõ nguyên nhân nghiệp vụ (`BOOKING_CUTOFF_PASSED`, `BERTH_INCOMPATIBLE`, `PREREQUISITE_NOT_MET`).

---

## 6. Truy vết Nguồn & Phân tách Thiết kế (Source Traceability)

### 6.1. Căn cứ từ Tài liệu Nội bộ & Quy định Chính thống
| Hạng mục trong API Spec | Nguồn đối chiếu |
| :--- | :--- |
| Chuỗi 6 endpoint tác nghiệp bến kho (`check-in`, `call`, `dock`, `loading-start`, `loading-end`, `depart`) & xuất báo cáo CSV `荷待ち`/`荷役` | [01-problem-statement.md](file:///home/lvhoaa01/Projects/pjfp/docs/01-problem-statement.md), [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md) *(v1.1)*, [btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md) (MLIT: https://www.revised-logistics-act-portal.mlit.go.jp/, MHLW: https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/koyou_roudou/roudoukijun/jikan/kaizen/index.html, Hacobu MOVO: https://hacobu.jp/movo-berth, https://hacobu.jp/movo-fleet). |
| Bảng 12 mã lỗi nghiệp vụ (`409`/`422`), tách `leg_live_tracking`, khóa `PESSIMISTIC_WRITE` + `@Version`, `AFTER_COMMIT`, bảo mật `storage_key` & Public Tracking Whitelist | [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md) *(v1.1)* & [AGENTS.md](file:///home/lvhoaa01/Projects/pjfp/AGENTS.md) Mục 5. |

### 6.2. Thiết kế Tự đặt cho Dự án BerthTrack B2B
* Toàn bộ đường dẫn REST `/api/v1/...`, cấu trúc JSON Request/Response, cấu trúc `PageResponse`, định dạng `Unified Error Contract`, cơ chế xác thực MVP chỉ dùng **JWT Access Token (TTL 12 giờ / `43200s`, không Refresh Token)**, quy ước truyền `version` / `If-Match`, quy định giới hạn trường `occurredAt` chỉ cho `ADMIN` và/hoặc profile `dev`/`test`, giới hạn kích thước upload ePOD (10MB — `image/jpeg`, `image/png`, `application/pdf`), định dạng mã `BT-...`/`RSV-...`, và UTF-8 BOM cho xuất CSV đều là **quy ước thiết kế riêng của dự án** (không trích từ đặc tả API đóng của Hacobu MOVO).
