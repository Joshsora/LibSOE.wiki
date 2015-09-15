# Session Request (0x01)

## Details
Starts the connection handshake.

The _only_ packet that can be sent to the server from a new client. Any packets sent before this one are ignored. Replied to with `Session Response (0x02)`.

**Compressable**: No  
**Encryptable**: No

## Packet Analysis
### Details:
| Name        | Type     | Byte-Order | Description                                            |
|-------------|----------|------------|--------------------------------------------------------|
| CRC Length  | uint32   | Net        | The length of the CRC appended to the end of a packet. |
| Session ID  | uint32   | Net        | The session ID of the client connection.               |
| Buffer Size | uint32   | Net        | The client's buffer size. (_always_ 512 bytes)         |
| Protocol    | n-string | Net        | The client's protocol name. (CGAPI_527, etc)           |
| **Unknown** | uint32?  | Net?       | It's _always_ 3.                                       |

### Example:
`02 00 00 00 00 03 2A 42 D7 8E 00 00 02 00 43 47 41 50 49 5f 35 32 37 00 00 00 00 03`
> CRC Length: 0x03  
> Session ID: 0x2A42D78E  
> Buffer Size: 0x2000  
> Protocol: `CGAPI_527`  