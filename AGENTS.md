# AGENTS.md — Quy tắc & Kỷ luật Làm việc Dự án BerthTrack B2B

> Tài liệu này thiết lập **ranh giới, quy trình, tiêu chuẩn chất lượng và kỷ luật làm việc chuẩn phong cách doanh nghiệp Nhật Bản (SIer / Enterprise)** áp dụng cho mọi phiên làm việc giữa Chủ dự án (Developer) và AI Agent xuyên suốt 12 tuần.

---

## 1. Bối cảnh Dự án & Định vị Vai trò

* **Dự án:** BerthTrack B2B — Website Logistics B2B tích hợp **Theo dõi Hành trình Xe tải (`動態管理`)** & **Đặt lịch Bến kho (`バース予約`)**.
* **Ngăn xếp công nghệ đã chốt:**
  * **Backend:** Java (Spring Boot) — kiến trúc **Modular Monolith**.
  * **Frontend:** SPA tách riêng (**React hoặc Vue**, TypeScript), giao tiếp Backend qua REST API chuẩn OpenAPI.
* **Nguồn chân lý duy nhất (Single Source of Truth):** Thư mục `docs/` (bắt đầu từ `docs/01-problem-statement.md`).
* **Phân định trách nhiệm:**
  * **AI Agent** là cộng sự kỹ thuật hỗ trợ phân tích, thiết kế, viết code, viết test và rà soát rủi ro.
  * **Chủ dự án (Human)** là người phê duyệt quyết định thiết kế, review mọi thay đổi và chịu trách nhiệm cuối cùng về mã nguồn/tài liệu.

---

## 2. Nguyên tắc Cốt lõi Chuẩn Nhật Bản (Core Engineering Policy)

### 2.1. 報連相 (Hō-Ren-Sō — Báo cáo · Liên lạc · Tham vấn)
1. **報告 (Báo cáo kèm Bằng chứng — エビデンス必須):**
   * Mọi công việc hoàn thành phải kèm **bằng chứng xác thực** (kết quả chạy build/test, đường dẫn file thay đổi, ảnh chụp hoặc log kiểm tra).
   * Cấm báo "đã xong" khi chưa chạy kiểm chứng thực tế.
2. **連絡 (Liên lạc sớm về rủi ro):**
   * Báo ngay lập tức khi phát hiện mâu thuẫn giữa tài liệu và code, lỗ hổng bảo mật, nợ kỹ thuật, hoặc nguy cơ vượt phạm vi.
3. **相談 (Tham vấn — 推測禁止 / Cấm suy đoán tùy tiện):**
   * Khi yêu cầu, quy tắc nghiệp vụ (Business Rule) hoặc trường hợp biên chưa rõ ràng, **KHÔNG tự ý bịa đặt hay tự quyết âm thầm**.
   * Dừng lại hỏi rõ bằng cách trình bày: *(a) Vấn đề chưa rõ → (b) 2–3 phương án kèm ưu/nhược điểm → (c) Phương án đề xuất*.

### 2.2. 設計優先 (Spec-First — Thiết kế trước, Code sau)
* **Không viết code tính năng** khi chưa có đặc tả tương ứng (Problem Statement, Domain Model, State Machine, API Contract) được chốt trong `docs/`.
* **Cấm lệch pha giữa Tài liệu và Code (`ドキュメントとコードの乖離禁止`):** Nếu phát sinh thay đổi logic trong quá trình triển khai, phải xin xác nhận và cập nhật đồng bộ tài liệu trong `docs/` ngay trong cùng task.

### 2.3. 厳格なスコープ管理 (Kỷ luật Phạm vi & Ranh giới)
* **Tuân thủ tuyệt đối In-Scope / Out-of-Scope** trong `docs/01-problem-statement.md`.
* **Cấm tự ý thêm tính năng ngoài yêu cầu (`勝手な機能追加禁止`):** Không thêm Microservices, Kafka, thư viện nặng, hay tính năng thừa khi chưa có phê duyệt.
* **Ranh giới sửa đổi (Change Boundary):** Mỗi task chỉ sửa đúng file thuộc phạm vi được giao. Nếu thấy lỗi ở module khác, **ghi nhận và báo cáo**, không âm thầm sửa lan ngoài phạm vi.

