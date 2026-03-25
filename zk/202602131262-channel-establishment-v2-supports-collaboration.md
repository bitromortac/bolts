# Channel Establishment v2 Supports Collaboration

The v2 channel establishment protocol, also known as dual-funding, allows both
peers to contribute inputs to the funding transaction. This contrasts with v1
where only the opener funds the channel.

## Workflow
1. **Initiation:** [Open channel v2](202602131263-64-open-channel2-message-proposes-dual-funding.md)
2. **Acceptance:** [Accept channel v2](202602131264-65-accept-channel2-acknowledges-dual-funding.md)
3. **Collaboration:** [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
4. **Signatures:** [Commitment signed](202602131274-132-commitment-signed-updates-state.md) and [Witness exchange](202602131249-71-tx-signatures-message-exchanges-witnesses.md)
5. **Ready:** [Channel ready](202602131230-36-channel-ready-activates-operation.md)

## Benefits
- **Shared Funding:** Both peers can contribute liquidity.
- **RBF:** The funding transaction can be fee-bumped using
  [RBF initiation](202602131250-72-tx-init-rbf-message-requests-fee-increase.md).
- **Privacy:** Breaks the assumption that all inputs belong to the opener.

Tags: #protocol #channel-establishment #v2 #dual-funding

## References
- Uses: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Uses: [Open channel v2](202602131263-64-open-channel2-message-proposes-dual-funding.md)
- Uses: [Accept channel v2](202602131264-65-accept-channel2-acknowledges-dual-funding.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [36 Channel Ready Activates Operation](202602131230-36-channel-ready-activates-operation.md)
- [Quiescence Freezes Channel Updates](202602131257-quiescence-freezes-channel-updates.md)
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
- [64 Open Channel2 Message Proposes Dual Funding](202602131263-64-open-channel2-message-proposes-dual-funding.md)
- [65 Accept Channel2 Acknowledges Dual Funding](202602131264-65-accept-channel2-acknowledges-dual-funding.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [Open Channel2 Requirements](202602141720-open-channel2-requirements.md)
- [Accept Channel2 Requirements](202602141725-accept-channel2-requirements.md)
- [Interactive Tx Requirements](202602141740-interactive-tx-requirements.md)
