# Yêu cầu cho lệnh `rename`

Họ tên: Nguyễn Sơn Minh
Lớp: CNTT1

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có, giữ nguyên số và trạng thái của việc đó.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi in có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi cách lưu của `todos.json`. Không đổi số, trạng thái xong/chưa xong và tên của các việc khác. Ba lệnh cũ `add`, `list`, `done` giữ nguyên. Mọi lỗi phải in đúng một dòng lý do ra stderr, thoát mã 1 và không ghi dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp": `node todo.js rename 1 "Đặt phòng họp lớn"` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn` và thoát mã 0.
- Sau lệnh đó, `node todo.js list` in `#1 [ ] Đặt phòng họp lớn`; việc #2 và mọi việc khác giữ nguyên tên, số, trạng thái.
- Tên mới nhiều từ không cần dấu nháy: `node todo.js rename 1 Gửi lịch demo` rồi `node todo.js list` phải in `#1 [ ] Gửi lịch demo`.
- Số không hợp lệ: `node todo.js rename abc X` in một dòng lý do ra stderr, thoát mã 1, nội dung `todos.json` không đổi.
- Số không có trong danh sách: `node todo.js rename 99 X` in một dòng lý do ra stderr, thoát mã 1, nội dung `todos.json` không đổi.
- Thiếu tên mới hoặc tên rỗng: `node todo.js rename 1` và `node todo.js rename 1 "   "` mỗi lệnh in một dòng lý do ra stderr, thoát mã 1, nội dung `todos.json` không đổi.
- Ba lệnh cũ vẫn đúng: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` in đúng như trước khi thêm `rename`.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
