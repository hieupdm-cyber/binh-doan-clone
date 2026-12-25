# Flowchart – Batch deletion

Flowchart dưới đây thể hiện vòng lặp While, hai nhánh Yes/No của điều kiện, bước tính batch, bước cập nhật trạng thái và mũi tên quay lại kiểm tra điều kiện.

```mermaid
flowchart TD
    A([Begin]) --> B[/Input totalBots/]
    B --> C[Set botsDeleted = 0]
    C --> D[Set batchSize = 100]
    D --> E{botsDeleted < totalBots?}
    E -- No --> Z([End])
    E -- Yes --> F[remaining = totalBots - botsDeleted]
    F --> G[deletedAmount = min(batchSize, remaining)]
    G --> H[Delete deletedAmount bots]
    H --> I[botsDeleted = botsDeleted + deletedAmount]
    I --> J[/Display deletedAmount and botsDeleted/]
    J --> E
```

## Giải thích luồng

1. Khởi tạo số bot đã xóa bằng 0 và kích thước batch bằng 100.
2. Kiểm tra `botsDeleted < totalBots`.
3. Nếu No, kết thúc.
4. Nếu Yes, tính số bot còn lại.
5. Chọn số lượng cần xóa là giá trị nhỏ hơn giữa 100 và số bot còn lại.
6. Thực hiện xóa, cập nhật `botsDeleted`, sau đó quay lại kiểm tra điều kiện.
