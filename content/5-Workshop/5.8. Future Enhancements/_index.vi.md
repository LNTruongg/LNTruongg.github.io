
---
title: "Định hướng phát triển"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

CoupleLife AI hướng đến việc mở rộng các tính năng hỗ trợ lập kế hoạch hẹn hò, nâng cao chất lượng đề xuất địa điểm và tối ưu hạ tầng AWS để đáp ứng nhu cầu sử dụng lâu dài.

### 5.8.1. Mở rộng tính năng người dùng

- **Nhắc lịch hẹn:** Tích hợp thông báo qua email hoặc thiết bị di động trước thời gian diễn ra các hoạt động đã lên kế hoạch.
- **Điều chỉnh lịch trình linh hoạt:** Đề xuất AI tự động thay đổi địa điểm và thời gian dựa trên điều kiện thời tiết, giao thông và giờ hoạt động thực tế.
- **Mở rộng khu vực:** Bổ sung dữ liệu địa điểm tại Hà Nội, Đà Nẵng và các thành phố khác ngoài TP. Hồ Chí Minh.

### 5.8.2. Cải tiến AI và dữ liệu

- **Nâng cao chất lượng đề xuất:** Cải tiến phương pháp xếp hạng kết hợp tìm kiếm ngữ nghĩa, sở thích người dùng, khoảng cách và ngân sách.
- **Tối ưu thuật toán lập lịch trình:** Nghiên cứu các phương pháp tối ưu tuyến đường có nhiều ràng buộc hơn không chỉ về thời gian, chi phí và số lượng điểm dừng.
- **Đánh giá chất lượng AI:** Xây dựng bộ dữ liệu kiểm thử để đo độ phù hợp của kết quả đề xuất, độ chính xác và thời gian phản hồi.
- **Đánh giá Amazon Bedrock:** Nghiên cứu khả năng tích hợp các mô hình AI trên AWS nhằm đa dạng hóa nhà cung cấp và nâng cao khả năng quản lý hệ thống.

### 5.8.3. Nâng cấp hạ tầng AWS

- **Tên miền riêng và bảo mật:** Sử dụng Amazon Route 53 và AWS Certificate Manager để cấu hình tên miền riêng
- **Xử lý tác vụ bất đồng bộ:** Sử dụng Amazon SQS cho các tác vụ tạo lịch trình phức tạp, cập nhật dữ liệu và gửi thông báo nhằm giảm tải cho Backend.
- **Nghiên cứu Amazon ECS Fargate:** Đánh giá phương án chuyển đổi từ EC2 sang dịch vụ container được quản lý để đơn giản hóa quá trình vận hành và mở rộng.
- **Tối ưu hiệu suất Backend:** Nghiên cứu Amazon ElastiCache để lưu đệm kết quả tìm kiếm địa điểm và dữ liệu thường xuyên được truy cập.
- **Nâng cao bảo mật hệ thống:** Tăng cường quy tắc AWS WAF, giới hạn tần suất gửi request và kiểm soát các truy cập bất thường.
- **Tối ưu chi phí dài hạn:** Đánh giá mức sử dụng thực tế, điều chỉnh cấu hình tài nguyên và lựa chọn phương án triển khai phù hợp với quy mô người dùng.
