# Quy ước dự án `ex02/app`

## 1. Tổng quan cấu trúc dự án

- Frontend (React + Vite): `src/main.jsx`, `src/Rooms.jsx`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/styles.css`. Proxy `/api` trỏ tới `http://localhost:5191` (`vite.config.js`).
- Backend (Node HTTP + `node:sqlite`): `server/index.js`, `server/db.js`, dữ liệu lưu tại `server/data.db`.
- Công cụ kiểm tra dữ liệu: `npm run show:bookings` (chạy `server/show-bookings.js`, in toàn bộ bảng `bookings`).
- Tài liệu thiết kế duy nhất của dự án là tệp `AGENTS.md` này (dự án không có `docs/design-decisions.md`).

## 2. Quy tắc nghiệp vụ bắt buộc (Đặt & Hủy lịch)

1. **Hủy lịch bằng soft-delete (không xóa dòng dữ liệu):**
   - Bảng `bookings` trong `server/db.js` phải có cột `cancelled_at TEXT` (mặc định `NULL`). Nếu `server/data.db` đã tồn tại từ trước mà chưa có cột `cancelled_at`, `server/db.js` phải tự động kiểm tra (ví dụ qua `PRAGMA table_info(bookings)`) và chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` khi khởi động.
   - Tuyệt đối **không** dùng `DELETE FROM bookings` khi hủy lịch.
   - Khi hủy lịch, giữ nguyên dòng trong bảng `bookings` và chỉ cập nhật `cancelled_at` thành thời điểm hủy (chuỗi thời gian ISO 8601, ví dụ `new Date().toISOString()`).

2. **API hủy lịch cố định:**
   - Endpoint hủy lịch là `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
   - Nếu `:id` không tồn tại hoặc đã hủy trước đó (`cancelled_at IS NOT NULL`), trả về `404` với `{error: 'Không tìm thấy'}` (hoặc thông báo lỗi rõ ràng).
   - Nếu hủy thành công, cập nhật `cancelled_at` và trả về `200` với `{ok: true}`.
   - Giao diện `src/MyBookings.jsx` khi người dùng xác nhận `"Chắc chắn hủy"` phải gọi `PATCH /api/bookings/${id}/cancel`.

3. **Ẩn lịch đã hủy khỏi danh sách & cho phép đặt lại khung giờ:**
   - `GET /api/bookings` chỉ trả về các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`, kết hợp điều kiện `b.owner = ?` nếu có query `owner`).
   - `POST /api/bookings` khi kiểm tra trùng giờ (`clash`) chỉ xét các lịch chưa hủy (`AND cancelled_at IS NULL`), để khung giờ của lịch đã hủy có thể đặt lại được.

## 3. Quy trình làm việc và tiêu chí kiểm chứng

1. **Đọc đúng tệp trước khi sửa:** Kiểm tra `server/db.js`, `server/index.js`, `server/show-bookings.js`, `src/MyBookings.jsx` và `src/BookingForm.jsx` để đảm bảo frontend, API và SQLite nhất quán.
2. **Kiểm tra build frontend:** Chạy `npm run build` trong `ex02/app` và đảm bảo thoát mã `0`, không có lỗi cú pháp.
3. **Kiểm chứng đủ 3 quy tắc trên server + dữ liệu thực tế:**
   - Khởi động server (nếu cổng `5191` đang chạy tiến trình cũ thì khởi động lại hoặc kiểm tra đúng code mới) và kiểm tra:
     - Gọi `PATCH /api/bookings/:id/cancel` thành công (`200`), giao diện gọi đúng `PATCH /api/bookings/:id/cancel`.
     - Chạy `npm run show:bookings`: dòng vừa hủy vẫn còn trong bảng `bookings` và có giá trị ở cột `cancelled_at`.
     - Gọi `GET /api/bookings`: lịch đã hủy không còn xuất hiện trong danh sách.
     - Gọi `POST /api/bookings` với đúng `roomId`, `date`, `startTime`, `endTime` của lịch vừa hủy: đặt lại thành công (`201`).
4. **Ghi nhật ký:** Cập nhật `ai-log.md` (nếu tệp tồn tại hoặc theo mẫu `../../templates/ai-log.md`) ghi rõ các thay đổi và bằng chứng đã kiểm tra.
