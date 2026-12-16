---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AMAZON RDS MULTI-AZ VS. READ REPLICAS: PHÂN BIỆT CƠ CHẾ DỰ PHÒNG LỖI VÀ MỞ RỘNG ĐỌC ĐỂ TRÁNH CHỌN SAI KIẾN TRÚC

> **Bài viết gốc:** [AWS Study Group – Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2349923415772617/)

Khi triển khai cơ sở dữ liệu quan hệ với Amazon RDS (MySQL, PostgreSQL hoặc MariaDB), có hai khái niệm rất dễ bị nhầm lẫn vì đều tạo thêm bản sao dữ liệu: **Multi-AZ Deployment** và **Read Replicas**. Không ít trường hợp bật Multi-AZ với kỳ vọng giảm tải truy vấn `SELECT` cho máy chủ chính, hoặc chỉ dựng Read Replica để thay thế phương án dự phòng sự cố.

Trên thực tế, hai tính năng này giải quyết hai bài toán kiến trúc hoàn toàn khác nhau. Bài viết này tổng hợp từ tài liệu chính thức của AWS để làm rõ cơ chế sao chép dữ liệu, khả năng chuyển đổi dự phòng (failover) và bài toán chi phí của từng lựa chọn. *(Lưu ý: Bài viết tập trung phân tích cơ chế kiến trúc từ tài liệu AWS, chưa bao gồm số liệu benchmark trên môi trường production.)*

![Amazon RDS Multi-AZ vs. Read Replicas](/my-workshop/images/3-BlogsPosted/rds-multi-az-vs-read-replicas.jpg)

---

### 1. Amazon RDS Multi-AZ: Giải bài toán tính sẵn sàng cao (High Availability)

Multi-AZ được thiết kế chuyên biệt cho mục tiêu chịu lỗi và duy trì tính liên tục của dịch vụ khi xảy ra sự cố hạ tầng (lỗi phần cứng, mất kết nối mạng tại một Availability Zone hoặc trong quá trình bảo trì nâng cấp hệ thống).

* **Cơ chế sao chép đồng bộ (Synchronous Replication):** AWS tự động khởi tạo một bản sao dự phòng (**Standby Instance**) nằm ở một Availability Zone khác trong cùng Region. Mọi thao tác ghi vào Primary DB đều được đồng bộ ngay lập tức sang Standby DB trước khi trả về xác nhận hoàn tất cho ứng dụng. Độ trễ ghi có thể nhỉnh hơn một chút so với Single-AZ, nhưng đổi lại đảm bảo **không mất dữ liệu (`RPO = 0`)** khi xảy ra sự cố.
* **Không phục vụ truy vấn đọc trực tiếp (Multi-AZ DB Instance):** Với mô hình tiêu chuẩn **Multi-AZ DB Instance** (1 Primary + 1 Standby), Standby Instance ở chế độ chờ thụ động nên ứng dụng không thể kết nối để chạy `SELECT`. *(Lưu ý mở rộng: AWS hiện có thêm mô hình **Multi-AZ DB Cluster** gồm 1 Writer và 2 Readable Standbys dùng sao chép bán đồng bộ với thời gian failover ~35 giây, kết hợp được cả HA lẫn đọc nhưng chi phí cao hơn.)*
* **Tự động chuyển vùng dự phòng (Automatic Failover) & DNS:** Khi Primary DB gặp sự cố, RDS tự động cập nhật bản ghi DNS CNAME của endpoint sang Standby DB (thường mất khoảng 60–120 giây). Ứng dụng giữ nguyên DB Endpoint mà không cần sửa code—tuy nhiên cần cấu hình tuân thủ DNS TTL ngắn (tránh JVM/OS cache IP cũ quá lâu) hoặc đặt qua **Amazon RDS Proxy** để giảm tối đa thời gian gián đoạn kết nối.
* **Không ảnh hưởng hiệu năng khi Backup:** Các bản Automated Backups và DB Snapshot được thực hiện trực tiếp từ Standby Instance, tránh gây treo I/O hoặc tăng độ trễ trên Primary DB.

---

### 2. Amazon RDS Read Replicas: Giải bài toán mở rộng hiệu năng đọc (Read Scaling)

Khác với Multi-AZ, Read Replicas sinh ra để chia sẻ gánh nặng truy vấn đọc cho cơ sở dữ liệu chính trong các hệ thống có tỷ lệ đọc lớn hơn ghi (ví dụ trang thương mại điện tử, hệ thống tìm kiếm sản phẩm hoặc xuất báo cáo thống kê).

* **Cơ chế sao chép bất đồng bộ (Asynchronous Replication):** Dữ liệu từ Primary DB được nhân bản sang một hoặc nhiều Read Replica thông qua cơ chế replication gốc của từng DB engine. Vì chạy bất đồng bộ nên hiệu năng ghi của Primary DB ít bị ảnh hưởng, nhưng luôn tồn tại một độ trễ nhỏ (**Replication Lag**)—người dùng có thể đọc phải dữ liệu hơi cũ ngay sau thao tác ghi (**Eventual Consistency**).
* **Có Endpoint riêng để nhận lưu lượng đọc:** Mỗi Read Replica sở hữu một DNS endpoint độc lập. Ứng dụng có thể định tuyến các truy vấn báo cáo, phân tích dữ liệu nặng sang Replica để tránh làm nghẽn luồng giao dịch chính (đặt hàng, thanh toán) trên Primary DB.
* **Không tự động Failover (Promote thủ công & Cross-Region DR):** Khi Primary DB gặp sự cố, Read Replica không tự động thay thế vị trí máy chủ chính. Quản trị viên phải thực hiện thao tác nâng cấp thủ công (**Promote Read Replica**) thành một DB instance độc lập và cập nhật lại endpoint phía ứng dụng. Bù lại, vì hỗ trợ triển khai **Cross-Region**, Read Replica còn rất hữu ích cho bài toán **Disaster Recovery (DR)** và giảm độ trễ đọc cho người dùng ở khu vực địa lý khác.

