---
title: "Worklog Tuần 3"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu và hiểu rõ về AWS CloudFormation.
* Thực hành viết CloudFormation templates cơ bản.
* Làm quen với cấu trúc template và cách triển khai stacks.
* Chuẩn bị kiến thức nền tảng để xây dựng workshop.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tìm hiểu cơ bản về CloudFormation: khái niệm, lợi ích, use cases. <br> - Đọc tài liệu về template structure: Resources, Parameters, Outputs. <br> - Xem các ví dụ CloudFormation templates mẫu. | 26/10/2026 | 26/10/2026 | [Infrastructure as Code with CloudFormation](https://cloudjourney.awsfcaj.com/3-devops/3.9-cloudformation/) <br> [Infrastructure as Code Workshop Series](https://cloudjourney.awsfcaj.com/3-devops/3.11-iac/) |
| 3 | - Thực hành viết template đơn giản: tạo S3 bucket. <br> - Tìm hiểu về intrinsic functions: Ref, GetAtt, Sub. <br> - Deploy stack đầu tiên trên AWS console. | 27/10/2026 | 27/10/2026 | [AWS CDK Essentials](https://cloudjourney.awsfcaj.com/3-devops/3.10-cdk/) |
| 4 | - Thực hành tạo template phức tạp hơn: VPC với subnets. <br> - Tìm hiểu về DependsOn và nested stacks. <br> - Debug lỗi khi deploy stack. | 28/10/2026 | 28/10/2026 | [Networking Essentials with VPC](https://cloudjourney.awsfcaj.com/1-explore/1.5-vpc/) |
| 5 | - Thực hành tạo template với Parameters và Conditions. <br> - Tìm hiểu về stack updates và change sets. <br> - Thử update và rollback stack. | 29/10/2026 | 29/10/2026 | [CloudFormation Best Practices](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html) |
| 6 | - Tổng kết kiến thức đã học về CloudFormation. <br> - Review các templates đã viết trong tuần. <br> - Chuẩn bị kiến thức để bắt đầu xây dựng workshop. | 30/10/2026 | 30/10/2026 | |

### Kết quả tuần 3:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Đã hiểu rõ CloudFormation là gì và tại sao nên dùng Infrastructure as Code.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Template S3 bucket đầu tiên deploy thành công, hiểu cách CloudFormation hoạt động.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Template VPC phức tạp hơn nhiều, gặp lỗi về dependencies nhưng đã fix được.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Hiểu cách dùng Parameters để template linh hoạt hơn, change sets giúp preview thay đổi trước khi apply.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Đã nắm vững CloudFormation cơ bản. Sẵn sàng áp dụng vào việc xây dựng workshop.