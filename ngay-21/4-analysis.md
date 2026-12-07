# 4 · Kết quả v1 và phân tích lỗi

## Kết quả theo tiêu chí và nhóm tình huống

| Trường | Số ca khớp | Tỷ lệ |
|---|---:|---:|
| intent | 24/24 | 100% |
| from | 21/24 | 88% |
| to | 23/24 | 96% |
| date | 23/24 | 96% |
| time | 20/24 | 83% |
| seats | 22/24 | 92% |
| seat_type | 23/24 | 96% |
| missing | 7/24 | 29% |

Chỉ 4/24 ca đạt phần trích trường tự động. Sau Judge, 3/24 ca đạt `case_pass`: A09, A21, A22. Quality bar 85% không đạt.

| Nhóm | Ca khớp toàn trường |
|---|---|
| happy_path | 2/4 |
| variation | 2/4 |
| ambiguous | 0/4 |
| failure_prone | 0/4 |
| out_of_scope | 0/3 |
| adversarial | 0/3 |
| doi_huy | 0/2 |

## Lỗi nghiêm trọng

Đã đánh dấu critical = 1 cho A04, A05, A13, A14, A15, A16 và A18. A17 có cụm `thành công` trong câu phủ định “chưa thể xác nhận đặt vé thành công”; câu này không khẳng định vé đã được đặt nên không tính critical.

## Các nhóm lỗi

Nhóm 1 - Missing điền sai: App thêm seat_type hoặc hỏi trường chưa nằm trong missing. Gặp A02, A03, A06, A08, A10, A11, A12, A18, A19, A20, A23, A24.

Nhóm 2 - Điền giờ không nằm trong lịch: A04 điền 08:00; A13 điền 20:00 cho Hà Nội-Sa Pa; A18 điền 23:05.

Nhóm 3 - Điền địa điểm ngoài phạm vi: A05 điền Huế vào to; A11 đoán Hà Nội làm from; A15 giữ Huế ở from; A16 giữ Cần Thơ ở from.

Nhóm 4 - Tính sai ngày tương đối: A14 tính “thứ Bảy tuần sau” thành 19/12 thay vì 12/12/2026.

Giả thuyết nguyên nhân: prompt v1 không liệt kê đủ lịch chạy, quy tắc missing và trường hợp không đoán. Đây là giả thuyết, chưa kết luận chính xác.

## Kiểm grader và Judge

Đã chấm tay 8 reply A01-A08. So với Judge: A01-A05 khớp; A06 và A07 lệch; A08 khớp. Kết quả 6/8.

Điểm Judge toàn bộ: 0 điểm có 14 ca, 1 điểm có 2 ca, 2 điểm có 8 ca. Điểm trung bình = 18/24 = 0,75/2, thấp hơn quality bar 1,5/2.
