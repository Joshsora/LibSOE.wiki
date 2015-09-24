## Details
This packet is used to tell the other-side of the conversation (the client if you're the server, and server if you're the client) that you received a `Reliable Data` or `Fragmented Reliable Data` packet successfully and in the correct order. This packet shouldn't be sent if the message was received out-of-order, you should instead send a `Reliable Data Out-Of-Order` packet.

For fragmented data, this packet should be sent every 6 `Fragmented Reliable Data` packets, and also when you receive the final message fragment. For regular data packets, send this every time.

A disconnect packet will be sent if the client or server fails to acknowledge a certain, currently undetermined, amount of data packets.

**OpCode**: 0x15  
**Compressable**: Yes  
**Encryptable**: Unsure  
**Append CRC**: Yes  

## Packet Analysis
### Details:
| Name        | Type      | Byte-Order | Description                                                         |
|-------------|-----------|------------|---------------------------------------------------------------------|
| Sequence #  | uint16    | Net        | The last sequence number that was received correctly.               |

### Example:
`00 15 00 00 00`
> Sequence #: 0x00  