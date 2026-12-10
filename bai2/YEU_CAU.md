# Yêu cầu cho lệnh `undone`

Họ tên: Nguyễn Tiến Lộc
Lớp: ENG_CNTT2

Trong thư mục này còn có: `todo.js` (app hiện tại, chạy thử để biết app in ra gì), `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác) và `kiem_khung.js` (công cụ kiểm hình thức khung).

Chạy thử (không bắt buộc): `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list`, và thử `node todo.js done abc` để xem một thông báo lỗi trông thế nào.

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và mục "Việc cần làm" bên dưới. Chỉ viết, chưa giao cho agent (việc giao là Bài 3).

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành từ 4 đến 6 gạch, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi (nhớ có cả trường hợp lỗi và lệnh cũ).

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong về trạng thái chưa xong và in `Đã mở lại #<số>: <tên việc>`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal với cú pháp `node todo.js <lệnh> [tham số]`. Tệp chạy chính là `todo.js` ở thư mục gốc của dự án, hiện đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong tệp `todos.json` nằm cùng thư mục với `todo.js`; khi `list`, mỗi việc có dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong). Khi lệnh không làm được, app in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu.

Ràng buộc: Chỉ sửa `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi tên hay đổi cách lưu dữ liệu của `todos.json`. Lệnh `undone <số>` chỉ đổi trạng thái của đúng việc được chỉ định, các việc khác giữ nguyên; khi gặp lỗi phải giữ nguyên `todos.json`. Ba lệnh cũ (`add`, `list`, `done`) phải chạy y như trước.

Tiêu chí hoàn thành:
- Có việc #1 [x] "Đặt phòng họp" và #2 [ ] "Gửi lịch demo": chạy `node todo.js undone 1` in đúng `Đã mở lại #1: Đặt phòng họp` và thoát mã 0; sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` (việc #2 giữ nguyên).
- Thiếu số việc: chạy `node todo.js undone` in đúng một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Số việc không hợp lệ: chạy `node todo.js undone abc` in đúng một dòng nêu lý do (theo mẫu tương tự `Số việc không hợp lệ: "abc".`), thoát mã 1 và nội dung `todos.json` không đổi.
- Số việc không có trong danh sách: chạy `node todo.js undone 99` in đúng một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Việc chưa đánh dấu xong (ví dụ việc #2 đang ở trạng thái `[ ]`): chạy `node todo.js undone 2` in đúng một dòng nêu lý do, thoát mã 1 và nội dung `todos.json` không đổi.
- Trên dữ liệu trống, ba lệnh cũ giữ nguyên hành vi: `node todo.js add "A"` in `Đã thêm #1: A`, `node todo.js done 1` in `Đã xong #1: A`, và `node todo.js list` in `#1 [x] A`.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Đủ bốn trường hợp lỗi và cả lệnh cũ.
