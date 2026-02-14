# Funding Created Message Identifies Outpoint

The `funding_created` message (Type 34) is sent by the funder after receiving
`accept_channel`. It provides the transaction ID and output index of the funding
output.

## Format
- `32*byte`: `temporary_channel_id`
- `sha256`: `funding_txid`
- `u16`: `funding_output_index`
- `signature`: `signature`

## Requirements
- **Outpoint:** Must identify the funding transaction output.
- **Signature:** Must include a valid signature for the peer's commitment
  transaction.
- **Broadcast:** The funding transaction MUST NOT be broadcast until
  `funding_signed` is received.

Tags: #protocol #message #channel-establishment #v1

## References
- Constraints: [[202602141510-funding-created-requirements.md]]
- Part of: [[202602131226-v1-workflow-locks-parameters.md]]

## Backlinks
- [[202602131226-v1-workflow-locks-parameters.md]]
- [[202602141510-funding-created-requirements.md]]
