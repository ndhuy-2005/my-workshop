---
title: "Nhật ký tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Củng cố phân đoạn VPC bằng subnet, route, security group, network ACL và Flow Logs.
* Nắm kiến trúc kết nối Site-to-Site VPN, vai trò gateway/tunnel và trình tự kiểm tra sự cố trong tài liệu.
* Cấu hình/đọc luồng CloudFront từ người dùng tới origin, hiểu cache, HTTPS và kiểm soát truy cập.
* Phân biệt các điểm xử lý Lambda@Edge trong vòng đời request/response và biết liên hệ với luồng phân phối nội dung.



### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Lab mạng VPC: lập sơ đồ subnet/route, rà soát security group và NACL; tìm hiểu cách bật Flow Logs và dùng Resource Map để quan sát cấu trúc mạng. | 09/11/2026 | 09/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Ba | Học workshop Site-to-Site VPN: xác định virtual private gateway, customer gateway, VPN connection/tunnel, route và thứ tự kiểm tra trạng thái khi kết nối chưa hoạt động. | 10/11/2026 | 10/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Tư | Lab CloudFront: tạo/đọc distribution và origin theo hướng dẫn; rà soát HTTPS, cache behavior, phương thức truy cập và cấu hình hạn chế truy cập origin. | 11/11/2026 | 11/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Học Lambda@Edge; vẽ vị trí viewer request/response và origin request/response, ghi ví dụ loại xử lý phù hợp theo nội dung tài liệu. | 12/11/2026 | 12/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Kiểm tra đường phân phối nội dung mẫu, ghi nhận cache/origin response và cách bảo vệ origin; rà soát cleanup và tổng hợp câu hỏi còn lại. | 13/11/2026 | 13/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 7

* Có sơ đồ subnet/route và diễn giải được phạm vi kiểm soát của security group/NACL; nhận biết mục tiêu thu thập thông tin mạng bằng Flow Logs.
* Gọi tên và mô tả được vai trò virtual private gateway, customer gateway, VPN connection/tunnel, route trong kiến trúc Site-to-Site; biết thứ tự kiểm tra theo hướng dẫn.
* Vẽ được luồng người dùng → CloudFront → origin và chỉ ra HTTPS, cache behavior, quyền truy cập cùng biện pháp bảo vệ origin cần kiểm tra.
* Phân biệt được bốn điểm kích hoạt viewer/origin request/response của Lambda@Edge ở mức kiến thức trong tài liệu.
* Nắm được các bước kiểm tra, cleanup và cách xác nhận kết nối VPN/distribution hoạt động theo tài liệu.

