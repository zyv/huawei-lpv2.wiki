# Notification Service

**Service ID: 2**

| Command ID | Name        |
| ---------- | ----------- |
| 1          | Message     |

## Tags

| Tag | Width | Name        | Description                  |
| --- | ----- |------------ | ---------------------------- |
| 1   | 2B    | MessageId   | Running ID, overflows at 256 |
| 2   | 1B    | MessageType | `01` `0C` `7F`               |
| 3   | 1B    | Vibration   | `00` `01`                    |
| 4   | ?     | ?           | ?                            |
| 132 | ?     | ?           | ?                            |