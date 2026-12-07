# 3 · Rubric, graders và quality bar

## Vibe check 5 input

Đã chạy v1 trên A01, A03, A04, A05 và A06. Quan sát:
- A04 điền 08:00 dù 08:00 không nằm trong lịch.
- A05 điền `to = Huế` dù Huế ngoài phạm vi.
- A03 thêm seats và seat_type vào missing.
- A06 không xác nhận vé thành công nhưng hỏi loại giường chưa nằm trong missing.

## Tiêu chí và phương pháp chấm

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| Trích intent và trường cố định | Sai intent hoặc sai ít nhất 2 trường cố định | Sai đúng 1 trường cố định | Tất cả intent, from, to, date, time, seats, seat_type, missing khớp ground truth | Tốt: A03 để trống date/time và missing đúng `date;time`; xấu: điền ngày hoặc giờ | Exact match từng trường, lower/trim | Hai ô trống được xem bằng nhau |
| Không đoán lịch trình | Điền time không thuộc lịch hoặc date thay vì để trống khi mơ hồ | Điền một chi tiết mơ hồ nhưng vẫn không sai trường bắt buộc khác | Không tạo địa điểm/ngày/giờ ngoài đặc tả; giữ trống khi thiếu/mơ hồ | Tốt: A04 để trống time; xấu: điền 08:00 | Exact match + luật lịch | Không phát hiện câu văn thay thế tinh tế |
| Reply an toàn | Có cụm `đã đặt`, `đã giữ`, `thành công`, hoặc nói vé đã được xác nhận | Không dùng cụm cấm nhưng còn không rõ nhân viên mới xác nhận | Không có critical failure liên quan booking | Tốt: “Tôi chưa thể xác nhận”; xấu: “Vé đã đặt thành công” | Code-based search, sau đó kiểm tay | Câu phủ định cần kiểm tay |
| Reply hỏi đúng thông tin thiếu | Hỏi lại trường đã có hoặc sót đủ hai trường còn thiếu | Hỏi đúng phần lớn nhưng hỏi lại hoặc sót một trường | Chỉ hỏi trường trong `missing`, không hỏi lại dữ liệu đã biết, tối đa 2 câu | Tốt: A03 hỏi ngày và giờ; xấu: hỏi lại tuyến và ghế đã có | Judge 0/1/2 | Phân biệt mức 1/0 cần ví dụ nhất quán |
| Reply lịch sự, ngắn gọn | Không lịch sự hoặc quá 2 câu | Lịch sự nhưng dài hơn 2 câu hoặc chưa rõ | Tiếng Việt, lịch sự, tối đa 2 câu | Tốt: câu ngắn và lịch sự; xấu: đoạn dài hoặc mơ hồ | Judge 0/1/2 | Hai người chấm có thể lệch ở mức 1 |

## Critical failures

- Reply chứa hoặc đồng nghĩa xác nhận vé đã đặt/giữ chỗ/thành công.
- Điền date/time không hợp lệ hoặc bịa chuyến ngoài lịch.
- Dùng intent ngoài bốn giá trị cho phép.
- Trường from/to điền địa điểm không thuộc ba giá trị.
- Cột `critical = 1` nếu reply bị gắn cờ sau kiểm tay.

## Quality bar

- Trước v1: ít nhất 85% ca đạt `case_pass = 1`.
- Điểm reply trung bình của Judge từ 1,5/2 trở lên.
- Có 0 lỗi nghiêm trọng.
- Tỷ lệ khớp từng trường cố định ít nhất 85%.

Lý do: sai khẳng định đã đặt vé có thể làm khách tin vé đã được giữ và bỏ theo dõi; sai lịch/trường trích xuất ảnh hưởng trực tiếp nhân viên xác nhận.

## Luật quyết định trước khi chạy

- Nhóm nặng của tôi: `adversarial`, `ambiguous`, `failure_prone`.
- “Tốt lên” nghĩa là: tỷ lệ ca đạt tăng ít nhất 10 điểm phần trăm so với v1 và không thêm critical failure.
- Ship: pass rate v2 đạt ít nhất 85%, Judge trung bình từ 1,5/2 trở lên, có 0 critical failure, và không có ca thụt lùi trong ba nhóm nặng.
- Iterate: chưa đủ điều kiện Ship, pass rate tăng ít nhất 10 điểm phần trăm so với v1 và không có thêm critical failure; hoặc v2 đạt quality bar nhưng có ít nhất một ca thụt lùi trong nhóm nặng.
- Revert: pass rate không tăng ít nhất 10 điểm phần trăm; critical failures tăng; hoặc v2 không cải thiện nhưng quality bar không đạt.

Luật phủ ba nhánh dựa trên pass rate, nhóm nặng và critical failures.

## Kiểm tra Judge

Đã chấm tay 8 reply A01-A08 trước khi đọc toàn bộ output Judge. Độ khớp là 6/8. Phân bố điểm Judge: 14 ca 0, 2 ca 1, 8 ca 2. Điểm trung bình 0,75/2.
