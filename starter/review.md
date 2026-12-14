# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` — 11/11 qua, nhưng lệnh này chỉ chạy test, chưa kiểm tên |
| `npm run check` | mã thoát 1; in `Kiểm tên: 4 chỗ sai` — lệnh kiểm đầy đủ của nhóm (test + `scripts/check_names.js`) CHƯA ĐẠT |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` và `test/checkList.test.js` viết hoa giữa chừng; đúng quy ước phải là `check_list.js` / `check_list.test.js` | Tin 6: tên tệp chữ thường, nối bằng dấu gạch dưới | `npm run check` in `Sai tên tệp: src/routes/checkList.js`; đọc tệp `src/routes/checkList.js` |
| Đường dẫn route `/devices/checkList` viết hoa giữa chừng; đúng phải là `/devices/check-list` | Tin 7: đường dẫn route chữ thường, nối bằng dấu gạch ngang | `npm run check` in `Sai đường dẫn route: GET /devices/checkList`; đọc bảng `routes` trong `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on`; đúng phải là `onCheckList` | Tin 8: hàm xử lý route đặt tên `on` + việc | `npm run check` in `Sai tên hàm xử lý: getCheckList`; đọc `src/routes/checkList.js` |
| Hàm `cleanCode` (trong `checkList.js`) viết lại việc chuẩn hóa mã đã có ở `normalizeCode`; hàm `codeOrder` viết lại `compareCode` (`src/lib/text.js`) | Tin 4: gọi hàm có sẵn, đừng viết lại | Đọc `src/routes/checkList.js` so với `src/lib/text.js` (cùng chuẩn hóa mã và so mã) |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Bản agent qua `npm test` (11/11) nhưng `npm run check` — lệnh kiểm đầy đủ của nhóm — mã thoát 1 vì bốn chỗ đặt tên trái quy ước (tệp, đường dẫn route, hàm xử lý) và viết lại hai hàm đã có (`cleanCode` trùng `normalizeCode`, `codeOrder` trùng `compareCode`). Trả lại để đổi tên theo quy ước và dùng lại `normalizeCode`, `compareCode`.
