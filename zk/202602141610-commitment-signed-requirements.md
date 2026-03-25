# Commitment Signed Requirements

The `commitment_signed` message (Type 132) is sent by a node to apply pending
updates and sign the remote commitment transaction.

## Sending Node Constraints
- **Updates Required:** MUST NOT send a `commitment_signed` message that does
  not include any updates.
- **Signatures:** MUST include one `htlc_signature` for every HTLC transaction
  corresponding to the ordering of the commitment transaction.
- **Fee Changes:** MAY send `commitment_signed` even if only the fee has
  changed.
- **Liveness:** SHOULD use `ping` and wait for `pong` before sending if the peer
  has been silent recently.

## Receiving Node Constraints
- **Validation:** MUST validate the `signature` against the local commitment
  transaction.
- **HTLC Count:** MUST check that `num_htlcs` matches the actual number of HTLC
  outputs.
- **HTLC Signatures:** MUST validate every `htlc_signature` for the
  corresponding HTLC transaction.
- **Error Handling:** MUST fail the channel (or close connection) if any
  signature is invalid or the count is mismatched.
- **Response:** MUST respond with a `revoke_and_ack` message upon successful
  validation.

## Rationale
Restricting messages to those with actual updates prevents spam and indicates
protocol conformance.

Tags: #requirement #bolt-2 #commitment #operation

## References
- Defined in: [Commitment message](202602131274-132-commitment-signed-updates-state.md)
- Logic: [Normal operation](202602131245-normal-operation-uses-htlcs.md)
- Response: [Revoke and ack](202602131276-133-revoke-and-ack-syncs-state.md)

## Backlinks
- [132 Commitment Signed Updates State](202602131274-132-commitment-signed-updates-state.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
