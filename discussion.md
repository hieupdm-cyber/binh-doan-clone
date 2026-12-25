Câu 1. Nếu totalBots = 0 ngay từ đầu, luồng đi sẽ diễn ra như thế nào? Nó có nhảy vào thực hiện thao tác xóa lần nào không?
Trả lời:

Không. Vì thuật toán sử dụng vòng lặp While, điều kiện được kiểm tra trước khi thực hiện.

Ban đầu:
- totalBots = 0
- botsDeleted = 0
Kiểm tra điều kiện:

botsDeleted < totalBots

Tức là:

0 < 0 → False.

Do điều kiện sai ngay từ đầu nên chương trình bỏ qua toàn bộ thân vòng lặp và đi thẳng đến End. Không có bot nào bị xóa.
Câu 2. Trong giải thuật này em đang sử dụng cấu trúc tương đương While hay Do-While? Tại sao em chọn thiết kế đó?
Trả lời:

Em sử dụng cấu trúc While Loop vì đây là vòng lặp kiểm tra điều kiện trước, sau đó mới thực hiện thao tác xóa.

Em chọn While vì số lượng bot cần xóa có thể bằng 0 ngay từ đầu. Khi đó, chương trình không cần thực hiện thao tác xóa nếu không có dữ liệu.

Nếu sử dụng Do-While, chương trình sẽ thực hiện thao tác xóa ít nhất một lần trước khi kiểm tra điều kiện, điều này không phù hợp với yêu cầu bài toán.
Câu 3. Hãy giải thích cách em cập nhật bước nhảy trong bản thiết kế này để đảm bảo vòng lặp chắc chắn sẽ dừng lại.
Trả lời:

Trong phiên bản ban đầu, thuật toán bị Infinite Loop vì biến botsDeleted không được cập nhật sau mỗi vòng lặp.

Để khắc phục, em bổ sung bước cập nhật:

botsDeleted = botsDeleted + deletedAmount

Trong đó, deletedAmount là số bot được xóa trong mỗi batch, tối đa 100 bot.

Sau mỗi vòng lặp, botsDeleted tăng lên, khiến khoảng cách giữa số bot đã xóa và tổng số bot cần xóa giảm dần.

Khi botsDeleted bằng totalBots, điều kiện While trở thành False và vòng lặp kết thúc.
