# BerthTrack B2B — Tổng hợp Thực hành Tuần 2

Kho lưu trữ dự án cá nhân **BerthTrack B2B** (Quản lý Hành trình Xe tải `動態管理` & Đặt lịch Bến kho `バース予約` theo chuẩn B2B Logistics Nhật Bản, sử dụng Java Spring Boot & React TypeScript).

## Nội dung chính Tuần 2

| Tài liệu | Nội dung tóm tắt |
| :--- | :--- |
| **[docs/evidence/t2-btvn1-prompts.md](docs/evidence/t2-btvn1-prompts.md)** | So sánh 3 mức prompt (**Tệ – Khá – Tốt**) và tổng hợp **5 prompt mẫu** (đặt vai trò, bối cảnh, ràng buộc `"chưa rõ"`, Few-shot, trích `file + dòng`) để phân tích luồng nghiệp vụ **Đặt & Dời lịch Bến kho (`BookSlot` / `RescheduleSlot`)**, kèm cải tiến prompt cũ từ Tuần 1. |
| **[docs/evidence/t2-btvn2-flow.md](docs/evidence/t2-btvn2-flow.md)** | Sơ đồ luồng xử lý hoàn chỉnh (Mermaid) cho chức năng **`BookSlot` & `RescheduleSlot`** (từ RBAC, Guard kho/tương thích, `PESSIMISTIC_WRITE`, `saveAndFlush()` đến `AFTER_COMMIT`) kèm bảng đối chiếu từng bước với tài liệu thiết kế `02`, `03`, `04`. |

*Ghi chú:* Toàn bộ ví dụ đều dùng dữ liệu giả lập, không chứa token hay thông tin cá nhân/khách hàng thật.
