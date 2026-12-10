# Bài 4: Không tin lời "đã xong"

Họ tên: Lê Phương Linh
Lớp: PTIT_CNTT1

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In thừa dòng log debug ra ngoài mẫu hợp đồng | Trong `diff.txt`: `+  console.log('DEBUG open =', open.length);`; trong `ket_qua_lenh.txt` và khi tự chạy `node todo.js next`: `DEBUG open = 2` | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên"; dòng `DEBUG` là log gỡ lỗi bị sót, làm sai định dạng đầu ra của lệnh `next`. |
| Lệnh `next` bị sập khi mọi việc đã xong | Trong `diff.txt`: `const task = open[0];` không kiểm tra rỗng trước khi in `task.id`; trong `ket_qua_lenh.txt` và khi tự chạy `node todo.js next` sau khi xong #1, #2: `TypeError: Cannot read properties of undefined (reading 'id')` (mã thoát 1) | Sửa | Hợp đồng yêu cầu khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát bình thường với mã 0. |
| Tự ý tạo thêm tệp `README.md` ngoài phạm vi | Trong `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` và có tệp `ban_giao/README.md` | Loại bỏ | Hợp đồng nêu rõ "Chỉ sửa `todo.js`, không thêm tệp khác"; `README.md` nằm ngoài yêu cầu. |
| Thêm hàm phụ `listOpen()` thừa không được dùng | Trong `diff.txt`: `+function listOpen() {` ... `+  return data.tasks.filter(t => !t.done);` `+}` nhưng trong `next()` lại tự lọc `data.tasks.filter(t => !t.done).sort(...)` mà không gọi `listOpen()` | Loại bỏ | Hàm `listOpen()` không được gọi ở bất kỳ đâu (mã thừa), không cần thiết theo yêu cầu. |
| Báo cáo "các test đều qua" không có bằng chứng và trái với thực tế | Trong `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.`, nhưng `ket_qua_lenh.txt` không có kết quả bộ test nào đạt hết mà ghi nhận ngay lỗi `DEBUG open = 2` và `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Không thể tin báo cáo miệng của agent; cần yêu cầu sửa lỗi xong và chạy kiểm chứng lại đủ cả hai trường hợp (còn việc và hết việc) kèm kết quả thật. |
| Logic tìm việc chưa xong nhỏ nhất, đăng ký lệnh `next`, cập nhật dòng `Cách dùng:` và hành vi 3 lệnh cũ đều đúng | Trong `diff.txt`: `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);`, `+const commands = { add, list, done, next };`, `+  fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');`; trong `ket_qua_lenh.txt`: `Việc tiếp theo: #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`, `#2 [x] Gửi lịch demo` | Giữ | Phần lọc và sắp xếp việc chưa xong theo `id` tăng dần, định dạng in khi còn việc, đăng ký lệnh mới và ba lệnh cũ `add`, `done`, `list` đều khớp hợp đồng. |

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

**Trả lại bản này** vì lệnh `next` còn in dòng debug thừa, bị sập khi không còn việc chưa xong, thêm hàm thừa `listOpen()` và tạo tệp `README.md` ngoài phạm vi hợp đồng. Câu gửi lại cho agent: "Chỉ sửa `todo.js` và xóa tệp `README.md`: xóa dòng `console.log('DEBUG open =', open.length);`, xóa hàm thừa `listOpen()`, và thêm kiểm tra trong `next()` để khi không còn việc chưa xong thì in `Không còn việc nào chưa xong.` rồi thoát mã 0. Kiểm lại bằng cách thêm 2 việc rồi chạy `node todo.js next` (chỉ in đúng 1 dòng `Việc tiếp theo: #1: <tên việc>`), sau đó `done` cả 2 việc rồi chạy `node todo.js next` (in đúng `Không còn việc nào chưa xong.` và thoát mã 0)."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
