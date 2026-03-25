# Tx Add Output Message Contributes Outputs

The `tx_add_output` message (Type 67) is used during the interactive transaction
construction protocol to contribute a transaction output.

## Format
- `channel_id`: `channel_id`
- `u64`: `serial_id`
- `u64`: `sats`
- `u16`: `scriptlen`
- `scriptlen*byte`: `script`

## Logic
Similar to adding inputs, each output MUST have a unique `serial_id` for
sorting. The recipient MUST verify that the `sats` amount is above the
`dust_limit` and below the network's maximum money limit. The `script`
represents the `scriptPubKey` for the output, and while typically standard
(P2WSH, P2TR), non-standard scripts can be accepted if they follow protocol
rules.

Tags: #protocol #message #transaction-construction

## References
- Protocol: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Dust Limit: [Deterring cheating](202602131228-reserves-deter-cheating.md)

## Backlinks
- [Reserves Deter Cheating](202602131228-reserves-deter-cheating.md)
- [69 Tx Remove Output Message Modifies Proposal](202602131247-69-tx-remove-output-message-modifies-proposal.md)
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
