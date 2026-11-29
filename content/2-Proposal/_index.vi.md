---
title: "Bản đề xuất"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# CoupleLife AI – Intelligent Couple Activity Discovery & Itinerary Planning Platform

## 2.1. Tổng quan đề xuất

CoupleLife AI là nền tảng hỗ trợ các cặp đôi tìm kiếm địa điểm, lựa chọn hoạt động và lập lịch trình đi chơi tại TP. Hồ Chí Minh. Hệ thống kết hợp dữ liệu địa điểm, dịch vụ định tuyến và trí tuệ nhân tạo để đưa ra các đề xuất dựa trên sở thích, thời gian và ngân sách của người dùng.

**Các chức năng chính**

- **Khám phá địa điểm:** Tìm kiếm, chuẩn hóa và xếp hạng POI (Points of Interest) theo sở thích, danh mục và mục đích chuyến đi.
- **Tìm địa điểm dọc tuyến đường:** Đề xuất các điểm dừng phù hợp trên hành trình từ điểm xuất phát đến điểm đến.
- **Lập và tối ưu lịch trình:** Thêm, xóa, sắp xếp điểm dừng, tối ưu thứ tự di chuyển và giữ nguyên hai điểm đầu cuối.
- **Quản lý thời gian và ngân sách:** Kiểm tra giờ hoạt động, chi phí dự kiến và phát hiện xung đột trong lịch trình.
- **Hỗ trợ bằng AI:** Đề xuất điều chỉnh lịch trình dựa trên dữ liệu địa điểm ứng viên của hệ thống.
- **Quản lý tài khoản:** Xác thực người dùng, lưu lịch trình và khôi phục mật khẩu bằng email OTP.

Ứng dụng được xây dựng bằng React, Vite và FastAPI, sử dụng PostgreSQL để lưu trữ dữ liệu và triển khai trên hạ tầng AWS tại Singapore.

## 2.2. Vấn đề cần giải quyết

- Thông tin địa điểm phân tán trên bản đồ, mạng xã hội và các trang đánh giá, khiến người dùng mất thời gian tìm kiếm và so sánh.
- Việc lựa chọn địa điểm phù hợp với sở thích, mục đích chuyến đi và tuyến đường còn khó khăn.
- Khoảng cách, thời gian di chuyển, giờ hoạt động và ngân sách thường phải được kiểm tra thủ công.
- Các công cụ AI có thể đề xuất địa điểm không tồn tại hoặc không phù hợp với hành trình thực tế.

CoupleLife AI tập trung các thao tác khám phá địa điểm, định tuyến và lập lịch trình trên cùng một giao diện, giúp người dùng giảm thời gian chuẩn bị và chủ động điều chỉnh kế hoạch.

## 2.3. Mục tiêu và phạm vi

**Mục tiêu**

- Xây dựng ứng dụng web hỗ trợ khám phá địa điểm và lập lịch trình theo nhu cầu của các cặp đôi.
- Kết hợp dữ liệu địa điểm thực tế, định tuyến và AI để nâng cao chất lượng đề xuất.
- Triển khai hạ tầng AWS có tính sẵn sàng cao, phân tách mạng và bảo vệ dữ liệu người dùng.
- Tự động hóa kiểm thử, triển khai và giám sát ứng dụng; kiểm soát chi phí trong ngân sách 120 USD cho 14 ngày vận hành.

**Phạm vi thực hiện**

Dự án tập trung vào địa điểm tại TP. Hồ Chí Minh, bao gồm các chức năng tìm kiếm POI, lập lịch trình, định tuyến nhiều điểm, kiểm tra thời gian và ngân sách, xác thực tài khoản và khôi phục mật khẩu. Hạ tầng gồm Frontend, Backend, AI Service, cơ sở dữ liệu và quy trình CI/CD trên AWS.

Về lâu dài, hệ thống có thể mở rộng dữ liệu sang các khu vực khác, phát triển chức năng cá nhân hóa và quản lý lịch sử chuyến đi.

## 2.4. Kiến trúc giải pháp trên AWS

Hệ thống sử dụng VPC ba tầng (Public, Private App và Private DB), gồm sáu subnet trên hai Availability Zones tại Singapore (ap-southeast-1).

![Kiến trúc AWS của CoupleLife AI](./image/couplelife-aws-architecture.png)

