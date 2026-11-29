
---
title: "Worklog Tuần 2"
date: 2026-09-22
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

- Tìm hiểu sâu hơn về Amazon EC2, các mô hình tính giá và dịch vụ lưu trữ Amazon EBS.
- Thực hành quản lý dung lượng ổ đĩa trên một EC2 Windows Server.
- Hiểu cách quản lý các tài nguyên AWS.
- Cài đặt và làm quen với AWS CLI để tương tác với các dịch vụ AWS thông qua dòng lệnh.
- Tìm hiểu Amazon S3 và thực hành các thao tác lưu trữ dữ liệu cơ bản.

### Công việc đã thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Thứ Ba | Đến văn phòng AWS, tìm hiểu môi trường làm việc và gặp gỡ các mentor cùng những thành viên khác trong lớp. | 2026-09-22 | 2026-09-22 | AWS Office |
| Thứ Tư | Tìm hiểu cách tính giá EC2, các trường hợp sử dụng và những loại EBS volume phổ biến. Thực hành gắn thêm một EBS volume vào EC2 Windows Server, khởi tạo và gắn ổ đĩa, tạo các file văn bản và thay đổi dung lượng volume thông qua AWS Management Console. | 2026-09-23 | 2026-09-23 | [AWS EC2 Tutorial](https://www.youtube.com/watch?v=ILQeF7Z-Sis) |
| Thứ Năm | Kiểm tra và chấm dứt các EC2 instance đã tạo trong quá trình thực hành nhằm tránh phát sinh thêm chi phí. Tìm hiểu thêm về cách quản lý tài nguyên AWS. | 2026-09-24 | 2026-09-24 | [AWS Roadmap](https://roadmap.sh/aws), [AWS Study Group](https://cloudjourney.awsstudygroup.com/) |
| Thứ Sáu | Cài đặt AWS CLI trên máy tính cá nhân, kiểm tra phiên bản và tìm hiểu cách cấu hình AWS CLI bằng access key. Đọc tài liệu giới thiệu về Amazon S3. | 2026-09-25 | 2026-09-25 | [AWS CLI Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |
| Thứ Bảy | Tìm hiểu khái niệm, tính năng và các trường hợp sử dụng Amazon S3. Thực hành tạo S3 bucket và thư mục, tải file lên, tải file xuống và xóa file. | 2026-09-26 | 2026-09-26 | [AWS Roadmap](https://roadmap.sh/aws), [AWS Study Group](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được trong tuần 2

#### Kiến thức đã học

- Các mô hình tính giá và trường hợp sử dụng Amazon EC2.
- Các loại Amazon EBS volume và cách quản lý dung lượng lưu trữ.
- Quản lý vòng đời EC2 instance và kiểm soát chi phí AWS.
- Cài đặt và cấu hình AWS CLI cơ bản.
- Các khái niệm về Amazon S3, bao gồm bucket, object và những thao tác lưu trữ dữ liệu cơ bản.

#### Thực hành Amazon EC2 và EBS

- Tìm hiểu các mô hình tính giá EC2 và những loại EBS volume phổ biến.
- Gắn thêm một EBS volume vào EC2 Windows Server.
- Khởi tạo và gắn ổ đĩa mới trên Windows Server.
- Tạo và quản lý các file văn bản trên ổ đĩa.
- Thực hành thay đổi dung lượng EBS volume thông qua AWS Management Console.
- Tìm hiểu cách mở rộng dung lượng lưu trữ khi máy chủ gần hết không gian ổ đĩa mà không cần tạo lại EC2 instance.

#### Quản lý tài nguyên và chi phí AWS

- Ghi nhận chi phí phát sinh khoảng **3,20 USD** trong quá trình thực hành EC2.
- Chấm dứt các EC2 instance không còn sử dụng.
- Nhận thấy tầm quan trọng của việc thường xuyên kiểm tra tài nguyên AWS và theo dõi chi phí.

#### Cài đặt và tìm hiểu AWS CLI

- Cài đặt AWS CLI trên máy tính cá nhân.
- Tìm hiểu cách kiểm tra phiên bản AWS CLI đã cài đặt.
- Tìm hiểu cách sử dụng access key để cấu hình thông tin xác thực cho AWS CLI.

#### Thực hành Amazon S3

- Hiểu rằng Amazon S3 là dịch vụ lưu trữ đối tượng (Object Storage) do AWS cung cấp.
- Tạo một S3 bucket.
- Tạo thư mục và tải file lên S3.
- Tải file từ S3 về máy tính cá nhân.
- Xóa các file được lưu trữ trên S3.
- Tìm hiểu những trường hợp sử dụng Amazon S3 để lưu trữ các loại dữ liệu khác nhau.

#### Những khó khăn gặp phải

- EC2 Windows Server phản hồi tương đối chậm, khiến quá trình thực hành gặp một số khó khăn.
- Việc tải nhiều file lên S3 cùng lúc mất khá nhiều thời gian, vì vậy phần lớn các file được tải lên riêng lẻ.
- Quá trình thực hành EC2 phát sinh chi phí, giúp tôi nhận ra cần thường xuyên kiểm tra tài nguyên và theo dõi chi phí AWS.
