# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Trần Đăng Việt · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story

Là thành viên nhóm sử dụng màn hình "Việc của nhóm" trên app di động, mình muốn tìm việc theo tên (kể cả khi gõ không dấu, khác hoa thường hoặc thừa dấu cách) và lọc theo người phụ trách, trạng thái xong và khoảng ngày hạn trên `GET /tasks`, để nhanh chóng tìm đúng việc cần xử lý trong buổi họp tuần.

## Tiêu chí chấp nhận

Chạy trong thư mục repo với dữ liệu gốc `data/tasks.json` (việc `#1` đến `#6`). Mỗi tiêu chí gồm lệnh gọi và kết quả mong đợi:

1. Tìm kiếm cơ bản theo một phần tên việc: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, trả về việc `#1, #5`.
2. Tìm kiếm không phân biệt chữ hoa, chữ thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, trả về việc `#1, #5`.
3. Tìm kiếm gõ không dấu (có `đ` → `d`): `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, trả về việc `#1, #5`.
4. Tìm kiếm gõ không dấu một phần tên khác: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, trả về việc `#4`.
5. Tìm kiếm có khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, trả về việc `#1, #5`.
6. Tham số tìm rỗng (như khi xóa hết chữ trong ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả về đủ 6 việc `#1, #2, #3, #4, #5, #6`.
7. Chỉ tìm trong `title`, không tìm theo tên người phụ trách (không có kết quả): `node scripts/try-request.js GET "/tasks?q=Nam"` → HTTP 200, trả về `[]`.
8. Lọc theo người phụ trách (`assignee_id`): `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả về việc `#2, #3`.
9. Lọc theo khoảng ngày hạn (`due_from`, `due_to`), loại việc chưa có hạn (`due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả về việc `#2, #3, #5` (không có `#4`).
10. Kết hợp tìm kiếm không dấu và lọc `done`: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, trả về việc `#5` (loại `#1` vì đã xong).
11. Kết hợp lọc theo người phụ trách và khoảng ngày hạn: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả về việc `#2, #3`.
12. Kết hợp bộ lọc không có kết quả (việc duy nhất của `#1` có `due_date: null`): `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"` → HTTP 200, trả về `[]`.
13. Đầu vào sai cho `assignee_id`: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
14. Đầu vào sai ngày không có thật cho `due_from`: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.
15. Đầu vào sai khoảng ngày (`due_from > due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
16. Gửi tham số lạ không hỗ trợ: `node scripts/try-request.js GET "/tasks?status=open"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. Giữ nguyên phần cũ và dữ liệu thật: `npm run check` → `Kiểm tên: 0 lỗi.`, test `6/6` qua (`pass 6, fail 0`); `git status --short data/` không in gì.

## Ngoài phạm vi

- Tìm kiếm theo tên người phụ trách trong ô `q` (chị Linh chốt để lần sau).
- Sắp xếp danh sách việc (giữ nguyên thứ tự hiện tại của `GET /tasks`).
- Chia trang (pagination) danh sách kết quả.
- Giao diện ô tìm kiếm và các nút lọc trên app di động (việc của Hà).

## Quy tắc chi tiết đã chốt

- 5 tham số hợp lệ của `GET /tasks`: `q`, `assignee_id`, `done`, `due_from`, `due_to` (snake_case theo `AGENTS.md`). Mọi tham số khác đều trả HTTP 400 `INVALID_QUERY`.
- Giá trị rỗng (sau `trim`) cho `q`, `assignee_id`, `due_from`, `due_to` được bỏ qua như không bật bộ lọc đó; `done` giữ đúng hành vi cũ (`true`/`false`, sai trả 400 `INVALID_QUERY`).
- Chuẩn hóa văn bản cho `q` và `title`: chuẩn hóa Unicode NFD bỏ dấu, đổi `đ`/`Đ` thành `d`, chuyển chữ thường, gộp nhiều khoảng trắng liên tiếp thành 1 khoảng trắng và bỏ khoảng trắng hai đầu.
- Phản hồi `200` giữ nguyên dạng mảng việc của `GET /tasks`; cập nhật dòng `GET /tasks` trong `docs/api.md`.
