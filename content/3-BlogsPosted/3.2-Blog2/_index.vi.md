---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# CHIA SẺ KINH NGHIỆM XỬ LÝ TẠO ẢNH THUMBNAIL TỰ ĐỘNG KHI UPLOAD LÊN S3 BẰNG S3 EVENT NOTIFICATIONS VÀ AWS LAMBDA

> **Bài viết gốc:** [AWS Study Group – Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2355881018510190/)

Khi làm các ứng dụng web có tính năng cho người dùng đăng bài hoặc cập nhật ảnh đại diện, một bài toán rất hay gặp là ảnh gốc người dùng tải lên thường có dung lượng khá lớn (vài MB). Nếu trang danh sách hiển thị hàng chục bài viết cùng lúc mà tải toàn bộ ảnh gốc về thì trang sẽ rất chậm và tốn băng thông.

Cách làm truyền thống là để backend nhận ảnh, dùng thư viện nén ảnh ngay trong luồng xử lý của API rồi mới lưu. Nhưng cách này dễ làm chậm thời gian phản hồi của API, thậm chí gây nghẽn RAM hoặc CPU của server nếu nhiều người cùng tải ảnh lên một lúc.

Để tách biệt phần xử lý nặng này ra khỏi luồng chính, mình đã chuyển sang **kiến trúc hướng sự kiện (Event-Driven)** trên AWS. Dưới đây là luồng hoạt động và những lưu ý thực tế mình rút ra được:

![Sơ đồ kiến trúc: Tự động tạo ảnh thumbnail khi upload lên S3](/my-workshop/images/3-BlogsPosted/s3-lambda-thumbnail-architecture.jpg)

---

### 1. Kiến trúc giải pháp

Thay vì bắt backend làm mọi việc, mình để hệ thống tự động kích hoạt quy trình xử lý ngầm ngay khi có file mới xuất hiện trên lưu trữ đám mây:

* **Amazon S3** đóng vai trò lưu trữ hai khu vực riêng biệt: nơi chứa ảnh gốc (`uploads/`) và nơi chứa ảnh đã thu nhỏ (`thumbnails/`). Khi triển khai thực tế, trình duyệt nên tải thẳng ảnh lên `uploads/` qua **S3 Presigned URL** để file dung lượng lớn không đi qua server Backend.
* **S3 Event Notifications** hoạt động như một cảm biến, tự động phát hiện sự kiện `ObjectCreated` khi có file ảnh mới trong thư mục nguồn (nên kết hợp cả bộ lọc **Prefix** `uploads/` và **Suffix** như `.jpg`, `.png`, `.webp` để tránh kích hoạt nhầm với file không phải ảnh).
* **AWS Lambda** nhận tín hiệu từ S3, tải ảnh gốc về bộ nhớ tạm, dùng thư viện xử lý ảnh (như **Sharp** trên Node.js hoặc **Pillow** trên Python) để thu nhỏ kích thước và nén dung lượng, sau đó lưu ngược lại vào thư mục `thumbnails/`.
* **Amazon CloudFront (Tầng phân phối mở rộng):** Phục vụ ảnh từ `thumbnails/` qua CloudFront kèm header `Cache-Control` giúp tăng tốc độ tải trang toàn cầu và giảm chi phí băng thông ra từ S3.

---

### 2. Luồng hoạt động thực tế

1. Người dùng tải ảnh gốc lên S3 vào thư mục `uploads/` thông qua ứng dụng (lý tưởng nhất là dùng Presigned URL có thời hạn ngắn). Quá trình này kết thúc ngay lập tức mà người dùng không cần chờ nén ảnh.
2. Ngay khi file được ghi xong, S3 tự động bắn một sự kiện `ObjectCreated` kèm thông tin tên bucket và **object key dạng URL-encoded** sang cho AWS Lambda.
3. Hàm Lambda thức dậy, **giải mã URL cho object key** (`urllib.parse.unquote_plus` trong Python hoặc `decodeURIComponent` trong Node.js—rất quan trọng nếu tên file có dấu cách hoặc ký tự tiếng Việt để tránh lỗi `NoSuchKey`), đọc file ảnh gốc, resize về kích thước chuẩn (ví dụ `300x300` pixel) và nén tối ưu cho web (WebP/JPEG).
4. Lambda ghi file ảnh mới vào thư mục `thumbnails/` với tên tương ứng kèm metadata `Content-Type` và `Cache-Control`, rồi tự động tắt. Khi giao diện cần hiển thị danh sách, ứng dụng chỉ cần gọi đường dẫn từ thư mục `thumbnails/`.

