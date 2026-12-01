---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Test toàn bộ workshop từ đầu đến cuối.
* Phát hiện và sửa lỗi trong các bước hướng dẫn.
* Cập nhật screenshots và cải thiện nội dung.
* Đảm bảo workshop có thể thực hiện thành công.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tạo AWS account mới để test workshop từ đầu. <br> - Thực hiện theo đúng các bước chuẩn bị. <br> - Ghi lại các vấn đề gặp phải. | 23/11/2026 | 23/11/2026 | [Creating Your First AWS Account](https://cloudjourney.awsfcaj.com/1-explore/1.1-account/) <br> [Managing Costs with AWS Budgets](https://cloudjourney.awsfcaj.com/1-explore/1.2-budgets/) |
| 3 | - Test các bước triển khai infrastructure (VPC, IAM, ECR). <br> - Phát hiện lỗi và cập nhật hướng dẫn. <br> - Thêm screenshots mới cho các bước đã sửa. | 24/11/2026 | 24/11/2026 | [Infrastructure as Code with CloudFormation](https://cloudjourney.awsfcaj.com/3-devops/3.9-cloudformation/) |
| 4 | - Test phần EKS Cluster (5.8): KMS, cluster, OIDC. <br> - Sửa các lỗi về configuration. <br> - Cải thiện giải thích cho các bước phức tạp. | 25/11/2026 | 25/11/2026 | [Getting Started with Amazon EKS](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.1-intro/) |
| 5 | - Test phần Post Deploy (5.9), Frontend (5.10) và CloudWatch (5.11). <br> - Sửa lỗi và bổ sung troubleshooting tips. <br> - Verify tất cả services hoạt động đúng. | 26/11/2026 | 26/11/2026 | [Advanced Monitoring with CloudWatch](https://cloudjourney.awsfcaj.com/3-devops/3.2-cloudwatch-advanced/) |
| 6 | - Review toàn bộ workshop một lần nữa. <br> - Cập nhật phần cleanup để xóa tài nguyên đúng thứ tự. <br> - Tổng hợp danh sách các issues đã fix. | 27/11/2026 | 27/11/2026 | |

### Kết quả tuần 7:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Testing trên account mới giúp phát hiện nhiều giả định không rõ ràng trong workshop.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Phát hiện vài lỗi trong CloudFormation templates, đã fix và cập nhật screenshots.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Phần EKS gặp một số issues về IRSA configuration, đã sửa và giải thích rõ hơn.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Các phần Post Deploy, Frontend và CloudWatch test thành công, chỉ sửa nhỏ về wording.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Workshop đã được test hoàn chỉnh và hoạt động từ đầu đến cuối. Sẵn sàng cho tuần finalization.