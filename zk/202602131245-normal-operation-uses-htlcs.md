# Normal Operation Uses HTLCs

Once both nodes have exchanged
[channel_ready](202602131230-36-channel-ready-activates-operation.md), the
channel enters normal operating mode. This phase is characterized by the
exchange of Hashed Time Locked Contracts (HTLCs) to execute payments and forward
funds through the network.

## Update Mechanism
Changes are sent in batches, with one or more `update_` messages (like
[update_add_htlc](202602131275-128-update-add-htlc-proposes-payment.md))
followed by a [commitment_signed](202602131274-132-commitment-signed-updates-state.md)
message. This process ensures that both peers synchronize their off-chain
balance and HTLC state.

## State Commitment
Updates apply to the *other node's* commitment transaction first. The local node
only adds those updates to its own commitment transaction when the remote node
acknowledges them via [revoke_and_ack](202602131276-133-revoke-and-ack-syncs-state.md).
This turn-based commitment cycle maintains trustless synchronization.

Tags: #protocol #lifecycle #operation #htlc

## References
- Entry: [Channel ready](202602131230-36-channel-ready-activates-operation.md)
- Quiescence: [Quiescence protocol](202602131257-quiescence-freezes-channel-updates.md)
- Dust Exposure: [Dust exposure](202602131269-max-dust-htlc-exposure-protects-channels.md)
- Fees: [Update fee](202602131253-134-update-fee-message-synchronizes-rates.md)

## Backlinks
- [36 Channel Ready Activates Operation](202602131230-36-channel-ready-activates-operation.md)
- [134 Update Fee Message Synchronizes Rates](202602131253-134-update-fee-message-synchronizes-rates.md)
- [130 Update Fulfill Htlc Supplies Preimage](202602131265-130-update-fulfill-htlc-supplies-preimage.md)
- [Max Dust Htlc Exposure Protects Channels](202602131269-max-dust-htlc-exposure-protects-channels.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [132 Commitment Signed Updates State](202602131274-132-commitment-signed-updates-state.md)
- [128 Update Add Htlc Proposes Payment](202602131275-128-update-add-htlc-proposes-payment.md)
- [133 Revoke And Ack Syncs State](202602131276-133-revoke-and-ack-syncs-state.md)
- [135 Update Fail Malformed Htlc Reports Parsing Errors](202602131286-135-update-fail-malformed-htlc-reports-parsing-errors.md)
- [Update Add Htlc Requirements](202602141550-update-add-htlc-requirements.md)
- [Update Fulfill Htlc Requirements](202602141555-update-fulfill-htlc-requirements.md)
- [Update Fail Htlc Requirements](202602141600-update-fail-htlc-requirements.md)
- [Commitment Signed Requirements](202602141610-commitment-signed-requirements.md)
- [Revoke And Ack Requirements](202602141615-revoke-and-ack-requirements.md)
