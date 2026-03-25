# Init Message Requirements

The `init` message (Type 16) is the foundational handshake message for the
Lightning Network protocol.

## Sending Node Constraints
- **First Message:** MUST send `init` as the first Lightning message for any
  connection.
- **Feature Bits:** MUST set feature bits as defined in BOLT #9.
- **Undefined Bits:** MUST set any undefined feature bits to 0.
- **Global Features:** SHOULD NOT set features greater than 13 in
  `globalfeatures`.
- **Field Length:** SHOULD use the minimum length required to represent the
  `features` field.
- **Padding:** MUST pad the `features` field to bytes with 0s.
- **Networks (Type 1):** SHOULD set `networks` to all chains it will gossip or
  open channels for.
- **Remote Address (Type 3):** SHOULD set `remote_addr` to reflect the remote IP
  address (and port) of an incoming connection, if the node is the receiver and
  the connection was done via IP. If set, it MUST be a valid address descriptor.

## Receiving Node Constraints
- **Wait for Init:** MUST wait to receive `init` before sending any other
  messages.
- **Feature Merging:** MUST combine (bitwise OR) the two feature bitmaps into
  one logical `features` map.
- **Unknown Odd Bits:** Upon receiving unknown *odd* feature bits that are
  non-zero, MUST ignore the bit.
- **Unknown Even Bits:** Upon receiving unknown *even* feature bits that are
  non-zero, MUST close the connection.
- **Network Compatibility:** Upon receiving `networks` containing no common
  chains, MAY close the connection.
- **Dependency Check:** If the feature vector does not set all known, transitive
  dependencies, MUST close the connection.

Tags: #requirement #bolt-1 #messaging

## References
- Defined in: [Init message](202602131238-16-init-message-reveals-features.md)
- Protocol: [Base messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)

## Backlinks
- [Bolt 1 Requirements](202602141540-Bolt-1-requirements.md)
