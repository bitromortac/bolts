# Quiescence Freezes Channel Updates

Channel Quiescence is a state where both peers agree to temporarily suspend any
new updates to the channel state. This is primarily used to perform complex
operations that require a stable state, such as splicing or dual-funding
upgrades, without the risk of concurrent modifications causing conflicts.

## The `stfu` Message
The process is initiated by sending the `stfu` (Type 2) message. Once a peer
sends `stfu`, it MUST NOT send any new `update_add_htlc`, `update_fulfill_htlc`,
or `update_fail_htlc` messages. Upon receiving `stfu`, the peer MUST respond
with its own `stfu` once it has finished clearing its pending updates.

## Resolving Quiescence
The channel is considered quiescent only when both peers have exchanged `stfu`
messages and all pending updates have been resolved (committed and revoked). The
state is terminated when a specific re-engagement message (defined by the
sub-protocol requiring quiescence) is sent.

Tags: #protocol #channel-state #synchronization #maintenance

## References
- Initiated by: [STFU message](202602131284-02-stfu-initiates-quiescence.md)
- Required for: [Channel v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)

## Backlinks
- [Normal Operation Uses Htlcs](202602131245-normal-operation-uses-htlcs.md)
- [02 Stfu Initiates Quiescence](202602131284-02-stfu-initiates-quiescence.md)
- [Quiescence Requirements](202602141745-quiescence-requirements.md)
