# Revoke and Ack Syncs State

The `revoke_and_ack` message (Type 133) is the acknowledgement of the
`commitment_signed` message. It revokes the previous commitment transaction
by revealing the revocation key (per-commitment secret).

## Purpose
- **Validation:** Confirms receipt and validity of the new commitment.
- **Revocation:** Invalidates the old state, preventing cheating.
- **Progress:** Allows the node to apply pending updates to its own commitment.

## Format
- `channel_id`: `channel_id`
- `32*byte`: `per_commitment_secret`
- `point`: `next_per_commitment_point`

## Data
- `per_commitment_secret`: The key to the revoked commitment.
- `next_per_commitment_point`: The key for the *next* commitment.

Tags: #protocol #message #revocation #state-update

## References
- Responds to: [Commitment signed](202602131274-132-commitment-signed-updates-state.md)
- Constraints: [Revoke and ack constraints](202602141615-revoke-and-ack-requirements.md)
- Part of: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [Per Commitment Secret Derives Keys](202602131218-per-commitment-secret-derives-keys.md)
- [Normal Operation Uses Htlcs](202602131245-normal-operation-uses-htlcs.md)
- [132 Commitment Signed Updates State](202602131274-132-commitment-signed-updates-state.md)
- [Commitment Signed Requirements](202602141610-commitment-signed-requirements.md)
- [Revoke And Ack Requirements](202602141615-revoke-and-ack-requirements.md)
