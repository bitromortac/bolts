# BOLT: Defines Layer 2 Protocol for Bitcoin

The Basis of Lightning Technology (BOLT) is a suite of specifications that
define the Lightning Network, a Layer 2 scaling solution for Bitcoin.

## Documentation Objectives
- **1:1 Mapping:** The Zettelkasten MUST provide a complete, atomic mapping of
  BOLT #1 and BOLT #2 specifications.
- **Implementation Ready:** A developer MUST be able to implement the protocol
  strictly by following the Zettelkasten, treating it as the primary source of
  truth.
- **Formalities:** All Zettels MUST adhere to the structural and semantic rules
  defined in [[202602142000-zettel-spec-mapping-rules.md]].

## Core Entry Points
- Messaging Protocol: [[202602131271-bolt-1-base-protocol-defines-messaging.md]]
- Requirements: [[202602141545-Bolt-protocol-requirements.md]]
- BOLT #2: [[202602131272-bolt-2-peer-protocol-manages-channels.md]]

## Domain Concepts
- Network Agents: [[202602131234-lightning-node-acts-as-network-agent.md]]
- Peer Communication:
  [[202602131235-lightning-peer-facilitates-communication.md]]
- Persistent Storage: [[202602131233-peer-storage-backs-up-critical-data.md]]
- Payments: [[202602131201-lightning-enables-fast-payments.md]]
- Channels: [[202602131202-channels-facilitate-mutual-exchange.md]]
- Invoices: [[202602131206-invoices-encode-payment-purpose.md]]
- Nodes Discovery: [[202602131205-nodes-discover-topology-via-gossip.md]]
- Onion Routing: [[202602131285-onion-routing-ensures-privacy.md]]
- Conditional Payments:
  [[202602131203-conditional-payments-connect-networks.md]]
- Interactive Construction:
  [[202602131261-interactive-transaction-construction-enables-collaboration.md]]

## Protocols
- Ping/Pong: [[202602131256-19-pong-message-acknowledges-liveness.md]]
- Errors: [[202602131240-17-error-message-reports-fatal-failures.md]]
- Establishment: [[202602131226-v1-workflow-locks-parameters.md]] and
  [[202602131262-channel-establishment-v2-supports-collaboration.md]]
- HTLC Fulfill: [[202602131265-130-update-fulfill-htlc-supplies-preimage.md]]
- HTLC Fail: [[202602131266-131-update-fail-htlc-reports-failure.md]]
- Closure: [[202602131260-channel-closure-methods-enforce-integrity.md]]

Tags: #bolt #lightning #protocol #index #entry-point

## References
- Specification: [Lightning RFC](https://github.com/lightningnetwork/lightning-rfc)

## Backlinks
- [[202602131201-lightning-enables-fast-payments.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- [[202602141545-Bolt-protocol-requirements.md]]
