# CNTT1_AIDD_Session08_Lab

- **Họ tên:** Trần Đăng Việt
- **Lớp:** CNTT1
- **Bài tập:** Session 08 — Bài tập 1 (Tầng Bắt buộc: Chặng 1 đến Chặng 5)

## Nội dung bài nộp

Nhánh `main` chứa toàn bộ tệp của hai dự án để có thể đọc trực tiếp trên GitHub, đồng thời lịch sử commit gốc (`.git`) của từng repo được giữ nguyên trên hai nhánh riêng:

1. **`todo-api/`** (lịch sử commit gốc ở nhánh `todo-api`):
   - `LOG.md` — nhật ký brainstorm (7 lượt), quyết định (8 quyết định), kiểm spec và plan.
   - `docs/specs/task-search-filter.md` — spec 17 tiêu chí chấp nhận, đủ 7/7 loại trường hợp biên (`check.mjs spec`: **7/7 đạt**).
   - `docs/plans/task-search-filter.md` — plan 4 task nhỏ, đúng thứ tự phụ thuộc (`check.mjs plan`: **7/7 đạt**).
   - Kết quả tự kiểm `node check.mjs todo-api`: **31/31 mục đạt**.
   - Lịch sử commit trên nhánh `todo-api`:
     ```text
     21406cf Plan: tìm kiếm và lọc GET /tasks
     a24b55a Spec: tìm kiếm và lọc GET /tasks
     3ee0daf Brainstorm: hỏi đáp về tìm kiếm và lọc
     4273332 Điểm xuất phát: todo-api có AGENTS.md
     ```

2. **`ai-critique/todo-sort/`** (lịch sử commit gốc ở nhánh `todo-sort`):
   - `LOG.md` — nhật ký phản biện 8 dòng (2 Giữ, 5 Sửa, 1 Loại bỏ), đủ nguồn `Yêu cầu`, `Dữ liệu`, `Mã`, `Đối chiếu`.
   - `docs/specs/sort-tasks.md` — spec đã sửa (mở rộng 5 → 9 tiêu chí).
   - `docs/plans/sort-tasks.md` — plan đã sửa (3 task có `Run:` và `Expected:` cụ thể).
   - Kết quả tự kiểm `node check.mjs critique ai-critique/todo-sort`: **24/24 mục đạt**.
   - Lịch sử commit trên nhánh `todo-sort`:
     ```text
     6c5947e Sửa spec và plan sau khi phản biện
     f476d44 Plan: sắp xếp danh sách việc
     a2defd3 Spec: sắp xếp danh sách việc
     3e94023 Chuẩn bị: todo-api có AGENTS.md
     ```
