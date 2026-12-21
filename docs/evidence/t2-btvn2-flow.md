# Tuần 2 — BTVN 2: Sơ đồ Luồng Chức năng Đặt & Dời lịch Bến kho (`BookSlot` & `RescheduleSlot`)

- **Họ và tên / Account FPT:** Lê Văn Hoà / HoaLV13
- **Tool AI sử dụng:** Antigravity (Agy)
- **Đối tượng học:** Module Đặt lịch Bến kho (`berth` — `バース予約`) trong dự án **BerthTrack B2B**.
- **Tài liệu nguồn đối chiếu:** [02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md), [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md), [04-api-spec.md](file:///home/lvhoaa01/Projects/pjfp/docs/04-api-spec.md).

---

## 1. Sơ đồ Luồng Chức năng (Đã kiểm chứng với Tài liệu Thiết kế)

> Luồng dưới đây thể hiện đường đi từ khi người dùng gửi yêu cầu **Đặt slot (`BookSlot`)** hoặc **Dời slot (`RescheduleSlot`)** qua REST API cho đến khi hoàn tất Transaction và phát thông báo `AFTER_COMMIT`.

```mermaid
flowchart TD
    START(["Client gọi POST /berth-reservations hoặc /reschedule"]) --> AUTH["1. Kiểm tra JWT, RBAC và Organization Scoping"]
    AUTH -->|"Sai quyền hoặc ngoài tổ chức"| ERR403(["403 ACCESS_DENIED"])
    AUTH -->|"Hợp lệ"| MODE{"2. Phân nhánh nghiệp vụ"}

    MODE -->|"BookSlot"| B_GUARD["3a. Kiểm tra Shipment/Leg không ở DRAFT, COMPLETED, CANCELLED và chưa có BOOKED trùng"]
    B_GUARD -->|"Vi phạm trạng thái hoặc trùng"| ERR409_A(["409 INVALID_STATE_TRANSITION / DUPLICATE_ACTIVE_BOOKING"])
    B_GUARD -->|"Hợp lệ"| COMPAT

    MODE -->|"RescheduleSlot"| R_GUARD["3b. Kiểm tra version/If-Match, phiếu cũ BOOKED, chưa có dock_sessions, newSlot khác oldSlot"]
    R_GUARD -->|"Lệch version hoặc sai trạng thái"| ERR409_B(["409 OPTIMISTIC_LOCK_CONFLICT / INVALID_STATE_TRANSITION"])
    R_GUARD -->|"Hợp lệ"| COMPAT

    COMPAT["4. Kiểm tra khớp kho theo operationType, Nhiệt độ, Cỡ xe, Trọng lượng và Cutoff"]
    COMPAT -->|"Lệch kho hoặc không tương thích"| ERR422_A(["422 BERTH_INCOMPATIBLE"])
    COMPAT -->|"Quá cutoff với Dispatcher"| ERR422_B(["422 BOOKING_CUTOFF_PASSED"])
    COMPAT -->|"Đạt toàn bộ"| LOCK["5. Bắt đầu Transaction: SELECT berth_time_slots FOR UPDATE theo id tăng dần"]

    LOCK --> CAP{"6. Kiểm tra slot đích OPEN và reserved_count nhỏ hơn capacity"}
    CAP -->|"Hết chỗ hoặc CLOSED"| ERR409_C(["409 SLOT_CAPACITY_EXCEEDED"])
    CAP -->|"Còn chỗ"| MUTATE["7. Cập nhật DB theo thứ tự bắt buộc"]

    MUTATE -->|"Nếu RescheduleSlot"| FLUSH["7a. Giảm reserved_count slot cũ; UPDATE phiếu cũ sang RESCHEDULED và saveAndFlush TRƯỚC"]
    FLUSH --> INSERT_NEW["7b. INSERT phiếu mới BOOKED, tăng reserved_count slot mới, cập nhật planned_arrival_at"]
    MUTATE -->|"Nếu BookSlot"| INSERT_ONLY["7c. Tăng reserved_count slot, INSERT phiếu BOOKED suy dẫn kho và cửa từ slot"]

    INSERT_NEW --> ETA_REC{"8. Nếu Leg DELAYED và ETA mới kịp slot mới hoặc ETA là NULL"}
    ETA_REC -->|"Thỏa"| RESOLVE["Đóng ETA_DELAY sang RESOLVED và Leg sang IN_TRANSIT"]
    ETA_REC -->|"Không thỏa hoặc không delay"| MILE
    RESOLVE --> MILE
    INSERT_ONLY --> MILE

    MILE["9. Ghi journey_milestones và Commit Transaction"]
    MILE --> AFTER["10. AFTER_COMMIT: ghi notification_logs bằng REQUIRES_NEW và gửi thông báo mock"]
    AFTER --> OK(["Trả 201 Created cho BookSlot / 200 OK và ETag cho RescheduleSlot"])
```

---

## 2. Bảng Đối chiếu Kiểm chứng từng Bước với Tài liệu Thật

| Bước trên sơ đồ | Nội dung kiểm chứng | Nguồn đối chiếu thật (`File & Dòng`) | Kết quả đối chiếu |
| :--- | :--- | :--- | :---: |
| **Bước 1** | Xác thực JWT, kiểm tra 4 role được phép đặt/dời (`SHIPPER_DISPATCHER`, `CARRIER_DISPATCHER`, `WAREHOUSE_OPERATOR`, `ADMIN`) và cô lập tổ chức. | `docs/03-state-machine-and-rules.md`, L183–184<br>`docs/04-api-spec.md`, L30–39, L144, L146 | **Đúng** |
| **Bước 2–3a** | `BookSlot`: chặn nếu `Shipment` đang `DRAFT`/`COMPLETED`/`CANCELLED` hoặc `Leg` đang `COMPLETED`/`CANCELLED`; chặn trùng `(leg_id, operation_type) WHERE status = 'BOOKED'`. | `docs/02-domain-and-erd.md`, L553–555<br>`docs/04-api-spec.md`, L144 | **Đúng** |
| **Bước 3b** | `RescheduleSlot`: bắt buộc khớp `version`/`If-Match`, phiếu cũ `BOOKED`, chưa phát sinh `dock_sessions` (xe chưa `ARRIVED`), slot mới khác slot cũ. | `docs/03-state-machine-and-rules.md`, L184<br>`docs/04-api-spec.md`, L41–45, L146 | **Đúng** |
| **Bước 4** | Khớp kho đi/đích theo `operationType` (`LOADING` ↔ `originWarehouseId`, `UNLOADING` ↔ `destinationWarehouseId`), tương thích nhiệt độ (`CHILLED`/`FROZEN`), cỡ xe, tải trọng (`total_weight_kg <= max_weight_kg`) và `booking_cutoff_minutes = 60` (Operator/Admin được override khi xử lý `ETA_DELAY`). | `docs/03-state-machine-and-rules.md`, L226–234<br>`docs/04-api-spec.md`, L88, L144, L146 | **Đúng** |
| **Bước 5–6** | Khóa `PESSIMISTIC_WRITE` (`SELECT ... FOR UPDATE`); khi khóa 2 slot phải sắp xếp `ORDER BY id ASC` chống Deadlock; kiểm tra `status == 'OPEN'` và `reserved_count < capacity`. | `docs/02-domain-and-erd.md`, L644<br>`docs/03-state-machine-and-rules.md`, L240, L249–250 | **Đúng** |
| **Bước 7a–7c** | Slot cũ chỉ mở lại `OPEN` khi `status == FULL` và `now_utc < end_at`; `RescheduleSlot` bắt buộc `UPDATE old -> RESCHEDULED` + `saveAndFlush()` **trước** khi `INSERT new BOOKED`; `warehouseId`/`berthId` server tự suy dẫn từ `timeSlotId`. | `docs/02-domain-and-erd.md`, L531, L648–650, L665<br>`docs/03-state-machine-and-rules.md`, L184, L245, L248 | **Đúng** |
| **Bước 8** | Khôi phục `DELAYED -> IN_TRANSIT` & đóng `ETA_DELAY -> RESOLVED` khi ETA mới kịp slot mới, **bao gồm cả trường hợp `current_eta_at == NULL`** (chế độ thủ công không bật GPS). | `docs/03-state-machine-and-rules.md`, L149, L321<br>`docs/04-api-spec.md`, L146 | **Lệch nhỏ (1 chỗ)** *(04 có ghi rõ nhánh `current_eta_at == NULL`, còn `03` L149/L321 chưa ghi nhánh `NULL` này — cần đồng bộ ở lần sửa tài liệu tới)* |
| **Bước 9–10** | Ghi `journey_milestones` trong transaction; ghi `notification_logs` & gửi thông báo giả lập trong `@TransactionalEventListener(AFTER_COMMIT)` với `REQUIRES_NEW`. | `docs/02-domain-and-erd.md`, L35–37<br>`docs/03-state-machine-and-rules.md`, L43, L183–184 | **Đúng** |

---

## 3. Tự chấm Checklist BTVN 2 (Theo `docs/de.md` trang 8)
- [x] Sơ đồ luồng sạch, rõ ràng cho 1 chức năng cụ thể (`BookSlot` & `RescheduleSlot`).
- [x] Đã đối chiếu từng bước với tài liệu thật (`docs/02`, `03`, `04` kèm số dòng cụ thể) và đánh dấu chỗ lệch nhỏ phát hiện được (**1 chỗ lệch < giới hạn tối đa 2 chỗ** của đề bài).
- [x] Không chứa token, mật khẩu, dữ liệu khách hàng thật hay thông tin cá nhân (PII).
