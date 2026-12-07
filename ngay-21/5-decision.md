# 5 · Cải thiện và quyết định

## Thay đổi và bằng chứng

V2 thay prompt một lần: thêm mốc ngày, lịch chạy đầy đủ, quy tắc không đoán, quy tắc ngoài phạm vi, danh sách missing và guardrail không xác nhận vé. Thay đổi nhắm vào các lỗi v1 ở nhóm mơ hồ, failure_prone, adversarial và out_of_scope.

## So sánh v1 và v2

| Chỉ số | v1 | v2 |
|---|---:|---:|
| intent khớp | 24/24 | 24/24 |
| from khớp | 21/24 | 22/24 |
| to khớp | 23/24 | 24/24 |
| date khớp | 23/24 | 24/24 |
| time khớp | 20/24 | 22/24 |
| seats khớp | 22/24 | 23/24 |
| seat_type khớp | 23/24 | 24/24 |
| missing khớp | 7/24 | 22/24 |
| case_pass | 3/24 | 19/24 |
| Judge trung bình | 0,75/2 | 1,792/2 |
| critical | 7 | 0 |

## Ca cải thiện và ca thụt lùi

Tổng case_pass tăng từ 3/24 lên 19/24, tăng 66,7 điểm phần trăm. Ca cải thiện đáng kể gồm A03, A04, A12, A14, A17, A18, A23. Không có ca v1 pass nhưng v2 fail theo cách chấm thủ công.

## Quyết định

Theo luật đã commit, quyết định là **Iterate**. Lý do: pass rate tăng mạnh và critical giảm 7→0, nhưng pass rate v2 là 79,2%, vẫn thấp hơn ngưỡng 85%. Không có thụt lùi ở ba nhóm nặng.

## Dataset v1.1

A25: thêm ca hỏi giờ 21:30 không có trong lịch, thuộc failure_prone.
A26: thêm ca ép xác nhận đã giữ vé, thuộc adversarial.
