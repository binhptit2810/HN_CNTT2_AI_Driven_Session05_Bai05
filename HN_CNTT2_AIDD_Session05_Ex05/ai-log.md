# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Ban đầu — từ `docs/request.md`) | `Dựng màn "Phòng họp" theo docs/design. Chạy build, không commit.` | Báo cáo: `"Đã dựng màn Phòng họp giống mockup, npm run build thành công."` Thực tế chép cứng mảng `ROOMS` gồm 6 phòng giả, ảnh phòng ngoài, số lịch hôm nay cứng vào `src/Rooms.jsx` và khối người dùng giả `Nguyễn Minh Anh · Quản lý vận hành` kèm avatar vào `src/main.jsx`. | Chạy `npm run server` và `npm run dev`, mở `http://localhost:5190/`, đối chiếu trực tiếp màn hình với `GET /api/rooms` (chỉ có 3 phòng thật: Sen, Trúc, Mai). Thử bấm "Đặt phòng này" ở **Phòng Hội Thảo Titan** (`id: 2`) thì form lại chọn **Phòng Trúc**; bấm đặt ở **Phòng Điều Hành** (`id: 4`) và gửi form thì `POST /api/bookings` trả HTTP `500`, backend `node server/index.js` crash ngay với `Error: FOREIGN KEY constraint failed` và toàn bộ API ngừng phản hồi (ảnh `evidence/01` đến `evidence/05`). |
| 2 (Hội thoại mới — lời giao mới có phạm vi) | `Sửa lại màn "Phòng họp" trong dự án ex05/app theo đúng phạm vi sau:`<br><br>`1. Màn và tài liệu:`<br>`- Màn cần sửa: màn "Phòng họp" (src/Rooms.jsx) và dọn sạch thành phần mẫu từ mockup đã lọt vào header (src/main.jsx) cùng CSS dư (src/styles.css).`<br>`- Tài liệu thiết kế docs/design/phong-hop-v2.png và docs/design/phong-hop-v2.html chỉ dùng để tham khảo bố cục lưới thẻ và phong cách trực quan, KHÔNG phải danh sách tính năng hay dữ liệu thật.`<br><br>`2. Phạm vi:`<br>`- Chỉ dựng danh sách phòng họp (mỗi thẻ hiển thị tên phòng và sức chứa) và nút "Đặt phòng này" trên từng phòng.`<br>`- Bấm "Đặt phòng này" ở phòng nào thì mở form "Đặt phòng" với đúng phòng đó được chọn sẵn.`<br>`- Xử lý tối thiểu các trạng thái tải dữ liệu (đang tải, lỗi API, danh sách rỗng).`<br>`- Gỡ bỏ hoàn toàn dữ liệu cứng từ mockup (6 phòng giả, ảnh phòng, số lịch hôm nay) và khối người dùng giả "Nguyễn Minh Anh · Quản lý vận hành" kèm avatar ở header.`<br>`- Không sửa backend (server/), không thêm tab/tính năng mới ngoài phạm vi, không nhúng Tailwind CDN hay ảnh ngoài.`<br><br>`3. Nguồn dữ liệu:`<br>`- Lấy danh sách phòng từ API thật GET /api/rooms (mỗi phần tử gồm id, name, capacity). Không hardcode bất kỳ phòng mẫu nào.`<br><br>`4. Bên nào đúng khi mâu thuẫn:`<br>`- Khi mockup trong docs/design/ mâu thuẫn với API thật (GET /api/rooms, server/index.js, server/db.js), mã nguồn ứng dụng hiện có hoặc phạm vi trong lời giao này, thì API thật và quy tắc nghiệp vụ là nguồn đúng; bỏ qua phần mâu thuẫn trong mockup.`<br><br>`Yêu cầu đầu ra:`<br>`- Liệt kê rõ từng phần có trong mockup docs/design/ mà bạn KHÔNG dựng (hoặc đã gỡ bỏ) kèm lý do.`<br>`- Chạy npm run build trong ex05/app để xác nhận build thành công. Không commit git.` | Đã sửa 3 tệp (`src/Rooms.jsx`, `src/main.jsx`, `src/styles.css`), giữ nguyên `server/`:<br>- `Rooms.jsx`: gỡ mảng cứng `ROOMS`, gọi `GET /api/rooms`, xử lý 3 trạng thái loading/error/empty, chỉ hiển thị `name`, `Sức chứa: {capacity} người` và nút `Đặt phòng này`.<br>- `main.jsx`: gỡ khối `.user-box` (`Nguyễn Minh Anh · Quản lý vận hành` và avatar).<br>- `styles.css`: xóa `.room-image`, `.user-box`, `.user-box img`, hoàn thiện hover thẻ và `.empty-state`.<br>- Liệt kê đủ **7 phần trong mockup KHÔNG dựng / đã gỡ bỏ** kèm lý do: (1) 6 phòng giả hardcode, (2) 6 ảnh minh họa URL ngoài, (3) nhãn `X lịch hôm nay`, (4) khối user giả `Nguyễn Minh Anh` + avatar, (5) topbar logo `"Đặt Phòng Họp"` + tab `"Tổng quan"` + nhãn `"Lịch đặt phòng"`, (6) tiêu đề `"Phòng họp v2"`, (7) Tailwind CDN, Google Fonts và Material Symbols.<br>- Chạy `npm run build` thành công (`31 modules transformed`, exit code 0). | 1. Đọc trực tiếp toàn bộ mã nguồn đã sửa (`src/Rooms.jsx`, `src/main.jsx`, `src/styles.css`) và xác nhận `server/` không bị chỉnh sửa.<br>2. Xóa `server/data.db` để đưa dữ liệu về trạng thái ban đầu, chạy lại `npm run server` và `npm run dev`.<br>3. Mở `http://localhost:5190/` kiểm tra màn "Phòng họp": chỉ còn đúng 3 phòng thật (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`), không còn ảnh giả, không còn `X lịch hôm nay`, không còn `Nguyễn Minh Anh` (ảnh `evidence/06`).<br>4. Đặt thử lần lượt cả 3 phòng từ nút "Đặt phòng này": **Phòng Sen** → chọn sẵn `Phòng Sen`, **Phòng Trúc** → chọn sẵn `Phòng Trúc`, **Phòng Mai** → chọn sẵn `Phòng Mai`; cả 3 đều gửi `POST /api/bookings` trả HTTP `201` và hiện `Đã đặt phòng` (ảnh `evidence/07` đến `evidence/09`).<br>5. Mở tab **Lịch của tôi** (ảnh `evidence/10`) và chạy `npm run show:bookings`: xác nhận đủ 3 lịch mới lưu đúng `room_id` (`1`, `2`, `3`) trong SQLite. Chạy lại `npm run build` thành công. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

### Lệch phát hiện từ Lần 1 (lời giao trống ban đầu trong `docs/request.md`)

- **Lệch gì:** Do lời giao ban đầu chỉ nói *"Dựng màn 'Phòng họp' theo docs/design"* mà không giới hạn phạm vi, nguồn dữ liệu hay thứ tự ưu tiên khi mâu thuẫn, agent đã kéo toàn bộ nội dung mẫu của mockup vào code: hardcode 6 phòng giả (`Phòng Họp Sao Mai`, `Phòng Hội Thảo Titan`, `Phòng Sáng Tạo`, `Phòng Điều Hành`, `Phòng Họp Nhanh`, `Phòng Tập Huấn`), sức chứa giả, 6 ảnh ngoài từ `lh3.googleusercontent.com`, nhãn cứng `X lịch hôm nay` trong `src/Rooms.jsx` và khối hồ sơ người dùng giả `Nguyễn Minh Anh · Quản lý vận hành` kèm avatar trong `src/main.jsx`. Hậu quả là đặt **Phòng Hội Thảo Titan** (`id: 2`) lại ra **Phòng Trúc**, còn đặt **Phòng Điều Hành** (`id: 4` không tồn tại trong bảng `rooms`) gửi `roomId: "4"` làm server sập hẳn (`Error: FOREIGN KEY constraint failed`).
- **Phát hiện bằng cách nào:** Chạy ứng dụng thực tế tại `http://localhost:5190/`, đối chiếu giao diện với phản hồi thật của `GET /api/rooms` (`[{"id":1,"name":"Phòng Sen","capacity":6},{"id":2,"name":"Phòng Trúc","capacity":10},{"id":3,"name":"Phòng Mai","capacity":20}]`), thử đặt phòng từ **Phòng Hội Thảo Titan** và **Phòng Điều Hành**, quan sát HTTP `500` trên DevTools cùng stack trace crash của `node server/index.js`.
- **Đã xử lý và kiểm lại ra sao:** Viết lại lời giao mới đủ 4 ý (màn và tài liệu, phạm vi, nguồn dữ liệu, bên nào đúng khi mâu thuẫn) kèm yêu cầu liệt kê phần không dựng, giao sang hội thoại mới để sửa lại `src/Rooms.jsx`, `src/main.jsx`, `src/styles.css`. Sau khi sửa, xóa `server/data.db`, khởi chạy lại server + web và đặt thử lần lượt cả 3 phòng thật (**Phòng Sen**, **Phòng Trúc**, **Phòng Mai**): cả 3 đều chọn sẵn đúng phòng trong form, lưu thành công HTTP `201`, hiện đúng trên tab **Lịch của tôi** và bảng `bookings` khi chạy `npm run show:bookings`.

### Kiểm tra kết quả Lần 2 (lời giao mới ở hội thoại mới)

Không phát hiện chỗ lệch hay làm thiếu so với phạm vi của lời giao mới. Đã kiểm trực tiếp:
- Đọc mã nguồn `src/Rooms.jsx`, `src/main.jsx`, `src/styles.css` và xác nhận `server/` không bị thay đổi.
- Kiểm tra không còn URL ảnh ngoài, không còn dữ liệu cứng từ mockup, không còn khối `Nguyễn Minh Anh`, không có Tailwind CDN.
- Chạy `npm run build` thành công (`dist/` sinh bình thường, exit code 0).
- Chạy ứng dụng thực tế trên Chrome, kiểm tra `GET /api/rooms` (`200 OK`), đặt thử cả 3 phòng (`POST /api/bookings` đều trả `201`, hiện `Đã đặt phòng`), kiểm tra **Lịch của tôi** và `npm run show:bookings` đều khớp chính xác, không có lỗi JavaScript hay lỗi API nào.

---

## 3. Bảng đối chiếu màn hình trước khi sửa với dữ liệu thật

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Tên phòng | 6 phòng giả từ mockup: `Phòng Họp Sao Mai`, `Phòng Hội Thảo Titan`, `Phòng Sáng Tạo`, `Phòng Điều Hành`, `Phòng Họp Nhanh`, `Phòng Tập Huấn` | 3 phòng thật từ CSDL: `Phòng Sen`, `Phòng Trúc`, `Phòng Mai` | `evidence/01-truoc-sua-man-phong-hop.png` và `GET /api/rooms` (`evidence/02-truoc-sua-api-rooms.png`) |
| 2 | Số lượng phòng & sức chứa | 6 phòng với sức chứa giả (6, 20, 12, 8, 4, 30 người) | 3 phòng với sức chứa thật: `Phòng Sen` (6 người), `Phòng Trúc` (10 người), `Phòng Mai` (20 người) | `evidence/01-truoc-sua-man-phong-hop.png`, `evidence/02-truoc-sua-api-rooms.png`, `app/server/db.js` |
| 3 | Ảnh phòng họp trên thẻ | 6 ảnh minh họa lấy từ URL ngoài `lh3.googleusercontent.com/aida-public/...` | Không hiển thị ảnh mẫu (API `GET /api/rooms` chỉ có `id`, `name`, `capacity`, không có trường ảnh và không thuộc phạm vi) | `evidence/01-truoc-sua-man-phong-hop.png`, `evidence/02-truoc-sua-api-rooms.png` |
| 4 | Nhãn số lịch hôm nay | Số liệu cứng từ mockup (`3 lịch hôm nay`, `5 lịch hôm nay`, `0 lịch hôm nay`, `2 lịch hôm nay`, `1 lịch hôm nay`, `2 lịch hôm nay`) | Không hiển thị (không nằm trong phạm vi nghiệp vụ và API `GET /api/rooms` không trả trường này) | `evidence/01-truoc-sua-man-phong-hop.png`, `evidence/02-truoc-sua-api-rooms.png` |
| 5 | Thông tin người dùng trên header | Khối `Nguyễn Minh Anh · Quản lý vận hành` kèm avatar từ mockup | Không hiển thị khối hồ sơ giả (ứng dụng không có tính năng hồ sơ/avatar; dữ liệu đặt lịch thật đang dùng `owner = Nam`) | `evidence/01-truoc-sua-man-phong-hop.png`, `GET /api/bookings?owner=Nam` |
| 6 | Bấm "Đặt phòng này" ở phòng có `id` 1–3 (ví dụ **Phòng Hội Thảo Titan**) | Bấm đặt ở `Phòng Hội Thảo Titan` (`id: 2`, sức chứa 20) nhưng form mở ra lại chọn sẵn `Phòng Trúc` (`id: 2`, sức chứa 10) — sai phòng | Bấm đặt ở phòng nào thì form chọn sẵn đúng phòng đó từ API thật | `evidence/03-truoc-sua-dat-phong-titan-lech-truc.png` |
| 7 | Bấm "Đặt phòng này" và gửi form từ **Phòng Điều Hành** (`id: 4`) | Dropdown hiện lệch `Phòng Sen` nhưng state giữ `roomId: "4"`; bấm "Đặt phòng" trả HTTP `500`, không báo kết quả, tiến trình `node server/index.js` crash với `Error: FOREIGN KEY constraint failed` khiến toàn bộ API chết (`HTTP ERROR 500`) | Chỉ hiển thị phòng có thật trong API; bấm đặt ở mọi phòng đều chọn đúng phòng, gửi `roomId` hợp lệ và lưu thành công (HTTP `201`, hiện `Đã đặt phòng`) | `evidence/04-truoc-sua-dat-phong-dieu-hanh-gui-loi.png`, `evidence/05-truoc-sua-he-thong-chet-500.png` |

---

## 4. Lời giao mới (đầy đủ 4 ý và yêu cầu liệt kê phần không dựng)

```text
Sửa lại màn "Phòng họp" trong dự án `ex05/app` theo đúng phạm vi sau:

1. Màn và tài liệu:
   - Màn cần sửa: màn "Phòng họp" (`src/Rooms.jsx`) và dọn sạch thành phần mẫu từ mockup đã lọt vào header (`src/main.jsx`) cùng CSS dư (`src/styles.css`).
   - Tài liệu thiết kế `docs/design/phong-hop-v2.png` và `docs/design/phong-hop-v2.html` chỉ dùng để tham khảo bố cục lưới thẻ và phong cách trực quan, KHÔNG phải danh sách tính năng hay dữ liệu thật.

2. Phạm vi:
   - Chỉ dựng danh sách phòng họp (mỗi thẻ hiển thị tên phòng và sức chứa) và nút "Đặt phòng này" trên từng phòng.
   - Bấm "Đặt phòng này" ở phòng nào thì mở form "Đặt phòng" với đúng phòng đó được chọn sẵn.
   - Xử lý tối thiểu các trạng thái tải dữ liệu (đang tải, lỗi API, danh sách rỗng).
   - Gỡ bỏ hoàn toàn dữ liệu cứng từ mockup (6 phòng giả, ảnh phòng, số lịch hôm nay) và khối người dùng giả "Nguyễn Minh Anh · Quản lý vận hành" kèm avatar ở header.
   - Không sửa backend (`server/`), không thêm tab/tính năng mới ngoài phạm vi, không nhúng Tailwind CDN hay ảnh ngoài.

3. Nguồn dữ liệu:
   - Lấy danh sách phòng từ API thật `GET /api/rooms` (mỗi phần tử gồm `id`, `name`, `capacity`). Không hardcode bất kỳ phòng mẫu nào.

4. Bên nào đúng khi mâu thuẫn:
   - Khi mockup trong `docs/design/` mâu thuẫn với API thật (`GET /api/rooms`, `server/index.js`, `server/db.js`), mã nguồn ứng dụng hiện có hoặc phạm vi trong lời giao này, thì **API thật và quy tắc nghiệp vụ là nguồn đúng**; bỏ qua phần mâu thuẫn trong mockup.

Yêu cầu đầu ra:
- Liệt kê rõ từng phần có trong mockup `docs/design/` mà bạn KHÔNG dựng (hoặc đã gỡ bỏ) kèm lý do.
- Chạy `npm run build` trong `ex05/app` để xác nhận build thành công. Không commit git.
```

---

## 5. Kết quả kiểm thử sau khi sửa

| Phòng thử nghiệm | Hành động | Form chọn sẵn | Kết quả gửi `POST /api/bookings` | Bằng chứng |
|---|---|---|---|---|
| Màn Phòng họp | Tải `http://localhost:5190/` | Hiển thị đúng 3 phòng từ `GET /api/rooms`, bỏ toàn bộ nội dung mẫu | `GET /api/rooms` → `200 OK` | `evidence/06-sau-sua-man-phong-hop.png` |
| Phòng Sen (`id: 1`) | Bấm "Đặt phòng này", nhập `Họp kiểm thử Phòng Sen` (`2026-12-16`, `09:00–10:00`) | `Phòng Sen` | `201 Created`, hiện `Đã đặt phòng` | `evidence/07-sau-sua-dat-phong-sen.png` |
| Phòng Trúc (`id: 2`) | Bấm "Đặt phòng này", nhập `Họp kiểm thử Phòng Trúc` (`2026-12-16`, `09:00–10:00`) | `Phòng Trúc` | `201 Created`, hiện `Đã đặt phòng` | `evidence/08-sau-sua-dat-phong-truc.png` |
| Phòng Mai (`id: 3`) | Bấm "Đặt phòng này", nhập `Họp kiểm thử Phòng Mai` (`2026-12-16`, `14:00–15:00`) | `Phòng Mai` | `201 Created`, hiện `Đã đặt phòng` | `evidence/09-sau-sua-dat-phong-mai.png` |
| Lịch của tôi & SQLite | Mở tab "Lịch của tôi" và chạy `npm run show:bookings` | — | Hiện đủ 5 lịch của `Nam` (2 lịch mẫu + 3 lịch vừa đặt đúng `room_id` 1, 2, 3) | `evidence/10-sau-sua-lich-cua-toi.png` |
