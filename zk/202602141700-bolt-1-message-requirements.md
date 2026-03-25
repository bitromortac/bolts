# BOLT 1 Message Requirements

This Zettel captures the general requirements for all Lightning messages defined
in BOLT #1.

## Sending Node Constraints
- **Even Types:** MUST NOT send an evenly-typed message not listed in the
  specification without prior negotiation.
- **TLV Records:** MUST NOT send evenly-typed TLV records in the `extension`
  without prior negotiation.
- **Negotiated Options:** MUST include all fields annotated with a negotiated
  option.
- **Custom Messages:** SHOULD pick random `type` identifiers for custom
  messages. SHOULD use odd `type` identifiers if the message is optional for the
  receiver, and even if it is mandatory.

## Receiving Node Constraints
- **Unknown Odd Types:** MUST ignore any message with an unknown odd `type`.
- **Unknown Even Types:** MUST close the connection if an unknown even `type` is
  received. MAY fail associated channels.
- **Insufficient Length:** MUST close the connection if a known message has
  insufficient length for its defined contents.
- **Invalid Extensions:** MUST close the connection if a message extension (TLV
  stream) is invalid.

Tags: #requirement #bolt-1 #messaging #protocol

## References
- Protocol Definition: [Base protocol](202602131271-bolt-1-base-protocol-defines-messaging.md)
- Format Logic: [Odd rule](202602131211-odd-rule-enables-extensibility.md)

## Backlinks
- [Bolt 1 Requirements](202602141540-Bolt-1-requirements.md)
