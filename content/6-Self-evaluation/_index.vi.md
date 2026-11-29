---
title: "Tự đánh giá"
date: 2026-11-05
weight: 6
chapter: false
pre: "<b>6. </b>"
---

Tôi thực tập trong chương trình First Cloud AI Journey Workforce Bootcamp tại **Công ty TNHH Amazon Web Services Viet Nam**, lớp FCAJ - FPT - Season 4, từ **14/09/2026** đến **14/12/2026**. Trang này nhìn lại những việc tôi đã làm tính đến ngày 29/11/2026, một ngày trước hạn nộp worklog.

Tôi học ngành Kỹ thuật phần mềm và gần như chưa làm cloud thực tế trước khi vào chương trình. Phần lớn thời gian là tự học, nên điều đầu tiên tôi phải tập là tự lên kế hoạch cho từng tuần. Công việc của tôi gồm bốn phần:

* **Lab:** làm theo Module 01–06 và các lab phân tích dữ liệu sau đó, tổng cộng hơn 30 lab trên tài khoản AWS thật. Các lab trải qua VPC, EC2, S3, kết nối hybrid, IAM, KMS, RDS, DMS, DynamoDB, Glue, Athena và QuickSight. Từng ngày đều được ghi trong [Worklog]({{< relref "1-Worklog" >}}).
* **Blog:** đăng 3 blog kỹ thuật trên AWS Study Group: các khoản phí vẫn phát sinh sau khi "tắt" tài nguyên (13/11), IAM role trên EC2 và IMDSv2 (17/11), và Amazon RDS Multi-AZ hay read replica (23/11). Mỗi blog đều bắt nguồn từ một lab tôi đã làm.
* **Sự kiện:** tham dự 5 sự kiện, từ buổi kickoff Buildrathon ngày 26/09 đến AWSxFPTU Cloud Mastery 1 ngày 14/11, và viết bài tổng kết cho từng sự kiện.
* **Workshop nhóm:** làm Backend Developer trong dự án SEAL Hackathon Management System, do Nguyễn Huỳnh Minh Nhật làm trưởng nhóm.

### Phần việc của tôi trong workshop nhóm

