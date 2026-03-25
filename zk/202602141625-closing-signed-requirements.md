# Closing Signed Requirements

The `closing_signed` message (Type 39) is used in the legacy closing negotiation
to agree on a final fee for the closing transaction.

## Sending Node Constraints
- **Trigger:** SHOULD send `closing_signed` after `shutdown` and all HTLCs are
  resolved.
- **Fee Estimate:** SHOULD set `fee_satoshis` based on the estimated cost of
  inclusion in a block.
- **Fee Range:** SHOULD set `fee_range` to define the acceptable min/max fees.
- **Timeout:** MUST fail the channel if a response is not received within a
  reasonable time.
- **Signature:** MUST provide a valid Bitcoin signature for the closing
  transaction.

## Receiving Node Constraints
- **Validation:** MUST validate the `signature` against the proposed closing
  transaction variants.
- **Agreement:** If the proposed `fee_satoshis` matches the previous offer or
  falls within the `fee_range`, the node SHOULD sign and broadcast the
  transaction.
- **No Overlap:** If `fee_range` has no overlap, SHOULD warn and MUST fail the
  channel if no resolution is reached.
- **Funder Logic:** If the funder, and the fee is in the overlap, MUST reply
  with the same `fee_satoshis`.
- **Non-Funder Logic:** MUST NOT change its fee if it has already sent a
  `closing_signed` and the funder's fee doesn't match.

## Rationale
The iterative negotiation allows nodes with different fee estimates to converge
on a single value without requiring a central oracle or complex pre-commitment
of fees.

Tags: #requirement #bolt-2 #closing #lifecycle

## References
- Defined in: [Closing signed message](202602131255-39-closing-signed-message-negotiates-fees.md)
- Logic: [Closure methods](202602131260-channel-closure-methods-enforce-integrity.md)
- Preceded by: [Shutdown requirements](202602141620-shutdown-requirements.md)

## Backlinks
- [39 Closing Signed Message Negotiates Fees](202602131255-39-closing-signed-message-negotiates-fees.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
