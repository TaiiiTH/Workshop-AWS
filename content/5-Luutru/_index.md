---
title: "5. Lưu trữ Nội dung trên S3"
weight: 5
chapter: false
pre: "<b>5. </b>"
---
## Lưu trữ Nội dung trên S3

Tạo S3 bucket để lưu tài liệu đào tạo.

1. Tìm "S3" trong AWS Console, chọn **Create bucket**.

   - **Bucket name**: `devops-training-content-[your-unique-id]` (thay `[your-unique-id]` bằng một chuỗi duy nhất, ví dụ: `user123`).
   - **Region**: Chọn vùng gần nhất (ví dụ: `us-east-1`).
   - **Object Ownership**: ACLs enabled.
   - Nhấn **Create bucket**.
     ![9](/images/9.png)

     ![10](/images/10.png)
2. Upload tài liệu:

   - Mở bucket vừa tạo, nhấn **Upload**.
   - Chọn file PDF hoặc video đào tạo, nhấn **Upload**.
     ![11](/images/11.png)

     ![12](/images/12.png)

Tiếp tục với [Theo dõi Tiến độ với DynamoDB](/6-theodoi/)
