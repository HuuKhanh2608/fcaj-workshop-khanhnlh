# Checklist báo cáo cá nhân — Nguyễn Lê Hữu Khánh

Nguồn đối chiếu: quy định FCAJ do người dùng cung cấp ngày 05/11/2026. Đây là checklist biên soạn nội bộ, chưa phải xác nhận đủ điều kiện nộp hoặc nhận mộc.

## Thông tin cần xác nhận

- [x] Thời gian thực tập đã xác nhận từ 14/09 đến 14/12/2026.
- [x] Ảnh cá nhân (static/images/avatar.jpg).
- [x] Mã lớp: FCAJ - FPT - Season 4 (trường Class / Lớp ở trang chủ).
- [ ] Ngày cần mộc; tính hạn nộp workshop trước ngày đó 15 ngày.
- [x] Đề tài: workshop nhóm SEAL Hackathon Management System (vai trò Backend Developer); Proposal và Workshop lấy từ repo trưởng nhóm với sự đồng ý của trưởng nhóm.
- [ ] Nhật ký đã thực hiện, các bài đăng và sự kiện có minh chứng.

## Đối chiếu theo mục báo cáo

| Yêu cầu | Nơi cập nhật | Điều kiện hoàn thiện |
| --- | --- | --- |
| Thông tin sinh viên | content/_index.md và _index.vi.md | Họ tên, điện thoại, email, trường, ngành, công ty, vị trí, thời gian được xác nhận |
| Worklog Week 1–12 | content/1-Worklog | Công việc hằng ngày, kết quả, references, khó khăn và bài học từ thực tế |
| Đề xuất | content/2-Proposal | Bài toán, mục tiêu/phạm vi, sơ đồ, timeline, COST, rủi ro và giảm thiểu |
| Tối thiểu 3 blog | content/3-BlogsPosted | Bài viết gốc, ngày đăng, link AWS Study Group, nguồn tham khảo, bản vi/en |
| Tối thiểu 3 sự kiện | content/4-EventParticipated | Tên, thời gian, địa điểm, vai trò, thu hoạch, đóng góp, ảnh check-in rõ mặt hợp lệ |
| Tổng quan / prerequisites | content/5-Workshop/5.1-Overview và 5.2-Prerequisites | Mục tiêu đo được, tài khoản, Region, quyền, công cụ và phiên bản |
| Kiến trúc / data flow | content/5-Workshop/5.3-Architecture | Tự thiết kế, icon AWS chính thức, giải thích lựa chọn dịch vụ, luồng dữ liệu, Well-Architected |
| Bảo mật | Kiến trúc và triển khai | Least privilege, quản lý secrets, giới hạn public phù hợp; không hard-code credentials |
| Hướng dẫn tái lập | content/5-Workshop/5.4-Network-Data → 5.9-CICD | Từng bước, câu lệnh và code block đúng ngôn ngữ, tệp triển khai, screenshot có chú thích, bản mã nguồn đã kiểm thử |
| Kiểm thử / giám sát | content/5-Workshop/5.10-Testing-Validation | Test luồng đúng và lỗi, actual vs expected, logs, metrics, alarms/alerts có bằng chứng |
| COST bắt buộc | content/5-Workshop/5.11-Cost và proposal | AWS Pricing Calculator, Region, ngày, tải, chi phí chi tiết, tệp xuất, tối ưu và ngân sách |
| Clean-up | content/5-Workshop/5.13-Cleanup | Thứ tự xóa, xử lý dữ liệu và tài nguyên phụ trợ, kiểm tra sau dọn |
| Demo sản phẩm bắt buộc | content/5-Workshop/5.14-Demo | Live demo, video thực tế hoặc production; phiên bản, kịch bản và cách truy cập |
| Tự chủ / troubleshooting | content/5-Workshop/5.12-Troubleshooting | Phần tự làm, tùy biến, lỗi thực tế và cách xử lý, bài học, hướng phát triển |
| Tự đánh giá | content/6-Self-evaluation | Tốt/Khá/Trung bình từng tiêu chí, nhận xét và dẫn chứng |
| Góp ý | content/7-Feedback | Cảm nhận, hài lòng, điểm cải thiện, đề xuất, giới thiệu bạn bè và lý do |
| Song ngữ / trình bày | Tất cả các cặp trang | Đủ vi/en, thuật ngữ nhất quán, hình rõ/chú thích/nguồn, mục lục và navigation, không còn nội dung mẫu của người khác |

## Điều kiện nhận mộc theo quy định đã cung cấp

- [ ] Workshop cá nhân đạt chuẩn và báo cáo đầy đủ.
- [ ] Thực tập tối thiểu 3 tháng.
- [ ] Tối thiểu 10 buổi văn phòng hoặc booking hợp lệ (bảng theo dõi đã bỏ khỏi trang Worklog để khớp template; cần giữ minh chứng riêng).
- [ ] Tối thiểu 3 sự kiện có ảnh check-in rõ mặt hợp lệ.
- [ ] Tối thiểu 3 bài blogs chất lượng đã đăng AWS Study Group.

Thiếu COST: 0 điểm mục Trình bày. Thiếu demo hoạt động: 0 điểm mục Demo. Không sử dụng sơ đồ do GenAI tạo 100%; sinh viên tự thiết kế và hiểu kiến trúc. Các điều kiện này cần được kiểm tra bằng sản phẩm và minh chứng thực tế.

## Quy ước cập nhật

- Chưa có dữ liệu: ghi rõ đang chờ; không suy diễn thành đã hoàn thành hoặc đã đạt.
- Khi cập nhật một trang, cập nhật bản dịch tương ứng và trạng thái trang tổng quan.
- Thêm file minh chứng khi thực sự có, kiểm tra đường dẫn, che dữ liệu nhạy cảm và ghi nguồn hình ảnh.
- Worklog giới thiệu kỳ thực tập 3 tháng từ 14/09 đến 14/12/2026 (13 tuần theo lịch), gồm 12 trang tuần, và chỉ cập nhật đến 30/11/2026 (hạn nộp worklog).
- Chỉ công bố sau khi chủ báo cáo đã kiểm tra nội dung.
