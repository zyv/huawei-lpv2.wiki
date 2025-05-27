# High-Level Communication

## General Notes

* All integers seem to be big-endian
* Encryption is mandatory for some packets, and optional for others (depending on the device)
  * There's a master key for the bonding (set when the user accepts a connection), and a connection key for encryption (set on every connection)
  * Encryption can be based on the following algorithms, depending on the device:
    * AES-128-CBC with PKCS7 padding, or
    * AES-128-GCM without padding

## Handshake

At this moment we only describe what we call the normal mode, but there are several others that might be necessary for a successful connection.
Which mode is necessary can be found in the link parameter response (this is not yet documented).

### Normal mode handshake

1. Link parameter negotiation (`service_id=1`, `command_id=1`)
2. Challenge-response authentication (`service_id=1`, `command_id=19`)
3. Bonding parameters negotiation (`service_id=1`, `command_id=15`)
4. (Optional) Bonding, if not already bonded (`service_id=1`, `command_id=14`)
5. Encrypted commands exchange (e.g. product information discovery, etc.)

## Next Steps

Remaining communication constitutes a stream of commands and acknowledgements. Some of it is encrypted, and some if it is without encryption - this depends on the service, command, and specific device. Some services are known to use data streams, which are not wrapped in TLVs.

## Universal Tags

It seems that some tags are not bound to any specific service or command:

| Tag | Description                                                 |
| --- | ----------------------------------------------------------- |
| 124 | Encryption marker, only known value is `0x01`               |
| 125 | Initialisation vector for AES encryption                    |
| 126 | Ciphertext (AES)                                            |
| 127 | Acknowledgement: 4-byte code, e.g. `00 01 86 A0` (`100000`) |

### Result Codes

* `100000`: OK
* `100001`: Failure
* `100002`: Request not supported
* `100003`: Permission denied
* `100004`: System busy
* `100005`: Format error
* `100006`: Parameter error
* `100007`: Out of memory
* `100008`: Response timeout
* `100009`: Error