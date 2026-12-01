---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Viết nội dung Workshop phần Post Deploy (5.9).
* Viết phần Frontend với S3 và CloudFront (5.10).
* Viết phần Giám sát với CloudWatch (5.11).
* Test và sửa lỗi các phần đã viết.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Viết phần 5.9: Post Deploy - Add-on cho Cluster. <br> - Hướng dẫn cài đặt AWS Load Balancer Controller. <br> - Hướng dẫn cài đặt External Secrets Operator. | 23/11/2026 | 23/11/2026 | [CI/CD for EKS Applications](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.3-cicd/) <br> [Credentials Management with Secrets Manager](https://cloudjourney.awsfcaj.com/3-security/3.9-secrets-manager/) |
| 3 | - Viết phần triển khai Secrets và Workload trong 5.9. <br> - Hướng dẫn tạo Kubernetes secrets từ AWS Secrets Manager. <br> - Hướng dẫn deploy các microservices lên EKS. | 24/11/2026 | 24/11/2026 | [Infrastructure as Code with CloudFormation](https://cloudjourney.awsfcaj.com/3-devops/3.9-cloudformation/) <br> [Getting Started with Amazon EKS](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.1-intro/) |
| 4 | - Viết phần 5.10: Frontend với S3 và CloudFront. <br> - Hướng dẫn tạo S3 bucket và cấu hình static website hosting. <br> - Hướng dẫn tạo CloudFront distribution. | 25/11/2026 | 25/11/2026 | [Static Website Hosting with S3](https://cloudjourney.awsfcaj.com/1-explore/1.9-s3/) <br> [Content Delivery with CloudFront](https://cloudjourney.awsfcaj.com/1-explore/1.20-cloudfront/) |
| 5 | - Viết phần 5.11: Giám sát với CloudWatch. <br> - Hướng dẫn cấu hình CloudWatch Logs cho EKS. <br> - Hướng dẫn tạo CloudWatch Alarms và Dashboard. | 26/11/2026 | 26/11/2026 | [Monitoring with CloudWatch](https://cloudjourney.awsfcaj.com/1-explore/1.14-cloudwatch/) <br> [Advanced Monitoring with CloudWatch](https://cloudjourney.awsfcaj.com/3-devops/3.2-cloudwatch-advanced/) |
| 6 | - Test toàn bộ các phần đã viết (5.9, 5.10, 5.11). <br> - Sửa lỗi và cải thiện nội dung dựa trên kết quả test. <br> - Thêm screenshots và troubleshooting tips. | 27/11/2026 | 27/11/2026 | [CloudWatch Advanced Workshop](https://cloudjourney.awsfcaj.com/3-devops/3.3-cloudwatch-workshop/) |

### Kết quả tuần 7:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Phần 5.9 về add-ons khá phức tạp, đặc biệt là External Secrets Operator, nhưng đã viết chi tiết từng bước.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Việc deploy workload lên EKS cần nhiều bước, đã document kỹ về service accounts và secrets.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Phần 5.10 về S3 và CloudFront tương đối đơn giản, đã hoàn thành với screenshots đầy đủ.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Phần 5.11 CloudWatch là phần yêu thích - viết về logs, alarms và dashboard giúp giám sát hệ thống.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Testing phát hiện vài lỗi nhỏ trong các bước, đã fix và bổ sung troubleshooting tips. Các phần 5.9, 5.10, 5.11 đã hoàn thiện.