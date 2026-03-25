# Pong Message Acknowledges Liveness Probe

The `pong` message (Type 19) is the required response to a `ping` message. It
serves to confirm that the node is active and the connection is still valid.

## Format
- `u16`: `byteslen`
- `byteslen*byte`: `ignored`

## Requirements
The sender MUST set `byteslen` equal to the `num_pong_bytes` received in the
corresponding `ping` message. The `ignored` data SHOULD be zeros and MUST NOT
include sensitive data.

Tags: #protocol #message #heartbeat

## References
- Parent: [Setup messages](202602131213-setup-messages-coordinate-connection.md)
- Request: [Ping probe](202602131280-18-ping-probes-liveness-and-obfuscates-traffic.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [18 Ping Probes Liveness And Obfuscates Traffic](202602131280-18-ping-probes-liveness-and-obfuscates-traffic.md)
