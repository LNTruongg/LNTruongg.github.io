
---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Tìm hiểu AWS Elastic Beanstalk và cách triển khai ứng dụng web.
- Tìm hiểu Docker, Amazon ECR và Amazon ECS.
- Hoàn thiện các chức năng chính của dự án CoupleLife AI.
- Thiết kế kiến trúc AWS, lập dự toán và triển khai hệ thống.
- Hoàn thiện CI/CD, kiểm thử ứng dụng và theo dõi chi phí vận hành.
- Hoàn thiện tài liệu Proposal và Workshop.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu Elastic Beanstalk, Application, Environment và Platform. Kiểm tra mã nguồn và tình trạng triển khai của dự án LoveSpot. | 23/11/2026 | 23/11/2026 | [AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html), Source code |
| 3 | Tìm hiểu Docker Image, Container, Amazon ECR, ECS, Cluster, Task Definition, Service và Fargate. | 24/11/2026 | 24/11/2026 | [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html), [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) |
| 4 | **Làm dự án:** Hoàn thiện phiên bản CoupleLife AI, cấu hình AI Service, cải thiện giao diện và kiểm tra chức năng đề xuất địa điểm, lập lịch trình. | 25/11/2026 | 25/11/2026 | Source code CoupleLife AI, Groq API, OSRM |
| 5 | **Làm dự án:** Rà soát và điều chỉnh kiến trúc AWS. Xác định các dịch vụ cần sử dụng, cấu hình mạng, máy chủ và cơ sở dữ liệu. | 26/11/2026 | 26/11/2026 | Draw.io, tài liệu kiến trúc AWS |
| 6 | **Làm dự án:** Kiểm tra và dọn dẹp tài nguyên AWS cũ, lập dự toán chi phí, cấu hình ngân sách và triển khai hạ tầng CoupleLife AI trên AWS. | 27/11/2026 | 27/11/2026 | [AWS Pricing Calculator](https://calculator.aws/), AWS Management Console |
| 7 | **Làm dự án:** Hoàn thiện CI/CD bằng GitHub Actions, cấu hình Gmail SMTP trong Secrets Manager, triển khai phiên bản mới và kiểm tra trạng thái hệ thống. | 28/11/2026 | 28/11/2026 | GitHub Actions, AWS Secrets Manager, CloudWatch |
| CN | **Làm dự án:** Kiểm thử chức năng quên mật khẩu bằng email OTP, rà soát sơ đồ kiến trúc, hoàn thiện Proposal, Workshop và tài liệu tổng hợp dự án. | 29/11/2026 | 29/11/2026 | Website CoupleLife AI, Draw.io, tài liệu Workshop |

### Kết quả tuần 11:

**Kiến thức AWS:**

- Phân biệt Docker Image và Container, hiểu vai trò của Amazon ECR và Amazon ECS.
- Hiểu cách tổ chức VPC, Public Subnet, Private Subnet và NAT Gateway.
- Nắm được cách kết hợp ALB, Auto Scaling Group và RDS Multi-AZ để nâng cao tính sẵn sàng của hệ thống.
- Hiểu cơ chế xác thực OIDC giữa GitHub Actions và AWS.
- Biết cách lập dự toán, theo dõi chi phí và thiết lập cảnh báo ngân sách.

**Hoạt động dự án CoupleLife AI:**

- Hoàn thiện và triển khai ứng dụng trên AWS tại Region Singapore.
- Triển khai hai EC2 trên hai Availability Zones, sử dụng ALB và RDS PostgreSQL Multi-AZ.
- Phân phối giao diện thông qua Amazon S3 và CloudFront.
- Hoàn thiện quy trình CI/CD tự động bằng GitHub Actions.
- Cấu hình Gmail SMTP và kiểm thử gửi mã OTP khôi phục mật khẩu.
- Hoàn thiện sơ đồ kiến trúc AWS và tài liệu hướng dẫn triển khai.
- Lập dự toán chi phí khoảng 103 USD cho 14 ngày vận hành.
- Rà soát và hoàn thiện Proposal, Workshop và tài liệu tổng hợp dự án.

**Khó khăn và hướng xử lý:**

- Gặp lỗi xác thực OIDC, quyền truy cập AWS và cập nhật Docker Image trong quá trình chạy CI/CD. Tiến hành kiểm tra cấu hình, phân quyền IAM và điều chỉnh workflow triển khai.
- Gặp khó khăn khi kiểm thử email OTP do địa chỉ email chưa đăng ký hoặc không hợp lệ. Kiểm tra lại tài khoản và sử dụng địa chỉ email thực tế.
- Chi phí NAT Gateway chiếm tỷ trọng lớn trong tổng dự toán. Sử dụng S3 Gateway Endpoint và theo dõi chi phí thường xuyên để hạn chế phát sinh ngoài dự kiến.
- Sơ đồ kiến trúc cần điều chỉnh nhiều lần để thống nhất với các dịch vụ AWS thực tế.
- Cần duy trì việc giám sát hệ thống và dọn dẹp tài nguyên sau khi kết thúc thời gian vận hành.
