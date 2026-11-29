---
title: "Worklog Tuần 6"
date: 2026-11-05
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

### Mục tiêu tuần 6:

* Hiểu ranh giới giữa trách nhiệm bảo mật của AWS và của người dùng.
* Áp dụng least privilege bằng IAM policy, condition và permission boundary.
* Dùng tag và Lambda để tổ chức tài nguyên và tự động hóa tác vụ lặp lại.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học Shared Responsibility Model (Module 05-01) <br>- Học sâu về AWS IAM (Module 05-02): <br>&emsp; + User, group, role và các policy gắn với chúng <br>&emsp; + Cách một request được đánh giá, bao gồm tác động của explicit deny <br>- **Workshop nhóm (SEAL):** nhận task Backend 1 cho tuần đầu của dự án (issue #6): đề xuất cơ sở dữ liệu, cách lưu file và quyền truy cập cho SEAL Hackathon Management System | 19/10/2026 | 19/10/2026 | <https://www.youtube.com/watch?v=tsobAlSg19g> <br> <https://www.youtube.com/watch?v=N_vlJGAqZxo> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/6> |
| 3 | - Học các dịch vụ định danh và bảo mật trong Module 05-03 → 05-07: <br>&emsp; + Amazon Cognito cho người dùng ứng dụng và AWS Organizations để quản lý nhiều tài khoản <br>&emsp; + IAM Identity Center cho đăng nhập một lần và AWS KMS để quản lý khóa mã hóa <br>- **Thực hành (Lab18):** bật Security Hub và xem điểm số, các phát hiện theo từng bộ tiêu chuẩn bảo mật | 20/10/2026 | 20/10/2026 | <https://www.youtube.com/watch?v=pZ2fgEFK3Vs> <br> <https://www.youtube.com/watch?v=5oQY8Rogz9Y> <br> <https://www.youtube.com/watch?v=NW1xrMkNMjU> <br> <https://www.youtube.com/watch?v=GMihNQojhZc> <br> <https://www.youtube.com/watch?v=clj2E0rNBEs> <br> <https://000018.awsfcaj.com/2-enable-sec-hub/> |
| 4 | - **Thực hành (Lab27):** gắn tag cho tài nguyên EC2 từ console và AWS CLI, sau đó gom vào Resource Group <br>- **Thực hành (Lab28):** <br>&emsp; + Viết IAM policy chỉ cho phép thao tác EC2 trên tài nguyên có tag đúng và trong Region được phép <br>&emsp; + Chuyển sang role bị giới hạn và xác nhận role được làm gì, không được làm gì <br>- **Workshop nhóm (SEAL) – đề xuất Backend 1 (issue #6):** <br>&emsp; + Khảo sát backend trên nhánh main (31 entity, 195 unit test) và phát hiện schema MySQL local còn thiếu bảng MentorSupportRequest và 3 cột của Notification, đồng thời vẫn còn bảng cũ AccountApproval <br>&emsp; + Đề xuất dùng Amazon RDS for MySQL cho dữ liệu quan hệ và một S3 bucket private để lưu file <br>&emsp; + Lập bảng cho từng loại dữ liệu, gồm nơi lưu và ai được đọc, ghi: avatar, đề bài của track (có phát hành và thu hồi), metadata của AI job, input snapshot và kết quả JSON <br>&emsp; + Xác định các trường tối thiểu của AI job: job ID, submission, người yêu cầu, snapshot URL repository, commit SHA, trạng thái (QUEUED, RUNNING, SUCCEEDED, FAILED, EXPIRED), các mốc thời gian, result key và thông tin lỗi <br>&emsp; + Chia phần việc backend thành các task B1–B5: cấu hình an toàn hơn (bỏ JWT secret dự phòng, chỉ bootstrap dữ liệu khi được bật), schema do Flyway quản lý và được kiểm tra khi khởi động, adapter lưu trữ S3, API cho AI job và tích hợp với BE2 qua SQS có dead-letter queue <br>&emsp; + Đăng bản đề xuất lên issue để cả nhóm review | 21/10/2026 | 21/10/2026 | <https://000027.awsfcaj.com/2-using-tags/2.1-using-tags-console/2.1.1-create-ec2-with-tag/> <br> <https://000027.awsfcaj.com/2-using-tags/2.2-using-tags-cli/> <br> <https://000027.awsfcaj.com/3-resource-group/> <br> <https://000028.awsfcaj.com/3-createiampolicy/> <br> <https://000028.awsfcaj.com/5-checkpolicy/5.2-checkiampolicy/5.2.3-ec2createtagsexisting/> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/6> <br> <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_MySQL.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html> |
| 5 | - **Thực hành (Lab22):** <br>&emsp; + Chuẩn bị VPC, security group và EC2 instance có gắn tag <br>&emsp; + Thiết lập Slack incoming webhook để nhận thông báo <br>&emsp; + Tạo IAM role và hai Lambda function dừng, khởi động instance theo tag <br>&emsp; + Kiểm tra trạng thái instance và tin nhắn Slack rồi dọn dẹp | 22/10/2026 | 22/10/2026 | <https://000022.awsfcaj.com/2-prerequiste/2.4-incomingwebhooksslack/> <br> <https://000022.awsfcaj.com/4-createroleforlambda/> <br> <https://000022.awsfcaj.com/5-createlambdafunction/5.1-createlambdafunction-stop/> <br> <https://000022.awsfcaj.com/5-createlambdafunction/5.2-createlambdafunction-start/> <br> <https://000022.awsfcaj.com/6-testingresults/> |
| 6 | - **Thực hành (Lab30):** giới hạn quyền tối đa của IAM user bằng permission boundary, kể cả khi policy của user cho phép nhiều hơn <br>- **Thực hành (Lab44):** <br>&emsp; + Tạo admin role và cho phép user chuyển sang role này <br>&emsp; + Thêm condition để role chỉ được dùng từ một địa chỉ IP nhất định và trong khung thời gian cho trước | 23/10/2026 | 23/10/2026 | <https://000030.awsfcaj.com/2-createpolicy/> <br> <https://000030.awsfcaj.com/4-checkuser/> <br> <https://000044.awsfcaj.com/4-configure-iam-role-with-condition/2-configure-switch-role/> <br> <https://000044.awsfcaj.com/4-configure-iam-role-with-condition/3-condition/3.1-ip/> <br> <https://000044.awsfcaj.com/4-configure-iam-role-with-condition/3-condition/3.2-timebase/> |

### Kết quả đạt được tuần 6:

* Hiểu được các kiến thức sau:
  * Shared Responsibility Model: AWS bảo vệ hạ tầng chạy dịch vụ, còn tôi chịu trách nhiệm về định danh, dữ liệu, rule mạng và hệ điều hành trên EC2
  * Cách IAM đánh giá policy: explicit deny luôn thắng, cần có explicit allow, mọi trường hợp còn lại bị từ chối ngầm định
  * Các condition key như aws:RequestedRegion, aws:ResourceTag, aws:SourceIp và aws:CurrentTime thu hẹp phạm vi áp dụng quyền
  * Permission boundary đặt mức quyền tối đa cho user hoặc role; quyền thực tế là phần giao với policy của chính nó
  * Organizations quản lý nhiều tài khoản, Identity Center cung cấp đăng nhập một lần, Cognito quản lý người dùng ứng dụng, Security Hub tổng hợp phát hiện theo các bộ tiêu chuẩn

* Viết IAM policy theo tag và Region, kiểm tra qua switch role.

* Áp dụng permission boundary và condition của role theo IP, thời gian.

* Tự động dừng, khởi động EC2 bằng Lambda và gửi kết quả về Slack.

* Đóng góp đề xuất Backend 1 cho SEAL (issue #6): RDS for MySQL cho dữ liệu quan hệ, S3 bucket private cho file, bảng quyền truy cập theo từng loại dữ liệu và danh sách task backend B1–B5; issue được đóng ngày 26/10/2026.

* Rút ra các bài học về bảo mật và chi phí:
  * Least privilege hiệu quả nhất khi áp dụng nhiều lớp: identity policy, boundary và condition
  * Gắn tag nhất quán giúp phân quyền, tự động hóa và theo dõi chi phí dễ dàng hơn nhiều
