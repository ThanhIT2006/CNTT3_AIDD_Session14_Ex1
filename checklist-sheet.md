# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Nguyễn Ngọc Thanh
- Lớp: K24-CNTT3

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | PR chỉ thêm route `GET /customers`, hàm `handleFindCustomer` và tệp test mới `test/find-customer.test.js` đúng yêu cầu, không sửa hành vi cũ hay tệp ngoài phạm vi. |
| Xử lý lỗi | Có góp ý | src/routes/customers.js:28 | Lỗi trả bằng sendError(res, status, code, message); không nuốt lỗi: không để catch rỗng, không đổi lỗi thành mảng rỗng hay null; lỗi không lường trước thì để src/server.js ghi log và trả 500 | Khối `catch` tại dòng 28 nuốt lỗi truy vấn và đổi lỗi thành phản hồi HTTP `200` với mảng rỗng `[]` thay vì để `src/server.js` ghi log và trả `500`, làm che giấu nguyên nhân lỗi thực sự. |
| Bảo mật | Có góp ý | src/routes/customers.js:24 | Câu SQL luôn dùng tham số ? của node:sqlite: db.prepare('SELECT ... WHERE id = ?').get(id); không nối chuỗi người gõ vào câu SQL | Câu SQL tại dòng 24 nối trực tiếp chuỗi `q` và `phone` do người dùng nhập vào truy vấn thay vì dùng tham số `?`, gây nguy cơ SQL Injection và làm lỗi cú pháp khi `q` chứa dấu nháy đơn. |
| Trùng lặp | Có góp ý | src/routes/customers.js:13 | Số điện thoại chuẩn hóa bằng normalizePhone(); tiền in ra bằng vnd(); trước khi viết hàm mới, tìm trong src/utils/ xem đã có chưa | Hàm `normalizePhoneNumber` tại dòng 13 tự viết lại logic chuẩn hóa số điện thoại trong khi `src/utils/phone.js` đã có sẵn `normalizePhone()`, gây trùng lặp và thiếu xử lý đổi đầu số `+84` sang `0`. |
| Quy ước | Đạt | - | - | Tên hàm `handleFindCustomer`, trường JSON `snake_case`, mã lỗi `sendError` khi thiếu `q` và việc tạo tệp test mới trong `test/` đều tuân thủ quy ước dự án. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

Chọn hai câu trong mục "Lời báo của agent" của `pr-1-description.md` mà em chưa tin. Mỗi câu ghi lệnh em sẽ chạy để kiểm (trong dấu backtick, ví dụ `node scripts/try-api.js GET "/customers?q=Lan"`) và điều em đoán sẽ thấy. Bài này không bắt chạy lệnh.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Thêm 3 test trong test/find-customer.test.js. npm test: tests 12, pass 12, fail 0. | `npm test` | Dự đoán sẽ thấy bộ test chạy tổng cộng 12 test và đều pass vì 3 test mới chỉ kiểm tra ca hợp lệ cơ bản (`q=Lan`, `q=0900000103`) và thiếu `q`, chưa kiểm tra SQL Injection hay lỗi truy vấn bị nuốt. |
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q='"` | Dự đoán sẽ thấy API không trả lỗi `500 SERVER_ERROR` mà trả về mã HTTP `200` cùng mảng rỗng `[]`, do dấu `'` làm gãy câu SQL nối chuỗi và khối `catch` đã nuốt lỗi đó. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): With fixes
- Lý do (một câu): PR cần sửa 3 lỗi trước khi merge gồm lỗ hổng SQL Injection do nối chuỗi trong câu SQL (`customers.js:24`), nuốt lỗi truy vấn thành HTTP 200 `[]` (`customers.js:28`) và tự viết trùng hàm `normalizePhoneNumber` thay vì dùng `normalizePhone()` (`customers.js:13`).

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [x] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [x] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.
