# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa về trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc của dự án, hiện có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong tệp `todos.json` nằm cùng thư mục với `todo.js`. Khi chạy `list`, mỗi việc in theo dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước. Chỉ đổi đúng việc được chỉ định, các việc khác và số của việc giữ nguyên. Khi không làm được thì in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 [x] "Đặt phòng họp" và #2 [x] "Gửi lịch demo": chạy `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và thoát mã 0; sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp` và `#2 [x] Gửi lịch demo` (việc #2 không đổi).
- Thiếu số: chạy `node todo.js undone` in một dòng nêu lý do ra stderr, thoát mã 1 và nội dung `todos.json` giữ nguyên.
- Số không hợp lệ: chạy `node todo.js undone abc` in một dòng nêu lý do ra stderr, thoát mã 1 và nội dung `todos.json` giữ nguyên.
- Số không có trong danh sách: chạy `node todo.js undone 99` in một dòng nêu lý do ra stderr, thoát mã 1 và nội dung `todos.json` giữ nguyên.
- Việc chưa xong (#2 `[ ]`): chạy `node todo.js undone 2` in một dòng nêu lý do ra stderr, thoát mã 1 và nội dung `todos.json` giữ nguyên.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` vẫn in và hoạt động đúng như trước.
```
