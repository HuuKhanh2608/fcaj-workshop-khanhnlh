---
title: "Worklog Tuần 7"
date: 2026-11-05
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

### Mục tiêu tuần 7:

* Mã hóa dữ liệu bằng AWS KMS và lưu vết truy cập với AWS CloudTrail.
* Cấp thông tin xác thực tạm thời cho ứng dụng qua IAM role.
* Hiểu các dịch vụ cơ sở dữ liệu của AWS và chạy ứng dụng trên Amazon RDS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành (Lab33):** <br>&emsp; + Chuẩn bị IAM policy, role, group và user cho bài lab <br>&emsp; + Tạo KMS key và tải dữ liệu lên S3 được mã hóa bằng key đó <br>&emsp; + Ghi lại hoạt động API bằng CloudTrail và truy vấn log bằng Athena <br>&emsp; + Kiểm tra ai đọc được object đã mã hóa khi chia sẻ <br>- **Workshop nhóm (SEAL):** <br>&emsp; + Đề xuất Backend 1 (issue #6) đã được review và issue được đóng <br>&emsp; + Nhận issue #13 cho tuần thứ hai của dự án: cùng BE2 xây dựng tầng dữ liệu trên RDS và S3, làm API tạo AI job và xem trạng thái, kết quả của job, đồng thời làm Scrum Master của nhóm trong tuần | 26/10/2026 | 26/10/2026 | <https://000033.awsfcaj.com/2-create-role-user/2.1-create-role/> <br> <https://000033.awsfcaj.com/3-create-kms/> <br> <https://000033.awsfcaj.com/4-create-s3/4.2-upload-data/> <br> <https://000033.awsfcaj.com/5-create-cloudtrail/5.1-create-cloudtrail/> <br> <https://000033.awsfcaj.com/5-create-cloudtrail/5.4-test-athena/> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/13> |
| 3 | - **Thực hành (Lab48):** <br>&emsp; + Truy cập S3 từ EC2 bằng access key lưu trên máy chủ <br>&emsp; + Thay access key bằng IAM role gắn vào instance <br>- Ôn tập Module 05 và tài liệu đọc thêm (05-08) | 27/10/2026 | 27/10/2026 | <https://000048.awsfcaj.com/2-accesskey/2.2-useaccesskey/> <br> <https://000048.awsfcaj.com/3-iamroleec2/3.1-createrole/> <br> <https://000048.awsfcaj.com/3-iamroleec2/3.2-useiamrole/> <br> <https://www.youtube.com/watch?v=0SdpD2GPYz4> |
| 4 | - Học nền tảng cơ sở dữ liệu trong Module 06-01: mô hình quan hệ và phi quan hệ, OLTP và OLAP, chỉ mục <br>- Học Amazon RDS và Amazon Aurora trong Module 06-02: triển khai Multi-AZ, read replica và sao lưu tự động <br>- **Workshop nhóm (SEAL) – tầng dữ liệu backend và AI job (issue #13):** <br>&emsp; + Thêm migration Flyway V1–V3: V1 tạo 31 bảng hiện có, V2 thêm 3 bảng cho AI job, V3 thêm cột row_version để dùng optimistic locking <br>&emsp; + Thêm storage adapter để file được lưu trên ổ đĩa local khi phát triển và trên S3 khi chạy trên AWS <br>&emsp; + Lưu AI job bền vững trong cơ sở dữ liệu, kèm worker MOCK để kiểm thử luồng job ở local <br>&emsp; + Thêm kiểm tra quyền truy cập theo vai trò của từng người dùng, yêu cầu tạo tài khoản admin một cách tường minh và thêm bộ khởi tạo cho cơ sở dữ liệu MySQL 8.4 trống <br>&emsp; + Kiểm thử: 613 unit test, 36 trường hợp lab MySQL và 8 test thứ tự triển khai <br>&emsp; + Viết tài liệu bàn giao cho BE2, người chuẩn bị triển khai lên AWS | 28/10/2026 | 28/10/2026 | <https://www.youtube.com/watch?v=OOD2RwWuLRw> <br> <https://www.youtube.com/watch?v=qbrobQZrokY> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/bab44e5> <br> <https://documentation.red-gate.com/fd/migrations-271585107.html> |
| 5 | - Học Amazon Redshift và Amazon ElastiCache trong Module 06-03 <br>- **Thực hành (Lab05):** <br>&emsp; + Chuẩn bị VPC, security group và DB subnet group <br>&emsp; + Tạo RDS instance và kết nối ứng dụng mẫu chạy trên EC2 <br>&emsp; + Tạo snapshot và khôi phục cơ sở dữ liệu từ snapshot đó | 29/10/2026 | 29/10/2026 | <https://www.youtube.com/watch?v=UvdiRW34aNI> <br> <https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/> <br> <https://000005.awsfcaj.com/3-create-rds/> <br> <https://000005.awsfcaj.com/5-deploy-app/> <br> <https://000005.awsfcaj.com/6-backup/> |
| 6 | - **Thực hành (Lab43 – phần 1):** <br>&emsp; + Chuẩn bị môi trường migration và kết nối cơ sở dữ liệu nguồn <br>&emsp; + Cấu hình cơ sở dữ liệu nguồn cho việc migration <br>&emsp; + Chuyển đổi schema nguồn bằng AWS Schema Conversion Tool và xem lại các mục cần chỉnh tay | 30/10/2026 | 30/10/2026 | <https://000043.awsfcaj.com/> <br> <https://www.youtube.com/watch?v=cxwAOP1379s> <br> <https://www.youtube.com/watch?v=cXbuxFVL6mU> <br> <https://www.youtube.com/watch?v=bTWkX3xHN4s> <br> <https://www.youtube.com/watch?v=s-6mXTFXwG8> |

### Kết quả đạt được tuần 7:

* Hiểu được các kiến thức sau:
  * AWS KMS: customer managed key được kiểm soát bằng key policy và S3 có thể mã hóa object bằng key đó (SSE-KMS)
  * CloudTrail ghi lại lời gọi API vào bucket S3 và Athena truy vấn được các log đó bằng SQL
  * IAM role gắn vào EC2 cung cấp thông tin xác thực tạm thời qua instance profile, không cần lưu key trên máy chủ
  * RDS Multi-AZ duy trì một bản standby đồng bộ để failover, còn read replica sao chép bất đồng bộ để mở rộng khả năng đọc
  * Redshift là kho dữ liệu dạng cột cho phân tích, ElastiCache cung cấp bộ nhớ đệm in-memory với Valkey, Redis OSS hoặc Memcached

* Mã hóa dữ liệu S3 bằng KMS key của mình và lần vết truy cập qua log CloudTrail trên Athena.

* Triển khai ứng dụng trên EC2 dùng RDS và khôi phục cơ sở dữ liệu từ snapshot.

* Chuyển đổi schema cơ sở dữ liệu bằng AWS Schema Conversion Tool.

* Xây dựng tầng dữ liệu backend của SEAL: migration Flyway V1–V3, storage adapter cho S3 và AI job bền vững, kiểm thử với 613 unit test, rồi bàn giao thông tin triển khai AWS cho BE2 (commit bab44e5).

* Làm Scrum Master cho tuần thứ hai của dự án (issue #13).

* Rút ra các bài học về bảo mật và chi phí:
  * Không bao giờ lưu access key trên máy chủ; IAM role là lựa chọn an toàn mặc định
  * Cơ sở dữ liệu nên nằm trong subnet private, với security group chỉ nhận lưu lượng từ ứng dụng
  * RDS instance, snapshot và KMS key đều phát sinh chi phí liên tục, và KMS key khi xóa phải chờ 7–30 ngày
