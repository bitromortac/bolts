# Error Message Reports Fatal Failures

The `error` message (Type 17) signals a critical failure that requires
immediate action, often leading to the closure of a channel or connection.

## Format
- `channel_id`: `channel_id`
- `u16`: `len`
- `len*byte`: `data`

## Usage
If `channel_id` is 0, the error applies to all channels with the peer. Upon
receipt, the node MUST fail the referenced channel(s) and close the
connection if the error is critical. This is distinct from
[warning messages](202602131239-warning-message-alerts-anomalies.md), which
handle recoverable issues.

Tags: #protocol #message #error-handling #channel-management

## References
- Defined in: [Setup messages](202602131213-setup-messages-coordinate-connection.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Setup Messages Coordinate Connection](202602131213-setup-messages-coordinate-connection.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