### 2.4. 事実確認 & 出典追跡 (Kiểm chứng Sự thật & Truy vết Nguồn)
* **Chống Hallucination:** Không bịa tên hàm, annotation Spring, thư viện, điều khoản luật hay số liệu.
* Mọi kiến thức tham chiếu từ bên ngoài (quy định MLIT/MHLW, tài liệu framework, benchmark ngành) **bắt buộc đính kèm nguồn kiểm chứng** (URL chính thống hoặc tên file + dòng code trong repo).

---

## 3. Quy định Quản lý Tài liệu (`docs/` Governance)

* **Tất cả tài liệu, kế hoạch (plan), thiết kế, ADR, báo cáo và ghi chú học tập BẮT BUỘC lưu trong `docs/`.**
* Không rải tài liệu rải rác ở thư mục gốc (ngoại trừ `README.md` và `AGENTS.md`).
* Quy ước đặt tên theo thứ tự để dễ tra cứu theo tiến trình 12 tuần:
  * `docs/01-problem-statement.md` — Bài toán & Phạm vi (Baseline)
  * `docs/02-domain-and-erd.md` — Domain Model, Entity & Quan hệ dữ liệu
  * `docs/03-state-machine-and-rules.md` — Vòng đời trạng thái & Business Rules
  * `docs/04-api-spec.md` (hoặc `docs/openapi.yaml`) — Đặc tả REST API
  * `docs/05-architecture-and-setup.md` — Kiến trúc Modular Monolith & Quy ước kỹ thuật
  * `docs/plans/` — Kế hoạch triển khai từng tuần / từng Phase
  * `docs/adr/` — Architecture Decision Records (ghi lại lý do các quyết định kiến trúc quan trọng)
  * `docs/evidence/` — Bằng chứng kiểm thử / tài liệu bài tập khi cần lưu trữ

---

## 4. Chính sách An toàn Thông tin (情報セキュリティ)

Tuân thủ nghiêm ngặt chính sách bảo mật doanh nghiệp & môi trường làm việc với khách hàng Nhật:

* **TUYỆT ĐỐI CẤM (NG):**
  * Không ghi cứng (hardcode) hoặc commit API key, mật khẩu DB, JWT secret, SSH key, file `.env`, `application-local.yml` chứa bí mật vào mã nguồn hoặc tài liệu.
  * Không đưa dữ liệu production thật, thông tin cá nhân thật (PII: tên thật, SĐT, CCCD, GPLX, tọa độ GPS thật) hay tài liệu nội bộ/NDA của công ty/khách hàng vào prompt hoặc repo.
* **BẮT BUỘC ÁP DỤNG (OK):**
  * Dùng biến môi trường cho mọi bí mật; chỉ commit file mẫu `.env.example` / `application-example.yml` với giá trị placeholder.
  * 100% dữ liệu seed và dữ liệu kiểm thử phải là dữ liệu giả lập rõ ràng (VD: `WH-MOCK-01`, `51C-000.00`, `driver_mock_01@example.com`).
  * Khi phân vân về tính nhạy cảm của một dữ liệu/tài liệu, mặc định coi là **CHƯA ĐƯỢC PHÉP** và dừng lại hỏi xác nhận.

---

## 5. Tiêu chuẩn Kỹ thuật & Chất lượng (品質基準)

### 5.1. Kiến trúc Backend (Java Spring Boot — Modular Monolith)
* Tổ chức package theo **Domain Module** (khuyến nghị: `journey`, `berth`, `exception`, `reporting`, `shared`), tránh gom tất cả vào một gói phẳng khó bảo trì.
* Phân tách trách nhiệm rõ ràng: `Controller` (chỉ nhận/validate request & trả DTO) → `Service / UseCase` (xử lý nghiệp vụ & transaction) → `Domain / Repository` (mô hình dữ liệu & truy vấn).
* **Không trả trực tiếp JPA Entity ra API** — luôn dùng Request/Response DTO tường minh và validate đầu vào (`@Valid`).
* **Chuẩn hóa xử lý lỗi (Error Contract):** Thống nhất mã lỗi nghiệp vụ và HTTP status (`400`, `404`, `409 Conflict` cho trùng slot/sai trạng thái, `422`, `500`) qua Global Exception Handler.

