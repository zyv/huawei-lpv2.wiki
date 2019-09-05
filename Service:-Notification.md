# Notification Service

**Service ID: 2**

| Command ID | Name        |
| ---------- | ----------- |
| 1          | Message     |
| 2          | Constraint  |
| 5          | PushPrompt  |

## Tags

| Tag | Width | Name        | Description                                                          |
| --- | ----- |------------ | -------------------------------------------------------------------- |
| 1   | 2B    | MessageId   | Running ID, overflows at 256                                         |
| 2   | 1B    | MessageType | `0x01`: Phone Call, `0x0C`, `0x7F`: Notification                     |
| 3   | 1B    | Vibration   | `0x00`: OFF, `0x01`: ON                                              |
| 4   | ?     | ?           | ?                                                                    |
| 132 | ?     | ?           | 140, 141, 14: Text Type (`0x01`), 15: Format Type (`0x02`), 16: Text |
