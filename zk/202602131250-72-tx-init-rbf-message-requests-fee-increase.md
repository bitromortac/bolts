# Tx Init RBF Message Requests Fee Increase

The `tx_init_rbf` message (Type 72) initiates a Replace-By-Fee (RBF) update for
a completed transaction negotiation.

## Format
- `channel_id`: `channel_id`
- `u32`: `locktime`
- `u32`: `feerate`
- `tx_init_rbf_tlvs`: `tlvs`

### TLV Types
- `0`: `funding_output_contribution` (s64)
- `2`: `require_confirmed_inputs`

## Logic
The message proposes a higher feerate (at least 25/24 times the previous one) to
ensure the transaction can be replaced on the network. The sender can
optionally contribute more to the funding output or require that only confirmed
inputs be used in the next negotiation phase.

Tags: #protocol #message #transaction-construction #rbf

## References
- RBF Logic: [Interactive updates](202602131229-interactive-updates-enable-replacement.md)
- Acknowledgement: [Tx ack RBF](202602131251-73-tx-ack-rbf-message-accepts-fee-increase.md)

## Backlinks
- [Interactive Updates Enable Replacement](202602131229-interactive-updates-enable-replacement.md)
- [73 Tx Ack Rbf Message Accepts Fee Increase](202602131251-73-tx-ack-rbf-message-accepts-fee-increase.md)
- [Channel Establishment V2 Supports Collaboration](202602131262-channel-establishment-v2-supports-collaboration.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
