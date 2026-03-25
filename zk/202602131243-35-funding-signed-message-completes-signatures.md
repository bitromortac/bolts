# Funding Signed Message Completes Signatures

The `funding_signed` message (Type 35) is the final signature exchange in the
legacy channel establishment protocol (v1). It provides the funder with the
signature needed for their version of the initial commitment transaction.

## Format
- `channel_id`: `channel_id`
- `signature`: `signature`

## Requirements
The `channel_id` is derived from the funding transaction's TXID and output
index. Upon receiving a valid signature, the funder is now safe to broadcast
the funding transaction to the Bitcoin network, as both parties have a valid
commitment state they can use to recover funds.

Tags: #protocol #message #channel-establishment #v1

## References
- Constraints: [Funding signed constraints](202602141515-funding-signed-requirements.md)
- Part of: [v1 establishment](202602131226-v1-workflow-locks-parameters.md)
- IDs: [Channel ID derivation](202602131220-channel-id-derivation-varies-by-version.md)
- Activation: [Channel ready](202602131230-36-channel-ready-activates-operation.md)

## Backlinks
- [V1 Workflow Locks Parameters](202602131226-v1-workflow-locks-parameters.md)
- [Funding Signed Requirements](202602141515-funding-signed-requirements.md)
