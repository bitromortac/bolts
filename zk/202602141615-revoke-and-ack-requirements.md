# Revoke and Ack Requirements

The `revoke_and_ack` message (Type 133) is sent to acknowledge the receipt of a
`commitment_signed` message and to revoke the previous commitment state.

## Sending Node Constraints
- **Secret:** MUST set `per_commitment_secret` to the secret for the last
  commitment transaction.
- **Next Point:** MUST set `next_per_commitment_point` to the point for the next
  commitment transaction.
- **Order:** MUST NOT send `revoke_and_ack` before receiving a valid
  `commitment_signed`.

## Receiving Node Constraints
- **Validation:** MUST validate that the `per_commitment_secret` generates the
  previous `per_commitment_point`.
- **Secret Storage:** MUST store the revoked secret (typically using a compact
  storage structure).
- **Penalty Logic:** If the peer broadcasts the revoked state, the node can now
  derive the revocation private key.
- **Next Point:** MUST use the `next_per_commitment_point` for the *next*
  `commitment_signed` it generates for the peer.

## Rationale
The asynchronous nature of updates requires this acknowledgment to ensure both
peers have converged on the same state before proceeding with further updates.

Tags: #requirement #bolt-2 #revocation #operation

## References
- Defined in: [Revoke and ack](202602131276-133-revoke-and-ack-syncs-state.md)
- Logic: [Normal operation](202602131245-normal-operation-uses-htlcs.md)
- Responds to: [Commitment message](202602131274-132-commitment-signed-updates-state.md)

## Backlinks
- [133 Revoke And Ack Syncs State](202602131276-133-revoke-and-ack-syncs-state.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
