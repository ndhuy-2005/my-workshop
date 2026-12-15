---
title: "Nhật ký tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Mô tả cách launch template, target group, load balancer và Auto Scaling phối hợp để triển khai/mở rộng EC2.
* Phân biệt các cách scaling được khóa học trình bày và xác định dữ liệu cần theo dõi khi điều chỉnh quy mô.
* Thực hành đọc metrics/logs, truy vấn Logs Insights, tạo alarm/dashboard và luồng thông báo SNS.
* Hiểu vai trò Route 53 Resolver endpoint và forwarding rule trong phân giải DNS hybrid.



### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Lab EC2 scaling: chuẩn bị ứng dụng/mạng, tạo launch template và target group, kết nối load balancer; ghi lại quan hệ giữa health check và instance nhận lưu lượng. | 26/10/2026 | 26/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Ba | Cấu hình Auto Scaling group theo lab; xem giới hạn min/desired/max và theo dõi kịch bản scaling thủ công, theo lịch, động hoặc dự đoán được tài liệu hướng dẫn. | 27/10/2026 | 27/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Tư | Lab CloudWatch: tìm metrics/logs, thử Logs Insights hoặc metric filter, thiết lập alarm, SNS notification và dashboard theo hướng dẫn; ghi nhận điều kiện kích hoạt. | 28/10/2026 | 28/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Học Route 53 Resolver inbound/outbound endpoint và forwarding rule; vẽ đường truy vấn DNS giữa mạng AWS và mạng ngoài theo mô hình hybrid trong tài liệu. | 29/10/2026 | 29/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Theo dõi luồng DNS mẫu, ghi lại điểm kiểm tra và cleanup; tổng hợp cách dùng metrics/alarm để nhận biết tình trạng ứng dụng trước khi cân nhắc scaling. | 30/10/2026 | 30/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 5

* Vẽ được luồng request qua load balancer tới target group/EC2 và giải thích vai trò launch template, health check và Auto Scaling group.
* So sánh được min/desired/max capacity cùng các kiểu scaling trong tài liệu; nêu được tín hiệu có thể dùng để đánh giá kịch bản.
* Xác định được nguồn metrics/log, truy vấn/filter, alarm, SNS và dashboard; mô tả được chuỗi quan sát → cảnh báo → kiểm tra.
* Vẽ được DNS query path và phân biệt vai trò inbound/outbound endpoint với forwarding rule trong tình huống hybrid.
* Tóm tắt được quy trình kiểm tra scaling, alarm và dọn tài nguyên theo nội dung workshop.

