---
title: "Nhật ký tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Khảo sát lựa chọn chạy Windows workloads trên AWS và xác định vai trò các dịch vụ/tài nguyên có trong bài học.
* Hiểu mô hình AWS Managed Microsoft AD, kết nối domain và cách tích hợp danh tính trong kiến trúc được hướng dẫn.
* Phân tích kiến trúc ứng dụng web highly available: các tầng, điểm phân phối lưu lượng, health check và khả năng phục hồi.
* Tổng hợp sơ đồ dịch vụ và giải thích lý do bố trí nhiều AZ/kiểm tra tình trạng thành phần.



### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Học Windows Workloads on AWS; lập bảng các lựa chọn/tài nguyên compute hoặc workspace mà bài hướng dẫn đề cập và ghi trường hợp sử dụng tương ứng theo tài liệu. | 16/11/2026 | 16/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Ba | Bài lab/sơ đồ Managed Microsoft AD: theo dõi bước triển khai directory, kết nối domain/membership và tích hợp danh tính; đánh dấu yêu cầu mạng/phụ thuộc được nêu trong hướng dẫn. | 17/11/2026 | 17/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Tư | Nghiên cứu Building Highly Available Web Applications; xác định tầng tiếp nhận request, tầng ứng dụng và dữ liệu cùng luồng request từ người dùng tới backend. | 18/11/2026 | 18/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Năm | Bài tập kiến trúc: vẽ load balancing, phân bố thành phần qua nhiều AZ, health check và luồng xử lý khi một thành phần không khỏe theo mẫu trong tài liệu. | 19/11/2026 | 19/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| Thứ Sáu | Ôn ba chủ đề, hoàn thiện service map có chú giải, ghi các giả định/câu hỏi cần xác minh và chọn nội dung có thể dùng làm minh chứng cho báo cáo. | 20/11/2026 | 20/11/2026 | [The First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả, thành tựu tuần 8

* Tổng hợp được các lựa chọn workload Windows có trong bài học và phân biệt mục đích của từng loại theo phạm vi tài liệu đã xem.
* Mô tả được vai trò Managed Microsoft AD trong triển khai directory, domain membership và tích hợp danh tính.
* Có sơ đồ kiến trúc web nhiều tầng thể hiện đường đi request từ người dùng qua thành phần phân phối/cân bằng tải tới ứng dụng và dữ liệu theo mẫu khóa học.
* Giải thích được ý nghĩa của bố trí nhiều AZ và health check trong phát hiện sự cố/duy trì phục vụ; xác định được luồng dự phòng ở mức kiến trúc.
* Hoàn thiện service map và danh sách câu hỏi/giả định cần xác minh trước khi đưa sơ đồ hoặc kết quả thực hành vào báo cáo.

