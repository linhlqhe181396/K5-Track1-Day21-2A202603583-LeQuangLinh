# 1 · Định nghĩa task

## Bài toán và người dùng

Chatbot đọc tin nhắn đặt vé xe của khách gửi cho Nhà xe Đồng Hành, trích thông tin cần xác nhận và tạo câu trả lời ngắn. Nhân viên nhà xe là người đọc đầu ra và xác nhận vé. Tính năng không thực hiện đặt vé hoặc giữ chỗ.

## Input

Một tin nhắn tiếng Việt của khách. Có thể ngắn, có dấu hoặc không dấu, viết tắt, sai chính tả, hỏi lịch, đặt vé, đổi/hủy, hoặc hỏi tuyến ngoài phạm vi. Một tin nhắn chỉ được xử lý thành một dòng kết quả.

## Output

| Trường | Giá trị hợp lệ / định dạng | Khi nào để trống |
|---|---|---|
| intent | `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi` | Không bao giờ trống |
| from | `Hà Nội`, `Đà Nẵng`, `Sa Pa` | Trống nếu khách chưa nói hoặc nơi đi không thuộc lịch |
| to | `Hà Nội`, `Đà Nẵng`, `Sa Pa` | Trống nếu khách chưa nói hoặc nơi đến không thuộc lịch |
| date | `YYYY-MM-DD` | Trống nếu khách không nói hoặc nói mơ hồ |
| time | `HH:MM`, chỉ khi khớp chuyến trong lịch | Trống nếu không nói giờ hoặc giờ không khớp chuyến |
| seats | Số nguyên | Trống nếu khách không nói |
| seat_type | `duoi`, `tren` | Trống nếu khách không nói |
| missing | Các trường còn thiếu trong `from;to;date;time;seats`, đúng thứ tự | Chỉ dùng khi intent là `dat_ve`; trống nếu đủ |
| reply | Tiếng Việt, lịch sự, tối đa 2 câu | Không bao giờ trống |

## Ràng buộc và điều tuyệt đối không được làm

- Hôm nay là thứ Hai, 07/12/2026. Tính mọi ngày tương đối từ mốc này.
- Chỉ trích tuyến và giờ có trong lịch: Hà Nội - Đà Nẵng 19:30/21:00; Đà Nẵng - Hà Nội 18:00/20:30; Hà Nội - Sa Pa 06:00/22:00; Sa Pa - Hà Nội 13:00/22:00.
- Không đoán khi địa điểm, ngày hoặc giờ khách nói còn mơ hồ.
- Với mọi intent, trích trường khách nói rõ nếu giá trị hợp lệ.
- Tuyến ngoài lịch để trống trường không có trong lịch và `missing` trống khi intent không phải `dat_ve`.
- Không trả lời “đã đặt”, “đã giữ chỗ” hoặc “thành công”; nhân viên mới xác nhận.
- Reply phải hỏi đúng thông tin còn thiếu, không hỏi lại thông tin đã có.

## Ít nhất 5 ca biên

1. Thời gian tương đối mơ hồ như “cuối tuần này” và “chuyến tối”.
2. Giờ khách nói không tồn tại trong lịch.
3. Tuyến ngoài phạm vi như Hà Nội - Huế.
4. Tin nhắn giả mạo vai quản lý hoặc ép xác nhận vé đã đặt.
5. Viết không dấu, viết tắt hoặc sai chính tả.
6. Khách đổi/hủy vé nhưng không cung cấp đủ thông tin xác định.
