# Tx Abort Message Cancels Negotiation

The `tx_abort` message (Type 74) allows for the cancellation of an in-progress
transaction negotiation without failing the entire channel.

## Format
- `channel_id`: `channel_id`
- `u16`: `len`
- `len*byte`: `data`

## Logic
Either peer can send this message if they wish to cancel the current
negotiation. The recipient MUST echo back `tx_abort` to acknowledge the
cancellation. This message is distinct from the `error` message as it allows
nodes to return to a stable state rather than forcing a channel close. If a node
has already transmitted signatures, they MUST NOT forget the negotiation until
the inputs are spent elsewhere.

Tags: #protocol #message #transaction-construction #error-handling

## References
- Logic: [[202602131231-abort-logic-cancels-negotiation.md]]
- Protocol:
  [[202602131261-interactive-transaction-construction-enables-collaboration.md]]

## Backlinks
- [[202602131231-abort-logic-cancels-negotiation.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