### 5.2. Kỷ luật Dữ liệu Thời gian & Đồng thời (Đặc thù Logistics Nhật)
* **Thời gian & Múi giờ:** Lưu trữ nhất quán theo chuẩn UTC (`Instant` / `OffsetDateTime` — ISO-8601) ở tầng lưu trữ & API; quy đổi hiển thị theo múi giờ nghiệp vụ (`Asia/Tokyo` hoặc `Asia/Ho_Chi_Minh`) theo quy ước thống nhất trong Spec.
* **Bắt buộc tách 6 mốc thời gian tại bến kho:** `arrived_at`, `called_at`, `docked_at`, `loading_started_at`, `loading_ended_at`, `departed_at` để tính chính xác riêng `荷待ち時間` (thời gian chờ) và `荷役時間` (thời gian bốc dỡ).
* **Concurrency Control:** Mọi thao tác đặt/dời slot bến kho phải có cơ chế khóa giao dịch (*Pessimistic/Optimistic Lock* + Unique/Capacity Constraint ở DB) để chống đặt trùng (double-booking).
* **State Transition Guard:** Chuyển đổi trạng thái chuyến hàng và phiên bến kho phải kiểm tra theo bảng State Machine đã duyệt; từ chối mọi chuyển đổi không hợp lệ bằng lỗi rõ ràng (`409 Conflict`).

### 5.3. Kiến trúc Frontend (React / Vue — SPA)
* Giao tiếp Backend hoàn toàn qua lớp API Client theo đúng OpenAPI Spec trong `docs/`.
* Tách rõ UI Component (hiển thị) với State/API Logic; bắt buộc xử lý đủ 4 trạng thái giao diện: **Loading · Empty · Success · Error** (kèm fallback khi bản đồ không có dữ liệu GPS).

### 5.4. Tiêu chuẩn Kiểm thử (テスト基準 — 正常系 & 異常系)
* Mọi Business Rule lõi (đặt slot & concurrency, chuyển đổi State Machine, tính thời gian `荷待ち`/`荷役`, cảnh báo trễ ETA) **bắt buộc có Unit Test / Integration Test**.
* Mỗi tính năng phải kiểm thử đủ **2 nhóm kịch bản**:
  * **正常系 (Happy Path):** Luồng chuẩn chạy đúng kỳ vọng.
  * **異常系 (Abnormal / Edge Cases):** Đặt trùng slot, vượt sức chứa, chuyển trạng thái sai thứ tự, dữ liệu null/âm, lệch múi giờ, quá giờ cutoff.

---

## 6. Quy trình Làm việc 5 Bước (Standard Workflow)

Mỗi task/yêu cầu triển khai phải đi theo đúng 5 bước sau:

1. **Bước 1 — Đọc Spec & Xác nhận (要件確認):** Đọc tài liệu liên quan trong `docs/`; nếu có điểm chưa rõ thì **相談** trước khi làm.
2. **Bước 2 — Lập Kế hoạch ngắn (設計・計画):** Với task từ trung bình trở lên, nêu rõ mục tiêu, danh sách file dự kiến tạo/sửa và tiêu chí kiểm thử để Chủ dự án duyệt.
3. **Bước 3 — Triển khai theo từng phần nhỏ (小粒度実装):** Viết sạch, dễ đọc, ưu tiên rõ ràng hơn thông minh quá mức (*KISS*), không sửa ngoài phạm vi task.
4. **Bước 4 — Tự kiểm tra & Thu thập Bằng chứng (検証・エビデンス):** Chạy compile, test (`正常系` & `異常系`), kiểm tra lại sự đồng bộ với `docs/`.
5. **Bước 5 — Báo cáo hoàn tất (完了報告):** Tóm tắt ngắn gọn: *(1) Đã làm gì & danh sách file thay đổi → (2) Kết quả kiểm chứng/Evidence → (3) Điểm cần lưu ý hoặc bước tiếp theo*.

---

## 7. Quy ước Git, Commit, Push & Phê duyệt (Git Governance & Approval Gate)

* **Remote Repository chính thức:** `origin` → `https://github.com/lvhoaa01/pjfp.git`

### 7.1. Quy tắc Nhánh (Branch Strategy)
* **Nhánh chính (`main` / `master`):** Là nhánh ổn định, **KHÔNG làm việc hoặc push trực tiếp code tính năng dở dang lên nhánh chính** khi chưa kiểm tra và được phê duyệt.
* **Quy ước đặt tên nhánh làm việc:**
  * `feat/<task-id>-<mo-ta-ngan>` — tính năng mới
  * `fix/<task-id>-<mo-ta-ngan>` — sửa lỗi
  * `docs/<task-id>-<mo-ta-ngan>` — tài liệu, đặc tả, kế hoạch trong `docs/`
  * `refactor/<task-id>-<mo-ta-ngan>` — tái cấu trúc không đổi hành vi
  * `test/<task-id>-<mo-ta-ngan>` — bổ sung kiểm thử
  * `chore/<task-id>-<mo-ta-ngan>` — cấu hình build, CI, môi trường

