---
title: "Nhật ký tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Giải thích instance profile và luồng EC2 nhận quyền tạm thời để truy cập S3.
* Nhận biết vai trò của CloudShell/Cloud9 trong việc thao tác AWS CLI theo hướng dẫn của khóa học.
* Tạo và kiểm tra website tĩnh trên S3; hiểu mối liên hệ giữa bucket, object, quyền truy cập và cấu hình hosting.
* Nắm các bước kiểm tra, phiên bản hóa/di chuyển object và dọn tài nguyên sau lab.



### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Học instance profile và IAM role cho EC2; vẽ luồng yêu cầu thông tin xác thực tạm thời từ instance đến dịch vụ AWS, đối chiếu với access key dài hạn. | 12/10/2026 | 12/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Ba | Lab EC2–S3: chuẩn bị tài nguyên theo hướng dẫn, gắn role/instance profile, thử thao tác S3 được cấp phép và kiểm tra trường hợp không được cấp quyền; ghi lại bước dọn tài nguyên. | 13/10/2026 | 13/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Tư | Ôn hướng dẫn Cloud9/CloudShell; mở môi trường trình duyệt, kiểm tra phiên làm việc, Region và quyền AWS CLI bằng các thao tác chỉ đọc được tài liệu nêu. | 14/10/2026 | 14/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Lab S3: tạo bucket theo yêu cầu, tải nội dung mẫu, bật static website hosting và rà soát block public access/object permissions trước khi kiểm tra endpoint. | 15/10/2026 | 15/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Kiểm tra website và xử lý các thiết lập truy cập theo hướng dẫn; tìm hiểu versioning, di chuyển/nhân bản object, lựa chọn CloudFront và xác nhận bước xóa bucket/object sau lab. | 16/10/2026 | 16/10/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 3

* Trình bày được sự khác nhau giữa IAM role/instance profile cấp thông tin xác thực tạm thời và access key lưu lâu dài; xác định được quyền S3 cần thiết theo thao tác.
* Mô tả được trình tự lab EC2–S3: gắn role, kiểm tra các hành động S3 được phép/bị từ chối và dọn tài nguyên.
* Nêu được cách mở CloudShell/Cloud9 theo tài liệu, xác định Region và kiểm tra môi trường CLI mà không đưa bí mật vào ghi chép.
* Lập được checklist S3 static website gồm bucket, object, hosting endpoint và các thiết lập quyền/block public access cần rà soát.
* Giải thích được mục đích của versioning, thao tác di chuyển/nhân bản object và tùy chọn CloudFront; ghi lại kết quả kiểm tra website mẫu theo các bước lab.

