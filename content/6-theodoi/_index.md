---
title: "6. Theo dõi Tiến độ với DynamoDB"
weight: 6
chapter: false
pre: "<b>6. </b>"
---
## Theo dõi Tiến độ với DynamoDB

Tạo DynamoDB table để lưu tiến độ người dùng.

1. Tìm "DynamoDB" trong AWS Console, chọn **Create table**.

   - **Table name**: `DevOpsProgress`.
   - **Partition key**: `UserID` (String).
   - Nhấn **Create table**.
     ![13](/images/13.png)

     ![14](/images/14.png)

     ![15](/images/15.png)
2. Thêm item mẫu:

   - Mở table, chọn **Explore table items** > **Create item**.
   - Thêm:

     - `UserID`: `user1`.
     - `Progress`: `Completed Lab 1`.
   - Nhấn **Create item**.

     ![16](/images/16.png)

     ![17](/images/17.png)

     ![18](/images/18.png)

Tiếp tục với [Dọn dẹp Tài nguyên](/7-dondep/)
