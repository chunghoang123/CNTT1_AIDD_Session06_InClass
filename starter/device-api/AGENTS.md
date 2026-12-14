# Quy ước repo device-api

## Lệnh
- Mở API cục bộ ở cổng 3000: `npm start`
- Chạy bộ kiểm thử tự động: `npm test`
- Kiểm quy ước tên tệp, đường dẫn route và hàm xử lý: `node scripts/check_names.js`
- Chạy kiểm đầy đủ (test và kiểm tên) trước khi bàn giao: `npm run check`
- Kiểm tra danh sách tệp thay đổi: `git status`
- Đọc chi tiết thay đổi trước khi bàn giao: `git diff`

## Cấu trúc thư mục
- `src/server.js`: khởi tạo HTTP server (`createServer`) và bảng `routes` (đường dẫn cố định đặt trước đường dẫn có tham số)
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị qua `readDevices`, `writeDevices` (ưu tiên biến `DEVICE_DATA` khi test)
- `src/lib/text.js`: hàm xử lý chuỗi dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả JSON `reply`, `replyError` và đọc thân JSON `readBody`
- `data/devices.json`: tệp dữ liệu sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý
- `test/start_server.js`: hàm `startServer` chép dữ liệu ra thư mục tạm và mở server cổng trống cho `test/devices.test.js`, `test/text.test.js`

## Quy ước code
- Tên mọi tệp `.js` trong `src` và `test` dùng chữ thường nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `check_list.test.js`, `devices.test.js` (không dùng camelCase hay dấu gạch ngang).
- Đường dẫn route API dùng chữ thường nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow`, `/devices/check-list` (không viết hoa giữa chừng; route cố định đặt trước `/devices/:code` trong `routes` của `src/server.js`).
- Hàm xử lý route đặt tên bắt đầu bằng `on` ghép tên việc như `onListDevices`, `onGetDevice`, viết trong `src/routes/devices.js` và khai báo vào `routes` của `src/server.js`.
- Tái sử dụng hàm có sẵn trong `src/lib/text.js`: gọi `normalizeCode` để chuẩn hóa mã, `compareCode` để xếp thứ tự mã (`LT-2` trước `LT-10`), `sameName` để đối chiếu tên người mượn; không viết hàm mới trùng chức năng.
- Phản hồi HTTP gọi `reply` (`{ "ok": true, "data": ... }`) và `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`; đọc thân JSON bằng `readBody`; đọc/ghi dữ liệu qua `readDevices`, `writeDevices`; test HTTP dùng `startServer` ở `test/start_server.js`.

## Không được làm
- Không sửa tay và không để code hay test ghi trực tiếp vào `data/devices.json`: đây là sổ mượn thật của nhóm (khi test phải chạy qua bản sao tạm của `test/start_server.js`).
- Không sửa, xóa hay nới lỏng `scripts/check_names.js`: đây là quy tắc kiểm tên chung của nhóm, sai tên thì phải sửa tên cho đúng.
- Không cài thêm gói npm ngoài (`npm install` gói mới): dự án chỉ dùng module chuẩn của Node (`node:http`, `node:fs`, `node:test`).
- Không tự chạy `git commit` thay Nam: giữ nguyên thay đổi chưa commit để Nam đọc `git diff` rồi mới commit.
