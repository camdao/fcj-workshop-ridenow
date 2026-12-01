---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Thực hành theo tài liệu đã viết để kiểm tra tính chính xác.
* Phát hiện lỗi trong các bước hướng dẫn.
* Sửa lỗi CloudFormation và cập nhật nội dung liên quan.
* Đảm bảo tài liệu có thể được thực hiện từ đầu đến cuối.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tạo AWS account mới để test workshop từ đầu. <br> - Thực hiện theo đúng các bước trong phần chuẩn bị. <br> - Ghi lại các bước gặp vấn đề hoặc không rõ ràng. | 23/11/2026 | 23/11/2026 | [Creating Your First AWS Account](https://cloudjourney.awsfcaj.com/1-explore/1.1-account/) <br> [Managing Costs with AWS Budgets](https://cloudjourney.awsfcaj.com/1-explore/1.2-budgets/) |
| 3 | - Thực hiện triển khai VPC và networking theo hướng dẫn. <br> - Phát hiện lỗi trong CloudFormation templates. <br> - Sửa lỗi và cập nhật tài liệu tương ứng. | 24/11/2026 | 24/11/2026 | [Infrastructure as Code with CloudFormation](https://cloudjourney.awsfcaj.com/3-devops/3.9-cloudformation/) <br> [CloudFormation Troubleshooting](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html) |
| 4 | - Tiếp tục test các bước triển khai database và messaging. <br> - Phát hiện các bước thiếu hoặc không rõ ràng. <br> - Cập nhật và bổ sung hướng dẫn chi tiết hơn. | 25/11/2026 | 25/11/2026 | [Database High Availability](https://cloudjourney.awsfcaj.com/4-reliability/4.6-ebs-ha/) |
| 5 | - Test triển khai EKS cluster và các services. <br> - Sửa các lỗi về configuration và dependencies. <br> - Cập nhật CloudFormation templates với các fixes. | 26/11/2026 | 26/11/2026 | [CI/CD for EKS Applications](https://cloudjourney.awsfcaj.com/8-containers/8.3-eks/8.3.3-cicd/) |
| 6 | - Review toàn bộ các thay đổi đã thực hiện trong tuần. <br> - Chạy lại một lần nữa để verify các fixes. <br> - Tổng hợp danh sách các issues đã resolved. | 27/11/2026 | 27/11/2026 | [Advanced Monitoring with CloudWatch](https://cloudjourney.awsfcaj.com/3-devops/3.2-cloudwatch-advanced/) |

### Kết quả tuần 7:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Việc test trên account mới giúp phát hiện nhiều giả định không rõ ràng trong tài liệu.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Đã phát hiện và sửa 5 lỗi trong CloudFormation templates liên quan đến VPC và networking.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Nhiều bước trong phần database cần được giải thích rõ hơn, đã cập nhật tài liệu.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ EKS deployment gặp nhiều issues nhất, đã fix và document lại carefully.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Workshop có thể được thực hiện từ đầu đến cuối thành công. Sẵn sàng hoàn thiện trong tuần cuối.