| Lớp kiến trúc | Dịch vụ và vai trò |
|---|---|
| Phân phối nội dung và bảo mật | CloudFront phục vụ giao diện qua HTTPS, AWS WAF bảo vệ lớp biên và S3 private lưu nội dung tĩnh, truy cập qua OAC. Website sử dụng tên miền mặc định của CloudFront. |
| Ứng dụng và cân bằng tải | CloudFront chuyển yêu cầu API qua HTTP đến ALB. ALB phân phối tải đến hai EC2 thuộc Auto Scaling Group. Mỗi EC2 chạy Backend FastAPI và AI Service FastAPI trong các Docker container, giao tiếp qua mạng nội bộ. |
| Mạng và dữ liệu | VPC, Internet Gateway, hai NAT Gateway và S3 Gateway Endpoint quản lý kết nối. Hai Backend truy cập cùng một endpoint RDS PostgreSQL Multi-AZ; standby phục vụ đồng bộ và failover. |
| Triển khai và quản lý truy cập | GitHub Actions sử dụng IAM OIDC để kiểm thử, đẩy image lên ECR, đồng bộ S3, làm mới cache CloudFront, chạy Alembic migration và rolling deployment qua Systems Manager. Secrets Manager quản lý thông tin xác thực; health check và rollback hỗ trợ cập nhật an toàn. |
| AI và dịch vụ bên ngoài | Dữ liệu địa điểm từ OpenStreetMap và nguồn nội bộ; OSRM phục vụ định tuyến, Groq API xử lý ngôn ngữ, Cloudflare Workers AI (BGE-M3) tạo embedding và Gmail SMTP gửi email OTP. |
| Giám sát và chi phí | CloudWatch theo dõi hệ thống, SNS gửi cảnh báo, CloudTrail Event History tra cứu hoạt động AWS API, AWS Budgets và Cost Explorer theo dõi chi phí. |

**AWS Well-Architected Framework**

| Trụ cột | Áp dụng trong thiết kế |
|---|---|
| Operational Excellence | CI/CD, CloudWatch, rolling deployment và rollback. |
| Security | Private Subnets, WAF, S3 OAC, IAM OIDC, Secrets Manager và HTTPS tại CloudFront. |
| Reliability | Hai AZ, ALB health checks, Auto Scaling Group và RDS Multi-AZ. |
| Performance Efficiency | CloudFront CDN, cân bằng tải và API AI bên ngoài. |
| Cost Optimization | AWS Budgets, Pricing Calculator, S3 Gateway Endpoint và dọn dẹp tài nguyên. |
| Sustainability | Sử dụng chung EC2 cho hai container, lựa chọn cấu hình theo nhu cầu và giải phóng tài nguyên không sử dụng. |


## 2.5. Kế hoạch và lộ trình thực hiện

Dự án được phát triển và kiểm thử tại môi trường local trước khi triển khai lên AWS. Các giai đoạn được thực hiện theo trình tự sau:

| Giai đoạn | Nội dung thực hiện |
|---|---|
| Phase 1 – Backend Safety & Configuration | Tách biệt cơ sở dữ liệu kiểm thử, chuẩn hóa SECRET_KEY và cấu hình AI Provider. |
| Phase 2 – Routing & Application Integration | Kiểm tra dữ liệu POI và Google Maps, xử lý tính toàn vẹn dữ liệu, cải thiện liên kết điều hướng, chuẩn hóa tọa độ A/B và tích hợp Routing API với Frontend. |
| Task 2.8 – Route-Based Itinerary Planning | Tích hợp Routing Engine, khám phá và xếp hạng POI dọc tuyến đường, quản lý điểm dừng, định tuyến nhiều điểm, kiểm tra thời gian và ngân sách, tinh chỉnh lịch trình bằng AI. |
| Phase 3 – Route-Based POI Discovery Foundation | Hoàn thiện khám phá POI theo tuyến đường, lọc danh mục, loại bỏ trùng lặp và kiểm tra Top 50 POI. Đồng bộ bản đồ, kết quả tìm kiếm và điểm dừng; xử lý thay đổi điểm A/B, tính lại tuyến đường và ngăn yêu cầu cũ ghi đè kết quả mới. |
| Phase 4 – Google Places Identity Resolution | Khảo sát kiến trúc, xây dựng đặc tả, tích hợp định danh địa điểm phía server bằng Place ID và matching, sau đó kiểm thử. |
| Phase 5 – Hybrid POI Intelligence & Ranking | Chuẩn hóa danh mục, đánh giá mức độ phù hợp với mục đích chuyến đi, kiểm tra giờ hoạt động và ngân sách, kiểm thử hồi quy luồng xếp hạng và lập lịch trình. |
| Phase 6 – Itinerary Optimization | Sắp xếp điểm dừng bằng kéo thả hoặc bàn phím; áp dụng Two-Opt và thứ tự theo tuyến đường, giữ nguyên A/B; định tuyến nhiều điểm, phát hiện xung đột, cho phép chấp nhận hoặc từ chối đề xuất và đồng bộ lịch trình với bản đồ, kiểm soát phiên bản thay đổi. |
| Kiểm thử và bảo mật | Kiểm thử tổng thể, lỗi đầu vào, lỗi provider và build; hoàn thiện cấu hình production, quản lý secrets, log, xác thực JWT/session, PostgreSQL và Alembic migration. |
| Triển khai AWS và nghiệm thu | Đóng gói Docker, thiết lập VPC, EC2, RDS và các dịch vụ hỗ trợ; hoàn thiện CI/CD, email OTP, kiểm tra hoạt động thực tế và giám sát ngân sách. |
| Vận hành và kết thúc | Duy trì hệ thống trong 14 ngày, theo dõi tình trạng ứng dụng và chi phí, sao lưu dữ liệu cần thiết và dọn dẹp tài nguyên. |

