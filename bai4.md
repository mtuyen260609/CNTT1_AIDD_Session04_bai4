# Bài 4: Không tin lời "đã xong"

Họ tên: Đỗ Minh Tuyến
Lớp: CNTT1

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
| `next` in thêm dòng DEBUG ngoài mẫu hợp đồng | `console.log('DEBUG open =', open.length);` | Sửa | Hợp đồng chỉ cho phép dòng việc tiếp theo hoặc thông báo danh sách trống. |
| Hàm phụ `listOpen()` không được dùng | `function listOpen() {` | Loại bỏ | `next()` tự lọc danh sách; hàm phụ thừa và không cần cho yêu cầu. |
| Thêm README ngoài phạm vi chỉ sửa `todo.js` | `README.md` | Loại bỏ | Hợp đồng yêu cầu không thêm tệp khác. |
| Danh sách còn việc: in đúng việc đầu tiên nhưng kèm DEBUG | `DEBUG open = 2` | Sửa | Kết quả thành công có thêm một dòng ngoài mẫu đã quy định. |
| Hết việc: chương trình lỗi thay vì thông báo và thoát bình thường | `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Khi không có việc mở, `open[0]` là `undefined`; cần in thông báo hết việc và kết thúc mã 0. |
| Báo cáo nói “các test đều qua” nhưng kết quả chạy cho thấy lỗi | `TypeError: Cannot read properties of undefined (reading 'id')` | Loại bỏ | Bản chạy thử có lỗi khi danh sách rỗng, trái với lời báo cáo. |
| Cập nhật dòng hướng dẫn dùng để liệt kê `next` | `+  fail('Cách dùng: node todo.js add "<tên việc>" | list | done <số> | next');` | Giữ | Hướng dẫn phản ánh lệnh mới và nằm trong `todo.js`, đúng phạm vi. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản bàn giao. Khi còn việc, `next` in thêm dòng DEBUG; khi mọi việc đã xong, lệnh ném `TypeError` thay vì in thông báo hết việc và thoát mã 0. Câu gửi lại: “Xóa dòng DEBUG, xử lý danh sách rỗng theo hợp đồng và bỏ `listOpen()` không dùng; kiểm lại bằng chuỗi lệnh trong `CHAY_THU.md`, bảo đảm hai lần `next` chỉ in đúng mẫu và lần cuối thoát mã 0.”

## Tự kiểm trước khi nộp

- [ ] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [ ] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [ ] Kết luận nói rõ nhận hay trả lại.
