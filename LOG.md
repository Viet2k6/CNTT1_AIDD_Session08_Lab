# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Trần Đăng Việt
- Lớp: CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): Antigravity IDE (không thấy số bản phụ)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `data/tasks.json`, `docs/api.md`. Hỏi: "Hà và chị Linh cần tìm kiếm và lọc danh sách việc để làm gì trên app?" | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó. | Lời Hà |
| 2 | Hỏi: "Ô tìm kiếm sẽ tìm trong trường nào và cần xử lý gõ không dấu, chữ hoa/thường hay khoảng trắng thừa thế nào?" | Lựa chọn | Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra, hỗ trợ không dấu ("dang nhap"), chữ hoa/thường và thừa dấu cách ở đầu, cuối hay giữa hai chữ. Chị Linh: Ô tìm chỉ tìm trong tên việc thôi, tìm theo tên người phụ trách để lần sau. | Lời Hà |
| 3 | Hỏi: "Các nút lọc gồm những bộ lọc nào, việc chưa có hạn (`due_date: null`) xử lý sao khi lọc theo khoảng hạn?" | Lựa chọn | Hà: Lọc theo người phụ trách (dùng số thành viên), theo `done` (đã có), và theo hạn từ ngày đến ngày; bật nhiều nút cùng lúc thì thỏa hết. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời chị Linh |
| 4 | Hỏi: "Khi tham số rỗng (`q=`), không có kết quả, hoặc gửi tham số sai/tham số lạ thì server trả về thế nào?" | Lựa chọn | Hà: Khi xóa hết chữ trong ô tìm (`q=`) thì hiện cả danh sách như chưa tìm; không có kết quả trả mảng rỗng `[]`; gửi tham số server không hiểu hoặc sai giá trị thì báo 400 `INVALID_QUERY`. | Lời Hà |
| 5 | Đề xuất tên tham số snake_case (`q`, `assignee_id`, `done`, `due_from`, `due_to`) và hai cách làm: (1) thêm hàm chuẩn hóa chữ không dấu vào `src/utils/input.js` và lọc trong `handleListTasks`, (2) lọc phía app di động. Khuyên Cách 1. Hỏi: "Bạn chọn cách nào?" | Cách làm | Cách 1. Đồng ý bộ tham số `q`, `assignee_id`, `done`, `due_from`, `due_to` vì đúng quy ước snake_case trong `AGENTS.md`. | Đồng ý đề xuất |
| 6 | Trình bày lại phần thiết kế (tham số, quy tắc kết hợp AND, các lỗi 400 `INVALID_QUERY`, giữ thứ tự gốc, không phân trang/sắp xếp) và hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Đúng rồi. Nhớ giữ phản hồi mảng việc như `GET /tasks` hiện nay và chưa làm sắp xếp hay chia trang (lời chị Linh). | Lời chị Linh |
| 7 | Báo đã ghi spec vào `docs/specs/task-search-filter.md` và dừng chờ duyệt. | Khác | (Dừng để chạy `check.mjs spec` và đối chiếu `requester-notes.md` trước khi duyệt.) | Mình quyết (kiểm chứng trước khi duyệt) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tên tham số truy vấn cho `GET /tasks`: `q` (tìm theo tên việc), `assignee_id` (lọc theo số thành viên), `done` (`true`/`false`, đã có), `due_from` và `due_to` (lọc hạn từ ngày đến ngày, `YYYY-MM-DD`) — tuân thủ `snake_case` của `AGENTS.md` (đề xuất của agent mình đồng ý).
- Tìm kiếm `q` chỉ tìm trong `title` (không tìm theo tên người phụ trách), khớp một phần, không phân biệt hoa/thường, không phân biệt dấu tiếng Việt (kể cả `đ`/`d`) và gộp/bỏ khoảng trắng thừa (lời Hà, lời chị Linh).
- Tham số rỗng (như `q=` hoặc `q=   `, `assignee_id=`, `due_from=`, `due_to=`) được coi như không áp dụng bộ lọc đó; nếu tất cả rỗng thì trả đủ danh sách như cũ (lời Hà, mình quyết để thống nhất mọi ô lọc).
- Lọc kết hợp theo logic AND: bật nhiều bộ lọc cùng lúc thì chỉ trả về các việc thỏa đồng thời tất cả bộ lọc (lời Hà).
- Khi lọc theo `due_from` hoặc `due_to`, việc chưa đặt hạn (`due_date: null`) bị loại khỏi kết quả (lời chị Linh).
- Không có việc nào khớp thì trả `200` với mảng rỗng `[]`, giữ nguyên cấu trúc mảng việc và thứ tự gốc của `GET /tasks` (lời Hà, lời chị Linh).
- Gửi tham số lạ không nằm trong 5 tham số hỗ trợ, hoặc giá trị sai (`assignee_id` không phải số nguyên dương, `due_from`/`due_to` không phải ngày hợp lệ `YYYY-MM-DD`, `due_from > due_to`, `done` khác `true`/`false`) đều trả `400` với mã `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Chưa làm sắp xếp, chia trang hay tìm theo tên người phụ trách trong lần này (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): `Kết quả: 7/7 mục đạt.`
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự đối chiếu từng tiêu chí với `requester-notes.md` và đếm tay trên `data/tasks.json` (xác nhận đủ cả 7/7 loại trường hợp biên: hoa/thường, không dấu `đ→d`, thừa khoảng trắng, tham số rỗng, tham số lạ, kết hợp nhiều bộ lọc, không kết quả; đủ lỗi 400 `INVALID_QUERY` và `npm run check`); không cần sửa thêm.
- `node check.mjs spec <tệp spec>` sau khi sửa: `Kết quả: 7/7 mục đạt.`

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: `Kết quả: 7/7 mục đạt.` (4 task, phủ 16/16 tiêu chí của spec)
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): 4 task tách gọn theo đúng thứ tự phụ thuộc (Task 1 hàm tiện ích → Task 2 tìm kiếm `q` & chặn tham số lạ → Task 3 lọc kết hợp `assignee_id`/`due_from`/`due_to` → Task 4 cập nhật `docs/api.md` & hồi quy); mỗi task đều có `Run:` + `Expected:` cụ thể và bước dừng đọc diff (không commit). Không cần sửa thêm.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 6 | 0 | Không |
| Plan | 1 | 0 | Không |
