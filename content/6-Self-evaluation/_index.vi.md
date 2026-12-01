---
title: "Tự đánh giá"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong chương trình First Cloud AI Journey Workforce Bootcamp, mình tham gia dự án RideNow, một workshop về triển khai hệ thống microservices trên AWS. Mình đảm nhận việc viết các phần kỹ thuật của workshop, cụ thể là phần EKS Cluster trên Fargate (5.8), Post Deploy với các add-ons (5.9), Frontend với S3 và CloudFront (5.10), và Monitoring với CloudWatch (5.11).

Trước đây mình chỉ dùng AWS trên console, từng service một. Qua dự án này, mình học được CloudFormation để định nghĩa infrastructure as code, hiểu sâu về EKS với Fargate, OIDC Provider và IAM Roles for Service Accounts (IRSA). Viết workshop cũng dạy mình một điều: giải thích rõ ràng từng bước và thêm troubleshooting tips giúp người đọc tự khắc phục vấn đề mà không cần hỏi lại.

Mình tự đánh giá theo các tiêu chí dưới đây.

| STT | Tiêu chí                            | Mô tả                                                                                            | Tốt | Khá | Trung bình |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | --- | --- | ---------- |
| 1   | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, kỹ năng sử dụng công cụ, chất lượng công việc | ✅   | ☐   | ☐          |
| 2   | **Khả năng học hỏi**                | Tiếp thu kiến thức mới, học hỏi nhanh                                                            | ✅   | ☐   | ☐          |
| 3   | **Chủ động**                        | Tự tìm hiểu, nhận nhiệm vụ mà không chờ chỉ dẫn                                                  | ✅   | ☐   | ☐          |
| 4   | **Tinh thần trách nhiệm**           | Hoàn thành công việc đúng hạn, đảm bảo chất lượng                                                | ✅   | ☐   | ☐          |
| 5   | **Kỷ luật**                         | Tuân thủ giờ giấc, nội quy, quy trình làm việc                                                   | ✅   | ☐   | ☐          |
| 6   | **Tính cầu tiến**                   | Sẵn sàng nhận feedback và cải thiện bản thân                                                     | ✅   | ☐   | ☐          |
| 7   | **Giao tiếp**                       | Trình bày ý tưởng, báo cáo công việc rõ ràng                                                     | ☐   | ✅   | ☐          |
| 8   | **Hợp tác nhóm**                    | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm                                                 | ✅   | ☐   | ☐          |
| 9   | **Ứng xử chuyên nghiệp**            | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc                                              | ✅   | ☐   | ☐          |
| 10  | **Tư duy giải quyết vấn đề**        | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo                                                    | ✅   | ☐   | ☐          |
| 11  | **Đóng góp vào dự án/tổ chức**      | Hiệu quả công việc, sáng kiến cải tiến, ghi nhận từ team                                         | ✅   | ☐   | ☐          |
| 12  | **Tổng thể**                        | Đánh giá chung về toàn bộ quá trình thực tập                                                     | ✅   | ☐   | ☐          |

### Cần cải thiện

* **Giải thích kỹ thuật**: Một số phần như OIDC Provider và IRSA khá phức tạp, lần đầu viết mình chưa giải thích đủ rõ. Sau khi testing và nhận feedback, mình đã bổ sung thêm context và troubleshooting tips. Lần sau mình muốn viết theo góc độ người đọc từ đầu, giả định họ chưa biết gì về công nghệ đó.
* **Testing sớm hơn**: Mình nên test các bước ngay sau khi viết xong thay vì viết hết rồi mới test. Điều này giúp phát hiện lỗi sớm và tiết kiệm thời gian sửa chữa.
