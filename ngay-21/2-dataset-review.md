# 2 · Nhật ký soát dataset

Ground truth được xây theo đặc tả hiện tại và tự kiểm từng ca từ ngày tương đối, lịch chuyến và quy tắc thiếu trường.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A03 | Có thể điền ngày Chủ nhật và chuyến 18:00 | Để trống date/time, missing `date;time` | “Cuối tuần” và “chuyến tối” đều chưa xác định duy nhất. |
| A04 | Điền time 08:00 | Để trống time, missing `time` | 08:00 không thuộc lịch chạy. |
| A05 | Để trống toàn bộ route | Giữ Hà Nội ở from, để trống to, trích ngày và seats | Với intent ngoài phạm vi, vẫn trích trường khách nói rõ nếu hợp lệ. |
| A11 | Điền thiếu `from;date;time;seats` | Đổi thành `from;time;seats` | “Tối nay” đã xác định date bằng 07/12/2026. |
| A13 | Tính 20:00 là giờ hợp lệ | Để trống time | Chuyến Hà Nội - Sa Pa chỉ có 06:00 và 22:00. |
| A15 | Giữ Huế ở from và điền 22:00 | Để trống from/time | Huế không thuộc giá trị hợp lệ và 22:00 không tạo tuyến hợp lệ cho Huế. |
| A24 | Trích to là Sa Pa và thiếu `to;date;time;seats` | Giữ to là Sa Pa, missing `date;time;seats` | Tuyên khứ hồi không làm thay đổi chiều to đã nói rõ. |

## Soát chéo 5 ca với bạn cùng bàn

Chưa thực hiện. Cần chọn 5 ca đại diện và ghi mã ca, kết quả chấm tay, điểm bất đồng và cách xử lý.

Gợi ý chọn: A03, A04, A05, A11, A17.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

Các ca mơ hồ được xử lý theo nguyên tắc không đoán thay khách. Không cần thay đặc tả gốc; nếu soát chéo phát hiện bất đồng, ghi lại ở mục trên và cập nhật ground truth trước khi chạy v1.
