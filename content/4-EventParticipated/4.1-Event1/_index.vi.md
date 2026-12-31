---
title: "Event 1"
date: 2026-11-14
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---


### Mục đích sự kiện

- Khám phá những điểm khác biệt chính giữa các dự án AI trong học thuật và các hệ thống AI cấp doanh nghiệp.
- Hiểu rõ các tiêu chuẩn và thực hành bảo mật doanh nghiệp dành cho ứng dụng AI.
- Làm rõ vai trò của hạ tầng đám mây (cloud) trong việc triển khai và mở rộng các ứng dụng hiện đại.
- Nắm bắt các nguyên tắc thực tiễn để sử dụng AI một cách hiệu quả và có trách nhiệm.
- Có được kiến thức thực tế về cách xây dựng và cấu hình một AgentCore.

---

### Danh sách diễn giả

- Khang
- Hiếu
- Bảo

---

### Các điểm nhấn chính

- Cách các tổ chức lớn tận dụng **AWS AI AgentCore** ở quy mô lớn để giải quyết các bài toán kinh doanh thực tế.
- Các phương pháp thực tiễn để thiết lập, cấu hình và triển khai một AI Agent.
- Kỹ thuật gỡ lỗi (debug), truy vết (trace) và giám sát đầu ra của agent.
- **Tổng quan kiến trúc AgentCore:**
  - Luồng dữ liệu vào và ra (Inbound and Outbound Flows)
  - Nhân xử lý chính của Agent (AgentCore)
  - Quản lý bộ nhớ cho Agent (Agent Memory Management)
  - Khả năng quan sát và giám sát Agent (Agent Observability)
  - Cơ chế phân quyền (Authorization) trong Bedrock AgentCore Gateway
- **Các thách thức chính trong bộ nhớ của Agent (Agentic Memory):**
  - Khả năng mở rộng lưu trữ và lập kế hoạch dung lượng
  - Làm mới bộ nhớ và quản lý vòng đời dữ liệu
  - Độ phức tạp khi tích hợp giữa các hệ thống
  - Rủi ro về quyền riêng tư và bảo mật dữ liệu
  - Vấn đề về độ chính xác khi truy xuất thông tin
  - Giám sát và khả năng quan sát (Observability)
- **Quy trình Con người trong vòng lặp (Human-in-the-Loop - HITL):** Yêu cầu (Request) → Đề xuất (Proposal) → Cổng phê duyệt (Approval Gate).
- Giới thiệu **Strands** hỗ trợ điều phối agent có kiểm soát.
- Giới thiệu **Langfuse**, nền tảng giám sát giúp truy vết luồng hoạt động của agent và các lượt gọi công cụ (tool invocations).

---

### Góc nhìn kỹ thuật

- Triển khai các hàng rào bảo vệ (guardrails) để bảo vệ hệ thống AI khỏi các đầu vào độc hại và các nỗ lực khai thác lỗ hổng.
- Duy trì sự tách biệt nghiêm ngặt giữa tập dữ liệu huấn luyện mô hình và dữ liệu cá nhân của người dùng cuối.
- Thiết kế kiến trúc và quản lý bộ nhớ của AI agent đúng cách để đảm bảo tính ổn định lâu dài.

---

### Bài học rút ra

#### Sự khác biệt trong AI Doanh nghiệp

- AI doanh nghiệp không chỉ dừng lại ở bản thân mô hình — nó đòi hỏi **độ tin cậy, tối ưu chi phí, bảo mật, khả năng mở rộng, đường ống dữ liệu (data pipeline) vững chắc và việc giám sát liên tục**.
- Hiểu rõ các bài toán vận hành thực tế mà các giải pháp AI doanh nghiệp được thiết kế riêng để giải quyết.

#### Tư duy thiết kế và bảo mật

- Luôn tách biệt dữ liệu huấn luyện khỏi thông tin nhạy cảm của người dùng (như địa chỉ email, thông tin thanh toán và dữ liệu định danh cá nhân).
- Lên kế hoạch dự phòng dung lượng và khả năng mở rộng cho bộ nhớ của agent ngay từ sớm để tránh tình trạng nghẽn cổ chai khi lượng sử dụng tăng lên.

---

### Trải nghiệm tại sự kiện

Tham gia workshop **“AI in Enterprise”** đã khơi dậy niềm hứng thú mạnh mẽ của tôi đối với các hệ thống AI doanh nghiệp và tạo động lực để tôi tìm hiểu cách tự huấn luyện các mô hình AI cục bộ (local AI). Một vài khoảnh khắc đáng nhớ bao gồm:

- **Học hỏi từ các diễn giả và nhà sáng lập giàu kinh nghiệm**
  - Có được góc nhìn thực tế sâu sắc hơn về các hệ thống AI cũng như kiến trúc đằng sau chúng.
  - Cảm thấy được truyền cảm hứng từ quan điểm thực tiễn và sự nhiệt huyết của các diễn giả.
- **Tham gia các mini-game tương tác**
  - Chủ động hòa mình vào các mini-game của workshop, giúp buổi chia sẻ trở nên sôi động và lôi cuốn.
- **Giao lưu và trao đổi kiến thức**
  - Kết nối trực tiếp với các anh chị đi trước trong ngành để lắng nghe về xu hướng công nghệ và kinh nghiệm làm việc thực tế.
  - Gặp gỡ và trao đổi ý tưởng với nhiều người bạn mới có cùng chung sở thích.

---

### Hình ảnh sự kiện

<!-- Thay đường dẫn ảnh thực tế trong static/images/ của bạn -->
![Event Photo 1](https://raw.githubusercontent.com/Zekkai2701/marstriage-ai-fcj-workshop-template/main/static/images/ev1.jpg)
