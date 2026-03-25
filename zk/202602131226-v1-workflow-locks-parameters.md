# v1 Workflow Locks Parameters

The v1 channel establishment workflow involves a 6-step message exchange to lock
in channel parameters, create the funding transaction, and exchange signatures.

## Workflow
1. **Open:** Initiator sends [open_channel](202602131273-32-open-channel-message-proposes-parameters.md).
2. **Accept:** Responder sends [accept_channel](202602131241-33-accept-channel-acknowledges-open.md).
3. **Fund:** Initiator sends [funding_created](202602131242-34-funding-created-message-identifies-outpoint.md).
4. **Sign:** Responder sends [funding_signed](202602131243-35-funding-signed-message-completes-signatures.md).
5. **Ready:** Both send [channel_ready](202602131230-36-channel-ready-activates-operation.md).

## Key Constraints
- **Single Funder:** Only the initiator contributes funds.
- **Parameters:** Locked in `open_channel` and `accept_channel`.
- **Channel ID:** Derived from funding outpoint.

Tags: #protocol #channel-establishment #v1

## References
- Defined in: [Peer protocol](202602131272-bolt-2-peer-protocol-manages-channels.md)
- Uses: [Channel identification](202602131259-channel-id-uniquely-identifies-channels.md)
- Uses: [Open channel message](202602131273-32-open-channel-message-proposes-parameters.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Open Parameters Propose Constraints](202602131227-open-parameters-propose-constraints.md)
- [36 Channel Ready Activates Operation](202602131230-36-channel-ready-activates-operation.md)
- [33 Accept Channel Acknowledges Open](202602131241-33-accept-channel-acknowledges-open.md)
- [34 Funding Created Message Identifies Outpoint](202602131242-34-funding-created-message-identifies-outpoint.md)
- [35 Funding Signed Message Completes Signatures](202602131243-35-funding-signed-message-completes-signatures.md)
- [Channel Id Uniquely Identifies Channels](202602131259-channel-id-uniquely-identifies-channels.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [32 Open Channel Message Proposes Parameters](202602131273-32-open-channel-message-proposes-parameters.md)
- [Funding Created Requirements](202602141510-funding-created-requirements.md)
- [Funding Signed Requirements](202602141515-funding-signed-requirements.md)
- [Channel Ready Requirements](202602141520-channel-ready-requirements.md)
