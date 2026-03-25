# BOLT 1 Requirements

This collection aggregates the mandatory requirements for the Base Protocol
(BOLT #1). BOLT #1 handles the initial connection, encryption, and the
fundamental message format used by all higher-level protocols.

## Connection & Setup
Before any Lightning messages can be exchanged, peers must establish an
authenticated and encrypted connection.
- **Init Message:** [Init requirements](202602141535-init-message-requirements.md)
  defines the feature negotiation handshake.
- **Ping/Pong:** Used for keepalives and traffic obfuscation
  [Ping probe](202602131280-18-ping-probes-liveness-and-obfuscates-traffic.md).

## Messaging Requirements
- **General Rules:** [Message requirements](202602141700-bolt-1-message-requirements.md)
  covers handling of unknown types and message framing.
- **TLV Encoding:** [TLV requirements](202602141705-bolt-1-tlv-requirements.md)
  specifies the flexible Type-Length-Value format for extensibility.

Tags: #requirement #bolt-1 #entry-point

## References
- Protocol Definition: [Base messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- Connection: [Setup messages](202602131213-setup-messages-coordinate-connection.md)

## Backlinks
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [Bolt Protocol Requirements](202602141545-Bolt-protocol-requirements.md)
