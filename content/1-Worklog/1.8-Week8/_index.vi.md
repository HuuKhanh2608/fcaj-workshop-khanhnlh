---
title: "Worklog Tuần 8"
date: 2026-11-05
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

### Mục tiêu tuần 8:

* Di chuyển dữ liệu giữa các hệ quản trị cơ sở dữ liệu bằng AWS DMS.
* Mô hình hóa và truy vấn dữ liệu trên Amazon DynamoDB.
* Xây dựng một data lake nhỏ, từ thu thập dữ liệu đến dashboard.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành (Lab43 – phần 2):** <br>&emsp; + Tạo replication instance, endpoint nguồn, endpoint đích và migration task <br>&emsp; + Chạy migration bằng DMS Serverless, dịch vụ tự điều chỉnh năng lực xử lý <br>&emsp; + Theo dõi task qua metric, log CloudWatch và xử lý các tình huống lỗi mẫu <br>- **Workshop nhóm (SEAL):** issue #13 được đóng khi kết thúc tuần thứ hai của dự án | 02/11/2026 | 02/11/2026 | <https://000043.awsfcaj.com/> <br> <https://www.youtube.com/watch?v=4LoLN6D1UU8> <br> <https://www.youtube.com/watch?v=tWGwAz_Ewk4> <br> <https://www.youtube.com/watch?v=TDlc5bRh6H8> <br> <https://www.youtube.com/watch?v=MU8XHe3OoxQ> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/13> |
| 3 | - **Thực hành (Lab60 – Amazon DynamoDB):** <br>&emsp; + Tìm hiểu partition key, sort key và secondary index quyết định những truy vấn nào thực hiện được <br>&emsp; + Tạo table, ghi, đọc và truy vấn item trên console và CloudShell <br>&emsp; + Thực hiện lại các thao tác bằng Python với boto3 <br>- **Workshop nhóm (SEAL) – bản release candidate để triển khai:** <br>&emsp; + Đổi tên backend thành seal-api với package com.seal.hackathon và thêm regression test cho JWT session <br>&emsp; + Thêm script kiểm tra biến môi trường của container và các template triển khai, cùng một file Docker Compose để chạy trực tiếp sau ALB <br>&emsp; + Thêm source manifest và công cụ kiểm tra release để BE2 xác nhận đúng bản build được triển khai <br>&emsp; + Trả lời bằng văn bản sáu câu hỏi của BE2 trước khi triển khai <br>&emsp; + 624 test pass và 9 test được bỏ qua | 03/11/2026 | 03/11/2026 | <https://000060.awsfcaj.com/1-introduce/1.2-primarykey/> <br> <https://000060.awsfcaj.com/1-introduce/1.3-secondaryindexes/> <br> <https://000060.awsfcaj.com/1-introduce/1.6-readwritecapacitymode/> <br> <https://000060.awsfcaj.com/2-prerequiste/2.2-useawscloudshell/> <br> <https://000060.awsfcaj.com/3-gettingstartedwithawssdk/3.2-pythonandynamodb/> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3eda1fb> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/4049d10> |
| 4 | - **Thực hành (Lab39 – DynamoDB Immersion Day):** <br>&emsp; + So sánh Query và Scan trên cùng một tập dữ liệu <br>&emsp; + Thêm global secondary index để phục vụ cách truy cập mới <br>&emsp; + Bật point-in-time recovery và tạo on-demand backup <br>- **Workshop nhóm (SEAL) – PR #23 vào nhánh develop:** <br>&emsp; + Giải quyết 115 đường dẫn bị conflict (111 file bị di chuyển hoặc đổi tên và 4 conflict nội dung) và thống nhất dùng tên SEAL <br>&emsp; + Sửa 5 launcher test end-to-end trên Windows và thêm 5 regression test cho chúng <br>&emsp; + Thêm workflow GitHub Actions pr-validation.yml để kiểm tra mọi pull request vào develop: kiểm tra tích hợp, frontend, backend với service MySQL 8.4 và Python worker <br>&emsp; + Kiểm tra workflow bằng actionlint; kết quả: 624 backend test, 162 frontend test, Python 10/10, deployment gate 8/8 và dump parser 7/7 | 04/11/2026 | 04/11/2026 | <https://000039.awsfcaj.com/1-lhol/1.2/> <br> <https://000039.awsfcaj.com/1-lhol/1.3/> <br> <https://000039.awsfcaj.com/1-lhol/1.4/> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/23> <br> <https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows> |
| 5 | - **Thực hành (Lab35 – Data Lake):** <br>&emsp; + Đẩy dữ liệu mẫu vào S3 bằng Amazon Data Firehose <br>&emsp; + Chạy Glue Crawler để tạo Data Catalog <br>&emsp; + Truy vấn dữ liệu bằng Athena và vẽ biểu đồ trên QuickSight <br>- **Workshop nhóm (SEAL):** PR #23 được merge vào nhánh develop | 05/11/2026 | 05/11/2026 | <https://000035.awsfcaj.com/3-ingestandstore/3.2-createdeliverystream/> <br> <https://000035.awsfcaj.com/3-ingestandstore/3.3-generatesampledata/> <br> <https://000035.awsfcaj.com/4-createdatacatalog/4.1-creategluecrawler/> <br> <https://000035.awsfcaj.com/6-analyzeandvisualize/6.1-analyzedatawithathena/> <br> <https://000035.awsfcaj.com/6-analyzeandvisualize/6.2-visualizewithquicksight/> <br> <https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/23> |
| 6 | - **Thực hành (Lab40):** truy vấn dữ liệu chi phí và mức sử dụng bằng AWS Glue và Amazon Athena để xem chi phí tập trung ở đâu và tag phân bổ chi phí ra sao <br>- **Thực hành (Lab73):** xây dựng dashboard QuickSight gồm biểu đồ đường, KPI, biểu đồ tròn, sau đó thêm bộ lọc và thao tác tương tác | 06/11/2026 | 06/11/2026 | <https://000040.awsfcaj.com/3-costandusageanalysis/3.2-cost/> <br> <https://000040.awsfcaj.com/3-costandusageanalysis/3.3-taggingandcost/> <br> <https://000073.awsfcaj.com/2-first-dashboard/> <br> <https://000073.awsfcaj.com/4-add-interactivity/> |

