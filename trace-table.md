# Trace Table – Dry-run

`batchSize = 100`

## Case 1: totalBots = 250

| Vòng | botsDeleted trước | remaining | deletedAmount | botsDeleted sau | Điều kiện ở đầu vòng |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 250 | 100 | 100 | True |
| 2 | 100 | 150 | 100 | 200 | True |
| 3 | 200 | 50 | 50 | 250 | True |
| Kiểm tra cuối | 250 | 0 | – | 250 | False |

Kết quả: xóa 3 batch (100 + 100 + 50), tổng cộng 250 bot. Vòng lặp kết thúc khi `250 < 250` là False.

## Case 2: totalBots = 0

| Lần kiểm tra | botsDeleted | totalBots | Điều kiện `botsDeleted < totalBots` | Kết quả |
|---|---:|---:|---|---|
| Ban đầu | 0 | 0 | False | Không vào vòng lặp |

Kết quả: không thực hiện thao tác xóa nào.

## Edge cases bổ sung

| Case | Input | Kết quả mong đợi | Lý do |
|---|---:|---|---|
| Không đủ một batch | 35 | Xóa 35 trong 1 batch | `min(100, 35) = 35` |
| Đúng một batch | 100 | Xóa 100 trong 1 batch | Không cần batch thứ hai |
| Vừa hơn một batch | 101 | Xóa 100, sau đó 1 | Batch cuối xử lý đúng phần dư |
| Đầu vào âm | -5 | Từ chối đầu vào | Vi phạm precondition |
| Không phải số nguyên | 12.5 | Từ chối đầu vào | Tổng số bot phải là số nguyên |

Lưu ý: các trường hợp âm và không phải số nguyên được xử lý ở bước validation trước vòng lặp, không phải bằng cách chạy vòng lặp.
