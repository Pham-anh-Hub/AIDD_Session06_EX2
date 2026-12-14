# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | 11/11 qua |
| `npm run check` | test qua, kiểm tên sai 4 chỗ |

## Chỗ sai quy ước

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Sai tên tệp: `checkList.js`, `checkList.test.js` | 6 | `npm run check` |
| Sai đường dẫn: `/devices/checkList` | 7 | `npm run check` |
| Sai tên hàm: `getCheckList` | 8 | `npm run check` |
| Trùng hàm: `cleanCode` (đã có `normalizeCode`) | 4 | Đọc mã nguồn |
| Trùng hàm: `codeOrder` (đã có `compareCode`) | 4 | Đọc mã nguồn |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` xanh nhưng `npm run check` báo 4 chỗ sai tên, và agent viết trùng 2 hàm đã có.