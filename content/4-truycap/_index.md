---
title: "4. Truy cập Jenkins và Thực hành"
weight: 4
chapter: false
pre: "<b>4. </b>"
---
## Truy cập Jenkins và Thực hành

Truy cập Jenkins để tạo pipeline thực hành.

1. Trong EC2 Console, chọn instance `DevOpsTrainingJenkins`, sao chép **Public IPv4 DNS**.
2. Mở trình duyệt, truy cập `http://[Public-DNS]:8080`.

   - Nhập mật khẩu ban đầu từ bước trước.
   - Cài đặt plugin đề xuất và tạo tài khoản admin.
3. Tạo pipeline mẫu:

   - Chọn **New Item** > **Pipeline**.
   - Đặt tên: `DevOpsSamplePipeline`.
   - Dán script pipeline cơ bản:
     ```groovy
     pipeline {
         agent any
         stages {
             stage('Hello') {
                 steps {
                     echo 'Hello, DevOps Training!'
                 }
             }
         }
     }
     ```
   - Nhấn Save và Build Now.

Tiếp tục với [Lưu trữ Nội dung trên S3](/5-luutru/)
