# Normal Operation Uses HTLCs

Once both nodes have exchanged
[[202602131230-36-channel-ready-activates-operation.md]], the channel enters normal
operating mode. This phase is characterized by the exchange of Hashed Time
Locked Contracts (HTLCs) to execute payments and forward funds through the
network.

## Update Mechanism
Changes are sent in batches, with one or more `update_` messages (like
[[202602131275-128-update-add-htlc-proposes-payment.md]]) followed by a
[[202602131274-132-commitment-signed-updates-state.md]] message. This process
ensures that both peers synchronize their off-chain balance and HTLC state.

## State Commitment
Updates apply to the *other node's* commitment transaction first. The local node
only adds those updates to its own commitment transaction when the remote node
acknowledges them via [[202602131276-133-revoke-and-ack-syncs-state.md]]. This
turn-based commitment cycle maintains trustless synchronization.

Tags: #protocol #lifecycle #operation #htlc

## References
- Entry: [[202602131230-36-channel-ready-activates-operation.md]]
- Quiescence: [[202602131257-quiescence-freezes-channel-updates.md]]
- Dust Exposure: [[202602131269-max-dust-htlc-exposure-protects-channels.md]]
- Fees: [[202602131253-134-update-fee-message-synchronizes-rates.md]]

## Backlinks
- [[202602131230-36-channel-ready-activates-operation.md]]
- [[202602131253-134-update-fee-message-synchronizes-rates.md]]
- [[202602131265-130-update-fulfill-htlc-supplies-preimage.md]]
- [[202602131269-max-dust-htlc-exposure-protects-channels.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- [[202602131274-132-commitment-signed-updates-state.md]]
- [[202602131275-128-update-add-htlc-proposes-payment.md]]
- [[202602131276-133-revoke-and-ack-syncs-state.md]]
- [[202602131286-135-update-fail-malformed-htlc-reports-parsing-errors.md]]
- [[202602141550-update-add-htlc-requirements.md]]
- [[202602141555-update-fulfill-htlc-requirements.md]]
- [[202602141600-update-fail-htlc-requirements.md]]
- [[202602141610-commitment-signed-requirements.md]]
- [[202602141615-revoke-and-ack-requirements.md]]
