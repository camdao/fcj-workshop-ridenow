---
title: "Worklog Tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Viết nội dung Workshop phần EKS Cluster trên Fargate (5.8).
* Hướng dẫn tạo KMS key, EKS cluster và Fargate profiles.
* Viết hướng dẫn cấu hình OIDC Provider và IAM Roles for Service Accounts.
* Thêm screenshots và giải thích chi tiết các bước triển khai.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Bắt đầu viết phần 5.8 EKS Cluster trên Fargate. <br> - Nghiên cứu và tổng hợp kiến thức về EKS và Fargate. <br> - Vẽ diagrams minh họa kiến trúc EKS cluster. | 09/11/2026 | 09/11/2026 | [Getting Started with Amazon EKS](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.1-intro/) <br> [Infrastructure as Code with EKS Blueprints](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.2-blueprints/) |
| 3 | - Viết phần 5.8.2: KMS key, EKS cluster, Fargate profiles. <br> - Thêm hướng dẫn tạo KMS key cho encryption. <br> - Hướng dẫn tạo EKS cluster với CloudFormation. | 10/11/2026 | 10/11/2026 | [Encryption with AWS KMS](https://cloudjourney.awsfcaj.com/3-security/3.7-kms/) <br> [Getting Started with Amazon EKS](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.1-intro/) |
| 4 | - Viết phần 5.8.3: OIDC Provider và IRSA. <br> - Giải thích về IAM Roles for Service Accounts. <br> - Hướng dẫn cấu hình OIDC identity provider. | 11/11/2026 | 11/11/2026 | [Instance Profiling with IAM Roles](https://cloudjourney.awsfcaj.com/1-explore/1.7-iam-role/) <br> [Access Management with IAM](https://cloudjourney.awsfcaj.com/1-explore/1.4-iam/) |
| 5 | - Thêm screenshots cho các bước trong phần 5.8. <br> - Test lại các bước hướng dẫn trên môi trường test. <br> - Sửa các lỗi và cải thiện nội dung. | 12/11/2026 | 12/11/2026 | [CI/CD for EKS Applications](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.3-cicd/) |
| 6 | - Review và hoàn thiện phần 5.8 EKS Cluster. <br> - Chuẩn bị outline cho các phần tiếp theo (Post Deploy, Frontend). <br> - Trao đổi với team về tiến độ. | 13/11/2026 | 13/11/2026 | |

### Kết quả tuần 5:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Đã hoàn thành outline và diagrams cho phần EKS Cluster, nắm rõ kiến trúc cần triển khai.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Phần 5.8.2 về KMS key và EKS cluster đã hoàn thành với hướng dẫn chi tiết từng bước.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Phần 5.8.3 về OIDC và IRSA khá phức tạp nhưng đã giải thích được rõ ràng về vai trò của IAM Roles.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Testing phát hiện vài bước thiếu chi tiết, đã bổ sung thêm giải thích và screenshots.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Phần 5.8 EKS Cluster đã hoàn thiện. Sẵn sàng chuyển sang viết các phần Post Deploy và Frontend.