---
title: "Nhật ký công việc Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: "<b>1.7.</b> "
---

**Thời gian:** 23/11/2026 – 27/11/2026

### Mục tiêu Tuần 7:

- Kết nối và kiểm thử bản demo trên trình duyệt với các endpoint và dữ liệu đầu ra của E0.
- Cải thiện trạng thái chờ, xử lý lỗi ở frontend và bước kiểm tra trước khi triển khai web.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Build frontend & biến môi trường:** <br>&emsp; - Cập nhật biến môi trường cho web demo và kiểm tra bản commit E0 mới nhất build không lỗi | 23/11/2026 | 23/11/2026 | [Commit tích hợp E0](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 3 | **Token xác thực & gọi API:** <br>&emsp; - Kiểm thử luồng đăng nhập và gắn header xác thực khi gửi yêu cầu tạo job từ giao diện | 24/11/2026 | 24/11/2026 | [Hướng dẫn IAM AWS](https://youtu.be/9Pk2J_5qnlk) <br> [Tài liệu API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| 4 | **Trải nghiệm tải ảnh & báo lỗi UI:** <br>&emsp; - Xử lý tải ảnh trực tiếp qua S3 presigned URL trên trình duyệt kèm thanh tiến trình và thông báo khi link hết hạn hoặc lỗi | 25/11/2026 | 25/11/2026 | [S3 Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| 5 | **Hiển thị kết quả & bố cục artifact:** <br>&emsp; - Trình bày 7 artifact đầu ra của E0 gọn gàng trên web demo và kiểm thử polling trạng thái cho tới khi hoàn tất | 26/11/2026 | 26/11/2026 | [Commit tích hợp E0](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 6 | **Độ mượt UI & đẩy code Git:** <br>&emsp; - Đo thời gian chờ thực tế từ lúc tải ảnh đến khi hiển thị kết quả và đẩy bản cập nhật frontend lên GitHub | 27/11/2026 | 27/11/2026 | [Repo MARSTRIAGE AI](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Thành tựu Tuần 7:

Tôi đã kết nối web demo E0 với luồng tải ảnh và hiển thị kết quả, bổ sung trạng thái chờ cùng xử lý lỗi rõ ràng trên trình duyệt, và đẩy bản cập nhật frontend đã kiểm tra lên GitHub.

### Video học tập

**Learn AWS IAM in less than 10 minutes (AWS Developers)** — Roles, token và nguyên tắc đặc quyền tối thiểu khi kết nối ứng dụng frontend với dịch vụ AWS.

{{< youtube 9Pk2J_5qnlk >}}
