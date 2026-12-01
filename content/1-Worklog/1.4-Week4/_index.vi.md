---
title: "Worklog Tuần 4"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tiếp tục triển khai các CloudFormation Stack cho hệ thống.
* Kiểm tra cấu hình và mối quan hệ giữa các tài nguyên AWS.
* Xử lý lỗi trong quá trình triển khai.
* Đảm bảo các stacks hoạt động ổn định và có thể tái tạo.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Triển khai CloudFormation stack cho RDS database instances. <br> - Cấu hình subnet groups và security groups cho databases. <br> - Test kết nối tới các RDS instances. | 02/11/2026 | 02/11/2026 | [Database Essentials with RDS](https://cloudjourney.awsfcaj.com/1-explore/1.10-rds/) <br> [Advanced PostgreSQL on AWS](https://cloudjourney.awsfcaj.com/9-analytics/9.5-advanced-postgres/) |
| 3 | - Triển khai stack cho ElastiCache (Redis/Valkey). <br> - Cấu hình replication groups và parameter groups. <br> - Kiểm tra kết nối và performance của cache. | 03/11/2026 | 03/11/2026 | [In-Memory Caching with ElastiCache](https://cloudjourney.awsfcaj.com/1-explore/1.18-elasticache/) |
| 4 | - Triển khai SNS topics và SQS queues. <br> - Cấu hình subscriptions và message filtering. <br> - Test message flow giữa các services. | 04/11/2026 | 04/11/2026 | [Messaging Systems with SQS and SNS](https://cloudjourney.awsfcaj.com/4-reliability/4.4-sqs-sns/) |
| 5 | - Debug và xử lý các lỗi trong quá trình triển khai. <br> - Kiểm tra dependencies giữa các CloudFormation stacks. <br> - Tối ưu lại template để giảm thời gian deployment. | 05/11/2026 | 05/11/2026 | [CloudFormation Troubleshooting](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html) <br> [Systems Management with AWS Systems Manager](https://cloudjourney.awsfcaj.com/3-devops/3.6-ssm/) |
| 6 | - Review toàn bộ các stacks đã triển khai. <br> - Viết tài liệu về dependencies và thứ tự triển khai. <br> - Test việc xóa và tạo lại toàn bộ infrastructure. | 06/11/2026 | 06/11/2026 | [Infrastructure as Code Workshop Series](https://cloudjourney.awsfcaj.com/3-devops/3.11-iac/) |

### Kết quả tuần 4:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Các RDS instances đã được tạo thành công với cấu hình Multi-AZ và encryption enabled.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ ElastiCache cluster hoạt động ổn định với replication để đảm bảo high availability.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Messaging infrastructure đã sẵn sàng, messages flow correctly giữa SNS và SQS.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Đã xử lý được nhiều lỗi liên quan đến dependencies và IAM permissions giữa các stacks.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Toàn bộ infrastructure có thể được tạo và xóa một cách tự động thông qua CloudFormation. Sẵn sàng bắt đầu xây dựng workshop.