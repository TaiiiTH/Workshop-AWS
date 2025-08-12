---
title: "3. Triển khai EC2 với Jenkins"
weight: 3
chapter: false
pre: "<b>3. </b>"
---
## Triển khai EC2 với Jenkins

Tạo một EC2 instance chạy Jenkins trực tiếp trên AWS Console.

1. Tìm "EC2" trong AWS Console, chọn "Instances" > "Launch instances".
   ![6](/images/6.png)
2. Cấu hình instance:

   - **Name**: `DevOpsTrainingJenkins`.
   - **AMI**: Chọn "Amazon Linux ".
   - **Instance type**: `t2.micro` (miễn phí).
   - **Key pair**: Tạo mới hoặc chọn key pair hiện có. (lưu file .pem nếu tạo mới).
   - **Network settings**: Cho phép HTTP (port 80) và TCP tùy chỉnh (port 8080) trong Security Group.
   - **IAM Role**: Chọn `DevOpsTrainingRole`.
     ![7](/images/7.png)

     ![7.2](/images/7.2.png)
     ![7.3](/images/7.3.png)
3. Nhấn **Launch instance** và chờ instance chạy.
   ![8](/images/8.png)
4. Cài đặt Jenkins:

   - Kết nối vào instance qua SSH (dùng key pair).
   - Chạy lệnh:
     ```bash
     sudo dnf update -y
     sudo dnf install java-11-amazon-corretto -y
     sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
     sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
     sudo dnf install jenkins -y
     sudo systemctl start jenkins
     sudo systemctl enable jenkins
     ```

Lấy mật khẩu ban đầu:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```


Tiếp tục với [Truy cập Jenkins và Thực hành](/4-truycap/)
