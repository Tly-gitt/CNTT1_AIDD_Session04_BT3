# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: ...
- Lớp: ...
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và sửa tệp)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` (trước khi sửa là `5/8 tình huống đạt.`) |
| Sau khi agent xong: bản sau | `node todo.js done 1` rồi `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp`; `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì, mã thoát 0 (hai bản giống nhau hoàn toàn) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 19 ++++++++++++++++---` (`1 file changed, 16 insertions(+), 3 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` trước và sau khi sửa | Sau khi thêm `undone`, đạt 8/8 tình huống (cả lệnh cũ, mở lại, cô lập việc khác và 4 lỗi) |
| Diff (tệp nào bị đổi) | Chạy `git status --short`, `git diff --stat` và `git diff todo.js` | Chỉ có `M todo.js`; chỉ thêm hàm `undone`, đăng ký vào `commands` và cập nhật dòng `Cách dùng`, không thêm tệp lạ hay dòng debug |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` hiện `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`; `undone 2` in `Việc #2 chưa xong.` và thoát mã 1 |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` trong `todo.js` xử lý đủ 4 trường hợp lỗi và giữ nguyên các việc khác | Giữ | Đạt 8/8 tình huống trong `node kiem_tra.js`, chạy thật đúng hợp đồng và `ban_luu.txt` khớp `ban_sau.txt` |
| Không thấy chỗ hỏng, không có tệp thừa, dòng debug hay thay đổi lệnh cũ | Giữ | `git status --short` chỉ hiện `M todo.js`; `git diff todo.js` không đụng tới `add`, `list`, `done` |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không
