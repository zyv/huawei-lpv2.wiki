# Huawei Link Protocol V2

## Network packets

* Single package
  - Non-sliced
  - Sliced
* Multi package

At the moment only single non-sliced packages are supported, other types need more research.

### Single Package

#### Non-sliced

```
0x5A LLLL 0x00 BODY CRC16
```
 
| Field | Width | Description       |
| ----- | ----- | ------------------ |
| LLLL  | 2B    | len(BODY) + 1      |
| BODY  | 64K   | content            |
| CRC16 | 2B    | CRC-CCITT (XMODEM) <br> CRC16(0x5A LLLL 0x00 BODY)|
