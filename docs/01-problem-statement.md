# 01 — Problem Statement: BerthTrack B2B

> **Tài liệu gốc (Baseline Specification)** cho dự án cá nhân 12 tuần.  
> Mọi tài liệu thiết kế, kế hoạch và đặc tả tiếp theo của dự án được quản lý thống nhất trong thư mục `docs/`.

| Thuộc tính | Thông tin |
| :--- | :--- |
| **Tên dự án** | **BerthTrack B2B** — Hệ thống Quản lý Hành trình Xe tải & Đặt lịch Bến kho |
| **Domain** | B2B Logistics (Vận tải hàng hóa & Kho bãi theo chuẩn nghiệp vụ Nhật Bản) |
| **Đối tượng học (12 tuần)** | Module **Theo dõi Hành trình Xe tải (`動態管理` — Dotai Kanri)** & **Đặt lịch Bến kho (`バース予約` — Berth Reservation)** |
| **Tham chiếu nghiệp vụ** | Luật Cải thiện Lưu thông Hàng hóa sửa đổi (改正物流効率化法 — MLIT), Cáo thị chuẩn cải thiện (改善基準告示 — MHLW), mô hình giải pháp Hacobu MOVO (MOVO Berth & MOVO Fleet) |
| **Quy mô & Thời gian** | 1 thành viên (Solo Developer) — 12 tuần |
| **Công nghệ cốt lõi** | **Backend:** Java (Spring Boot — Modular Monolith) · **Frontend:** Tách riêng SPA (React + TypeScript) · **API:** REST API (OpenAPI) |
| **Trạng thái tài liệu** | **Approved (v1.0)** — Đã chốt phạm vi |

---

## 1. Tóm tắt một câu (One-Liner)

Xây dựng một nền tảng web Logistics B2B kết hợp **Đặt lịch Bến kho (`バース予約` — Berth Reservation)** và **Theo dõi Hành trình Chuyến xe (`動態管理` — Dotai Kanri)** nhằm xóa điểm mù giữa *trên đường* và *tại kho*, giảm thời gian xe chờ bốc dỡ (`荷待ち`), đồng thời ghi nhận chính xác dữ liệu thời gian chờ/bốc dỡ theo chuẩn tuân thủ Logistics Nhật Bản.

---

## 2. Bối cảnh & 3 Nỗi đau cốt lõi (Context & Pain Points)

Trong vận tải hàng hóa B2B — đặc biệt tại thị trường Nhật Bản dưới tác động của **Vấn đề Logistics 2024 (`物流の2024年問題`)** (giới hạn làm thêm 960 giờ/năm và siết thời gian ràng buộc `拘束時間`) cùng **Luật Cải thiện Lưu thông Hàng hóa sửa đổi (`改正物流効率化法` 2025–2026)** — quá trình phối hợp giữa **Chủ hàng – Nhà vận tải – Kho bãi** đối mặt với 3 điểm nghẽn chính:

1. **Ùn tắc tại cửa kho (`荷待ち` — Nimachi):** Xe tải đến kho tự phát, tập trung vào giờ cao điểm gây xếp hàng chờ kéo dài nhiều giờ do thiếu cơ chế đặt lịch và kiểm soát sức chứa theo khung giờ (*Berth Slot Capacity*).
2. **Đứt gãy thông tin giữa Đường và Kho (Visibility Gap):** Quản lý kho không nắm được vị trí và thời gian dự kiến đến (*ETA*) của xe đang chạy; khi xe bị kẹt/trễ trên đường, cửa kho bị bỏ trống lãng phí trong khi xe đến sau bị dồn ứ.
3. **Thiếu dữ liệu tách bạch để quản trị & báo cáo tuân thủ:** Ghi chép thủ công hoặc chỉ dựa vào GPS/Geofence chỉ đo được *tổng thời gian xe lưu trú trong khuôn viên kho (`滞在時間`)*, không tách chính xác được **Thời gian chờ (`荷待ち時間`)** và **Thời gian bốc dỡ (`荷役時間`)** để kiểm soát mục tiêu ≤ 2 giờ/chuyến (≤ 1 giờ/lần giao nhận) và phục vụ báo cáo định kỳ của Chủ hàng đặc định (`特定荷主`).

---

## 3. Mục tiêu hệ thống (Solution Goals)

