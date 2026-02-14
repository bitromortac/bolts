# Commitment Signed Updates State

The `commitment_signed` message (Type 132) is sent by a node to commit to
changes initiated by the peer (e.g., adding HTLCs). It contains signatures for
the peer's new commitment transaction.

## Format
- `channel_id`: `channel_id`
- `signature`: `signature`
- `u16`: `num_htlcs`
- `num_htlcs*signature`: `htlc_signature`

## Signatures
- **Commitment Signature:** Validates the peer's commitment transaction.
- **HTLC Signatures:** Signatures for all HTLC outputs in that transaction.

## Protocol Flow
1. Receive `update_` messages.
2. Send `commitment_signed`.
3. Wait for [[202602131276-133-revoke-and-ack-syncs-state.md]].

Tags: #protocol #message #state-update #commitment

## References
- Constraints: [[202602141610-commitment-signed-requirements.md]]
- Part of: [[202602131245-normal-operation-uses-htlcs.md]]

## Backlinks
- [[202602131245-normal-operation-uses-htlcs.md]]
- [[202602131262-channel-establishment-v2-supports-collaboration.md]]
- [[202602131276-133-revoke-and-ack-syncs-state.md]]
- [[202602141610-commitment-signed-requirements.md]]
- [[202602141615-revoke-and-ack-requirements.md]]
