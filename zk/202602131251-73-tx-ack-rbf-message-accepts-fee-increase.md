# Tx Ack RBF Message Accepts Fee Increase

The `tx_ack_rbf` message (Type 73) is used to acknowledge an RBF update request
during interactive transaction construction.

## Format
- `channel_id`: `channel_id`
- `tx_ack_rbf_tlvs`: `tlvs`

### TLV Types
- `0`: `funding_output_contribution` (s64)
- `2`: `require_confirmed_inputs`

## Logic
By sending this message, the recipient agrees to restart the interactive
transaction construction protocol with the new feerate proposed in
`tx_init_rbf`. They can also propose their own changes to the funding output
contribution or set constraints on the types of inputs to be used.

Tags: #protocol #message #transaction-construction #rbf

## References
- Protocol: [Interactive construction](202602131221-interactive-construction-builds-txs-collaborative.md)
- Request: [RBF initiation](202602131250-72-tx-init-rbf-message-requests-fee-increase.md)

## Backlinks
- [72 Tx Init Rbf Message Requests Fee Increase](202602131250-72-tx-init-rbf-message-requests-fee-increase.md)
