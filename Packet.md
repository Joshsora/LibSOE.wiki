## Details
*This will not explain the basics of networking, but more specifically what an `SOEPacket` is.*  
A "packet" is the most basic form of data that can be sent from either the client or server.

There is a specific set of packets for:
- Connecting
    - 01. [Session Request][packet1]
    - 02. [Session Response][packet2]
- Sending multiple packets
    - 03. [Multi][packet3]
- Disconnecting
    - 05. [Disconnect][packet5]
- Pinging
    - 06. [Keep Alive][packet6]
- Sending [messages][message]
    - 09. [Reliable Data][packet9]
    - 0D. [Fragmented Reliable Data][packetD]
    - 15. [Reliable Data Acknowledge][packet15]

A full listing can be found [here][packets].

| Name          | Type    | Byte-Order | Description                                                    |
|---------------|---------|------------|----------------------------------------------------------------|
| OpCode        | uint16  | Net        | The type of packet. (The operation that should be carried out) |
| Packet Header | N/A     | N/A        | Determines whether the packet args are compressed, or encrypted. |
| Packet Args   | N/A     | N/A        | The data for this packet.                                      |
| CRC Checksum  | byte[]  | Net        | The CRC of the entire contents of the packet. More info [here][crc]. |

**Note**: The packet header and CRC checksum only appear in packets *after* the initial connection handshake.  
**Implementation:** [SOEPacket][packet]

## Handling a Packet
If you come across a message that is not handled please contribute to this repository and add it into the `SOEProtocol` handlers found [here][handlers].

All packet types should be handled.

## Writing a Packet
You can write packets through an `SOEWriter` instance that has been initialized to write packets.
```csharp
SOEWriter writer = new SOEWriter(0x02, false);
```

Calling `GetFinalSOEMessage` on a writer that is set-up to write packets will return null in any case.

[message]: https://github.com/Joshsora/LibSOE/wiki/Message
[handlers]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Handlers/SOEHandlers.cs
[crc]: https://github.com/Joshsora/LibSOE/wiki/CRC32

[packet]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Interfaces/SOEPacket.cs
[packets]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Globals/SOEOpCodes.cs
[packet1]: https://github.com/Joshsora/LibSOE/wiki/Session-Request
[packet2]: https://github.com/Joshsora/LibSOE/wiki/Session-Response
[packet3]: https://github.com/Joshsora/LibSOE/wiki/Multi
[packet5]: https://github.com/Joshsora/LibSOE/wiki/Disconnect
[packet6]: https://github.com/Joshsora/LibSOE/wiki/Keep-Alive
[packet9]: https://github.com/Joshsora/LibSOE/wiki/Reliable-Data
[packetD]: https://github.com/Joshsora/LibSOE/wiki/Fragmented-Reliable-Data
[packet15]: https://github.com/Joshsora/LibSOE/wiki/Reliable-Data-Acknowledge