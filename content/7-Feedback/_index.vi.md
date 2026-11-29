---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-11-05
weight: 7
chapter: false
pre: "<b>7. </b>"
---

> Đây là cảm nhận của riêng tôi về chương trình First Cloud AI Journey, lớp FCAJ - FPT - Season 4, viết ngày 29/11/2026. Tôi mong những ý này có ích cho team FCAJ khi chuẩn bị cho khóa sau.

### Đánh giá chung

**1. Môi trường làm việc**  
Phần lớn các buổi lên văn phòng và một số sự kiện của tôi diễn ra ở văn phòng AWS tại tòa nhà Bitexco. Chỗ làm yên tĩnh, chuyên nghiệp, và việc gặp những người ngày nào cũng làm với AWS khiến tôi thấy đây là môi trường làm việc thật, khác hẳn một khóa học. Phía online, chủ yếu là cộng đồng AWS Study Group, rất sôi nổi. Khi bị kẹt ở một lab, tôi thường tìm được người từng gặp đúng lỗi đó. Vì mỗi người làm một lab khác nhau nên các buổi lên văn phòng đôi khi khá im ắng. Nếu có một hoạt động chung ngắn trong những ngày đó, ví dụ 30 phút hỏi đáp, các bạn thực tập sinh sẽ quen nhau hơn và buổi lên văn phòng cũng có ích hơn.

**2. Sự hỗ trợ của mentor / team admin**  
Chương trình yêu cầu chúng tôi tự học. Lúc đầu tôi chưa biết mỗi tuần nên làm gì, và phải mất một thời gian mới quen được nhịp học lý thuyết, làm lab rồi ghi lại. Mentor và admin ít khi đưa đáp án trực tiếp. Họ chỉ cho tôi đúng tài liệu và để tôi tự thử trước. Có lúc việc này khá mệt, nhưng nhờ vậy tôi đọc tài liệu AWS tốt hơn hẳn. Sự hỗ trợ có ích nhất đến vào cuối kỳ: admin rà soát kiến trúc AWS v3 của nhóm và gợi ý xem xét ECS. Nhờ vậy nhóm có một bước tiếp theo rõ ràng, và admin đã duyệt sơ đồ ngày 27/11/2026.

**3. Sự phù hợp giữa công việc và chuyên ngành học**  
Ở trường tôi học Kỹ thuật phần mềm, nên tôi biết viết backend nhưng chưa biết nó chạy ở đâu. FCAJ lấp đúng khoảng trống đó. Trong dự án SEAL, code backend của tôi phải khớp với hạ tầng: cơ sở dữ liệu nằm trong private subnet, file lưu ở S3 bucket private, còn các lệnh gọi AI chậm thì đi qua hàng đợi. Giờ tôi xem việc triển khai và chi phí là một phần của thiết kế phần mềm, không phải việc làm sau cùng.

**4. Cơ hội học hỏi & phát triển kỹ năng**  
Tôi học được nhiều nhất từ ba việc:
- **Làm lab trên tài khoản thật.** Tự tạo rồi xóa tài nguyên thật dạy tôi phải kiểm tra những gì vẫn còn tính phí sau khi xong lab. Đó cũng là chủ đề blog đầu tiên của tôi.
- **Viết blog.** Để giải thích IAM role, IMDSv2 và RDS Multi-AZ cho người khác, tôi phải hiểu chúng cho thật kỹ trước.
- **Workshop nhóm.** Biến thiết kế thành code, bàn giao cho bạn cùng nhóm, xử lý conflict khi merge và bảo vệ kiến trúc trước admin là những kỹ năng tôi không thể có nếu chỉ làm lab.

**5. Văn hóa & tinh thần đồng đội**  
Mọi người chia sẻ rất thoải mái. Các bạn thực tập sinh đăng ghi chú lab, trả lời câu hỏi của nhau và cùng đi sự kiện. Trong nhóm tôi, công việc trải qua frontend, backend, AI và hạ tầng, nên có rất nhiều chi tiết cần thống nhất. Chúng tôi thường chốt các chi tiết đó trong một issue hoặc pull request trên GitHub, nơi ai cũng xem được lý do và có thể xem lại sau.

**6. Chính sách / phúc lợi cho thực tập sinh**  
Thời gian linh hoạt: tôi tự đặt lịch lên văn phòng và tự sắp xếp thời gian học, nên có tuần tôi làm nhanh hơn, có tuần chậm hơn. Lab, video và các sự kiện AWS đều miễn phí cho thực tập sinh. Các tiêu chí hoàn thành (worklog, workshop, blog, sự kiện và số buổi lên văn phòng) được công bố ngay từ đầu, nên tôi luôn biết mình còn thiếu gì.

---

### Một số câu hỏi khác

- Điều bạn **hài lòng nhất** trong thời gian thực tập?  
  Có hai điều. Thứ nhất là được làm lab trên tài khoản AWS thật: tự tạo tài nguyên, kiểm tra kết quả và dọn dẹp sau khi xong. Thứ hai là thấy kiến trúc của nhóm được duyệt ngày 27/11 sau bốn ngày rà soát cùng trưởng nhóm, trong khi tầng dữ liệu backend phía sau là phần tôi làm.
- Điều bạn nghĩ công ty **cần cải thiện** cho các thực tập sinh sau?  
  Kế hoạch rõ hơn cho hai tuần đầu, và hướng dẫn sớm hơn về workshop: thế nào là một đề tài tốt, phạm vi nên lớn đến đâu và admin sẽ kiểm tra những gì.
- Nếu giới thiệu cho bạn bè, bạn có **khuyên họ thực tập ở đây không**? Vì sao?  
  Có, nếu bạn đó tự học được và muốn làm cloud hoặc DevOps. Tôi sẽ nói trước rằng không ai kiểm tra tiến độ của mình mỗi ngày, nên phải tự lên kế hoạch cho từng tuần.

---

### Đề xuất & mong muốn

- Bạn có đề xuất gì để cải thiện trải nghiệm trong kỳ thực tập?  
  - Một checklist lab cần làm theo từng tuần, để thực tập sinh biết mình có đang đúng tiến độ không
  - Mỗi tuần một buổi live ngắn vào ngày lên văn phòng, để hỏi đáp hoặc cùng làm một lab
  - Một workshop mẫu của khóa trước, kèm các nhận xét mà workshop đó nhận được
  - Một buổi review kiến trúc giữa kỳ cho từng nhóm, để góp ý đến trước khi làm chứ không phải gần cuối kỳ
- Bạn có muốn tiếp tục chương trình này trong tương lai?  
  Có. Tôi muốn hoàn thành tốt những tuần còn lại, rồi hướng tới một chứng chỉ AWS, dùng các lab để luyện tập.
- Góp ý khác (tự do chia sẻ):  
  Cảm ơn các admin và mentor FCAJ vì những lần rà soát và góp ý. Cảm ơn các bạn trong nhóm, đặc biệt là Nguyễn Huỳnh Minh Nhật, đã tin giao cho tôi tầng dữ liệu backend và cùng tôi hoàn thiện kiến trúc.
