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
3. Wait for [revoke_and_ack](202602131276-133-revoke-and-ack-syncs-state.md).

Tags: #protocol #message #state-update #commitment

## References
- Constraints: [Commitment constraints](202602141610-commitment-signed-requirements.md)
- Part of: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [Normal Operation Uses Htlcs](202602131245-normal-operation-uses-htlcs.md)
- [Channel Establishment V2 Supports Collaboration](202602131262-channel-establishment-v2-supports-collaboration.md)
- [133 Revoke And Ack Syncs State](202602131276-133-revoke-and-ack-syncs-state.md)
- [Commitment Signed Requirements](202602141610-commitment-signed-requirements.md)
- [Revoke And Ack Requirements](202602141615-revoke-and-ack-requirements.md)
