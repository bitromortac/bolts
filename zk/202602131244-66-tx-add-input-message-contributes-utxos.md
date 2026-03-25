# Tx Add Input Message Contributes UTXOs

The `tx_add_input` message (Type 66) is used during the interactive transaction
construction protocol to contribute a UTXO to the transaction being built.

## Format
- `channel_id`: `channel_id`
- `u64`: `serial_id`
- `u16`: `prevtx_len`
- `prevtx_len*byte`: `prevtx`
- `u32`: `prevtx_vout`
- `u32`: `sequence`

## Logic
Peers use this message to iteratively build a transaction. Each input MUST
have a unique `serial_id` for sorting. To prevent collisions, the initiator
MUST use even serial IDs, while the non-initiator MUST use odd serial IDs.
The `prevtx` field provides the full transaction being spent, which is
essential for verifying the input is non-malleable.

Tags: #protocol #message #transaction-construction

## References
- Protocol: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Mitigation: [Griefing mitigation](202602131224-liquidity-griefing-mitigation-protects-funds.md)

## Backlinks
- [68 Tx Remove Input Message Modifies Proposal](202602131246-68-tx-remove-input-message-modifies-proposal.md)
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
