---
title: "1. Giới thiệu chi tiết"
weight: 1
chapter: false
pre: "<b>1. </b>"
---
## Giới thiệu chi tiết

Workshop này hướng dẫn bạn xây dựng một nền tảng đào tạo DevOps trên AWS bằng các công cụ giao diện tích hợp, không cần file cấu hình bên ngoài. Bạn sẽ:

- Tạo một EC2 instance chạy Jenkins để thực hành pipeline.
- Sử dụng S3 để lưu trữ tài liệu đào tạo (PDF, video).
- Dùng DynamoDB để theo dõi tiến độ người dùng.
- Tìm hiểu cách tối ưu chi phí bằng cách dọn dẹp tài nguyên.

**Kiến trúc**:

- EC2 instance chạy Jenkins (môi trường thực hành).
- S3 bucket lưu trữ nội dung.
- DynamoDB table theo dõi tiến độ.
- Tất cả được tạo qua AWS Console.

Tiếp tục với [Chuẩn bị Môi trường](/2-chuanbi/)
