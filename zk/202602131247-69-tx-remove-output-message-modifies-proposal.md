# Tx Remove Output Message Modifies Proposal

The `tx_remove_output` message (Type 69) enables the dynamic pruning of
transaction outputs during the construction phase. This is primarily used to
adjust payment destinations or remove change outputs that are no longer valid
due to input changes.

## Protocol Mechanics
Sending this message for a given `serial_id` signals that the specific output
should be discarded from the shared transaction state. It does not affect
inputs.

## Format
- `channel_id`: `channel_id`
- `u64`: `serial_id`

Tags: #protocol #message #transaction-construction

## References
- Protocol: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Addition: [Adding outputs](202602131258-67-tx-add-output-message-contributes-outputs.md)

## Backlinks
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