1. **Số hóa & chuẩn hóa vòng đời hành trình B2B theo lõi mở rộng:** Thiết kế lõi `Shipment ➔ Legs (Chặng) ➔ Milestones/Events (Mốc)` ngay từ đầu — vận hành mượt cho 1 chặng ở giai đoạn MVP và mở rộng tự nhiên sang đa chặng (Kho đi → Kho trung chuyển → Kho đích) mà không phải đập bỏ kiến trúc.
2. **Kiểm soát xung đột lịch bến kho:** Quản lý bến kho theo khung giờ, sức chứa và thuộc tính cửa kho (thường / lạnh / tải trọng), xử lý đồng thời chống đặt trùng slot (*Concurrency Control*).
3. **Liên kết dữ liệu hành trình xe với lịch bến kho:** Cập nhật tiến độ/tọa độ xe theo thời gian thực (qua giao diện tài xế hoặc GPS Simulator), tự động phát hiện nguy cơ **trễ slot (`ETA Delay Alert`)** để điều phối kho chủ động dời lịch/đổi cửa.
4. **Đo lường tự động & minh bạch KPI tuân thủ:** Ghi nhận tách bạch 6 mốc thời gian tại kho (`arrived_at`, `called_at`, `docked_at`, `loading_started_at`, `loading_ended_at`, `departed_at`) để tính chính xác `Thời gian chờ (荷待ち)` và `Thời gian bốc dỡ (荷役)`, tự động cảnh báo chuyến vượt ngưỡng 60 phút / 120 phút.

---

## 4. Các vai trò người dùng (Actors)

| Vai trò | Trách nhiệm chính trên hệ thống |
| :--- | :--- |
| **1. Chủ hàng / Nhà vận tải** *(Shipper / Carrier)* | Tạo chuyến hàng (`Shipment` gồm 1 hoặc nhiều chặng), đặt lịch slot bến kho, theo dõi tiến độ hành trình, nhận cảnh báo ngoại lệ và tải chứng từ/ảnh `ePOD`. |
| **2. Quản lý kho / Điều phối** *(Warehouse Operator / Admin)* | Cấu hình kho, danh sách cửa bến (`Berths`) và khung giờ; theo dõi bảng lịch bến kho kết hợp bản đồ xe đang đến; gọi xe vào cửa (*Calling*); xử lý ngoại lệ (dời slot/đổi cửa) và xem/xuất báo cáo KPI (`荷待ち`/`荷役`). |
| **3. Tài xế** *(Driver — Web Mobile / GPS Simulator)* | Xem chuyến được giao, chạy giả lập/gửi tọa độ GPS, thực hiện Check-in khi đến bãi, cập nhật các mốc bốc dỡ tại cửa kho và tải ảnh bằng chứng giao nhận (`ePOD`). |
| **4. Khách tra cứu công khai** *(Guest — Public Tracking)* | Tra cứu bằng mã chuyến hoặc mở link chia sẻ để xem tiến độ hành trình & ETA (chế độ chỉ đọc, ẩn thông tin nhạy cảm). |

---

## 5. Phạm vi dự án (In-Scope & Out-of-Scope)

### 5.1. In-Scope (Thuộc phạm vi triển khai trong 12 tuần)

* **Kiến trúc tổng thể:** Backend **Java (Spring Boot)** theo mô hình **Modular Monolith** (tách rõ 5 module: `shared` (gồm `auth`), `journey`, `berth`, `exception`, `reporting`) + Frontend tách riêng **React (TypeScript)** giao tiếp qua REST API chuẩn OpenAPI.
* **Lõi Hành trình (`Journey / Dotai Kanri`):**
  * Mô hình `Shipment ➔ Legs ➔ Milestones/Events` (hỗ trợ 1 chặng ở MVP và đa chặng ở Phase scale-up).
  * Trang theo dõi trực quan: Timeline theo mốc + Bản đồ lộ trình (có fallback khi thiếu GPS) + Link chia sẻ Public.
  * **GPS Simulator** phục vụ test & demo hành trình chuyển động, tính toán ETA và kích hoạt cảnh báo trễ slot.
* **Module Đặt lịch Bến kho (`Berth Reservation`):**
  * Quản lý danh mục Kho, Cửa bến (`Berth`), Khung giờ (`Time Slot`) và sức chứa.
  * Đặt lịch, dời lịch, hủy lịch với cơ chế khóa chống đặt trùng slot (*Optimistic/Pessimistic Locking*).
* **Vận hành tại bến & Quản lý Ngoại lệ (`Dock Lifecycle & Exceptions`):**
  * Vòng đời bến kho đầy đủ: `Booked ➔ Arrived (Check-in) ➔ Called ➔ Docked ➔ Loading Started ➔ Loading Ended ➔ Departed`.
  * Xử lý ngoại lệ: Trễ ETA, không đến (*No-show*), dời slot/đổi cửa kho, lưu nhật ký lịch sử (*Audit Trail*).
