# Ping Probes Liveness and Obfuscates Traffic

The `ping` message (Type 18) is used to check the liveness of a TCP connection
at the application level and to obfuscate traffic patterns.

## Purpose
- **Liveness:** Prompts a [pong message](202602131256-19-pong-message-acknowledges-liveness.md)
  response to confirm the peer is active.
- **Traffic Analysis Defense:** Senders can request a specific number of bytes
  in the response to create synthetic traffic, hindering packet analysis.
- **Key Rotation:** Periodic pings promote frequent key rotations as required
  by BOLT #8.

## Format
- `u16`: `num_pong_bytes`
- `u16`: `byteslen`
- `byteslen*byte`: `ignored` (SHOULD be zeros)

Tags: #protocol #message #liveness #privacy #security

## References
- Responded by: [Pong message](202602131256-19-pong-message-acknowledges-liveness.md)
- Defined in: [Base messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)

## Backlinks
- [19 Pong Message Acknowledges Liveness](202602131256-19-pong-message-acknowledges-liveness.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [Bolt 1 Requirements](202602141540-Bolt-1-requirements.md)
