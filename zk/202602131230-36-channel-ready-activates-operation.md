# Channel Ready Activates Operation

The `channel_ready` message (Type 36) indicates that the funding transaction
has reached sufficient depth on-chain. Once both nodes have exchanged this
message, the channel enters [[202602131245-normal-operation-uses-htlcs.md]].

## Format
- `channel_id`: `channel_id`
- `point`: `second_per_commitment_point`
- `channel_ready_tlvs`: `tlvs`

### TLV Types
- `1`: `short_channel_id` (alias)

## Requirements
- **Depth:** Non-funders SHOULD wait for `minimum_depth` confirmations.
- **Keys:** Includes the `second_per_commitment_point` for future state updates.
- **Aliases:** Nodes MAY provide a `short_channel_id` alias for private routing.

## Transition
Receipt of this message signals that the channel is no longer in the
establishment phase and can now be used for routing payments.

Tags: #protocol #message #lifecycle #activation

## References
- Constraints: [[202602141520-channel-ready-requirements.md]]
- Part of: [[202602131226-v1-workflow-locks-parameters.md]]
- Part of: [[202602131262-channel-establishment-v2-supports-collaboration.md]]

## Backlinks
- [[202602131226-v1-workflow-locks-parameters.md]]
- [[202602131243-35-funding-signed-message-completes-signatures.md]]
- [[202602131245-normal-operation-uses-htlcs.md]]
- [[202602131262-channel-establishment-v2-supports-collaboration.md]]
- [[202602141520-channel-ready-requirements.md]]