**Công nghệ sử dụng:** React, Vite, TypeScript (Frontend); Python, FastAPI, Pydantic, REST API (Backend và AI Service); PostgreSQL, Alembic (dữ liệu); OpenStreetMap, Overpass API, OSRM, GeoJSON và Google Places Identity Resolution trong quá trình phát triển dữ liệu, định tuyến; Groq API, Cloudflare Workers AI và Gmail SMTP; Docker, AWS và GitHub Actions (triển khai).

## 2.6. Dự toán ngân sách và chi phí
![](./image/caculate.png)

Chi phí được ước tính bằng AWS Pricing Calculator tại Region Singapore với hai EC2 `t3.small` (20 GiB gp3 mỗi máy), RDS PostgreSQL `db.t3.micro` Multi-AZ (20 GiB gp3), hai NAT Gateway và một ALB. Dự toán sử dụng 730 giờ hoạt động mỗi tháng.

| Dịch vụ | Chi phí dự kiến (USD/tháng) |
|---|---:|
| VPC, NAT Gateway và public IPv4 | 101,32 |
| Amazon RDS PostgreSQL | 46,40 |
| Amazon EC2 và EBS | 42,38 |
| Application Load Balancer | 24,24 |
| AWS WAF | 7,60 |
| AWS Secrets Manager | 1,70 |
| Amazon ECR | 0,10 |
| Amazon S3 | 0,03 |
| Amazon SNS | 0,00 |
| Amazon CloudFront | 0,00 |
| **Tổng cộng** | **223,77** |

| Kế hoạch ngân sách | Chi phí (USD) |
|---|---:|
| Dự toán 14 ngày (336 giờ) | 103,00 |
| Ngân sách nội bộ | 120,00 |
| Dự phòng | 17,00 |

[Dự toán CoupleLife AI trên AWS Pricing Calculator](https://calculator.aws/#/estimate?id=01ec0aee30504f4a008d08d0db765ffb13d06485)

Nguồn kinh phí dự kiến là AWS Promotional Credits với hạn mức 200 USD, tùy điều kiện tài khoản. Chi phí trên được tính trước credits và thuế, dựa trên cấu hình và lưu lượng giả định; chi phí thực tế phụ thuộc vào mức sử dụng.

**Phương án tối ưu chi phí:** Cache nội dung tĩnh qua CloudFront, giảm lưu lượng NAT bằng S3 Gateway Endpoint, sử dụng chung EC2 cho Backend và AI Service, sử dụng API AI trong hạn mức miễn phí. Duy trì hai NAT Gateway và RDS Multi-AZ để bảo đảm thiết kế dự phòng. Theo dõi Bills, Cost Explorer và Credits, đặt cảnh báo AWS Budgets ở 50%, 80% và 100%, sau đó dọn dẹp tài nguyên đúng hạn.

## 2.7. Đánh giá rủi ro và phương án giảm thiểu

| Rủi ro | Mức ảnh hưởng | Phương án giảm thiểu |
|---|---|---|
| Dữ liệu POI thiếu, sai hoặc trùng lặp | Cao | Chuẩn hóa, lọc trùng, kiểm tra và đối chiếu dữ liệu địa điểm. |
| API định tuyến hoặc AI gặp lỗi, vượt quota | Cao | Giới hạn request và timeout, kiểm soát dữ liệu đầu ra, sử dụng fallback đối với chức năng có hỗ trợ và thông báo khi dịch vụ không khả dụng. |
| Lịch trình vượt ngân sách hoặc xung đột thời gian | Trung bình | Kiểm tra ràng buộc và giờ hoạt động trước khi áp dụng đề xuất. |
| Rò rỉ thông tin xác thực, truy cập trái phép hoặc kết nối origin qua HTTP | Cao | Sử dụng IAM, Secrets Manager, Private Subnets và xác thực Backend; giới hạn truy cập origin và xem xét HTTPS cho CloudFront đến ALB khi mở rộng. |
| Máy chủ hoặc cơ sở dữ liệu gặp sự cố | Cao | Triển khai hai AZ, ALB health checks, ASG, RDS Multi-AZ và backup; sử dụng failover hoặc khôi phục dữ liệu khi cần. |
| Lỗi triển khai hoặc migration | Cao | Kiểm thử, kiểm tra tương thích schema, rolling deployment và rollback image phù hợp. |
| Cảnh báo không đến người nhận | Trung bình | Xác nhận SNS email subscription và kiểm tra khả năng nhận cảnh báo. |
| Vượt ngân sách AWS | Cao | Theo dõi chi phí hằng ngày, cảnh báo ngân sách, sao lưu và dọn dẹp tài nguyên đúng hạn. |

**Kết quả kỳ vọng:** Hoàn thiện ứng dụng hỗ trợ khám phá địa điểm và lập lịch trình dựa trên dữ liệu thực tế; vận hành trên hạ tầng AWS Multi-AZ với CI/CD, giám sát và quản lý chi phí. Kiến trúc phân tách giao diện, Backend và AI Service tạo điều kiện bảo trì và mở rộng các chức năng cá nhân hóa trong tương lai.
