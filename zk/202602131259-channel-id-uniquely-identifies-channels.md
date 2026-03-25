# Channel ID Uniquely Identifies Channels

The `channel_id` is a 32-byte value that uniquely identifies a channel. Its
definition depends on the establishment version.

## Derivation v1
For channels established via [v1 establishment](202602131226-v1-workflow-locks-parameters.md),
it is derived from the funding transaction: `SHA256(funding_txid ||
funding_output_index)`. This binds the ID to the on-chain anchor.

## Derivation v2
For [dual-funded establishment](202602131222-dual-funded-establishment-allows-collaboration.md),
it is derived from the revocation basepoints:
`SHA256(lesser_basepoint || greater_basepoint)`. This decouples the ID from the
transaction, allowing for more flexible funding (e.g., RBF).

## Temporary ID
Prior to establishment, a `temporary_channel_id` (a random nonce) is used to
reference the channel during negotiation.

Tags: #protocol #identifier #channel #v1 #v2

## References
- Used in: [Open channel message](202602131273-32-open-channel-message-proposes-parameters.md)
- Used in: [Accept channel](202602131241-33-accept-channel-acknowledges-open.md)

## Backlinks
- [Channel Id Derivation Varies By Version](202602131220-channel-id-derivation-varies-by-version.md)
- [V1 Workflow Locks Parameters](202602131226-v1-workflow-locks-parameters.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
