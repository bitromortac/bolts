# v1 Workflow Locks Parameters

The v1 channel establishment workflow involves a 6-step message exchange to lock
in channel parameters, create the funding transaction, and exchange signatures.

## Workflow
1. **Open:** Initiator sends
   [[202602131273-32-open-channel-message-proposes-parameters.md]].
2. **Accept:** Responder sends
   [[202602131241-33-accept-channel-acknowledges-open.md]].
3. **Fund:** Initiator sends
   [[202602131242-34-funding-created-message-identifies-outpoint.md]].
4. **Sign:** Responder sends
   [[202602131243-35-funding-signed-message-completes-signatures.md]].
5. **Ready:** Both send [[202602131230-36-channel-ready-activates-operation.md]].

## Key Constraints
- **Single Funder:** Only the initiator contributes funds.
- **Parameters:** Locked in `open_channel` and `accept_channel`.
- **Channel ID:** Derived from funding outpoint.

Tags: #protocol #channel-establishment #v1

## References
- Defined in: [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- Uses: [[202602131259-channel-id-uniquely-identifies-channels.md]]
- Uses: [[202602131273-32-open-channel-message-proposes-parameters.md]]

## Backlinks
- [[202602131200-Bolt-Defines-Layer-2-Protocol.md]]
- [[202602131227-open-parameters-propose-constraints.md]]
- [[202602131230-36-channel-ready-activates-operation.md]]
- [[202602131241-33-accept-channel-acknowledges-open.md]]
- [[202602131242-34-funding-created-message-identifies-outpoint.md]]
- [[202602131243-35-funding-signed-message-completes-signatures.md]]
- [[202602131259-channel-id-uniquely-identifies-channels.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- [[202602131273-32-open-channel-message-proposes-parameters.md]]
- [[202602141510-funding-created-requirements.md]]
- [[202602141515-funding-signed-requirements.md]]
- [[202602141520-channel-ready-requirements.md]]