---

### 3. Những điểm cần lưu ý để tránh lỗi vòng lặp, bộ nhớ và sự cố vận hành

1. **Tránh bẫy vòng lặp vô tận (Infinite Loop) & giới hạn quyền IAM:**  
   Đây là lỗi kinh điển nhất khi mới cấu hình. Nếu bạn lưu ảnh đầu ra vào cùng một thư mục với ảnh đầu vào và không cấu hình bộ lọc (Prefix/Suffix), việc Lambda ghi file thumbnail mới sẽ lại kích hoạt một sự kiện S3 mới, gọi tiếp Lambda chạy liên tục không ngừng nghỉ. Giải pháp bắt buộc là tách riêng `uploads/` và `thumbnails/` (hoặc dùng hai bucket khác nhau) và chỉ đặt trigger trên `uploads/`. Đồng thời, hãy áp dụng IAM Least Privilege: chỉ cấp `s3:GetObject` trên `arn:aws:s3:::<bucket>/uploads/*` và `s3:PutObject` trên `arn:aws:s3:::<bucket>/thumbnails/*` như lớp bảo vệ bổ sung.

2. **Cấu hình RAM cho Lambda quyết định tốc độ xử lý:**  
   Trên AWS Lambda, sức mạnh CPU được cấp phát tỷ lệ thuận với dung lượng RAM bạn chọn. Với tác vụ xử lý ảnh nặng, nếu để mặc định `128 MB` RAM thì hàm chạy rất chậm và dễ báo lỗi hết bộ nhớ. Tăng mức RAM lên khoảng `512 MB` hoặc `1024 MB` giúp tốc độ nén ảnh nhanh hơn gấp nhiều lần, tổng thời gian chạy giảm xuống nên chi phí thực tế gần như không đổi.

3. **Đóng gói thư viện đúng môi trường hệ điều hành:**  
   Các thư viện xử lý ảnh như Sharp hay Pillow thường phụ thuộc vào mã nhị phân của hệ điều hành (C/C++ bindings). Nếu bạn cài đặt thư viện trên máy Windows rồi nén file zip tải thẳng lên Lambda (chạy môi trường Amazon Linux), hàm sẽ báo lỗi không tìm thấy module. Bạn cần build thư viện thông qua Docker hoặc sử dụng **Lambda Layers** tương thích với kiến trúc `x86_64` hoặc `arm64` (Graviton2) của AWS.

4. **Xử lý retry bất đồng bộ, file lỗi & đột biến lưu lượng:**  
   S3 gọi Lambda theo cơ chế **bất đồng bộ (Asynchronous)** nên Lambda sẽ tự retry tối đa 2 lần nếu gặp lỗi trước khi hủy sự kiện. Hãy gắn thêm **SQS Dead-Letter Queue (DLQ)** hoặc **Lambda OnFailure Destination** để lưu vết các ảnh bị hỏng/sai định dạng thay vì để lỗi trôi mất. Bên cạnh đó, cấu hình **Reserved Concurrency** giúp ngăn việc người dùng upload hàng loạt làm cạn quota concurrency của các API quan trọng khác trong cùng tài khoản AWS.

---

### Kết luận

Với cách thiết kế này, luồng tải ảnh của ứng dụng chính luôn mượt mà, không bị ảnh hưởng bởi kích thước file của người dùng, và hệ thống chỉ tốn chi phí tính toán trong vài trăm mili-giây ngắn ngủi mỗi khi có ảnh mới được tải lên. Kết hợp bộ lọc Prefix/Suffix chặt chẽ, IAM Least Privilege, cấu hình RAM hợp lý và DLQ giúp pipeline sẵn sàng cho môi trường production.

### Tài liệu tham khảo chính thức của AWS

* [Using AWS Lambda with Amazon S3 – AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)
* [Amazon S3 Event Notifications – Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
* [Working with Lambda layers – AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/chapter-layers.html)
* [Asynchronous invocation & Error handling in AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html)

`#AWS` `#AWSStudyGroup` `#FCAJ` `#AmazonS3` `#AWSLambda` `#Serverless` `#EventDriven` `#CloudComputing`
