# Yêu cầu cho lệnh `rename`

Họ tên: Tạ Xuân Chiến
Lớp: K24CNTT3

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
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` để đổi tên một việc đã có, giữ nguyên ID, trạng thái và các việc khác.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js`, hiện có các lệnh `add`, `list`, `done`; dữ liệu nằm trong `todos.json` cùng thư mục. Gọi lệnh theo mẫu `node todo.js <lệnh> [tham số]`. Tên mới gồm mọi tham số sau ID, ghép cách nhau bằng dấu cách.

Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm hoặc đổi cách lưu `todos.json`. Giữ nguyên hành vi `add`, `list`, `done`. Nếu lệnh `rename` không hợp lệ, in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- `node todo.js add "A"`, `node todo.js add "B"`, `node todo.js done 1`, `node todo.js rename 2 "B mới"`, `node todo.js list` lần lượt in đúng thông báo của ba lệnh cũ và `Đã đổi tên #2: B -> B mới`; danh sách là `#1 [x] A` và `#2 [ ] B mới`.
- Với việc #1 tên `A`, `node todo.js rename 1 Gửi lịch demo` in `Đã đổi tên #1: A -> Gửi lịch demo`; `list` hiển thị `#1 [ ] Gửi lịch demo`.
- Với dữ liệu đã có, `node todo.js rename abc X` in một dòng lý do, thoát mã 1 và không đổi dữ liệu.
- Với dữ liệu đã có, `node todo.js rename 99 X` in một dòng lý do, thoát mã 1 và không đổi dữ liệu.
- Với việc #1 đã có, `node todo.js rename 1` in một dòng lý do, thoát mã 1 và không đổi dữ liệu.
- Với việc #1 đã có, `node todo.js rename 1 "   "` in một dòng lý do, thoát mã 1 và không đổi dữ liệu.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
