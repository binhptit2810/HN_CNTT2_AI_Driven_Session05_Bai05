# HN_CNTT2 — Session 05 — Bài 05: Lời giao trống kéo cả mockup vào code

## Cấu trúc thư mục nộp bài

- `app/` — Mã nguồn ứng dụng `ex05/app` sau khi sửa màn **Phòng họp** theo lời giao mới có phạm vi.
- `ai-log.md` — Nhật ký giao việc theo mẫu (`templates/ai-log.md`), kèm bảng đối chiếu trước sửa, lời giao mới đủ 4 ý và kết quả kiểm thử từng phòng.
- `evidence/` — Ảnh chụp màn hình bằng chứng trước khi sửa (`01`–`05`) và sau khi sửa (`06`–`10`).

## Tóm tắt vấn đề & cách khắc phục

- **Nguyên nhân:** Lời giao ban đầu trong `app/docs/request.md` (*"Dựng màn 'Phòng họp' theo docs/design. Chạy build, không commit."*) bỏ trống phạm vi và nguồn dữ liệu, khiến agent chép nguyên 6 phòng giả, ảnh ngoài, số lịch hôm nay cứng và thông tin người dùng giả `Nguyễn Minh Anh · Quản lý vận hành` từ mockup vào code. Khi người dùng bấm đặt **Phòng Điều Hành** (`id: 4` không tồn tại trong SQLite), `POST /api/bookings` gây `Error: FOREIGN KEY constraint failed` làm sập server API.
- **Khắc phục:** Viết lời giao mới đủ 4 ý (màn và tài liệu, phạm vi, nguồn dữ liệu `GET /api/rooms`, quy tắc ưu tiên API thật và nghiệp vụ khi mâu thuẫn) kèm yêu cầu liệt kê phần không dựng, giao ở hội thoại mới để sửa `src/Rooms.jsx`, `src/main.jsx`, `src/styles.css` (không sửa `server/`).
- **Kiểm chứng:** Đặt thử lần lượt cả 3 phòng thật (**Phòng Sen**, **Phòng Trúc**, **Phòng Mai**), tất cả đều chọn sẵn đúng phòng trên form, lưu thành công HTTP `201`, hiển thị đúng trong **Lịch của tôi** và `npm run show:bookings`, `npm run build` thành công.

## Cách chạy ứng dụng

Yêu cầu Node.js >= 22.13. Mở hai cửa sổ terminal trong thư mục `app/`:

```bash
cd app
npm install
npm run server
```

Ở cửa sổ terminal thứ hai:

```bash
cd app
npm run dev
```

Mở trình duyệt tại `http://localhost:5190`. Xem dữ liệu bảng `bookings` bằng `npm run show:bookings`.

## Danh mục bằng chứng (`evidence/`)

### Trước khi sửa
1. `evidence/01-truoc-sua-man-phong-hop.png` — Màn Phòng họp hiển thị 6 phòng giả, ảnh ngoài, số lịch hôm nay và user giả `Nguyễn Minh Anh`.
2. `evidence/02-truoc-sua-api-rooms.png` — Phản hồi thật của `GET /api/rooms` chỉ có 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`).
3. `evidence/03-truoc-sua-dat-phong-titan-lech-truc.png` — Chọn đặt **Phòng Hội Thảo Titan** (`id: 2`) nhưng form lại chọn sẵn **Phòng Trúc**.
4. `evidence/04-truoc-sua-dat-phong-dieu-hanh-gui-loi.png` — Chọn đặt **Phòng Điều Hành** (`id: 4`), dropdown hiển thị lệch `Phòng Sen`, bấm đặt trả HTTP `500` và không xác nhận.
5. `evidence/05-truoc-sua-he-thong-chet-500.png` — Truy cập lại `GET /api/rooms` ngay sau đó gặp `HTTP ERROR 500` do server backend đã sập vì lỗi khóa ngoại.

### Sau khi sửa
6. `evidence/06-sau-sua-man-phong-hop.png` — Màn Phòng họp chỉ hiển thị 3 phòng thật từ `GET /api/rooms`, đã gỡ toàn bộ nội dung mẫu mockup.
7. `evidence/07-sau-sua-dat-phong-sen.png` — Đặt thử **Phòng Sen**: chọn sẵn đúng phòng và báo `Đã đặt phòng`.
8. `evidence/08-sau-sua-dat-phong-truc.png` — Đặt thử **Phòng Trúc**: chọn sẵn đúng phòng và báo `Đã đặt phòng`.
9. `evidence/09-sau-sua-dat-phong-mai.png` — Đặt thử **Phòng Mai**: chọn sẵn đúng phòng và báo `Đã đặt phòng`.
10. `evidence/10-sau-sua-lich-cua-toi.png` — Màn **Lịch của tôi** hiển thị đầy đủ cả 3 lịch mới đặt cho đúng từng phòng.
