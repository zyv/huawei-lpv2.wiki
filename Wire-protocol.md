# Huawei Link Protocol V2

## Network Packets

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
 
| Field | Width | Description        |
| ----- | ----- | ------------------ |
| LLLL  | 2B    | `len(BODY) + 1`    |
| BODY  | 64K   | Command            |
| CRC16 | 2B    | CRC-CCITT (XMODEM) |

```
CRC16 = CRC-CCITT(0x5A LLLL 0x00 BODY, 0)
```

#### Sliced

```
0x5A LLLL XX YY BODY CRC16
```

| Field | Width | Description                     |
| ----- | ----- | ------------------------------- |
| LLLL  | 2B    | `len(BODY) + 2`                 |
| XX    | 1B    | Unknown: `0x01`, `0x02`, `0x03` |
| YY    | 1B    | Unknown: slice index?           |
| BODY  | 64K   | Command                         |
| CRC16 | 2B    | CRC-CCITT (XMODEM)              |

### Multi Package

Needs more research.

## Command Structure

### BODY Structure

```
SS CC TLV1 TLV2 ...
```

| Field | Width | Description      |
| ----- | ----- | ---------------- |
| SS    | 1B    | Service ID       |
| CC    | 1B    | Command ID       |
| TLVN  | >= 2B | Tag Length Value |

### TLV Structure

Inspired by ASN.1 X.690 DER encoding.

````
TAG LENGTH VALUE
````

| Field  | Width | Description                                    |
| ------ | ----- | ---------------------------------------------- |
| TAG    | 1B    | Tag ID, may indicate nesting (see below)       |
| LENGTH | >= 1B | `len(VALUE)`, VarInt                           |
| VALUE  | >= 0B | Value: integer, bytes, further TLVs            |

#### Variable-Length Integer (VarInt)

See [Variable-length quantity](https://en.wikipedia.org/wiki/Variable-length_quantity).

#### Nested TLVs

If `TAG` MSB is set, this TLV contains one or more nested TLVs.