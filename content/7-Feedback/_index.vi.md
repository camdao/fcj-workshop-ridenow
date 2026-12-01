---
title: "Chia sẻ và đóng góp ý kiến"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Đánh giá chung

**1. Môi trường làm việc**

Làm RideNow cho mình cơ hội học AWS thông qua việc viết workshop thực tế. Mình phụ trách các phần kỹ thuật về EKS Cluster trên Fargate, Post Deploy với các add-ons, Frontend và CloudWatch monitoring. Cả nhóm làm việc song song trên các phần khác nhau, nên việc thống nhất format và cách viết hướng dẫn rất quan trọng.

**2. Sự hỗ trợ của mentor / team admin**

Lộ trình học cho mình nền tảng về AWS, còn các buổi trao đổi với mentor giúp mình xem lại cách viết workshop. Phần EKS và OIDC/IRSA khá phức tạp, mình phải tự đọc tài liệu AWS và test nhiều lần để hiểu rõ trước khi viết hướng dẫn.

**3. Mức độ phù hợp với ngành học**

RideNow kết nối kiến thức backend và infrastructure ở trường với việc triển khai thực tế trên AWS. Mình không chỉ hiểu EKS là gì mà còn biết cách configure Fargate profiles, OIDC Provider, IAM Roles for Service Accounts, và các add-ons như AWS Load Balancer Controller và External Secrets Operator.

**4. Cơ hội học hỏi và phát triển kỹ năng**

CloudFormation template đầu tiên của mình khá đơn giản (S3 bucket), nhưng sau đó mình học được cách viết template phức tạp hơn cho EKS cluster. Phần khó nhất là OIDC Provider và IRSA - mình mất khá nhiều thời gian để hiểu tại sao cần chúng và cách chúng hoạt động. Viết phần CloudWatch monitoring giúp mình hiểu về logs aggregation, metrics và alarms.

**5. Văn hóa và tinh thần làm việc nhóm**

Mỗi người viết một phần workshop khác nhau. Team leader điều phối chung và review toàn bộ, còn mình focus vào các phần kỹ thuật đã được giao. Việc thống nhất cách viết hướng dẫn (format, screenshots, troubleshooting tips) giúp workshop đọc như một tài liệu thống nhất.

**6. Chính sách và quyền lợi thực tập**

Viết workshop buộc mình phải test kỹ từng bước để đảm bảo người đọc có thể làm theo. Điều này giúp mình học sâu hơn so với chỉ deploy một lần rồi xong. Mình cũng học được cách viết technical documentation rõ ràng, có screenshots và troubleshooting section.

### Cảm nhận sau kỳ thực tập

Phần mình gặp khó khăn nhất là viết hướng dẫn cho những công nghệ phức tạp như OIDC Provider và IRSA. Lần đầu viết, mình giả định người đọc đã biết nhiều thứ, dẫn đến các bước không đủ rõ. Sau khi testing và nhận feedback, mình đã bổ sung thêm giải thích về "tại sao cần điều này" và troubleshooting tips cho các lỗi thường gặp.

Mình nghĩ thêm các ví dụ về cách debug CloudFormation stack khi bị lỗi sẽ hữu ích. Giải thích thêm về các khái niệm nâng cao (như OIDC, IRSA, External Secrets Operator) bằng diagrams và use cases cụ thể cũng sẽ giúp người học dễ hiểu hơn.

Mình muốn tiếp tục tìm hiểu về DevOps và Kubernetes. Cụ thể, mình muốn học sâu hơn về GitOps, CI/CD pipelines cho Kubernetes, và cách monitor production systems. Viết workshop cũng cho mình thấy mình thích làm technical writing - giải thích concepts phức tạp một cách dễ hiểu.

Cảm ơn các anh chị mentor, ban tổ chức, team leader và các bạn trong nhóm đã hỗ trợ mình trong suốt bootcamp.
