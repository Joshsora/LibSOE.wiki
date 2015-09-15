## Details
A 'message' is an application-specific piece of data that is sent through the `Reliable Data` packet.

| Name   | Type     | Byte-Order | Description                                                   |
|--------|----------|------------|---------------------------------------------------------------|
| OpCode | uint16   | Host       | The type of data the message contains. (Application-specific) |
| Data   | N/A      | N/A        | The session ID of the client connection.                      |

**Implementation**: [SOEMessage][message]

[message]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Interfaces/SOEMessage.cs