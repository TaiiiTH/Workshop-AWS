---
title: "2. Chuẩn bị Môi trường"
weight: 2
chapter: false
pre: "<b>2. </b>"
---
## Chuẩn bị Môi trường

Đảm bảo bạn có tài khoản AWS với quyền admin để thực hiện workshop.

1. Đăng nhập AWS Management Console tại https://console.aws.amazon.com/.

   - Tìm "IAM" trong thanh tìm kiếm và chọn dịch vụ.
     ![1](/images/iam.png)
2. Trong IAM, chọn "Roles" > "Create role".

   - Chọn **Trusted entity type**: AWS service.
   - Chọn **Use case**: EC2.
   - Nhấn **Next**.
     ![2](/images/2.1.png)

     ![3](/images/2.2.png)
3. Tìm và chọn chính sách **AdministratorAccess**.

   - Đặt tên role: `DevOpsTrainingRole`.
   - Nhấn **Create role**.
     ![4](/images/2.3.png)
     ![5](/images/2.4.png)

Tiếp tục với [Triển khai EC2 với Jenkins](/3-trienkhai/)
