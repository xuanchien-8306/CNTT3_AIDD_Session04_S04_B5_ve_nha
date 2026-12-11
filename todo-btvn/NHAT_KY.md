# Nhật ký Bài 5: lệnh `rename`

- Họ tên: Tạ Xuân Chiến
- Lớp: K24CNTT3
- Antigravity: Không sử dụng; Computer Use bị từ chối nên không thể cấu hình Fast/hỏi trước. Lệnh được triển khai thủ công theo khung đã duyệt.
- Ngày làm: 2026-12-10

## 1. Các chặng đã thực hiện

| Chặng | Lệnh / thao tác | Kết quả thực tế |
|---|---|---|
| 1. Điểm xuất phát | `git init`, `git add .`, `git commit -m "Điểm xuất phát"` | Repo được khởi tạo trong `bai5/todo-btvn`; commit `37d615b Điểm xuất phát`; `git status --short` sạch; log có đúng 1 commit. |
| 2. Khung yêu cầu | Điền `YEU_CAU.md`; chạy `node kiem_khung.js YEU_CAU.md 5 7` | 12 dòng `ĐẠT`, có 6 tiêu chí; mã thoát 0. Khung được người dùng duyệt trước khi commit. |
| 3. Commit khung | `git add YEU_CAU.md`; `git commit -m "Yêu cầu: lệnh rename"` | Commit `75cd2b2 Yêu cầu: lệnh rename`; sau commit log có 2 commit, status sạch. |
| 4. Lưu bản trước | `node todo.js add "Đặt phòng họp"`; `node todo.js add "Gửi lịch demo"`; `node todo.js done 1`; `node todo.js list > ../ban_luu.txt` | Tạo hai việc, hoàn thành #1. Bản lưu chứa `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. |
| 5. Triển khai | Computer Use không được bật nên không thao tác Antigravity; triển khai thủ công sau khi có commit khung và bản lưu. | Chỉ sửa `todo.js`; không sửa `HOP_DONG.md`, `kiem_tra.js`, `kiem_khung.js` hoặc `YEU_CAU.md`. |
| 6. Kiểm chứng | `node kiem_tra.js`; `git status --short`; `git diff --stat`; `git diff`; chạy rename và các ca lỗi; so sánh bản lưu | Xem chi tiết ở các mục dưới. |
| 7. Nhật ký / commit | Cập nhật nhật ký theo kết quả trên; kiểm tra diff trước commit cuối. | Nhật ký và `todo.js` được đưa vào commit cuối sau khi kiểm tra. |

## 2. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt, mã thoát 0; lần chạy cuối sau khi xử lý lỗi snapshot cũng 9/9. Từng tình huống được liệt kê ở mục 3. |
| Diff | `git status --short`, `git diff --stat`, `git diff` | Chỉ `M todo.js`; stat: `todo.js | 18 ++++++++++++++++--` (16 dòng thêm, 2 dòng bỏ). Diff có `+function rename(args)`, `+const title = args.slice(1).join(' ').trim();`, `+  task.title = title;`, `+const commands = { add, list, done, rename };`; không đổi thân `add`, `list`, `done`. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`; `node todo.js list` | In `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách` (mã 0); list có #1 `[x] Đặt phòng họp`, #2 `[ ] Gửi lịch demo cho khách`. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Lần đầu PowerShell tạo UTF-16 snapshots, Git báo `Binary files ... differ` (mã 1); đã xác định nguyên nhân qua byte NUL và chạy lại snapshot bằng native redirection. Diff văn bản sau đó chỉ đổi dòng #2 từ `Gửi lịch demo` thành `Gửi lịch demo cho khách`; mã 1 là do có khác biệt như mong đợi. |

### Kết quả `node kiem_tra.js`

```text
ĐẠT  1. Lệnh cũ add / list / done vẫn chạy đúng
ĐẠT  2. rename đổi tên và in "Đã đổi tên #1: <tên cũ> -> <tên mới>"
ĐẠT  3. Sau rename, list hiện tên mới, số giữ nguyên
ĐẠT  4. rename giữ nguyên trạng thái xong / chưa xong
ĐẠT  5. Tên mới gồm nhiều từ không cần dấu nháy vẫn nhận đủ
ĐẠT  6. Số không có trong danh sách: một dòng lý do, mã thoát 1, dữ liệu giữ nguyên
ĐẠT  7. Không phải số: một dòng lý do, mã thoát 1, dữ liệu giữ nguyên
ĐẠT  8. Thiếu tên mới: một dòng lý do, mã thoát 1, dữ liệu giữ nguyên
ĐẠT  9. Tên mới rỗng: một dòng lý do, mã thoát 1, dữ liệu giữ nguyên

