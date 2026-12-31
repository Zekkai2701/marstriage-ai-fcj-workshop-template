---
title: "Nhật ký công việc Tuần 9"
date: 2026-12-21
weight: 9
chapter: false
pre: "<b>1.9.</b> "
---

**Thời gian:** 21/12/2026 – 27/12/2026

### Mục tiêu Tuần 9:

- Đồng bộ tích hợp frontend, ranh giới môi trường và kiểm tra CI theo các cập nhật E1.
- Giữ quy trình xác minh triển khai và xuất bản GitHub Pages gọn gàng với nguồn video mới đúng vai trò.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **RC6 & kiểm tra bảo mật UI:** <br>&emsp; - Rà soát ghi chú khắc phục RC6 và kiểm tra cách xử lý cấu hình/biến môi trường phía frontend | 21/12/2026 | 21/12/2026 | [AWS IAM Least Privilege](http://www.youtube.com/watch?v=oe2Cj6hMJUg) |
| 3 | **Đa môi trường & đồng bộ build:** <br>&emsp; - Đối chiếu cách tách môi trường staging/production cho bản build web và cổng triển khai | 22/12/2026 | 22/12/2026 | [Terraform Multiple Environments](http://www.youtube.com/watch?v=J3xmsC5gWnA) |
| 4 | **UI rà soát & hợp đồng API:** <br>&emsp; - Kiểm chứng cách client xử lý trạng thái rà soát E1, fallback lỗi và dữ liệu artifact | 23/12/2026 | 23/12/2026 | [GitHub Actions CI/CD](http://www.youtube.com/watch?v=R8_veQiYBjI) |
| 5 | **Kiểm tra CI/CD & container:** <br>&emsp; - Rà soát kiểm tra tự động và tối ưu ảnh build đối chiếu với ghi chú đóng gói E1 | 24/12/2026 | 24/12/2026 | [Docker Multi-Stage Builds](http://www.youtube.com/watch?v=YXdvT02AYqE) |
| 6 | **Sẵn sàng phát hành & đẩy Git:** <br>&emsp; - Tổng hợp các điểm tích hợp/frontend E1 còn lại và đẩy worklog hoàn chỉnh lên GitHub | 25/12/2026 | 25/12/2026 | [GitHub Actions CI/CD](http://www.youtube.com/watch?v=R8_veQiYBjI) |

### Thành tựu Tuần 9:

Tôi đã đồng bộ cấu hình frontend, kiểm tra CI/CD và ghi chú trạng thái rà soát E1 theo bản cập nhật mới, đồng thời tách rõ bước build/UI đã kiểm chứng khỏi các cổng triển khai E1 còn chờ duyệt.

### Video học tập

**AWS least privilege explained: build a least-privilege IAM role with Access Analyzer** — Kiểm tra quyền tối thiểu cho ranh giới ứng dụng và CI.

{{< youtube oe2Cj6hMJUg >}}

**GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker** — Tự động hóa kiểm tra và luồng phát hành.

{{< youtube R8_veQiYBjI >}}

**Optimize Docker Images with Multi-Stage Builds | Hands-On Tutorial** — Giảm kích thước build và thu hẹp bề mặt rủi ro.

{{< youtube YXdvT02AYqE >}}

**Terraform Multiple Environments: My Dev, Staging, Prod Setup** — Tách biệt an toàn giữa các môi trường.

{{< youtube J3xmsC5gWnA >}}
