# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Trần Đăng Việt
- Lớp: CNTT1
- Agent báo (chép một câu từ `agent-session.txt`): Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay.
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý ai, muốn gì, để làm gì và khớp yêu cầu gốc của chị Linh ("việc gần hạn lên đầu; cho chọn xếp theo tên nữa") | `sed -n 7p docs/specs/sort-tasks.md`: có câu `Là người dùng app di động của nhóm, mình muốn... để...` |
| `docs/specs/sort-tasks.md` dòng 17–21 (Ngoài phạm vi) | Yêu cầu | Giữ | Ghi rõ 4 mục ngoài phạm vi (chia trang, xếp nhiều trường, lưu lựa chọn, giao diện của Hà), tránh phình phạm vi | `sed -n 17,21p docs/specs/sort-tasks.md`: đủ 4 gạch ngoài phạm vi |
| `docs/specs/sort-tasks.md` dòng 11–12 (`sort=due_date`, `-due_date`) | Dữ liệu | Sửa | Bỏ sót hoàn toàn việc `#4` (`due_date: null`), chỉ liệt kê 5/6 việc; đã sửa thêm `#4` vào cuối danh sách (ghi "chờ chị Linh duyệt") và quy ước cùng hạn xếp theo `id` | `node scripts/try-request.js GET /tasks`: trả đủ 6 việc `#1..#6`, trong đó `#4` là `"Đặt phòng họp tầng 3"` có `"due_date": null` |
| `docs/specs/sort-tasks.md` dòng 13 (`sort=title`) | Dữ liệu | Sửa | Sai thứ tự tiếng Việt: agent xếp `#4` (`Đặt`) sau `#6` (`Viết`), trong khi tiếng Việt `Đ` đứng ngay sau `D` và trước `G` (`#2, #1, #4, #3, #5, #6`); đồng thời bổ sung `-title` | `node -e "const t = require('./data/tasks.json'); console.log(t.sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id).join(','))"` in `2,1,4,3,5,6` |
| `docs/specs/sort-tasks.md` dòng 9–15 (thiếu ca lỗi `sort` sai và kết hợp `done=false`) | Mã | Sửa | Hà đã dặn gọi kèm `done=false` và báo lỗi như `done=maybe`, nhưng spec thiếu cả hai tiêu chí; đã thêm tiêu chí `done=false&sort=due_date`, `sort=priority` (400 `INVALID_QUERY`) và `sort=` | `git grep -n "INVALID_QUERY" src`: `src/routes/tasks.js:11` dùng `sendError(res, 400, 'INVALID_QUERY', ...)` cho `done` sai |
| `docs/plans/sort-tasks.md` dòng 31, 35 (Task 1 `compareByDue` và lệnh `Run:`) | Dữ liệu | Sửa | Lệnh kiểm lọc bỏ `.filter(x => x.due_date)` nên che giấu lỗi `TypeError` khi gặp `#4` (`due_date: null`); sửa Task 1 xử lý `null` xuống cuối và kiểm trên toàn bộ 6 việc cùng `title`/`-title` | `cat data/tasks.json`: việc `#4` có `"due_date": null`, nếu không kiểm tra `null` sẽ lỗi `localeCompare` |
| `docs/plans/sort-tasks.md` dòng 54–59 (Task 2 gộp nhiều việc, `Expected:` mơ hồ) | Đối chiếu | Sửa | Task 2 chỉ có 1 lệnh `Run:` cho `sort=due_date`, `Expected:` ghi mơ hồ `"chạy ổn là xong"`, bỏ sót `-due_date`, `title`, `-title`, `done=false` và `400 INVALID_QUERY`; sửa bổ sung đủ 8 lệnh `Run:` + `Expected:` cụ thể | `grep -n "Expected:" docs/plans/sort-tasks.md` trước sửa: dòng 59 ghi `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` |
| `docs/plans/sort-tasks.md` dòng 63–68 (Task 3 cũ "Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Không có lệnh `Run:` nào, chỉ ghi `"đảm bảo mọi thứ hoạt động đúng, không có lỗi gì"` (không kiểm được); thay bằng Task 3 cập nhật `docs/api.md` kèm `npm run check` và `git status --short data/` | `node ../../check.mjs critique .` trước sửa báo 3 mục Chưa đạt ở Plan vì Task 3 thiếu `Run:`/`Expected:` và kiểm mơ hồ |
