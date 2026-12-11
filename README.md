# ADV-K24 — Session 05 Bài 06: Bàn giao sơ sài làm mất lịch sử

## Mục tiêu

Bổ sung bản bàn giao `docs/handoff.md` đầy đủ 6 mục — đặc biệt là quyết định nghiệp vụ của chị Linh mà mã nguồn giao diện không thể hiện (đổi giờ phải hủy mềm dòng cũ bằng `cancelled_at` và tạo dòng mới trong transaction) — sau đó mở hội thoại mới chỉ giao agent đọc `docs/handoff.md` để sửa hậu quả và kiểm chứng cả trường hợp đổi giờ thành công lẫn trùng giờ.

## Bảng đối chiếu hiện trạng trước khi sửa

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Số dòng sau khi đổi giờ | Không tăng (vẫn là 3 dòng) | Thêm một dòng mới (tăng lên 4 dòng) | `evidence/01-before-bug-show-bookings.png` → `evidence/03-after-reschedule-show-bookings.png` |
| 2 | Dòng lịch cũ `09:00–10:00` | Bị ghi đè thành `10:30–11:30`, mất lịch sử | Giữ nguyên `09:00–10:00` và ghi `cancelled_at` | `evidence/03-after-reschedule-show-bookings.png` |
| 3 | Dòng lịch mới | Không phát sinh dòng mới | Tạo dòng mới `id=4` với `10:30–11:30`, `cancelled_at=null` | `evidence/02-after-reschedule-ui.png`, `evidence/03-after-reschedule-show-bookings.png` |
| 4 | Đổi sang khung giờ bị trùng | Cần đảm bảo không hủy nhầm lịch cũ khi báo lỗi | Báo lỗi `409`, giữ nguyên lịch cũ (`cancelled_at=null`), không thêm dòng | `evidence/04-clash-test-ui.png`, `evidence/05-clash-test-show-bookings.png` |
| 5 | Bản bàn giao `docs/handoff.md` | Sơ sài (1 dòng) | Đủ 6 mục theo chuẩn bàn giao | `docs/handoff.md` |

## Cách chạy và kiểm chứng

```bash
npm install
npm run server
npm run dev
```

Mở `http://localhost:5190`. Xem dữ liệu bảng `bookings` bằng:

```bash
npm run show:bookings
```

## Tài liệu & Bằng chứng

- Bản bàn giao đầy đủ 6 mục: [docs/handoff.md](./docs/handoff.md)
- Nhật ký giao việc theo mẫu: [ai-log.md](./ai-log.md)
- Ảnh bằng chứng trong [`evidence/`](./evidence/):
  1. `01-before-bug-show-bookings.png` — Trước khi sửa: đổi giờ ghi đè dòng cũ `id=1`, làm mất lịch `09:00–10:00`.
  2. `02-after-reschedule-ui.png` — Sau khi sửa: giao diện **Lịch của tôi** cập nhật khung giờ mới `10:30–11:30`.
  3. `03-after-reschedule-show-bookings.png` — Sau khi sửa: `npm run show:bookings` có 4 dòng (`id=1` giữ `09:00–10:00` với `cancelled_at`, `id=4` là lịch mới `10:30–11:30`).
  4. `04-clash-test-ui.png` — Thử đổi sang khung giờ đã có người đặt (`12:00–13:00`): UI hiển thị lỗi `"Phòng đã có người đặt trong giờ này"`.
  5. `05-clash-test-show-bookings.png` — `npm run show:bookings` xác nhận lịch cũ `id=4` giữ nguyên `10:30–11:30` (`cancelled_at: null`), không sinh thêm dòng mới.
