# Quy ước dự án device-api

## Lệnh
- `npm test`: chạy bộ test (node:test), phải xanh trước khi giao việc tiếp.
- `npm run check`: chạy test và kiểm tên (`scripts/check_names.js`) — lệnh kiểm đầy đủ của nhóm.
- `npm start`: mở API ở http://localhost:3000.
- `git status --short`: xem thay đổi trước khi giao việc.

## Cấu trúc thư mục
- `src/server.js`: bảng `routes` và máy chủ http.
- `src/routes/`: mỗi nhóm route một tệp, ví dụ `src/routes/devices.js`.
- `src/lib/text.js`: hàm xử lý mã và tên (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: trả JSON (`reply`, `replyError`, `readBody`).
- `src/store/device_store.js`: đọc, ghi `data/devices.json`.
- `scripts/check_names.js`: kiểm tên tệp, route, hàm xử lý theo quy ước.
- `test/`: mỗi nhóm một tệp test, chạy bằng `npm test`.

## Quy ước code
- Tên tệp chữ thường, nối bằng dấu gạch dưới: `device_store.js`, tệp test là `devices.test.js`.
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang: `/devices/:code/borrow`.
- Tên hàm xử lý route bắt đầu bằng `on` và việc: `onListDevices`.
- Chuẩn hóa và xếp mã dùng `normalizeCode`, `compareCode` có sẵn ở `src/lib/text.js`, không viết hàm mới.

## Không được làm
- Không sửa `data/devices.json`: đây là sổ mượn thật của nhóm (test tự chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js`: đây là luật tên chung, sai tên thì sửa tên.
- Không cài gói npm ngoài: API chạy bằng Node thuần (`node:http`).
- Không tự commit thay Nam: Nam đọc diff rồi mới commit.