### Kết quả đạt được tuần 8:

* Hiểu được các kiến thức sau:
  * AWS DMS: replication instance chạy task giữa endpoint nguồn và đích, gồm full load rồi đến change data capture liên tục
  * DynamoDB: partition key phân tán dữ liệu ra các partition, sort key sắp xếp item trong một partition, global secondary index bổ sung một cách truy cập mới
  * Capacity mode: on-demand cho lưu lượng khó dự đoán, provisioned cho lưu lượng ổn định; mặc định đọc theo eventual consistency
  * Luồng data lake: Firehose gom dữ liệu vào S3, Glue Crawler đăng ký bảng trong Data Catalog, Athena chạy SQL trực tiếp trên S3 và QuickSight trực quan hóa kết quả

* Di chuyển cơ sở dữ liệu bằng DMS và DMS Serverless, giám sát qua CloudWatch và task log.

* Tạo, truy vấn và sao lưu table DynamoDB từ console, CloudShell và boto3.

* Xây dựng pipeline thu thập → lập catalog → truy vấn → dashboard hoạt động.

* Chuẩn bị bản release candidate của backend SEAL cho BE2, kèm công cụ kiểm tra release và phần trả lời các câu hỏi trước khi triển khai.

* PR #23 được merge vào develop ngày 05/11/2026: giải quyết 115 conflict, sửa launcher test trên Windows và thêm workflow kiểm tra pull request trên GitHub Actions.

* Rút ra các bài học về bảo mật và chi phí:
  * Scan đọc toàn bộ table, nên thiết kế để dùng Query giúp giảm cả độ trễ lẫn chi phí
  * Athena tính phí theo lượng dữ liệu quét, còn replication instance của DMS và gói QuickSight cần được gỡ sau lab
