# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Nguyễn Sơn Minh
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast (Antigravity CLI, model `gemini-4-neon-low`)
- Cài đặt hỏi trước đã bật: Dùng `--mode accept-edits` của CLI: chỉ tự chấp nhận sửa tệp, không tự chạy lệnh terminal. Em đọc `git diff` và quyết định Giữ trước khi commit.
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt ngay khi agent báo xong; không có tình huống hỏng. |
| Diff | `git status --short`, `git diff --stat` | Agent chỉ đụng `todo.js`: `1 file changed, 16 insertions(+), 2 deletions(-)`. Không có tệp mới, không đụng `HOP_DONG.md`, `YEU_CAU.md`, `kiem_tra.js`. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | `rename` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `list` in `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. Việc #1 giữ nguyên số, tên và trạng thái xong. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ đúng một dòng đổi: `-#2 [ ] Gửi lịch demo` thành `+#2 [ ] Gửi lịch demo cho khách`. Dòng #1 không đổi. |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Agent chỉ sửa `todo.js`, không tạo tệp thừa | Giữ | Đúng ràng buộc "chỉ sửa `todo.js`"; `git status --short` chỉ có `M todo.js`. |
| Hàm `rename` chỉ đổi `task.title`, giữ `id` và `done` | Giữ | Đúng yêu cầu; tình huống 3 và 4 của `kiem_tra.js` đều đạt, `ban_sau.txt` cho thấy #1 vẫn `[x]`. |
| Cập nhật thêm một dòng hướng dẫn cách dùng ở cuối tệp | Giữ | Đây là dòng `fail(...)` sẵn có, agent chỉ nối thêm `| rename <số> <tên mới>`; không phải dòng in thừa khi lệnh chạy đúng, ba lệnh cũ vẫn đạt tình huống 1. |
| Không thấy chỗ hỏng | Giữ | Bằng chứng: `node kiem_tra.js` 9/9; `git diff` chỉ thêm hàm `rename` và đăng ký lệnh; `git diff --no-index` chỉ đổi đúng dòng của việc #2. Không có hàm không dùng, không có `console.log` thừa, không đụng dữ liệu của việc khác. |

## 3. Số liệu

- Số lượt em gửi cho agent: 1 (một lượt giao, không phải sửa lại)
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không
