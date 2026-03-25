# Interactive Construction Workflow

The interactive transaction construction process follows a specific state
machine to ensure both peers agree on the transaction inputs and outputs.

## State Transitions
1. **Initialization:** Starts with `open_channel2` and `accept_channel2`.
2. **Negotiation:** Peers exchange `tx_add_input`, `tx_add_output`,
   `tx_remove_input`, and `tx_remove_output`.
3. **Completion:** Peers exchange `tx_complete` when satisfied.
4. **Signing:** Once both send `tx_complete`, they exchange signatures.

## Concurrency
Multiple negotiation sessions can occur simultaneously for different channels,
even if they result in a single funded transaction.

Tags: #protocol #transaction #workflow

## References
- Implementation details: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)

## Backlinks
- [Dual Funded Establishment Allows Collaboration](202602131222-dual-funded-establishment-allows-collaboration.md)
- [73 Tx Ack Rbf Message Accepts Fee Increase](202602131251-73-tx-ack-rbf-message-accepts-fee-increase.md)
