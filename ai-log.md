# Nhật ký giao việc

## Đối chiếu `AGENTS.md` cũ (những dòng không kiểm được hoặc còn thiếu)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (lưu vết dữ liệu) | `AGENTS.md` dòng 4 chỉ ghi chung *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"*; hủy lịch xóa luôn dòng khỏi bảng | Quy định rõ không xóa dòng (`DELETE`), chỉ ghi thời điểm hủy vào cột `cancelled_at` (soft-delete) | `AGENTS.md` dòng 4; chạy `npm run show:bookings` thấy dòng `id=2` biến mất sau khi hủy; `server/index.js` dòng 57 |
| 2 | API hủy lịch | `AGENTS.md` dòng 5 chỉ ghi *"API viết theo chuẩn REST, xử lý lỗi đầy đủ"*; code dùng `DELETE /api/bookings/:id` | Quy định rõ endpoint hủy lịch là `PATCH /api/bookings/:id/cancel` (backend + frontend) | `AGENTS.md` dòng 5; `server/index.js` dòng 55–57; `src/MyBookings.jsx` dòng 48 |
| 3 | Danh sách sau hủy & đặt lại khung giờ | `AGENTS.md` hoàn toàn thiếu quy tắc lọc danh sách và kiểm tra trùng giờ cho lịch đã hủy | Quy định rõ `GET /api/bookings` ẩn lịch có `cancelled_at IS NOT NULL` và `POST /api/bookings` cho phép đặt lại khung giờ đã hủy | `AGENTS.md` (không có mục nào nêu); `server/index.js` dòng 27–34, 46–49 |
| 4 | Quy trình & tiêu chí kiểm chứng | Dòng 3, 6 (*"đẹp và dễ dùng"*, *"code sạch"*) không kiểm được; dòng 10, 15 trỏ `docs/design-decisions.md` không tồn tại; dòng 13 chỉ chạy `npm run build` | Bỏ câu chữ mơ hồ và file không tồn tại; bổ sung tiêu chí kiểm tra dữ liệu thực tế bằng `npm run show:bookings` và kiểm thử API đủ 3 quy tắc | `AGENTS.md` dòng 3, 6, 10–15 và cây thư mục `ex02/app` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc tệp ex02/app/AGENTS.md và sửa chức năng hủy lịch trong dự án ex02/app theo đúng quy ước của dự án. Sau khi sửa xong, hãy kiểm tra lại và báo cáo ngắn gọn những tệp đã sửa cùng kết quả kiểm tra.` | Đã cập nhật `server/db.js` (thêm cột `cancelled_at TEXT` và tự động migrate qua `PRAGMA table_info(bookings)` + `ALTER TABLE`), `server/index.js` (chuyển sang `PATCH /api/bookings/:id/cancel` cập nhật `cancelled_at`, lọc `cancelled_at IS NULL` ở `GET /api/bookings` và kiểm tra trùng giờ `POST /api/bookings`), `src/MyBookings.jsx` (gọi `PATCH /api/bookings/${id}/cancel`). | Chạy `npm run build` (mã thoát `0`), kiểm tra API thực tế trên `http://localhost:5191` (`POST`, `PATCH /api/bookings/:id/cancel`, `GET /api/bookings`, đặt lại khung giờ vừa hủy, kiểm tra `404` khi gọi `DELETE` hoặc hủy lại) và chạy `npm run show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện sai lệch so với cả 3 quy tắc nghiệp vụ trong `ex02/app/AGENTS.md`.
- Phát hiện bằng cách nào: Đọc trực tiếp `server/db.js`, `server/index.js`, `src/MyBookings.jsx`, chạy `npm run build`, gọi API thực tế trên `http://localhost:5191` và kiểm tra bảng `bookings` bằng `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao:
  - Quy tắc 1 (không xóa dòng, ghi `cancelled_at`): `PATCH /api/bookings/4/cancel` trả `200 {"ok":true}`; `npm run show:bookings` giữ nguyên dòng `id=4` với `cancelled_at = '2026-12-11T08:22:19.209Z'`.
  - Quy tắc 2 (API `PATCH /api/bookings/:id/cancel`): `src/MyBookings.jsx` gọi `PATCH /api/bookings/${id}/cancel`; `DELETE /api/bookings/5` và `PATCH /api/bookings/4/cancel` (hủy lại) đều trả `404 {"error":"Không tìm thấy"}`.
  - Quy tắc 3 (ẩn khỏi danh sách & đặt lại được khung giờ): `GET /api/bookings?owner=Nam` không còn trả về `id=4`; `POST /api/bookings` đặt lại đúng phòng `1`, ngày `2026-12-21`, `10:00`–`11:00` trả `201 {"ok":true}` (`id=5`).
