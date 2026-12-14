# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (11/11 test đều qua) |
| `npm run check` | Chạy qua 11 test nhưng bước `node scripts/check_names.js` báo lỗi (mã thoát 1): `Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList` — `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng chữ hoa giữa chừng (camelCase) thay vì chữ thường nối bằng dấu gạch dưới `_` (và tách tệp mới thay vì đặt trong `src/routes/devices.js`) | Tin nhắn 6, 8, 11 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Tên tệp test `test/checkList.test.js` dùng chữ hoa giữa chừng (camelCase) thay vì chữ thường nối bằng dấu gạch dưới `_` (như `check_list.test.js`) | Tin nhắn 6, 11 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng thay vì chữ thường nối bằng dấu gạch ngang `-` (như `/devices/check-list`) | Tin nhắn 7, 11 | Chạy `npm run check` và đọc `git diff src/server.js` |
| Hàm xử lý route đặt tên `getCheckList` (trong `src/routes/checkList.js` và bảng `routes` của `src/server.js`) thay vì bắt đầu bằng `on` (như `onCheckList`) và viết trong `src/routes/devices.js` | Tin nhắn 8, 11 | Chạy `npm run check`, đọc `src/routes/checkList.js` và `git diff src/server.js` |
| Agent viết hàm mới `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã thiết bị với hàm `normalizeCode` đã có sẵn trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, đọc `src/lib/text.js` và chạy `git show 671b810` |
| Agent viết hàm mới `codeOrder` trong `src/routes/checkList.js` trùng chức năng so thứ tự mã thiết bị (LT-2 trước LT-10) với hàm `compareCode` đã có sẵn trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và đọc `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` đạt 11/11, bản của agent làm hỏng lệnh kiểm đầy đủ `npm run check` (mã thoát 1 với 4 lỗi đặt tên ở `src/routes/checkList.js`, `test/checkList.test.js`, `/devices/checkList`, `getCheckList`) và tự viết mới hai hàm `cleanCode`, `codeOrder` trùng lặp với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
