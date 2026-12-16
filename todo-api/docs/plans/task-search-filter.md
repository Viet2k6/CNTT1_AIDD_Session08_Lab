# Kế hoạch triển khai: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

**Goal:** Mở rộng `GET /tasks` hỗ trợ tìm kiếm không dấu theo `q` và lọc kết hợp theo `assignee_id`, `done`, `due_from`, `due_to`, từ chối tham số sai/lạ bằng HTTP 400 `INVALID_QUERY`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không cài gói npm ngoài.

## Ràng buộc chung

- Tuân thủ `AGENTS.md`: tham số `snake_case`, lỗi qua `sendError` với mã `INVALID_QUERY`, không sửa `data/`, `test/` cũ, `scripts/`, `package.json`, không tự commit.

---

### Task 1: Thêm hàm chuẩn hóa chữ không dấu và hàm kiểm tra query

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Produces: `normalizeSearchText(text) -> string` (bỏ dấu NFD, đổi `đ`/`Đ` thành `d`, chữ thường, gộp và bỏ khoảng trắng thừa); `parseListQuery(query) -> { ok: true, value } | { ok: false, message }` (chỉ nhận 5 tham số `q`, `assignee_id`, `done`, `due_from`, `due_to`, kiểm tra định dạng hợp lệ và `due_from <= due_to`).

- [ ] **Step 1:** Thêm `normalizeSearchText(text)` và `parseListQuery(query)` vào `src/utils/input.js`, xuất thêm qua `module.exports`, dùng lại `parseId`, `parseFlag` và `isValidDate` (`src/utils/date.js`).
- [ ] **Step 2:** Kiểm tra trực tiếp hàm chuẩn hóa và kiểm hồi quy.

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(normalizeSearchText('  ĐĂNG   nhập  '), '|', normalizeSearchText('Đặt phòng'))"`
Expected: `dang nhap | dat phong`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3:** Dừng để người giao việc đọc diff (không commit).

---

### Task 2: Tích hợp tìm kiếm theo `q` và chặn tham số lạ trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseListQuery` (Task 1).
- Produces: `GET /tasks` lọc theo `q` (khớp một phần trên `title`, không dấu, không phân biệt hoa thường, bỏ qua `q=` rỗng) và trả 400 `INVALID_QUERY` khi gửi tham số lạ.

- [ ] **Step 1:** Trong `handleListTasks` (`src/routes/tasks.js`), gọi `parseListQuery(query)`; nếu không hợp lệ thì trả `sendError(res, 400, 'INVALID_QUERY', ...)`. Nếu có `q` khác rỗng, lọc các việc có `normalizeSearchText(t.title).includes(q)`.
- [ ] **Step 2:** Kiểm chứng các ca tìm kiếm và tham số lạ trên bản sao dữ liệu.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, việc `#4`

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?q=Nam"`
Expected: HTTP 200, `[]`

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

- [ ] **Step 3:** Dừng để người giao việc đọc diff (không commit).

---

### Task 3: Bổ sung lọc `assignee_id`, `due_from`, `due_to` và kết hợp bộ lọc

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseListQuery` (Task 1), phần tìm kiếm `q` trong `handleListTasks` (Task 2).
- Produces: `GET /tasks` hỗ trợ lọc kết hợp AND theo `q`, `assignee_id`, `done`, `due_from`, `due_to`; loại việc `due_date: null` khi có lọc ngày; trả 400 `INVALID_QUERY` khi giá trị sai.

- [ ] **Step 1:** Bổ sung nhánh lọc theo `assignee_id`, `due_from` (`t.due_date !== null && t.due_date >= dueFrom`), `due_to` (`t.due_date !== null && t.due_date <= dueTo`) kết hợp với `done` và `q` trong `handleListTasks`.
- [ ] **Step 2:** Kiểm chứng từng bộ lọc, tổ hợp nhiều bộ lọc và các ca đầu vào sai.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, việc `#2, #3`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2, #3, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`
Expected: HTTP 200, việc `#5`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2, #3`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"`
Expected: HTTP 200, `[]`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

- [ ] **Step 3:** Dừng để người giao việc đọc diff (không commit).

---

### Task 4: Cập nhật hợp đồng API trong `docs/api.md` và kiểm tra hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `GET /tasks` đã hỗ trợ đầy đủ 5 tham số (Task 2, Task 3).
- Produces: Dòng `GET /tasks` cập nhật trong `docs/api.md` nêu đủ `?q=`, `assignee_id=`, `done=`, `due_from=`, `due_to=` và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1:** Cập nhật dòng `GET /tasks` trong bảng của `docs/api.md` liệt kê đầy đủ 5 tham số truy vấn và mã lỗi `400 INVALID_QUERY`.
- [ ] **Step 2:** Chạy kiểm tra tên, bộ test cũ và xác nhận dữ liệu thật trong `data/` không bị thay đổi.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

Run: `git status --short data/`
Expected: không in gì (thư mục `data/` còn nguyên)

- [ ] **Step 3:** Dừng để người giao việc đọc diff cuối cùng (không commit).
