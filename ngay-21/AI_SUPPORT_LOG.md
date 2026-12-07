# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task | AI đề xuất cấu trúc task và ràng buộc | Người học chốt phạm vi bài A theo đặc tả nhà xe | Đối chiếu từng trường và ràng buộc với tài liệu chính thức |
| Dataset ban đầu | AI hỗ trợ sinh và đề xuất ground truth | Người học soát từng ca và sửa các ca mơ hồ | Ghi ca đã sửa trong nhật ký dataset |
| Rubric và quality bar | AI hỗ trợ đề xuất tiêu chí và luật | Người học chốt ngưỡng và ba nhánh quyết định trước khi chạy | Cần commit rubric trước khi tạo v1.csv |
| Ground truth và giải thích | AI hỗ trợ gợi ý rationale | Người học kiểm lại ngày tương đối và lịch chuyến | Chưa được soát chéo 5 ca với bạn cùng bàn |
| Prompt Judge | AI hỗ trợ viết prompt chấm reply | Người học giữ rubric trong prompt và phạm vi 0/1/2 | Chưa kiểm mức khớp với 8 reply chấm tay |
| Chạy App v1 | AI đóng vai App theo prompt v1 | Người học chạy 24 tin nhắn và lưu output | Đã so exact match; reply chưa chạy Judge đủ |
| Chạy App v2 | AI chạy 24 ca với prompt v2 cùng model | Người học lưu output và so với ground truth | V2 đạt 19/24 case_pass, Judge 1,792/2, 0 critical |
| Quyết định Ship/Iterate/Revert | Chưa thực hiện | Người học quyết định theo luật đã commit và số liệu thật | Chưa có bảng so v1-v2 |