* **Tuần 6–7 (issue #6):** viết đề xuất Backend 1. Đề xuất ghi rõ từng loại dữ liệu lưu ở đâu (RDS for MySQL hay S3 bucket private), ai được đọc, ghi, và một bản ghi AI job cần những trường gì. Tôi cũng chia phần việc backend thành năm task.
* **Tuần 7 (issue #13):** làm Scrum Master của nhóm trong tuần thứ hai của dự án. Tôi xây dựng tầng dữ liệu: migration Flyway V1–V3, storage adapter cho S3 và AI job lưu trong cơ sở dữ liệu, rồi viết tài liệu bàn giao cho bạn phụ trách triển khai lên AWS.
* **Tuần 8:** chuẩn bị bản release candidate và trả lời sáu câu hỏi của bạn đó trước khi triển khai. Pull request của tôi vào nhánh develop (PR #23) phải giải quyết 115 đường dẫn bị conflict sau khi dự án đổi tên. Tôi cũng thêm một workflow GitHub Actions chạy toàn bộ bộ test cho mỗi pull request.
* **Tuần 11:** cùng trưởng nhóm rà soát sơ đồ kiến trúc AWS v3 và code backend (PR #30), gỡ một luồng AI đồng bộ không còn hợp với thiết kế. Admin duyệt sơ đồ ngày 27/11/2026. Ngày 28/11, tôi viết lại README của dự án kèm các bước triển khai (PR #57).

Chi tiết và link nằm ở [tuần 6]({{< relref "1-Worklog/1.6-Week6" >}}), [tuần 7]({{< relref "1-Worklog/1.7-Week7" >}}), [tuần 8]({{< relref "1-Worklog/1.8-Week8" >}}) và [tuần 11]({{< relref "1-Worklog/1.11-Week11" >}}).

### Tự đánh giá theo tiêu chí

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, kỹ năng sử dụng công cụ, chất lượng công việc | ☐ | ✅ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu kiến thức mới, học hỏi nhanh | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Tự tìm hiểu, nhận nhiệm vụ mà không chờ chỉ dẫn | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành công việc đúng hạn, đảm bảo chất lượng | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ giờ giấc, nội quy, quy trình làm việc | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng nhận feedback và cải thiện bản thân | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Trình bày ý tưởng, báo cáo công việc rõ ràng | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo | ☐ | ✅ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Hiệu quả công việc, sáng kiến cải tiến, ghi nhận từ team | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung về toàn bộ quá trình thực tập | ✅ | ☐ | ☐ |

### Vì sao tôi chọn các mức này

1. **Kiến thức và kỹ năng chuyên môn – Khá.** Giờ tôi đã tự dựng và giải thích được một VPC có subnet public, private, IAM role và cơ sở dữ liệu RDS. Tôi cũng lập luận được vì sao SEAL dùng RDS thay vì DynamoDB. Nhưng phần lớn việc tôi làm trên AWS vẫn đi theo hướng dẫn lab hoặc một thiết kế đã có người rà soát. Tôi chưa vận hành hệ thống chịu tải thật hay xử lý một lần failover thật, nên tôi chưa tự xếp mức Tốt.
2. **Khả năng học hỏi – Tốt.** Tôi bắt đầu từ con số không về cloud và làm xong Module 01–06 cùng các lab phân tích dữ liệu trước tuần 9. Việc viết blog buộc tôi đọc thẳng tài liệu của AWS thay vì chỉ dừng ở các bước của lab.
3. **Chủ động – Tốt.** Tôi nhận task Backend 1 ngay trong tuần đầu của dự án. Trong PR #23, tôi thêm luôn một workflow kiểm tra mọi pull request vào develop. Cả ba chủ đề blog đều do tôi tự chọn dựa trên các lab đã làm.
4. **Tinh thần trách nhiệm – Tốt.** Việc lab và việc nhóm đều xong trong tuần đã lên kế hoạch. Trước khi bàn giao, tôi chạy test (613 unit test ngày 28/10, 624 test ngày 03/11) và ghi lại cách triển khai.
5. **Kỷ luật – Tốt.** Tôi ghi lại lab từng ngày và theo đúng định dạng báo cáo mà chương trình yêu cầu. Tôi cũng dọn tài nguyên AWS sau các lab, và đó cũng là nơi bắt đầu ý tưởng cho Blog 1.
6. **Tính cầu tiến – Tốt.** Khi admin góp ý về lựa chọn compute, nhóm giữ EC2 cho bản này và ghi ECS là bước tiếp theo. Tôi cũng sửa worklog và báo cáo nhiều lần sau khi đối chiếu với template chính thức.
7. **Giao tiếp – Khá.** Tài liệu bàn giao và đề xuất tôi viết khá đầy đủ, nhưng thường dài nên quyết định chính dễ bị lẫn. Tôi cần đưa kết luận lên đầu và viết báo cáo tiến độ ngắn hơn.
8. **Hợp tác nhóm – Tốt.** Tôi làm việc sát với bạn phụ trách triển khai AWS, trả lời câu hỏi của bạn bằng văn bản, và cùng trưởng nhóm rà soát kiến trúc trong bốn ngày đến khi được duyệt.
9. **Ứng xử chuyên nghiệp – Tốt.** Tôi tuân thủ quy định ở văn phòng và tại các sự kiện. Tôi chỉ đưa nội dung của nhóm vào báo cáo sau khi trưởng nhóm đồng ý.
10. **Tư duy giải quyết vấn đề – Khá.** Tôi tìm được nguyên nhân khi log chỉ rõ chỗ sai, như với 115 conflict trong PR #23. Nhưng khi lỗi không rõ ràng, có lúc tôi nhờ hỗ trợ trước khi thử phương án thứ hai. Tôi muốn tự liệt kê các nguyên nhân có thể và thử trước.
11. **Đóng góp vào dự án/tổ chức – Tốt.** Tầng dữ liệu, workflow CI, phần rà soát kiến trúc và README đều đã được merge vào repository của nhóm.
12. **Tổng thể – Tốt.** Tôi đã đáp ứng các yêu cầu của chương trình: worklog, 3 blog, 5 sự kiện và một workshop nhóm chạy được. Tôi cũng biết rõ những kỹ năng mình còn cần bổ sung.

### Cần cải thiện

* **Viết báo cáo ngắn hơn.** Đưa quyết định hoặc vướng mắc lên hai dòng đầu, chi tiết để sau. Tôi sẽ áp dụng cho các báo cáo tuần còn lại.
* **Tự debug lâu hơn.** Trước khi nhờ hỗ trợ, ghi lại những gì đã kiểm tra và ít nhất hai nguyên nhân có thể.
* **Merge thường xuyên hơn.** PR #23 cho tôi thấy một nhánh để quá lâu sẽ rất tốn công merge. Chia thành các pull request nhỏ hơn thì đã tránh được phần lớn 115 conflict đó.
* **Làm vượt ra ngoài hướng dẫn lab.** Chọn một dịch vụ đã dùng, ví dụ Amazon RDS, và tự thử một kịch bản lỗi thật thay vì chỉ đọc về nó.
