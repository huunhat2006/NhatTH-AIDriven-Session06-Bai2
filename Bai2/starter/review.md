# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test qua 11/11, nhưng `node scripts/check_names.js` chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (sai tên tệp `src/routes/checkList.js`, `test/checkList.test.js`; sai đường dẫn route `GET /devices/checkList`; sai tên hàm xử lý `getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` có chữ hoa giữa chừng thay vì chữ thường nối bằng dấu gạch ngang `-` | Tin nhắn 7 | Chạy `npm run check` và xem `git diff src/server.js` |
| Hàm xử lý route `getCheckList` không bắt đầu bằng `on` và đặt ở tệp riêng `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `npm run check`, xem `git diff src/server.js` và đọc `src/routes/checkList.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` (cùng `git show 671b810`) |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng xếp thứ tự mã với hàm `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` không đạt với 4 lỗi sai quy ước đặt tên (tệp, đường dẫn route, tên hàm xử lý) và agent viết mới 2 hàm trùng chức năng (`cleanCode`, `codeOrder`) thay vì dùng `normalizeCode`, `compareCode` trong `src/lib/text.js`. Cần trả lại để sửa đúng toàn bộ quy ước của nhóm trước khi nhận.
