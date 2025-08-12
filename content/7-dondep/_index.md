---
title: "7. Dọn dẹp Tài nguyên"
weight: 7
chapter: false
pre: "<b>7. </b>"
---
## Dọn dẹp Tài nguyên

Xóa tài nguyên để tránh chi phí.

1. **Xóa EC2 instance**:

   - Trong EC2 Console, chọn instance `DevOpsTrainingJenkins`.
   - Chọn **Instance state** > **Terminate instance**.
     ![19](/images/19.png)
2. **Xóa S3 bucket**:

   - Trong S3 Console, chọn bucket `devops-training-content-[your-unique-id]`.
   - Nhấn **Empty** (xóa hết nội dung) > **Delete**.
     ![20](/images/20.png)

     ![21](/images/21.png)
3. **Xóa DynamoDB table**:

   - Trong DynamoDB Console, chọn table `DevOpsProgress`.
   - Nhấn **Delete** > xác nhận.

Tiếp tục với [Lưu ý và Hướng dẫn](/8-luuy/)
