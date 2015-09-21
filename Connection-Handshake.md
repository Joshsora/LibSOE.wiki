## Details
The connection handshake is initiated by the client when a `Session Request` packet is received on the server. The server replies with a `Session Response` containing the connection's information, the connection is then considered safe and managed by the server's `ConnectionManager`.

**Any** packets sent by the client to the server before the handshake that aren't `Session Request` are ignored.

## Encryption, Compression and CRC
As far as we've seen, **all** packets after the connection has been established contain the compression flag and calculated Seeded-CRC32 checksum. You can find more information about [encryption][encryption], [compression][compression] and the [CRC32 footer][crc] on their respective pages.

## Client Session Request
Details about the packet can be found [here][session-request].

## Server Session Response
Details about the packet can be found [here][session-response].

[session-request]: https://github.com/Joshsora/LibSOE/wiki/Session-Request
[session-response]: https://github.com/Joshsora/LibSOE/wiki/Session-Response

[encryption]: https://github.com/Joshsora/LibSOE/wiki/Encryption
[compression]: https://github.com/Joshsora/LibSOE/wiki/Compression
[crc]: https://github.com/Joshsora/LibSOE/wiki/CRC32