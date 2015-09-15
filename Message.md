## Details
A 'message' is an application-specific piece of data that is sent through the `Reliable Data` packet.

| Name           | Type     | Byte-Order | Description                                                   |
|----------------|----------|------------|---------------------------------------------------------------|
| Operand Count* | N/A      | N/A        | Not currently supported.                                      |
| OpCode         | uint16   | Host       | The type of data the message contains. (Application-specific) |
| Data           | N/A      | N/A        | The actual data.                                              |

*Some applications that use SOE's protocol have a Operand Count before the OpCode. This is not currently supported.*  
**Implementation**: [SOEMessage][message]

## Handling a Message
You can use the method attribute `SOEMessageHandler(SOEClient, SOEMessage)` to handle messages specific to the application you are writing/emulating.

[message]: https://github.com/Joshsora/LibSOE/blob/master/LibSOE/Interfaces/SOEMessage.cs