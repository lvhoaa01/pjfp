# Tuần 2 — Thực hành & BTVN 1: Bộ 5 Prompt Mẫu (BerthTrack B2B)

- **Họ và tên / Account FPT:** Lê Văn Hoà / HoaLV13
- **Tool AI sử dụng:** Antigravity (Agy)
- **Đối tượng học (xuyên suốt 12 tuần):** Module Theo dõi Hành trình Xe tải (`動態管理` — Dotai Kanri) & Đặt lịch Bến kho (`バース予約` — Berth Reservation) trong dự án **BerthTrack B2B** ([02-domain-and-erd.md](file:///home/lvhoaa01/Projects/pjfp/docs/02-domain-and-erd.md), [03-state-machine-and-rules.md](file:///home/lvhoaa01/Projects/pjfp/docs/03-state-machine-and-rules.md), [04-api-spec.md](file:///home/lvhoaa01/Projects/pjfp/docs/04-api-spec.md)).
- **Chức năng trọng tâm Tuần 2:** **Đặt & Dời lịch Bến kho (`BookSlot` & `RescheduleSlot`)**.

---

## Phần A — Thực hành: So sánh 3 mức Prompt (Tệ – Khá – Tốt)

**Tác vụ:** Giải thích luồng đặt lịch bến kho (`BookSlot`) trong dự án BerthTrack B2B.

| Mức độ | Prompt sử dụng | Kết quả AI trả về (Tóm tắt) | Nhận xét (Tốt / Chưa tốt) |
| :--- | :--- | :--- | :--- |
| **Tệ** | `"Giải thích chức năng đặt lịch bến kho."` | Trả lời một đoạn văn dài chung chung về việc tài xế chọn ngày giờ trên web, lưu vào database và gửi email xác nhận; tự bịa thêm bước thanh toán phí đặt chỗ không có trong dự án. | **Chưa tốt:** Thiếu vai trò, bối cảnh, ràng buộc, định dạng. AI tự đoán bối cảnh và bịa chi tiết ngoài phạm vi (`Out-of-Scope`). |
| **Khá** | `"Giải thích luồng đặt lịch bến kho BookSlot của dự án BerthTrack B2B cho dev mới vào dự án."` | Liệt kê được các bước kiểm tra sức chứa, tạo phiếu đặt lịch, có nhắc đến `berth_time_slots` và `berth_reservations`, nhưng viết dạng văn xuôi dài, bỏ sót điều kiện tương thích tải trọng và không trích số dòng nên khó đối chiếu. | **Khá hơn nhưng chưa đạt chuẩn:** Đã có đối tượng đọc và bối cảnh, nhưng thiếu định dạng bảng/bước, thiếu trích dẫn nguồn (`file + dòng`) và thiếu ràng buộc *"không chắc ghi chưa rõ"*. |
| **Tốt** | `"Bạn là Senior Backend Java. Đọc docs/02-domain-and-erd.md, docs/03-state-machine-and-rules.md và docs/04-api-spec.md. Tóm tắt luồng BookSlot (POST /api/v1/berth-reservations) thành tối đa 7 bước, mỗi bước ghi rõ tên tài liệu + số dòng. Chỗ nào không có trong tài liệu ghi 'chưa rõ', không đoán. Trả về bảng 3 cột: Bước \| Tài liệu & Dòng \| Mô tả & Mã lỗi nếu vi phạm."` | Trả về đúng bảng 7 dòng, liệt kê chính xác: kiểm tra trạng thái chuyến/chặng, khớp kho đi/đích theo `operationType`, khóa `PESSIMISTIC_WRITE` trên `berth_time_slots`, kiểm tra tương thích + cutoff, tăng `reserved_count`, tạo `berth_reservations`, và gửi thông báo `AFTER_COMMIT`, kèm trích dẫn dòng cụ thể. | **Tốt:** Đủ vai trò, bối cảnh, nhiệm vụ, ràng buộc (`chưa rõ`), định dạng bảng 3 cột. Có thể mở từng dòng tài liệu để đối chiếu 1-1. |

---

## Phần B — BTVN Bắt buộc 1: Bộ 5 Prompt Mẫu (Kèm Đầu vào, Kết quả & Kiểm chứng)

### Prompt 1 — Lượt 1 (Bản đồ thành phần của chức năng)
* **Mục đích:** Xác định nhanh toàn bộ bảng dữ liệu, endpoint và quy tắc liên quan đến chức năng Đặt & Dời lịch Bến kho.
* **Prompt:**
  > **Vai trò:** Bạn là Solution Architect đang rà soát thiết kế cho dev mới.  
  > **Bối cảnh:** Dự án BerthTrack B2B. Tài liệu tham chiếu: `docs/02-domain-and-erd.md`, `docs/03-state-machine-and-rules.md`, `docs/04-api-spec.md`.  
  > **Nhiệm vụ:** Liệt kê các thành phần liên quan đến chức năng `BookSlot` và `RescheduleSlot` (Bảng dữ liệu, Endpoint REST API, Business Rule).  
  > **Ràng buộc:** Tối đa 6 dòng; mỗi thành phần bắt buộc trích `tên file + số dòng`. Chỗ nào không thấy ghi `"chưa rõ"`, không tự suy diễn.  
  > **Định dạng đầu ra:** Bảng 3 cột: `Thành phần | Nguồn (File & Dòng) | Vai trò trong BookSlot / RescheduleSlot`.
* **Ví dụ đầu vào (Input):** 3 file đặc tả `02`, `03`, `04` trong thư mục `docs/`.
* **Kết quả nhận được (Output):**
  | Thành phần | Nguồn (File & Dòng) | Vai trò trong `BookSlot` / `RescheduleSlot` |
  | :--- | :--- | :--- |
  | `berth_time_slots` | `docs/02-domain-and-erd.md`, L514–532 | Lưu khung giờ (`start_at`, `end_at`), sức chứa `capacity`, `reserved_count` và trạng thái `OPEN`/`FULL`/`CLOSED`. |
  | `berth_reservations` | `docs/02-domain-and-erd.md`, L533–557 | Lưu phiếu đặt lịch (`BOOKED`, `RESCHEDULED`), tham chiếu `rescheduled_from_id` và Partial Unique Index `uq_active_reservation_per_leg_op`. |
  | Bảng chuyển trạng thái `BerthReservation` | `docs/03-state-machine-and-rules.md`, L179–185 | Quy định Actor, Guard Condition, Side Effect và mã lỗi của `BookSlot` và `RescheduleSlot`. |
  | Quy tắc `BR-01` | `docs/03-state-machine-and-rules.md`, L224–251 | Quy định tương thích cửa bến, Cutoff Time (60 phút), khóa 3 lớp và thứ tự flush. |
  | Endpoint `POST /berth-reservations` & `/reschedule` | `docs/04-api-spec.md`, L144, L146 | Hợp đồng REST API, yêu cầu `version`/`If-Match` khi dời lịch và server tự suy dẫn `warehouseId`/`berthId`. |
  | Ràng buộc `L3` về `noshow_grace_minutes` | `docs/02-domain-and-erd.md`, L499 | Quy định độ dài slot phải lớn hơn `noshow_grace_minutes` khi tạo slot (không phải trong `BookSlot`). |
* **Nhận xét & Kiểm chứng:** **Tốt.** Kết quả gọn đúng 6 dòng, mở trực tiếp `02`, `03`, `04` tại các dòng trích dẫn đều khớp 100%, giúp định vị ngay nơi cần đọc sâu ở lượt 2.

---

### Prompt 2 — Lượt 2 (Đào sâu luồng xử lý từng bước của `RescheduleSlot`)
* **Mục đích:** Nắm thứ tự thực thi chi tiết khi người dùng dời lịch bến kho để tránh lỗi khóa DB và Hibernate flush.
* **Prompt:**
  > **Vai trò:** Bạn là Senior Java Spring Boot Developer.  
  > **Bối cảnh:** Dự án BerthTrack B2B sử dụng Spring Boot + PostgreSQL. Tài liệu đính kèm: `docs/02-domain-and-erd.md` (Mục 3.3, 4.2), `docs/03-state-machine-and-rules.md` (Mục 2.3, 3.1, 3.3), `docs/04-api-spec.md` (Mục 2.3, 3.2).  
  > **Nhiệm vụ:** Mô tả theo đúng thứ tự thời gian luồng xử lý của `POST /api/v1/berth-reservations/{reservationId}/reschedule`.  
  > **Ràng buộc:** Tối đa 8 bước. Tách rõ bước nào chạy **trong Transaction (`@Transactional`)** và bước nào chạy **sau Commit (`AFTER_COMMIT`)**. Mỗi bước ghi `File + Dòng`. Chỗ không chắc ghi `"chưa rõ"`.  
  > **Định dạng đầu ra:** Danh sách đánh số `1..8`, mỗi bước theo mẫu: `Bước X [Trong TX / AFTER_COMMIT]: <hành động> [File, dòng]`.
* **Ví dụ đầu vào (Input):** Request `RescheduleSlot` giả lập (`version: 0`, `newTimeSlotId: "44444444-..."`, `reason: "Xe tre ETA 25 phut (Mock)"`).
* **Kết quả nhận được (Output):**
  1. `Bước 1 [Trong TX]:` Kiểm tra `version`/`If-Match` của phiếu cũ (`409 OPTIMISTIC_LOCK_CONFLICT` nếu lệch), kiểm tra chưa có `dock_sessions` và `Shipment`/`Leg` chưa kết thúc/hủy [`03`, L184; `04`, L146].
  2. `Bước 2 [Trong TX]:` Kiểm tra `newTimeSlot.warehouseId` khớp `originWarehouseId` (`LOADING`) hoặc `destinationWarehouseId` (`UNLOADING`), kiểm tra tương thích nhiệt độ/cỡ xe/tải trọng và `booking_cutoff_minutes` (Dispatcher không được vượt cutoff; Warehouse Operator/Admin được override khi xử lý `ETA_DELAY`) [`03`, L184, L226–234; `04`, L146].
  3. `Bước 3 [Trong TX]:` Khóa `PESSIMISTIC_WRITE` cả 2 dòng `berth_time_slots` (`old_slot_id` và `new_slot_id`) theo **thứ tự `id` tăng dần (`ORDER BY id ASC`)** để chống Deadlock [`02`, L644; `03`, L249].
  4. `Bước 4 [Trong TX]:` Kiểm tra slot mới đang `OPEN` và `reserved_count < capacity`; giảm `reserved_count` slot cũ (chỉ mở lại `OPEN` nếu `status == FULL` và `now_utc < old_slot.end_at`) [`02`, L531; `03`, L184, L248].
  5. `Bước 5 [Trong TX]:` Chuyển phiếu cũ sang `RESCHEDULED` và gọi **`saveAndFlush()` TRƯỚC** để đẩy `UPDATE` xuống DB, tránh vi phạm `uq_active_reservation_per_leg_op` [`02`, L648–650; `03`, L245].
  6. `Bước 6 [Trong TX]:` `INSERT` phiếu mới `BOOKED` (`rescheduled_from_id = old.id`, `warehouseId`/`berthId` suy dẫn từ slot mới), tăng `reserved_count` slot mới (đổi `FULL` nếu bằng `capacity`), cập nhật `shipment_legs.planned_arrival_at = new_slot.start_at` [`02`, L539–540, L650; `03`, L184, L320].
  7. `Bước 7 [Trong TX]:` Ghi `journey_milestones` (`SLOT_RESCHEDULED`); nếu `leg.status == DELAYED` và thỏa điều kiện ETA mới (hoặc `current_eta_at == NULL` ở `04`), đóng exception `ETA_DELAY` → `RESOLVED` và đưa chặng về `IN_TRANSIT` [`03`, L184, L321; `04`, L146].
  8. `Bước 8 [AFTER_COMMIT]:` Listener `@TransactionalEventListener(AFTER_COMMIT)` ghi `notification_logs` (`REQUIRES_NEW`) và gửi thông báo giả lập [`02`, L35–37; `03`, L43, L184].
* **Nhận xét & Kiểm chứng:** **Rất tốt.** AI tách rõ đúng 8 bước, không bỏ sót thứ tự `saveAndFlush()` (`L6`) và khóa `id ASC`. Khi đối chiếu ở Bước 7, phát hiện điểm khác biệt nhỏ: `04` (L146) ghi rõ xử lý trường hợp `current_eta_at == NULL`, trong khi `03` (L321) chưa ghi nhánh `NULL` này — nhờ yêu cầu trích dòng nên phát hiện ngay!

---

### Prompt 3 — Lượt 3 (Kiểm tra giả định & rẽ nhánh lỗi `異常系`)
* **Mục đích:** Rà soát các kịch bản lỗi/tranh chấp đồng thời để chuyển thành test case JUnit 5 / Integration Test.
* **Prompt:**
  > **Vai trò:** Bạn là QA Lead / Senior Backend Engineer kiểm thử kịch bản ngoại lệ (`異常系`).  
  > **Bối cảnh:** Chức năng `BookSlot` và `RescheduleSlot` trong `docs/03-state-machine-and-rules.md` và `docs/04-api-spec.md`.  
  > **Nhiệm vụ:** Kiểm tra 4 tình huống lỗi sau được xử lý ở đâu và trả về HTTP Status + `errorCode` nào: (a) 2 request đặt cùng 1 chỗ cuối cùng; (b) 2 request dời slot ngược chiều `A↔B` đồng thời; (c) đặt slot kho Osaka cho chặng đi Tokyo → Yokohama; (d) Dispatchers đặt slot khi chỉ còn 45 phút trước giờ hẹn (cutoff = 60 phút).  
  > **Ràng buộc:** Trích dẫn chính xác `Mã TC` hoặc `File + dòng`. Chỗ nào tài liệu không quy định thì ghi `"chưa rõ"`.  
  > **Định dạng đầu ra:** Bảng 4 cột: `Tình huống | Cơ chế xử lý | HTTP & errorCode | Nguồn chứng minh`.
* **Ví dụ đầu vào (Input):** 4 tình huống ngoại lệ `(a), (b), (c), (d)` trên dữ liệu giả lập (`WH-MOCK-01`, `cutoff = 60`).
* **Kết quả nhận được (Output):**
  | Tình huống | Cơ chế xử lý | HTTP & `errorCode` | Nguồn chứng minh |
  | :--- | :--- | :--- | :--- |
  | **(a) 2 request tranh 1 chỗ cuối** | Giao dịch 1 khóa `PESSIMISTIC_WRITE` tăng `reserved_count` thành công (`201`); giao dịch 2 đọc lại thấy `reserved_count == capacity` và bị chặn. | `409 SLOT_CAPACITY_EXCEEDED` | `03` Mục 3.1 (L250), `TC-BK-02` (L369). |
  | **(b) 2 request dời ngược `A↔B`** | Cả 2 giao dịch đều khóa 2 slot theo `ORDER BY id ASC FOR UPDATE` nên không khóa chéo nhau (không Deadlock), cả 2 hoàn tất nhất quán. | Không lỗi (`200 OK`, không Deadlock) | `02` Mục 4.2 (L644), `03` `TC-BK-06` (L373). |
  | **(c) Đặt sai kho (`Osaka` cho chặng `Tokyo→Yokohama`)** | Logic Guard kiểm tra `timeSlot.warehouseId` phải khớp `originWarehouseId` (`LOADING`) hoặc `destinationWarehouseId` (`UNLOADING`). | `422 BERTH_INCOMPATIBLE` | `04` Mục 1.5 (L88), Mục 2.3 (L144). |
  | **(d) Đặt sát giờ (`45p < cutoff 60p`)** | Kiểm tra `now_utc <= start_at - booking_cutoff_minutes` đối với `SHIPPER_DISPATCHER` / `CARRIER_DISPATCHER`. | `422 BOOKING_CUTOFF_PASSED` | `03` Mục 3.1 (L231–233), `TC-BK-04` (L371). |
* **Nhận xét & Kiểm chứng:** **Tốt.** Toàn bộ 4 nhánh lỗi đều đối chiếu được tới từng `Mã TC` và số dòng; không bịa mã lỗi.

---

### Prompt 4 — Few-shot tóm tắt ràng buộc DB chống trùng & toàn vẹn
* **Mục đích:** Dùng kỹ thuật **Few-shot** để AI trích xuất nhanh danh sách ràng buộc PostgreSQL trong `02-domain-and-erd.md` đúng 1 định dạng duy nhất.
* **Prompt:**
  > **Nhiệm vụ:** Tóm tắt mỗi ràng buộc cứng ở tầng PostgreSQL của module `berth` thành đúng 1 dòng.  
  > **Quy tắc:** Bắt buộc trích `[02-domain-and-erd.md, dòng]`; không thêm bình luận ngoài; chỗ không thấy ghi `"chưa rõ"`.  
  > **Ví dụ mẫu (Few-shot):**  
  > - Đầu vào: Ràng buộc không tạo trùng khung giờ trên cùng cửa bến.  
  > - Đầu ra: `UNIQUE(berth_id, start_at, end_at)` trên `berth_time_slots` — ngăn trùng khung giờ trên 1 cửa [`02-domain-and-erd.md`, L530].  
  > **Cần làm:** Liệt kê 3 ràng buộc chống đặt trùng/quá tải/chiếm cửa của `berth_time_slots`, `berth_reservations`, `dock_sessions`.
* **Ví dụ đầu vào (Input):** 3 bảng `berth_time_slots`, `berth_reservations`, `dock_sessions` trong `docs/02-domain-and-erd.md`.
* **Kết quả nhận được (Output):**
  1. `CHECK (reserved_count >= 0 AND reserved_count <= capacity)` trên `berth_time_slots` — chặn âm hoặc vượt sức chứa [`02-domain-and-erd.md`, L524, L653].
  2. `uq_active_reservation_per_leg_op` (`UNIQUE (leg_id, operation_type) WHERE status = 'BOOKED'`) trên `berth_reservations` — mỗi chặng/chiều chỉ giữ tối đa 1 lịch `BOOKED` [`02-domain-and-erd.md`, L553–555].
  3. `uq_active_physical_berth_occupancy` (`UNIQUE (assigned_berth_id) WHERE status IN ('DOCKED', 'LOADING_STARTED', 'LOADING_ENDED')`) trên `dock_sessions` — tối đa 1 xe vật lý chiếm 1 cửa bến tại cùng thời điểm [`02-domain-and-erd.md`, L587–589].
* **Nhận xét & Kiểm chứng:** **Rất tốt.** Nhờ ví dụ Few-shot, định dạng đầu ra chuẩn xác từng ký tự và trích đúng từng dòng SQL trong `02-domain-and-erd.md`.

---

### Prompt 5 — Cải tiến một Prompt cũ (Mục Mở rộng Tuần 2: Trước / Sau)
* **Mục đích:** Lấy lại prompt khởi đầu từ Tuần 1 ([btvn1.md](file:///home/lvhoaa01/Projects/pjfp/docs/btvn1.md#L6)) và cải tiến theo chuẩn 6 phần của Tuần 2.

| Tiêu chí | Prompt CŨ (Tuần 1 — `docs/btvn1.md`, L6) | Prompt MỚI (Đã cải tiến theo chuẩn Tuần 2) |
| :--- | :--- | :--- |
| **Nội dung Prompt** | *"Trong bài toán Logistics B2B tại Nhật Bản (...), hãy giải thích nghiệp vụ cốt lõi để thiết kế Module Quản lý Hành trình Xe tải kết hợp Đặt lịch Bến kho tham chiếu mô hình Hacobu MOVO: (1) Các giới hạn pháp lý... (2) Lộ trình 2025–2026... (3) MOVO Berth và MOVO Fleet... (4) Có thể dùng thuần GPS... và MOVO Berth có công khai REST API mở không?"* | *"Bạn là Chuyên gia Nghiệp vụ Logistics Nhật Bản. Dựa trên tài liệu công khai của MLIT, MHLW và trang chính thức Hacobu MOVO (`hacobu.jp/movo-berth`, `hacobu.jp/movo-fleet`), hãy trả lời 4 câu hỏi về: (1) giới hạn giờ 2024; (2) nghĩa vụ Chủ hàng đặc định; (3) phân vai Berth/Fleet; (4) khả năng tách `荷待ち/荷役` bằng thuần GPS & tính công khai của MOVO API. **Ràng buộc:** Trả lời ngắn gọn tối đa 2 dòng/ý; mọi con số/tính năng phải đính kèm URL chính thống; thông tin nào không có tài liệu công khai thì bắt buộc ghi `'Chưa rõ — không có tài liệu công khai'`, không suy diễn. **Định dạng:** Bảng 3 cột `Nội dung khẳng định \| Nguồn URL kiểm chứng \| Mức độ chắc chắn`."* |
| **Giải thích từng thay đổi** | - Chưa chỉ định **Vai trò** cho AI.<br>- Gộp 4 câu hỏi lớn nhưng không có **Định dạng đầu ra** → AI viết thành bài văn dài, dễ trộn lẫn suy đoán với sự thật.<br>- Thiếu **Ràng buộc trích URL cho từng ý** và thiếu lệnh **"Chưa rõ"** → Ở Tuần 1 AI đã khẳng định sai về cơ chế phạt ngay và đoán có OpenAPI spec công khai. | 1. **Thêm Vai trò** (*Chuyên gia Nghiệp vụ Logistics Nhật Bản*) → khóa ngữ cảnh thuật ngữ chuẩn Nhật.<br>2. **Giới hạn nguồn & bắt buộc URL từng dòng** → loại bỏ hallucination số liệu luật MLIT/MHLW.<br>3. **Thêm ràng buộc `"Chưa rõ — không có tài liệu công khai"`** → ép AI thừa nhận khi MOVO không mở spec API.<br>4. **Ép định dạng Bảng 3 cột** → kiểm chứng đối chiếu trực tiếp nhanh gấp 3 lần. |

---

- [x] Đủ 5 prompt mẫu (gồm đầu vào, kết quả, nhận xét tốt/chưa tốt) + phần so sánh Tệ/Khá/Tốt + phần Mở rộng cải tiến prompt cũ.
- [x] Mọi khẳng định đều kèm nguồn kiểm chứng (`Tên file + số dòng` trong `docs/02`, `03`, `04`).
- [x] Không chứa token, mật khẩu, dữ liệu khách hàng thật hay PII.
