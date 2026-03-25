# Init Message Reveals Negotiated Features

The `init` message (Type 16) is the first Lightning message sent by any node
after authentication is complete. It is used to reveal the features supported or
required by the node.

## Format
- `u16`: `gflen`
- `gflen*byte`: `globalfeatures`
- `u16`: `flen`
- `flen*byte`: `features`
- `init_tlvs`: `tlvs`

### TLV Types
- `1`: `networks` (...*chain_hash)
- `3`: `remote_addr` (...*byte)

## Negotiation Process
A node MUST send `init` as its first message for any connection. It reveals
feature bitmasks that define what protocol extensions (e.g., dual-funding,
anchors) are available. A feature is considered negotiated if both peers offer
it or if a peer offers it as a compulsory (even) bit and the other node does not
disconnect.

Tags: #protocol #message #setup #initialization

## References
- Parent: [Setup messages](202602131213-setup-messages-coordinate-connection.md)
- Logic: [Odd rule](202602131211-odd-rule-enables-extensibility.md)

## Backlinks
- [Setup Messages Coordinate Connection](202602131213-setup-messages-coordinate-connection.md)
- [Peer Storage Backs Up Critical Data](202602131233-peer-storage-backs-up-critical-data.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [Init Message Requirements](202602141535-init-message-requirements.md)
