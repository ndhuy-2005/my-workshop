---
title: "Nhật ký tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Nắm các điều kiện mạng và bảo mật để ứng dụng kết nối Amazon RDS; hiểu lựa chọn engine/instance và quy trình backup/restore.
* Thực hành triển khai ứng dụng mẫu trên Lightsail và nhận biết static IP, firewall, snapshot, alarm cùng vòng đời tài nguyên.
* Phân biệt triển khai máy chủ Lightsail với Lightsail Containers, từ image đến phiên bản phát hành.
* Biết ghi lại cấu hình/kết quả lab và kiểm tra dọn tài nguyên sau thực hành.



### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Lab RDS: chuẩn bị VPC, security group và DB subnet group; so sánh engine/instance theo hướng dẫn, ghi lại điều kiện để ứng dụng và database liên lạc. | 19/10/2026 | 19/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Ba | Lab RDS–EC2: khởi chạy database và host ứng dụng; kiểm tra endpoint/thiết lập kết nối, sau đó theo dõi quy trình tạo backup và khôi phục trong tài liệu. | 20/10/2026 | 20/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Tư | Lab Lightsail: triển khai WordPress hoặc instance mẫu, gắn static IP và rà soát firewall/database; ghi lại đường truy cập và các cổng cần mở theo lab. | 21/10/2026 | 21/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Học/thực hành các bước snapshot, thay đổi quy mô/di chuyển, alarm và cleanup Lightsail; ghi chú mục đích từng bước cùng tài nguyên cần xóa. | 22/10/2026 | 22/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Lab Lightsail Containers: triển khai image công khai, tìm hiểu build/push image riêng và phát hành phiên bản; đối chiếu với luồng deploy instance truyền thống. | 23/10/2026 | 23/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 4

* Liệt kê được điều kiện chuẩn bị RDS (VPC, DB subnet group, security group, engine/instance) và mô tả luồng kết nối ứng dụng tới database.
* Trình bày được mục đích backup/restore và các bước kiểm tra kết nối theo hướng dẫn.
* Mô tả được cách triển khai Lightsail instance/WordPress, gắn static IP, xem firewall; phân biệt snapshot, alarm và thao tác thay đổi quy mô/di chuyển.
* So sánh được luồng triển khai image container với instance Lightsail theo hướng dẫn của khóa học.
* Có checklist sau lab để kiểm tra và dọn database, instance, IP, container hoặc tài nguyên còn chạy.

