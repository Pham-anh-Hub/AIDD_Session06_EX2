# device-api: quy ước của nhóm

## Lệnh
- Chạy API: `npm start` (mở http://localhost:3000/devices)
- Chạy test: `npm test`
- Kiểm đầy đủ trước khi báo xong: `npm run check` (chạy test rồi kiểm tên, cần 0 test hỏng và 0 chỗ sai tên)
- Chỉ kiểm tên: `node scripts/check_names.js`
- Xem thay đổi để Nam đọc diff: `git diff`

## Cấu trúc thư mục
- `src/server.js`: bảng `routes`, khai báo mọi route; đường dẫn cố định đặt trước đường dẫn có `:code`
- `src/routes/devices.js`: hàm xử lý route
- `src/lib/text.js`: hàm mã thiết bị `normalizeCode` (chuẩn hóa mã), `compareCode` (xếp mã, LT-2 trước LT-10), `sameName`
- `src/lib/reply.js`: `reply` (trả kết quả), `replyError` (trả lỗi)
- `src/store/device_store.js`: đọc ghi dữ liệu (`readDevices`, `writeDevices`)
- `data/devices.json`: sổ mượn thật của nhóm
- `scripts/check_names.js`: luật kiểm tên chung của nhóm
- `test/start_server.js`: mở API cho test, chép dữ liệu ra thư mục tạm

## Quy ước code
- Tên tệp (cả test) chữ thường, nối bằng dấu gạch dưới: `device_store.js`, `devices.test.js`
- Đường dẫn API chữ thường, nối bằng dấu gạch ngang: `/devices/:code/borrow`
- Hàm xử lý route đặt tên `on` + việc: `onListDevices`, viết trong `src/routes/devices.js`
- Trả kết quả bằng `reply` dạng `{ "ok": true, "data": ... }`; trả lỗi bằng `replyError` dạng `{ "ok": false, "code", "message" }`
- Cần chuẩn hóa hay xếp mã thì gọi `normalizeCode`, `compareCode` trong `src/lib/text.js`, tên người thì `sameName`
- Node thuần với `node:http`, dữ liệu là tệp JSON

## Không được làm
- Không sửa tay `data/devices.json` và không để code hay lệnh thử ghi vào đó: là sổ mượn thật (test tự chép dữ liệu ra thư mục tạm)
- Không viết lại hàm có sẵn trong `src/lib/text.js`: nhóm dặn dùng hàm sẵn có, tránh trùng chức năng
- Không sửa `scripts/check_names.js` cho qua: sai tên thì sửa tên
- Không cài thêm gói npm: repo chỉ dùng Node thuần
- Không `git commit`: Nam đọc diff rồi mới commit