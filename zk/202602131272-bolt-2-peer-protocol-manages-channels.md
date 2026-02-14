# BOLT #2: Peer Protocol manages Channels

The Peer Protocol defines the lifecycle of a channel through three phases:
establishment, normal operation, and closing.

## Phases
1. **Establishment:** Handshake and parameter locking.
   - v1 (Legacy): [[202602131226-v1-workflow-locks-parameters.md]]
   - v2 (Dual Funded):
     [[202602131262-channel-establishment-v2-supports-collaboration.md]]
2. **Normal Operation:** [[202602131245-normal-operation-uses-htlcs.md]]
   - Facilitates mutual exchange of funds via HTLCs.
3. **Closing:** [[202602131260-channel-closure-methods-enforce-integrity.md]]
   - Mutual or unilateral channel termination.

## Core Mechanisms
- **Identification:**
  [[202602131259-channel-id-uniquely-identifies-channels.md]]
- **Collaboration:**
  [[202602131261-interactive-transaction-construction-enables-collaboration.md]]
- **Stability:**
  [[202602131254-136-channel-reestablish-message-synchronizes-reconnection.md]]

Tags: #bolt #specification #channel #lifecycle #protocol

## References
- Parent: [[202602131200-Bolt-Defines-Layer-2-Protocol.md]]
- Requirements: [[202602141530-Bolt-2-requirements.md]]
- Preceded by: [[202602131271-bolt-1-base-protocol-defines-messaging.md]]
- Shutdown: [[202602131267-38-shutdown-message-initiates-channel-close.md]]
- Fees: [[202602131255-39-closing-signed-message-negotiates-fees.md]]
- RBF: [[202602131250-72-tx-init-rbf-message-requests-fee-increase.md]]
- Abort: [[202602131252-74-tx-abort-message-cancels-negotiation.md]]
- Simple Close: [[202602131287-40-closing-complete-message-negotiates-close.md]]
  and [[202602131288-41-closing-sig-message-signs-close.md]]

## Backlinks
- [[202602131200-Bolt-Defines-Layer-2-Protocol.md]]
- [[202602131226-v1-workflow-locks-parameters.md]]
- [[202602131267-38-shutdown-message-initiates-channel-close.md]]
- [[202602131271-bolt-1-base-protocol-defines-messaging.md]]
- [[202602141530-Bolt-2-requirements.md]]
