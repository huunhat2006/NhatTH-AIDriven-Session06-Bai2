# Quy ước dự án device-api

## Lệnh

- Chạy API (mở http://localhost:3000/devices): `npm start`
- Chạy bộ test tự động: `npm test`
- Chạy kiểm đầy đủ (test và kiểm tên theo quy ước): `npm run check`
- Chạy riêng kiểm quy ước đặt tên: `node scripts/check_names.js`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`)
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON và đọc thân yêu cầu (`reply`, `replyError`, `readBody`)
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý
- `test/`: bộ test tự động (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`)

## Quy ước code

- Tên tệp mã nguồn và tệp test dùng chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route dùng chữ thường, nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`; trong `src/server.js` đặt route cố định trước route có `:code`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (như `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp mã và so tên người phải dùng hàm có sẵn trong `src/lib/text.js` (`normalizeCode`, `compareCode`, `sameName`), không viết hàm mới trùng chức năng.
- Trả kết quả thành công gọi `reply` (`{ "ok": true, "data": ... }`), trả lỗi gọi `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay `data/devices.json` hay để code thử nghiệm ghi vào tệp này: đây là sổ mượn thật của nhóm (test đã tự chép sang thư mục tạm qua biến `DEVICE_DATA`).
- Không sửa `scripts/check_names.js` để cho qua kiểm tra: đây là luật chung của nhóm, sai tên thì sửa mã nguồn.
- Không cài thêm gói npm bên ngoài (`npm install`): dự án viết bằng Node thuần (`node:http`).
- Không tự commit thay Nam: Nam cần xem diff trước khi commit.
