---
title: "Nhật ký công việc Tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: "<b>1.5.</b> "
---

**Thời gian:** 09/11/2026 – 13/11/2026

### Mục tiêu Tuần 5:

- Ánh xạ ràng buộc suy luận của AI4MARS vào ranh giới compute, lưu trữ và quản lý trạng thái trên AWS.
- Tổ chức module Terraform rõ ràng và thống nhất hợp đồng dữ liệu artifact cho phía frontend.

### Công việc thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Luồng tiền xử lý & nhãn địa hình:** <br>&emsp; - Rà soát các bước tiền xử lý cho 4 nhóm địa hình Sao Hỏa <br>&emsp; - Chuẩn hóa kích thước tensor và quy tắc chuẩn hóa để tránh lệch giữa huấn luyện và suy luận | 09/11/2026 | 09/11/2026 | [Repo MARSTRIAGE AI](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 3 | **Ước lượng suy luận vs. huấn luyện:** <br>&emsp; - Đối chiếu tác vụ huấn luyện theo lô với nhu cầu phản hồi của suy luận <br>&emsp; - Ước tính vCPU, RAM và cách đóng gói trọng số mô hình | 10/11/2026 | 10/11/2026 | [Hướng dẫn IAM AWS](https://youtu.be/9Pk2J_5qnlk) <br> [Repo MARSTRIAGE AI](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 4 | **Ràng buộc lưu trữ đối tượng:** <br>&emsp; - Thiết kế quy ước prefix S3 cho ảnh tải lên, trọng số và mặt nạ đầu ra <br>&emsp; - Rà soát mã hóa, vòng đời lưu trữ và quyền truy cập tối thiểu cho bucket | 11/11/2026 | 11/11/2026 | [Tài liệu S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 5 | **Theo dõi job & metadata:** <br>&emsp; - Mô hình hóa khóa DynamoDB cho các job phân loại bất đồng bộ <br>&emsp; - Giữ ảnh/mask dung lượng lớn trên S3, lưu trạng thái, mốc thời gian và phiên bản ở DB | 12/11/2026 | 12/11/2026 | [Tài liệu DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 6 | **Module IaC & output:** <br>&emsp; - Nhóm tài nguyên Terraform với phụ thuộc rõ ràng và output gọn <br>&emsp; - Khớp ID/ARN xuất ra với cấu hình môi trường cho frontend và CI/CD | 13/11/2026 | 13/11/2026 | [Repo khóa Terraform](https://github.com/sidpalas/devops-directive-terraform-course) |

### Thành tựu Tuần 5:

Tôi đã phác thảo quy ước prefix S3, cách tách trạng thái job phục vụ UI polling và tổ chức output Terraform để dễ gắn cấu hình vào ứng dụng web.

### Video học tập

**Learn AWS IAM in less than 10 minutes (AWS Developers)** — Ranh giới định danh và đặc quyền tối thiểu cho giao tiếp giữa các dịch vụ.

{{< youtube 9Pk2J_5qnlk >}}
