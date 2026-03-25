# BOLT #2: Peer Protocol manages Channels

The Peer Protocol defines the lifecycle of a channel through three phases:
establishment, normal operation, and closing.

## Phases
1. **Establishment:** Handshake and parameter locking.
   - v1 (Legacy): [v1 establishment](202602131226-v1-workflow-locks-parameters.md)
   - v2 (Dual Funded): [v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)
2. **Normal Operation:** [Normal operation](202602131245-normal-operation-uses-htlcs.md)
   - Facilitates mutual exchange of funds via HTLCs.
3. **Closing:** [Channel closure](202602131260-channel-closure-methods-enforce-integrity.md)
   - Mutual or unilateral channel termination.

## Core Mechanisms
- **Identification:** [Channel ID](202602131259-channel-id-uniquely-identifies-channels.md)
- **Collaboration:** [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- **Stability:** [Channel reestablish](202602131254-136-channel-reestablish-message-synchronizes-reconnection.md)

Tags: #bolt #specification #channel #lifecycle #protocol

## References
- Parent: [Layer 2 protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- Requirements: [BOLT #2 requirements](202602141530-Bolt-2-requirements.md)
- Preceded by: [Base messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- Shutdown: [Shutdown message](202602131267-38-shutdown-message-initiates-channel-close.md)
- Fees: [Closing signed](202602131255-39-closing-signed-message-negotiates-fees.md)
- RBF: [RBF initiation](202602131250-72-tx-init-rbf-message-requests-fee-increase.md)
- Abort: [Transaction abort](202602131252-74-tx-abort-message-cancels-negotiation.md)
- Simple Close: [Closing complete](202602131287-40-closing-complete-message-negotiates-close.md) and [Closing sig](202602131288-41-closing-sig-message-signs-close.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Channels Facilitate Mutual Exchange](202602131202-channels-facilitate-mutual-exchange.md)
- [V1 Workflow Locks Parameters](202602131226-v1-workflow-locks-parameters.md)
- [38 Shutdown Message Initiates Channel Close](202602131267-38-shutdown-message-initiates-channel-close.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
