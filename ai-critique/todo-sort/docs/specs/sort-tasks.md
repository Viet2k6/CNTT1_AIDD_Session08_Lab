# Spec: sắp xếp danh sách việc (`GET /tasks`)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người phản biện và sửa: Trần Đăng Việt · Trạng thái: đã sửa sau phản biện
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story

Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên (xuôi hoặc ngược) trên `GET /tasks`, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận

Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (đủ 6 việc `#1` đến `#6`, trong đó `#4` có `due_date: null`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo đúng thứ tự.

1. Xếp theo hạn tăng dần (việc `due_date: null` xuống cuối, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc `#1, #2, #5, #3, #6, #4`.
2. Xếp theo hạn giảm dần (việc `due_date: null` vẫn xuống cuối, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc `#6, #3, #5, #2, #1, #4`.
3. Xếp theo tên A → Z theo tiếng Việt (`localeCompare('vi')`, chữ `Đ` đứng sau `D` và trước `G`): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc `#2, #1, #4, #3, #5, #6`.
4. Xếp theo tên ngược Z → A (`-title`, dấu trừ xếp ngược theo lời Hà): `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc `#6, #5, #3, #4, #1, #2`.
5. Kết hợp với `done=false` (theo lời Hà "App hay gọi kèm done=false"): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc `#2, #5, #3, #6, #4` (loại `#1` vì `done: true`).
6. Giá trị `sort` không hợp lệ (báo lỗi như `done=maybe` trong `src/routes/tasks.js`): `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
7. Giá trị `sort` rỗng (`sort=`): `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY` (giống `done=` rỗng, chờ chị Linh duyệt).
8. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, giữ nguyên thứ tự hiện nay, việc `#1, #2, #3, #4, #5, #6`.
9. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`; `git status --short data/` không in gì.

## Ngoài phạm vi

- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt

- Tham số `sort` nhận bốn giá trị: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà). Giá trị khác hoặc rỗng trả HTTP 400 `INVALID_QUERY`.
- Việc chưa có hạn (`due_date: null`, như `#4`) luôn xếp ở cuối danh sách khi xếp theo `due_date` hoặc `-due_date` (đề xuất, chờ chị Linh duyệt).
- Khi hai việc có cùng hạn (`due_date` bằng nhau), giữ thứ tự theo `id` tăng dần (đề xuất, chờ chị Linh duyệt).
- Xếp theo tên dùng `localeCompare(..., 'vi')` để đúng thứ tự chữ cái tiếng Việt (`D` → `Đ` → `G`).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).

## Ràng buộc (từ AGENTS.md)

Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn (`INVALID_QUERY`); dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc

- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