9/9 tình huống đạt.
exit=0
```

### Chạy thật và so sánh dữ liệu

Thành công: `node todo.js rename 2 "Gửi lịch demo cho khách"` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`, mã 0. `node todo.js list` in:

```text
#1 [x] Đặt phòng họp
#2 [ ] Gửi lịch demo cho khách
```

Các lỗi thực tế, mỗi lệnh thoát mã 1 và in đúng một dòng:

| Lệnh | Đầu ra |
|---|---|
| `node todo.js rename abc X` | `Số việc không hợp lệ: "abc".` |
| `node todo.js rename 999 X` | `Không có việc #999.` |
| `node todo.js rename 1` | `Tên mới không được rỗng.` |
| `node todo.js rename 1 "   "` | `Tên mới không được rỗng.` |

Sau các lỗi, `node todo.js list` vẫn in cùng danh sách, cho thấy dữ liệu không bị đổi.

Lần so sánh đầu, PowerShell `>` tạo file UTF-16 (đã kiểm tra: `ban_luu.txt` 90 byte/39 byte NUL; `ban_sau.txt` 110 byte/49 byte NUL); `git diff --no-index` vì vậy chỉ báo hai file binary khác nhau. Đã khôi phục tên #2 bằng `node todo.js rename 2 "Gửi lịch demo"`, tạo lại `../ban_luu.txt` bằng `& $env:ComSpec /d /c 'node todo.js list > ..\ban_luu.txt'`, chạy lại rename và tạo lại `../ban_sau.txt` bằng native redirection. Diff văn bản thực tế:

```diff
 #1 [x] Đặt phòng họp
-#2 [ ] Gửi lịch demo
+#2 [ ] Gửi lịch demo cho khách
```

## 3. Quyết định (Chặng 7)

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Handler `rename` kiểm tra ID, ghép tên mới từ các tham số còn lại, giữ tên cũ để in thông báo rồi lưu tên mới. | Giữ | Bám sát hợp đồng; chín tình huống kiểm tra đạt và chạy thật in đúng thông báo. |
| `rename` được thêm vào bảng lệnh và hướng dẫn sử dụng. | Giữ | Cần thiết để gọi lệnh mới; diff không thay đổi phần thân ba lệnh cũ. |
| Các trường hợp ID sai/không tồn tại và tên thiếu/rỗng. | Giữ | Mỗi lỗi thực tế in một dòng, mã 1; bộ kiểm tra xác nhận dữ liệu không đổi. |
| Snapshot đầu tiên được chuyển hướng bằng PowerShell nên Git xem là binary. | Sửa | Xác định nguyên nhân encoding, tái tạo snapshot bằng native redirection và xác nhận diff văn bản chỉ có thay đổi tên #2. |
| Các file ngoài phạm vi hoặc hàm không cần thiết. | Giữ | `git status --short` chỉ ghi nhận `todo.js`; diff không thêm file hoặc helper. |

## 4. Số liệu và trạng thái

- Số lượt gửi cho agent: 0; không dùng Antigravity do Computer Use không được bật.
- Bộ kiểm tra sau triển khai: 9/9; sau khi xử lý snapshot encoding: 9/9.
- Agent có sửa tệp nào ngoài `todo.js` không: Không áp dụng, không có agent; phần triển khai thủ công chỉ sửa `todo.js`.
- Sửa khung yêu cầu sau commit: Không.
- Tệp dữ liệu kiểm thử `todos.json` bị `.gitignore` loại khỏi Git; `ban_luu.txt` và `ban_sau.txt` nằm ngoài thư mục repository.
- Lịch sử trước commit cuối: `75cd2b2 Yêu cầu: lệnh rename`, `37d615b Điểm xuất phát`; commit cuối chứa `todo.js` và `NHAT_KY.md`.

### `git log --oneline` trước commit cuối

```text
75cd2b2 Yêu cầu: lệnh rename
37d615b Điểm xuất phát
```

C:\Users\Admin\Documents\ADV-K24\SS4\S04_BTVN_tai_nguyen\S04_BTVN\bai5\todo-btvn>git log --oneline
8317997 (HEAD -> master) Thêm lệnh rename
75cd2b2 Yêu cầu: lệnh rename
37d615b Điểm xuất phát
