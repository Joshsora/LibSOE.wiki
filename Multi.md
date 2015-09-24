## Details
This packet can be used to send multiple packets in one single packet.

**OpCode**: 0x03   
**Compressable**: No  
**Encryptable**: No  
**Append CRC**: No

**Min-Length**: 14 Bytes

## Packet Analysis
### Details:
| Name          | Type     | Byte-Order | Description                                               |
|---------------|----------|------------|-----------------------------------------------------------|
| Packet Length | byte     | N/A        | The length of the CRC appended to the end of a packet.    |
| Packet        | Packet   | N/A        | The packet, without the compression flag or CRC32 footer. |

This pattern repeats for each packet contained inside the multi packet. If the `Packet length` is 0xFF, then the next byte is how many more bytes to add onto the length, and the bytes after that are the bytes to add. For example, `FF 01 01` would be equal to 0x100, which is 256.

### Example:
`00 03 00 04 00 15 00 00 06 00 09 00 00 01 00`