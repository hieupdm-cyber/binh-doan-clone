# Pseudocode – Batch deletion

## Preconditions

- `totalBots` là số nguyên không âm.
- `batchSize = 100`.
- Mỗi thao tác batch được giả định xóa thành công đúng `deletedAmount` bot.

## Algorithm

```text
BEGIN

    INPUT totalBots

    IF totalBots < 0 OR totalBots is not an integer THEN
        DISPLAY "Invalid totalBots"
        STOP
    END IF

    botsDeleted = 0
    batchSize = 100

    WHILE botsDeleted < totalBots DO

        remaining = totalBots - botsDeleted
        deletedAmount = MIN(batchSize, remaining)

        DELETE deletedAmount bots

        botsDeleted = botsDeleted + deletedAmount

        DISPLAY "Deleted", deletedAmount, "bots"
        DISPLAY "Total deleted:", botsDeleted

    END WHILE

    DISPLAY "All bots deleted"

END
```

## Vì sao batch cuối không bị âm hoặc vượt quá số còn lại?

`deletedAmount = MIN(batchSize, remaining)` đảm bảo `deletedAmount` không lớn hơn `remaining`. Vì vậy phép cập nhật `botsDeleted = botsDeleted + deletedAmount` không thể làm `botsDeleted` vượt quá `totalBots`, với giả định thao tác xóa thành công như yêu cầu.
