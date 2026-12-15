---
title: "Nhật ký tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

* Phân biệt IAM user, group, policy và role; hiểu cách quyền được gán và áp dụng nguyên tắc đặc quyền tối thiểu.
* Mô tả được cấu trúc mạng VPC từ CIDR, subnet và route table đến Internet Gateway/NAT Gateway.
* Nhận biết vai trò của security group, network ACL, VPC Resource Map và VPC Flow Logs trong cấu hình/quan sát mạng.
* Nắm các lựa chọn quan trọng khi tạo EC2 và cách kiểm tra kết nối theo hệ điều hành của instance.



### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Học IAM user, group, policy và role; lập bảng ngắn so sánh đối tượng, cách nhận quyền và tình huống sử dụng. Ghi lại ví dụ áp dụng quyền tối thiểu trong tài liệu. | 05/10/2026 | 05/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Ba | Lab IAM: tạo group/user theo hướng dẫn, gắn policy, kiểm tra quyền đăng nhập và thực hành chuyển role . Ghi lại quyền mong đợi và cách xác nhận quyền thay đổi; không lưu thông tin xác thực. | 06/10/2026 | 06/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Tư | Học VPC và vẽ sơ đồ CIDR, subnet công khai/riêng, bảng định tuyến, Internet Gateway và NAT Gateway. Đánh dấu đường đi dự kiến của lưu lượng vào/ra theo route. | 07/10/2026 | 07/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Lab VPC: tạo VPC, subnet, Internet Gateway, route table và quy tắc bảo mật theo tài liệu; xem VPC Resource Map/Flow Logs . Ghi lại cấu hình và cách kiểm tra liên lạc. | 08/10/2026 | 08/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Lab EC2: chọn AMI, loại instance, key pair, subnet và security group; khởi chạy Linux hoặc Windows theo lab rồi thử phương thức kết nối tương ứng. Ghi nhận lỗi/kết quả kiểm tra và trạng thái dọn tài nguyên. | 09/10/2026 | 09/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 2

* Phân biệt được user, group, policy và role; mô tả được cách group nhận policy, cách kiểm tra quyền và lý do giới hạn quyền theo nhiệm vụ.
* Có sơ đồ VPC thể hiện CIDR, subnet, route table và gateway; giải thích được vì sao tuyến định tuyến quyết định subnet có đường ra Internet trực tiếp hay qua NAT.
* Nêu được khác biệt cơ bản giữa security group và network ACL, đồng thời chỉ ra mục đích quan sát tài nguyên bằng Resource Map/Flow Logs trong lab.
* Lập được danh sách thông số cần xem khi tạo EC2 (AMI, loại máy, mạng, key pair, security group) và xác định phương thức kết nối phù hợp với Linux/Windows.
* Mô tả được quy trình kiểm tra sau triển khai gồm quyền IAM, đường mạng, kết nối EC2 và bước dọn tài nguyên.

