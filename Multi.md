## Details
This packet can be used to send multiple packets in one single packet.

**OpCode**: 0x03   
**Compressable**: Yes  
**Encryptable**: Unsure  
**Append CRC**: Yes

## Packet Analysis
### Details:
| Name          | Type   | Byte-Order | Description                                               |
|---------------|--------|------------|-----------------------------------------------------------|
| Packet Length | Length | N/A        | The length of the CRC appended to the end of a packet. A definition can be found [here][dtypes]. |
| Packet        | Packet | N/A        | The packet, without the compression flag or CRC32 footer. |

### Example:
`00 03 00 04 00 15 00 00 06 00 09 00 00 01 00`

[dtypes]: https://github.com/Joshsora/LibSOE/wiki/Data-Types