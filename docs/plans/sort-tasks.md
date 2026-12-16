# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã phản biện và sửa. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), xử lý an toàn `due_date: null`, xếp đúng tiếng Việt `vi`, kết hợp được với `done=false` và báo 400 `INVALID_QUERY` khi `sort` sai.

**Architecture:** Thêm `src/utils/sort.js` chứa `sortTasks(tasks, sortKey)` dùng `compareByDue` (đẩy `null` xuống cuối, trùng hạn xếp theo `id`) và `compareByTitle` (`localeCompare('vi')`); `handleListTasks` kiểm tra `sort` và áp dụng sau lọc `done`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError(res, 400, 'INVALID_QUERY', ...)`.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết hàm sắp xếp theo hạn (an toàn với `null`) và theo tên tiếng Việt

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `ALLOWED_SORTS` (`['due_date', '-due_date', 'title', '-title']`), `sortTasks(tasks, sortKey) -> Array` (trả mảng mới, không đổi mảng gốc; `due_date: null` luôn ở cuối cho cả `due_date` và `-due_date`; cùng hạn xếp theo `id`; tên dùng `localeCompare(..., 'vi')`).

- [ ] **Step 1:** Viết `ALLOWED_SORTS` và `sortTasks(tasks, sortKey)` trong `src/utils/sort.js` xử lý đủ 4 kiểu sắp xếp và trường hợp `due_date === null`.
- [ ] **Step 2:** Kiểm tra trên toàn bộ 6 việc của `data/tasks.json` (không lọc bỏ `#4`).

Run: `node -e "const { sortTasks } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(['due_date','-due_date','title','-title'].map(k => k + ':' + sortTasks(t, k).map(x => x.id).join(',')).join(' | '))"`
Expected: `due_date:1,2,5,3,6,4 | -due_date:6,3,5,2,1,4 | title:2,1,4,3,5,6 | -title:6,5,3,4,1,2`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3:** Dừng để Nam đọc diff (không commit).

---

### Task 2: Tích hợp `sort` và báo lỗi `INVALID_QUERY` vào `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `ALLOWED_SORTS`, `sortTasks` (Task 1).
- Produces: `GET /tasks?sort=...` hỗ trợ 4 giá trị hợp lệ, kết hợp với `done`, trả 400 `INVALID_QUERY` khi giá trị sai hoặc rỗng.

- [ ] **Step 1:** Trong `handleListTasks` (`src/routes/tasks.js`), nếu `query.has('sort')` thì kiểm tra `ALLOWED_SORTS.includes(sort)`; sai hoặc rỗng trả `sendError(res, 400, 'INVALID_QUERY', ...)`; hợp lệ thì gọi `tasks = sortTasks(tasks, sort)` sau bước lọc `done`.
- [ ] **Step 2:** Kiểm tra từng tiêu chí của spec trên bản sao dữ liệu.

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, việc `#1, #2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, việc `#6, #3, #5, #2, #1, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, việc `#2, #1, #4, #3, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, việc `#6, #5, #3, #4, #1, #2`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, việc `#2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc `#1, #2, #3, #4, #5, #6`

- [ ] **Step 3:** Dừng để Nam đọc diff (không commit).

---

### Task 3: Cập nhật `docs/api.md` và kiểm tra hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 2).
- Produces: Dòng `GET /tasks` trong `docs/api.md` ghi đủ tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1:** Cập nhật dòng `GET /tasks` trong `docs/api.md` bổ sung mô tả tham số `sort`.
- [ ] **Step 2:** Chạy kiểm tra tên, bộ test cũ và kiểm tra dữ liệu thật không đổi.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

Run: `git status --short data/`
Expected: không in gì (thư mục `data/` giữ nguyên)

- [ ] **Step 3:** Dừng để Nam đọc diff cuối cùng (không commit).
