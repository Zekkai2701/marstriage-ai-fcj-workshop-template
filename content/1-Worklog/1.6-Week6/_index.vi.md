---
title: "Nhật ký công việc Tuần 6"
date: 2026-11-16
weight: 6
chapter: false
pre: "<b>1.6.</b> "
---

**Thời gian:** 16/11/2026 – 20/11/2026

### Mục tiêu Tuần 6:

- Thiết kế luồng suy luận không chặn client bằng container và hàng đợi xử lý bất đồng bộ.
- Đồng bộ phạm vi IAM và ranh giới Terraform giữa ECR, ECS, SQS cùng cơ chế polling ở frontend.

### Công việc thực hiện trong tuần:

| hứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Kho ảnh & vòng đời ECR:** <br>&emsp; - Rà soát tag build container, quét lỗ hổng và quy tắc lưu giữ trên ECR <br>&emsp; - Kiểm tra digest bất biến để đảm bảo triển khai tái lập được | 16/11/2026 | 16/11/2026 | [Tài liệu ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 3 | **So sánh compute cho worker:** <br>&emsp; - Đối chiếu ECS Fargate với cụm EC2 cho tác vụ suy luận CPU <br>&emsp; - Xem xét kích thước task, độ trễ khởi động và độ ổn định chi phí | 17/11/2026 | 17/11/2026 | [Tài liệu ECS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) |
| 4 | **Chịu lỗi hàng đợi & DLQ:** <br>&emsp; - Căn chỉnh visibility timeout của SQS theo thời gian chạy suy luận <br>&emsp; - Đưa bản tin lỗi lặp lại vào Dead-Letter Queue để điều tra | 18/11/2026 | 18/11/2026 | [Tài liệu SQS DLQ](https://docs.aws.amazon.com/AWSSQueue/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 5 | **Điều phối job bất đồng bộ:** <br>&emsp; - Vẽ luồng tải ảnh -> đẩy queue -> worker xử lý -> xuất mask lên S3 -> polling UI <br>&emsp; - Chốt khóa job idempotent để tránh chạy trùng | 19/11/2026 | 19/11/2026 | [Repo MARSTRIAGE AI](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **IaC & phân tách role IAM:** <br>&emsp; - Tách execution role, task role và policy cho queue/bucket trong Terraform <br>&emsp; - Kiểm tra output liên module trước bước tích hợp E0 | 20/11/2026 | 20/11/2026 | [Hướng dẫn IAM AWS](https://youtu.be/9Pk2J_5qnlk) <br> [Repo khóa Terraform](https://github.com/sidpalas/devops-directive-terraform-course) |

### Thành tựu Tuần 6:

- Làm rõ cách digest ECR, task definition ECS và cơ chế retry SQS giữ phản hồi client mượt mà.
- Chuẩn hóa quy tắc xử lý lỗi và tính idempotent cho các job phân đoạn bất đồng bộ.
- Hoàn tất ranh giới IAM và Terraform trước đợt kiểm tra tích hợp E0 tuần kế tiếp.

### Video học tập

**Learn AWS IAM in less than 10 minutes (AWS Developers)** — Vai trò IAM, ranh giới đặc quyền tối thiểu và tránh cấp quyền quá rộng cho dịch vụ.

{{< youtube 9Pk2J_5qnlk >}}
