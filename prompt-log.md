# AI Prompt Log – Binh đoàn Clone

> Nhật ký này phân biệt prompt/nội dung đã trao đổi với AI và prompt gợi ý trong đề bài. Chỉ giữ lại các mục phản ánh đúng quá trình làm bài; không ghi prompt gợi ý là đã sử dụng nếu chưa thực sự gửi.

## 1. Trao đổi đã thực hiện

### Prompt 1 – Đọc tài liệu bài thực hành
**Prompt:** "can you read the content in my pdf file?" kèm liên kết repository GitHub.

**Mục đích:** Nhờ AI đọc tài liệu PDF và xác định nội dung bài thực hành.

**Kết quả sử dụng:** Xác định bài toán xóa bot theo batch, flowchart, pseudocode và trace table trong tài liệu.

### Prompt 2 – Hỗ trợ chuẩn bị vấn đáp
**Prompt:** "based on my file, anwers the questions vấn đáp"

**Mục đích:** Ôn tập các câu hỏi về While, điều kiện dừng, bước cập nhật và xử lý batch cuối.

**Kết quả sử dụng:** Làm rõ sự khác nhau giữa While và Do-While, lý do cần cập nhật `botsDeleted`, và cách xử lý trường hợp 250 bot hoặc 0 bot.

## 2. Prompt gợi ý từ đề bài (để tham khảo hoặc thực hiện nếu có)

Các prompt dưới đây được đề bài gợi ý. Nếu học viên chưa thực sự gửi những prompt này cho AI thì không nên ghi chúng là tương tác đã thực hiện.

### Prompt về Infinite Loop
"Giải thích cho tôi khái niệm Infinite Loop (vòng lặp vô hạn) trong thuật toán. Tại sao việc quên cập nhật 'bước nhảy' trong vòng lặp While lại khiến thuật toán không bao giờ kết thúc?"

### Prompt về Off-by-one
"Tôi dự định thiết kế vòng lặp chạy từ i = 1 đến i <= 100 để đếm số user bị xóa. Trong tư duy lập trình (khi mảng thường bắt đầu từ index 0), logic chạy từ 1 này của tôi có nguy cơ gây ra lỗi Off-by-one (lệch một đơn vị) không? Hãy phân tích."

### Prompt về batch cuối
"Tôi đang viết mã giả để xóa tài khoản theo lô 100 user. Nếu tổng số user là 250, làm sao để biểu diễn bằng toán học hoặc logic điều kiện cho lô cuối cùng chỉ xóa đúng 50 user còn dư thay vì xóa 100?"

### Prompt về edge cases
"Hãy đóng vai một Tester thuật toán. Nhìn vào yêu cầu bài toán xóa bot theo lô 100 của tôi, bạn hãy đưa ra 2 trường hợp đầu vào (Edge cases - ví dụ đầu vào là số âm) để tôi dry-run cái flowchart của mình xem có bị sập logic không."

## 3. Tự đánh giá việc sử dụng AI

AI được sử dụng để giải thích, rà soát và đặt câu hỏi phản biện. Người học cần tự kiểm tra lại từng nhánh trong flowchart, từng phép gán trong pseudocode và từng dòng trace table trước khi nộp.