* **Dashboard & Báo cáo Tuân thủ (`Reporting & KPI`):**
  * Tự động tính toán `荷待ち時間` (Thời gian chờ) và `荷役時間` (Thời gian bốc dỡ) từng lần ghé & tổng theo chuyến.
  * Cảnh báo các chuyến vượt ngưỡng 60 phút / 120 phút, thống kê tỷ lệ đúng hẹn và xuất báo cáo CSV.

### 5.2. Out-of-Scope (Cố ý loại trừ để kiểm soát phạm vi)

* Không xây dựng ứng dụng Mobile Native (Android/iOS) — dùng giao diện Web Mobile responsive và GPS Simulator.
* Không tích hợp thiết bị IoT vật lý, camera nhận diện biển số hay dịch vụ SMS/LINE trả phí thật — dùng Notification Log / Webhook mock / Email giả lập.
* Không làm kế toán, tính cước vận tải, xuất hóa đơn (*Billing/Invoicing*) hoặc quản lý tồn kho chi tiết từng SKU (*WMS nội bộ*).
* Không sử dụng kiến trúc Microservices / Kafka phức tạp vượt quá nhu cầu của dự án 1 người / 12 tuần.

---

## 6. Lộ trình tổng quan 12 tuần (High-Level Roadmap)

| Giai đoạn | Tuần | Trọng tâm đầu ra |
| :--- | :--- | :--- |
| **Phase 1: Phân tích & Thiết kế** | Tuần 1 – 2 | Chốt Problem Statement, Domain Model (ERD), State Machine, Business Rules, API Spec (OpenAPI) và khung repo Java + Frontend. |
| **Phase 2: MVP 1 chặng (End-to-End)** | Tuần 3 – 6 | Luồng 1 chặng hoàn chỉnh: Quản lý kho/bến, đặt slot chống trùng, tạo chuyến, GPS Simulator + trang tracking Public (Timeline + Map), check-in & bốc dỡ tại kho + ePOD. |
| **Phase 3: Scale-up Đa chặng & Ngoại lệ** | Tuần 7 – 9 | Mở rộng Multi-leg (nhiều chặng qua kho trung chuyển), ETA Delay Alert tự động, luồng xử lý ngoại lệ (dời slot/No-show/đổi cửa), Portal B2B quản lý nhiều chuyến & chứng từ. |
| **Phase 4: Control Tower & Hoàn thiện** | Tuần 10 – 12 | Dashboard điều phối & KPI tuân thủ (`荷待ち`/`荷役` 1h–2h), Export CSV, tối ưu giao diện & fallback bản đồ, kiểm thử hồi quy (`正常系`/`異常系`), đóng gói tài liệu & demo. |

---

## 7. Tiêu chí hoàn thành (Definition of Done)

1. Vận hành thông suốt luồng end-to-end (cả 1 chặng và đa chặng): **Tạo chuyến ➔ Đặt slot bến kho (chống đặt trùng) ➔ Mô phỏng xe di chuyển & phát hiện trễ ETA ➔ Kho dời slot & gọi xe vào cửa ➔ Tài xế cập nhật bốc dỡ & ePOD ➔ Báo cáo hiển thị chính xác thời gian chờ (`荷待ち`) và bốc dỡ (`荷役`)**.
2. Bộ tài liệu kỹ thuật đồng bộ với mã nguồn trong `docs/` (Problem Statement, ERD, State Machine, API Spec, Test Evidence).
3. Có Unit Test và Integration Test kiểm chứng đầy đủ luồng bình thường (`正常系`) và ngoại lệ (`異常系`) cho các nghiệp vụ lõi: khóa slot đồng thời, chuyển đổi trạng thái hợp lệ/bất hợp lệ và công thức tính thời gian chờ/bốc dỡ.

---

## 8. Nguồn tham khảo nghiệp vụ (References)

* Bộ Y tế, Lao động & Phúc lợi Nhật Bản (MHLW) — *Cáo thị chuẩn cải thiện (改善基準告示)*: https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/koyou_roudou/roudoukijun/jikan/kaizen/index.html
* Bộ Đất đai, Hạ tầng, Giao thông & Du lịch Nhật Bản (MLIT) — *Cổng thông tin Luật Cải thiện Lưu thông Hàng hóa sửa đổi*: https://www.revised-logistics-act-portal.mlit.go.jp/
* MLIT — *Trang chính thức về Luật Cải thiện Lưu thông Hàng hóa*: https://www.mlit.go.jp/seisakutokatsu/freight/ryutsu03_hh_00097.html
* Hacobu — *MOVO Berth (Hệ thống đặt lịch bến kho)*: https://hacobu.jp/movo-berth
* Hacobu — *MOVO Fleet (Hệ thống quản lý động thái xe)*: https://hacobu.jp/movo-fleet
