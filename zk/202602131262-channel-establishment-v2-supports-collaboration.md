# Channel Establishment v2 Supports Collaboration

The v2 channel establishment protocol, also known as dual-funding, allows both
peers to contribute inputs to the funding transaction. This contrasts with v1
where only the opener funds the channel.

## Workflow
1. **Initiation:**
   [[202602131263-64-open-channel2-message-proposes-dual-funding.md]]
2. **Acceptance:**
   [[202602131264-65-accept-channel2-acknowledges-dual-funding.md]]
3. **Collaboration:**
   [[202602131261-interactive-transaction-construction-enables-collaboration.md]]
4. **Signatures:** [[202602131274-132-commitment-signed-updates-state.md]] and
   [[202602131249-71-tx-signatures-message-exchanges-witnesses.md]]
5. **Ready:** [[202602131230-36-channel-ready-activates-operation.md]]

## Benefits
- **Shared Funding:** Both peers can contribute liquidity.
- **RBF:** The funding transaction can be fee-bumped using
  [[202602131250-72-tx-init-rbf-message-requests-fee-increase.md]].
- **Privacy:** Breaks the assumption that all inputs belong to the opener.

Tags: #protocol #channel-establishment #v2 #dual-funding

## References
- Uses: [[202602131261-interactive-transaction-construction-enables-collaboration.md]]
- Uses: [[202602131263-64-open-channel2-message-proposes-dual-funding.md]]
- Uses: [[202602131264-65-accept-channel2-acknowledges-dual-funding.md]]

## Backlinks
- [[202602131200-Bolt-Defines-Layer-2-Protocol.md]]
- [[202602131230-36-channel-ready-activates-operation.md]]
- [[202602131257-quiescence-freezes-channel-updates.md]]
- [[202602131261-interactive-transaction-construction-enables-collaboration.md]]
- [[202602131263-64-open-channel2-message-proposes-dual-funding.md]]
- [[202602131264-65-accept-channel2-acknowledges-dual-funding.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- [[202602141720-open-channel2-requirements.md]]
- [[202602141725-accept-channel2-requirements.md]]
- [[202602141740-interactive-tx-requirements.md]]
