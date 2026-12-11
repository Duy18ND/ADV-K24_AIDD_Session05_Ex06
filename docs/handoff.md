# Bản bàn giao — Sửa chức năng đổi giờ đặt phòng (Ex06)

## 1. Mục tiêu

Hoàn thiện chức năng **Đổi giờ** (`PATCH /api/bookings/:id/reschedule`) sao cho vẫn giữ đầy đủ lịch sử đặt phòng trong bảng `bookings` để lễ tân và quản trị có thể tra cứu lại khung giờ cũ (ví dụ lịch `09:00–10:00` trước khi đổi), đồng thời xử lý đúng trường hợp đổi sang giờ bị trùng.

## 2. Đã xong

- **Cơ sở dữ liệu (`server/db.js`)**: Bảng `bookings` đã có cột `cancelled_at TEXT` và tự động migrate nếu DB cũ chưa có cột này.
- **Giao diện (`src/MyBookings.jsx`, `src/styles.css`)**:
  - Đã có nút **Đổi giờ** mở form inline chọn `Từ` (`startTime`) và `Đến` (`endTime`), kiểm tra rỗng và kiểm tra `endTime > startTime`.
  - Đã gọi `PATCH /api/bookings/${id}/reschedule` và cập nhật state bằng `result.booking` trả về từ server (`prev.map((item) => (item.id === id ? result.booking : item))`), sau đó sắp xếp lại theo ngày và giờ bắt đầu.
  - Đã kiểm thử giao diện hiện tại: hiển thị lỗi đỏ dưới form khi API trả lỗi `409` hoặc `400`.
- **Phát hiện lỗi hiện tại (`server/index.js`)**:
  - Đã thử đổi giờ lịch `id=1` (`09:00–10:00` → `10:30–11:30`) và kiểm tra `npm run show:bookings`: số dòng vẫn là 3, dòng `id=1` bị ghi đè trực tiếp bằng `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?`, làm mất hoàn toàn lịch sử khung giờ `09:00–10:00`.

## 3. Còn lại

- Sửa logic xử lý của `PATCH /api/bookings/:id/reschedule` trong `server/index.js` để không ghi đè dòng cũ nữa mà thực hiện **hủy mềm dòng cũ + tạo dòng mới** theo quyết định đã chốt.
- Kiểm tra lại frontend (`src/MyBookings.jsx`) bảo đảm khi dòng mới có `id` mới (ví dụ `id=4` thay cho `id=1`), state trong UI giữ đúng `id` mới để lần đổi giờ/hủy lịch kế tiếp không bị `404`.
- Kiểm thử đủ cả trường hợp đổi giờ thành công và trường hợp đổi sang khung giờ bị trùng.

## 4. Quyết định đã chốt

1. **Quy tắc nghiệp vụ (chị Linh đã chốt — bắt buộc tuân thủ):**
   - **Không được `UPDATE` ghi đè `start_time` / `end_time` trên dòng cũ.**
   - Khi đổi giờ hợp lệ và không trùng:
     1. Đánh dấu hủy dòng cũ bằng cách ghi `cancelled_at = new Date().toISOString()` (`WHERE id = ? AND cancelled_at IS NULL`).
     2. Tạo một dòng lịch mới (`INSERT INTO bookings`) giữ nguyên `room_id`, `owner`, `title`, `date` từ dòng cũ và lưu `start_time`, `end_time` mới (`cancelled_at` là `NULL`).
     3. Hai thao tác `UPDATE` (hủy dòng cũ) và `INSERT` (tạo dòng mới) **bắt buộc bọc trong transaction SQLite (`BEGIN` ... `COMMIT`, lỗi thì `ROLLBACK`)** để đảm bảo tính nguyên tử.
2. **Hợp đồng API `PATCH /api/bookings/:id/reschedule`:**
   - Input JSON: `{ "startTime": "HH:MM", "endTime": "HH:MM" }`.
   - Validation: thiếu `startTime`/`endTime` hoặc `endTime <= startTime` → trả HTTP `400 { "error": "Thông tin chưa hợp lệ" }`.
   - Không tìm thấy lịch đang hoạt động (`id = ? AND cancelled_at IS NULL`) → trả HTTP `404 { "error": "Không tìm thấy" }`.
   - Kiểm tra trùng giờ: truy vấn lịch khác cùng `room_id`, cùng `date`, `cancelled_at IS NULL`, `id != ?`, `start_time < newEndTime AND end_time > newStartTime`.
     - Nếu trùng → trả HTTP `409 { "error": "Phòng đã có người đặt trong giờ này" }`, **lịch cũ giữ nguyên (`cancelled_at` vẫn `NULL`) và không tạo dòng mới**.
   - Thành công → trả HTTP `200 { "ok": true, "booking": <bản ghi mới với id mới> }`.
3. **Không đổi phạm vi tính năng:**
   - Giữ nguyên chức năng `GET /api/rooms`, `GET /api/bookings`, `POST /api/bookings`, `PATCH /api/bookings/:id/cancel` và giữ nguyên thiết kế giao diện hiện tại.

## 5. Bước tiếp

1. Mở `server/index.js`, tìm handler `PATCH /api/bookings/:id/reschedule`.
2. Thay câu lệnh `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?` bằng transaction `BEGIN` → `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` → `INSERT INTO bookings (...)` lấy `lastInsertRowid` → `COMMIT` (có `try/catch` với `ROLLBACK`).
3. Truy vấn lại bản ghi vừa tạo theo `newId` bằng `BOOKING_SELECT` và trả về `{ ok: true, booking }`.
4. Kiểm tra lại `src/MyBookings.jsx` xem có cần chỉnh gì khi `result.booking.id` khác `id` cũ hay không (chú ý `key={booking.id}` và `prev.map(...)`).
5. Chạy `npm run build` để đảm bảo không lỗi cú pháp/biên dịch.

## 6. Cách kiểm

1. **Reset dữ liệu sạch**: xóa `server/data.db` nếu có, khởi động `npm run server` và `npm run dev`.
2. **Kiểm trường hợp đổi giờ thành công**:
   - Đổi lịch `id=1` (`Phòng Sen`, `2026-12-14`, `09:00–10:00`) sang `10:30–11:30`.
   - Kiểm tra API trả `200`, `booking.id` là `4` (khác `1`), UI **Lịch của tôi** chỉ hiển thị 1 thẻ `Họp nhóm tuần` với giờ `10:30–11:30`.
   - Chạy `npm run show:bookings`:
     - Tổng số dòng tăng từ `3` lên `4`.
     - Dòng `id=1` vẫn giữ `start_time='09:00'`, `end_time='10:00'` và có giá trị `cancelled_at` (ISO timestamp).
     - Dòng `id=4` có `start_time='10:30'`, `end_time='11:30'` và `cancelled_at=null`.
3. **Kiểm trường hợp đổi sang giờ bị trùng**:
   - Tạo thêm 1 lịch ở `Phòng Sen`, ngày `2026-12-14`, giờ `12:00–13:00` (sẽ là `id=5`).
   - Thử đổi lịch `id=4` (`10:30–11:30`) sang `12:00–13:00` (hoặc `12:30–13:30`).
   - Kết quả phải có: API trả `409` với `"Phòng đã có người đặt trong giờ này"`, UI hiển thị thông báo lỗi ngay trên form đổi giờ.
   - Chạy `npm run show:bookings`: tổng số dòng vẫn là `5`, dòng `id=4` vẫn giữ nguyên `10:30–11:30` và `cancelled_at=null`.
