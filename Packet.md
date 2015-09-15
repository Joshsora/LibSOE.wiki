## Details
*This will not explain the basics of networking, but more specifically what an `SOEPacket` is.*  
A "packet" is the most basic form of data that can be sent from either the client or server. There is a specific set of control packets for:
* Connecting
* Disconnecting
* Sending [messages][message]

| Name          | Type    | Byte-Order | Description                                                    |
|---------------|---------|------------|----------------------------------------------------------------|
| OpCode        | uint16  | Net        | The type of packet. (The operation that should be carried out) |
| Compression   | boolean | N/A        | Determines whether the packet args are compressed. (Will only appear in compress-able packets) |
| Packet Args   | N/A     | N/A        | The data for this packet.                                      |
| CRC Checksum  | byte[]  | Net        | The CRC of the entire contents of the packet. More info [here][crc]. (Will only appear if the packet requires that a CRC32 be appended) |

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

[packet]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Interfaces/SOEPacket.cs
[message]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Interfaces/SOEMessage.cs
[handlers]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Handlers/SOEHandlers.cs
[crc]: https://github.com/Joshsora/LibSOE/wiki/CRC32