---

### 3. Đặt lên bàn cân: Khác biệt cốt lõi và đánh đổi chi phí

| Tiêu chí | Amazon RDS Multi-AZ (DB Instance) | Amazon RDS Read Replicas |
| :--- | :--- | :--- |
| **Mục tiêu kiến trúc** | Tính sẵn sàng cao (HA) & dự phòng lỗi tự động | Mở rộng hiệu năng đọc (Read Scaling) & Cross-Region DR |
| **Cơ chế đồng bộ** | Đồng bộ (Synchronous, `RPO = 0` khi failover) | Bất đồng bộ (Asynchronous, có Replication Lag nhỏ) |
| **Nhận truy vấn đọc?** | Không (Standby thụ động; *trừ Multi-AZ DB Cluster*) | Có (mỗi Replica có Endpoint riêng cho `SELECT`) |
| **Xử lý khi Primary lỗi** | Tự động failover trong 60–120 giây, giữ nguyên Endpoint | Không tự động; cần Promote thủ công & đổi Endpoint |
| **Giảm tải I/O khi Backup** | Có (backup chạy trên Standby) | Không (Primary vẫn đảm nhận backup mặc định) |
| **Phạm vi triển khai** | Khác AZ trong **cùng một Region** | Cùng AZ, khác AZ hoặc **Cross-Region** |

* **Đánh đổi về chi phí (Cost Trade-off):** Cả hai tính năng đều nhân đôi chi phí instance và lưu trữ tương ứng với số bản sao tạo thêm (riêng Cross-Region Read Replica còn phát sinh thêm phí truyền dữ liệu liên Region). Với môi trường Dev/Test hoặc đồ án giai đoạn thử nghiệm, chạy **Single-AZ kết hợp Automated Backups** sẽ tiết kiệm ngân sách hơn nhiều, chỉ nên bật Multi-AZ khi lên Production cần cam kết SLA.

---

### 4. Câu hỏi kiểm tra & Mô hình kết hợp thực tế trên Production

Trước khi chốt kiến trúc RDS, hãy trả lời bốn câu hỏi sau:

1. Hệ thống đang gặp nút thắt ở **tỷ lệ truy vấn đọc quá cao** hay cần ưu tiên **khả năng tự phục hồi khi một AZ gặp sự cố**?
2. Nghiệp vụ đọc dữ liệu từ Replica có chấp nhận độ trễ đồng bộ vài trăm mili-giây đến vài giây (**Eventual Consistency**) hay bắt buộc đọc dữ liệu mới nhất ngay sau khi ghi (Read-After-Write)?
3. Tầng ứng dụng (Backend) đã tách biệt chuỗi kết nối **Read/Write** (ví dụ cấu hình routing datasource) để tận dụng Endpoint của Read Replica chưa?
4. Với hệ thống **Production** quan trọng, đã cân nhắc kết hợp cả hai chưa?
   * **Mô hình kết hợp khuyến nghị:** Bật **Multi-AZ** cho Primary DB để đảm bảo HA (`RPO = 0`), gắn thêm **1–2 Read Replicas** riêng cho báo cáo BI/tìm kiếm, đặt cảnh báo CloudWatch trên chỉ số **`ReplicaLag`** để phát hiện sớm độ trễ đồng bộ, và cân nhắc dùng **Amazon RDS Proxy** để quản lý connection pool cũng như rút ngắn thời gian phục hồi khi failover.

---

### Kết luận

Amazon RDS Multi-AZ và Read Replicas không thay thế lẫn nhau mà bổ trợ cho hai nhu cầu vận hành khác biệt: **Multi-AZ** bảo vệ hệ thống trước sự cố hạ tầng bằng cơ chế đồng bộ và tự động failover, trong khi **Read Replicas** giải phóng tài nguyên cho máy chủ chính trước áp lực truy vấn đọc lớn và hỗ trợ Cross-Region DR. Hiểu rõ sự khác biệt này giúp tránh lãng phí chi phí hạ tầng và thiết kế kiến trúc cơ sở dữ liệu sát với bài toán thực tế.

### Tài liệu tham khảo chính thức của AWS

* [High availability (Multi-AZ) for Amazon RDS – Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
* [Working with DB instance read replicas – Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
* [Using Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
* [Amazon RDS Pricing (Single-AZ vs. Multi-AZ & Read Replicas)](https://aws.amazon.com/rds/pricing/)
* [Best practices for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)

`#AWS` `#AmazonRDS` `#MultiAZ` `#ReadReplica` `#DatabaseArchitecture` `#HighAvailability` `#CostOptimization` `#AWSStudyGroupVN` `#FCAJ`
