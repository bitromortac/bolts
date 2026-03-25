# Odd Rule Enables Extensibility

The "it's ok to be odd" rule is a fundamental versioning and extensibility
pattern used throughout the Lightning protocol. It applies to message types and
feature bits.

## Logic
- **Even Numbers:** Indicate a compulsory feature or message. If a node
  receives an even-numbered type it does not understand, it MUST fail the
  connection or channel.
- **Odd Numbers:** Indicate an optional feature or message. If a node receives
  an odd-numbered type it does not understand, it MAY safely ignore it.

## Rationale
This semantic allows for both forward-compatible extensions (odd) and
breaking/required upgrades (even) without requiring complex version
negotiation for every minor change.

Tags: #protocol #extensibility #versioning

## References
- Applied in: [Base messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- Applied in: [TLV format](202602131212-tlv-ensures-backward-compatibility.md)

## Backlinks
- [Tlv Ensures Backward Compatibility](202602131212-tlv-ensures-backward-compatibility.md)
- [16 Init Message Reveals Features](202602131238-16-init-message-reveals-features.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [Bolt 1 Message Requirements](202602141700-bolt-1-message-requirements.md)
