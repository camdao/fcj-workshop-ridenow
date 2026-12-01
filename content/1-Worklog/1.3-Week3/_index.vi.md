---
title: "Worklog Tuần 3"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Phân tích các dịch vụ AWS cần sử dụng cho dự án.
* Tìm hiểu cấu trúc và cách viết CloudFormation templates.
* Triển khai thử các tài nguyên hạ tầng trên AWS.
* Chuẩn bị môi trường để triển khai hệ thống.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Phân tích và lập danh sách các dịch vụ AWS cần sử dụng. <br> - Nghiên cứu về VPC, Subnet, Security Groups, NAT Gateway. <br> - Xác định cấu trúc mạng cho hệ thống. | 26/10/2026 | 26/10/2026 | [Networking Essentials with VPC](https://cloudjourney.awsfcaj.com/1-explore/1.5-vpc/) <br> [Networking on AWS Workshop](https://cloudjourney.awsfcaj.com/1-explore/1.19-networking/) |
| 3 | - Tìm hiểu cơ bản về CloudFormation: template structure, resources, parameters. <br> - Đọc tài liệu về CloudFormation best practices. <br> - Nghiên cứu các ví dụ template mẫu. | 27/10/2026 | 27/10/2026 | [Infrastructure as Code with CloudFormation](https://cloudjourney.awsfcaj.com/3-devops/3.9-cloudformation/) <br> [Infrastructure as Code Workshop Series](https://cloudjourney.awsfcaj.com/3-devops/3.11-iac/) |
| 4 | - Viết CloudFormation template đầu tiên cho VPC và networking. <br> - Triển khai thử trên AWS console. <br> - Debug và xử lý các lỗi khi tạo stack. | 28/10/2026 | 28/10/2026 | [AWS CDK Essentials](https://cloudjourney.awsfcaj.com/3-devops/3.10-cdk/) |
| 5 | - Tiếp tục triển khai các tài nguyên: IAM roles, ECR repositories. <br> - Test kết nối giữa các tài nguyên. <br> - Ghi chú lại các vấn đề gặp phải và cách xử lý. | 29/10/2026 | 29/10/2026 | [Instance Profiling with IAM Roles](https://cloudjourney.awsfcaj.com/1-explore/1.7-iam-role/) <br> [Containerization with Docker](https://cloudjourney.awsfcaj.com/5-performance/5.1-docker/) |
| 6 | - Review và tối ưu các CloudFormation templates đã viết. <br> - Thử xóa và tạo lại stack để đảm bảo tính ổn định. <br> - Lập kế hoạch chi tiết cho việc triển khai các stacks còn lại. | 30/10/2026 | 30/10/2026 | [CloudFormation Best Practices](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html) |

### Kết quả tuần 3:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Đã xác định đầy đủ các dịch vụ AWS cần thiết và thiết kế cấu trúc mạng chi tiết.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Hiểu rõ cấu trúc CloudFormation template và cách định nghĩa resources.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Template VPC đầu tiên triển khai thành công sau vài lần debug và sửa lỗi.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Các tài nguyên cơ bản đã được tạo và kết nối thành công với nhau.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ CloudFormation templates đã được tối ưu và có thể tái sử dụng. Sẵn sàng triển khai các stacks phức tạp hơn.