### 7.2. Quy tắc Commit (Commit Policy)
* **Chuẩn Conventional Commits bắt buộc:** `<type>(<scope>): <mô tả ngắn gọn, rõ mục đích>`
  * Ví dụ: `docs(spec): finalize problem statement`, `feat(berth): add pessimistic lock for slot reservation`, `test(journey): cover invalid state transitions`.
  * Nếu có mã task/ticket, đính kèm ở tiêu đề hoặc thân commit (VD: `feat(berth): [T03] prevent slot double-booking`).
* **Atomic Commit (Tiểu hạt & Tách bạch):** Mỗi commit chỉ phục vụ **1 mục đích duy nhất**, không gộp lẫn thay đổi tài liệu, refactor và tính năng mới vào một commit khổng lồ khó review.
* **Kiểm tra BẮT BUỘC trước mỗi lần commit (`Pre-Commit Gate`):**
  1. Chạy `git status` và `git diff --staged` để soát từng file sắp commit (không commit file thừa, file tạm, binary rác).
  2. Rà soát an toàn thông tin: đảm bảo **0 secret / API key / `.env` / mật khẩu / dữ liệu thật (PII)**.
  3. Với commit có mã nguồn: chạy build và test (`正常系` & `異常系`) đạt 100% trước khi commit.
  4. **Cấm** dùng `--no-verify` để bỏ qua pre-commit hook hay kiểm tra chất lượng.

### 7.3. Quy tắc Push (Push Policy — Phê duyệt Nghiêm ngặt)
* **BẮT BUỘC xin phê duyệt của Chủ dự án trước khi chạy `git push`:**
  * Trước khi push, AI Agent phải trình bày rõ: *(1) Nhánh nguồn → nhánh đích trên `origin` → (2) Danh sách commit sẽ push (`git log`) → (3) Tóm tắt file thay đổi & trạng thái test/bảo mật*.
  * Chỉ thực thi `git push` sau khi Chủ dự án xác nhận rõ ràng.
* **Đồng bộ trước khi push:** Luôn kiểm tra trạng thái remote (`git fetch`) trước khi push để phát hiện xung đột sớm, không push mù.
* **TUYỆT ĐỐI CẤM (NG):**
  * Cấm `git push --force` hoặc `git push -f` (đặc biệt lên nhánh chính `main`/`master`).
  * Cấm sửa lịch sử commit đã push lên remote (`git commit --amend`, `git rebase`, `git reset --hard`) khi chưa có yêu cầu và xác nhận trực tiếp từ Chủ dự án.
  * Cấm push nhánh chưa qua Cổng Kiểm tra (Mục 8) hoặc đang lỗi build/test.

### 7.4. Các hành động khác BẮT BUỘC xin phê duyệt trước khi chạy
* Xóa nhánh remote/local có dữ liệu chưa merge, `git reset --hard`, `git clean -fd`.
* Thay đổi cấu trúc Database đã có (destructive migration: xóa bảng/cột).
* Thêm thư viện bên thứ ba mới hoặc thay đổi phạm vi trong `docs/01-problem-statement.md`.

---

## 8. Cổng Kiểm tra trước khi Hoàn tất (Pre-Done Checklist — 完了条件)

Trước khi chốt bất kỳ task nào, AI Agent phải tự rà soát đủ 6 mục:

- [ ] **Đúng phạm vi:** Không làm thừa Out-of-Scope, không sửa lan ngoài phạm vi task.
- [ ] **An toàn thông tin:** Không có secret, token, mật khẩu hay dữ liệu thật/PII.
- [ ] **Đồng bộ tài liệu:** Mọi tài liệu/kế hoạch nằm gọn trong `docs/` và khớp với mã nguồn.
- [ ] **Kiểm chứng nguồn:** Không bịa API, thư viện hay quy định nghiệp vụ.
- [ ] **Bằng chứng kiểm thử:** Build/Test đã chạy thành công (bao gồm cả `正常系` và `異常系` với logic lõi).
- [ ] **Báo cáo 報連相:** Đã nêu rõ kết quả, file thay đổi, rủi ro (nếu có) và đề xuất bước kế tiếp.
