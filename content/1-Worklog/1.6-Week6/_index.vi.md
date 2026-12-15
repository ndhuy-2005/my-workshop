---
title: "Nhật ký tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Thiết lập AWS CLI profile/Region và hiểu cách xác nhận danh tính, quyền trước khi chạy lệnh.
* Thực hành nhóm lệnh AWS CLI được tài liệu minh họa trên S3, SNS, IAM, VPC và EC2.
* Tạo DynamoDB table, thao tác item/key và liên hệ thiết kế khóa với access pattern.
* Hiểu mục đích cache in-memory và vai trò của ElastiCache for Valkey trong mô hình ứng dụng.



### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Lab AWS CLI: cài/kiểm tra phiên bản, cấu hình profile và Region theo hướng dẫn; xác nhận danh tính/quyền và tránh ghi credential vào file báo cáo. | 02/11/2026 | 02/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Ba | Thực hành lệnh AWS CLI trong tài liệu để liệt kê/kiểm tra tài nguyên S3, SNS, IAM, VPC, EC2; phân biệt lệnh chỉ đọc với lệnh tạo/sửa/xóa trước khi chạy. | 03/11/2026 | 03/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Tư | Lab DynamoDB: tạo table theo hướng dẫn, xác định partition/sort key nếu có, thêm/đọc/cập nhật item và ghi lại kết quả truy vấn. | 04/11/2026 | 04/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Phân tích access pattern của bài DynamoDB: truy vấn dựa trên key nào, kiểu dữ liệu nào được lưu; đối chiếu điểm khác với bảng và truy vấn quan hệ. | 05/11/2026 | 05/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Học ElastiCache for Valkey; ghi lại ứng dụng dùng cache, luồng ứng dụng đọc/ghi cache theo hướng dẫn và checklist xóa tài nguyên sau lab. | 06/11/2026 | 06/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 6

* Mô tả được cách chọn CLI profile/Region, kiểm tra danh tính/quyền và phân biệt nhóm lệnh đọc với nhóm lệnh làm thay đổi tài nguyên.
* Có bảng tóm tắt nhóm lệnh AWS CLI cho S3, SNS, IAM, VPC và EC2 cùng mục đích sử dụng.
* Trình bày được cấu trúc table/item/key DynamoDB trong bài lab và giải thích cách access pattern chi phối thao tác đọc dữ liệu.
* So sánh được truy vấn theo khóa của NoSQL với cách tiếp cận cơ sở dữ liệu quan hệ ở mức nội dung học.
* Giải thích được cache giữ dữ liệu truy cập thường xuyên để phục vụ ứng dụng và nêu được bước cleanup tài nguyên ElastiCache cần kiểm tra.

