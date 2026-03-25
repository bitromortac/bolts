# Tx Remove Input Message Modifies Proposal

The `tx_remove_input` message (Type 68) allows a peer to revoke a previous UTXO
contribution during the interactive transaction construction. This is essential
for handling race conditions where a UTXO might become spent or unavailable
during the negotiation.

## Protocol Mechanics
When a node sends this message, it targets a specific `serial_id` corresponding
to an input it previously added. The peer MUST verify ownership of that serial
ID before removing the input from the provisional transaction set.

## Format
- `channel_id`: `channel_id`
- `u64`: `serial_id`

Tags: #protocol #message #transaction-construction

## References
- Protocol: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Addition: [Adding inputs](202602131244-66-tx-add-input-message-contributes-utxos.md)

## Backlinks
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
