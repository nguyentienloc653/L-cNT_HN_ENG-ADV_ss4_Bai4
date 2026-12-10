# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Nguyễn Tiến Lộc
- Lớp: ENG_CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Agent (Antigravity)
- Cài đặt hỏi trước đã bật: Có (duyệt lệnh terminal và thay đổi tệp)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát `0`, hai bản giống nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 20 +++++++++++++++++---` (`1 file changed, 17 insertions(+), 3 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` sau khi sửa `todo.js` | Đạt 8/8 tình huống (lệnh cũ `add`/`list`/`done`, `undone` in đúng mẫu, `list` về `[ ]`, không đụng việc khác, và đủ 4 trường hợp lỗi) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `M todo.js` (`17 insertions(+), 3 deletions(-)`), không sửa hay thêm tệp nào ngoài `todo.js` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, và `node todo.js undone abc`; sau đó chạy `node todo.js done 1` rồi so bản lưu | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` in `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`; `undone abc` in `Số việc không hợp lệ: "abc".` và thoát mã `1`; so bản lưu không có sai khác |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Tách hàm `findTask(args)` dùng chung cho `done` và `undone` | Giữ | Tránh lặp lại logic kiểm tra số việc và tìm việc trong `todos.json`, vẫn giữ nguyên hành vi và thông báo lỗi của `done` |
| Hàm `undone(args)` kiểm tra `!task.done` trước khi cập nhật | Giữ | Đáp ứng đúng trường hợp việc chưa xong: báo lỗi 1 dòng, thoát mã 1 và giữ nguyên dữ liệu `todos.json` |
| Chỉ thay đổi duy nhất tệp `todo.js`, không có tệp thừa | Giữ | Tuân thủ đúng ràng buộc trong `YEU_CAU.md`, đã xác nhận bằng `git status --short` và `git diff --stat` |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không (chỉ sửa `todo.js`)
