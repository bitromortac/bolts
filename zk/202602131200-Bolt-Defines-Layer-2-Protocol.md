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
  defined in [Mapping rules](202602142000-zettel-spec-mapping-rules.md).
- **Automation:** We use [Automated
  Comparators](202603251210-automated-comparators-reconcile-specifications.md)
  to ensure the map and territory remain in sync.

## Core Entry Points
- Messaging Protocol: [Base protocol](202602131271-bolt-1-base-protocol-defines-messaging.md)
- Requirements: [BOLT requirements](202602141545-Bolt-protocol-requirements.md)
- BOLT #2: [Peer protocol](202602131272-bolt-2-peer-protocol-manages-channels.md)

## Domain Concepts
- Network Agents: [Lightning node](202602131234-lightning-node-acts-as-network-agent.md)
- Peer Communication: [Lightning peer](202602131235-lightning-peer-facilitates-communication.md)
- Persistent Storage: [Peer storage](202602131233-peer-storage-backs-up-critical-data.md)
- Payments: [Lightning payments](202602131201-lightning-enables-fast-payments.md)
- Channels: [Payment channels](202602131202-channels-facilitate-mutual-exchange.md)
- Invoices: [Invoices](202602131206-invoices-encode-payment-purpose.md)
  (see also [BOLT 11 Lifecycle](202603251200-bolt-11-payment-lifecycle.md))
- Nodes Discovery: [Nodes discovery](202602131205-nodes-discover-topology-via-gossip.md)
- Onion Routing: [Onion routing](202602131285-onion-routing-ensures-privacy.md)
- Conditional Payments: [Conditional payments](202602131203-conditional-payments-connect-networks.md)
- BOLT 12: [Offers protocol](202603251215-Bolt-12-offers-protocol.md)
- Interactive Construction: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)

## Protocols
- Ping/Pong: [Pong message](202602131256-19-pong-message-acknowledges-liveness.md)
- Errors: [Error message](202602131240-17-error-message-reports-fatal-failures.md)
- Establishment: [v1 establishment](202602131226-v1-workflow-locks-parameters.md) and [v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)
- HTLC Fulfill: [HTLC fulfill](202602131265-130-update-fulfill-htlc-supplies-preimage.md)
- HTLC Fail: [HTLC fail](202602131266-131-update-fail-htlc-reports-failure.md)
- Closure: [Channel closure](202602131260-channel-closure-methods-enforce-integrity.md)

Tags: #bolt #lightning #protocol #index #entry-point

## References
- Specification: [Lightning RFC](https://github.com/lightningnetwork/lightning-rfc)

## Backlinks
- [Lightning Enables Fast Payments](202602131201-lightning-enables-fast-payments.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [Bolt Protocol Requirements](202602141545-Bolt-protocol-requirements.md)
- [Zettel Spec Mapping Rules](202602142000-zettel-spec-mapping-rules.md)
- [Bolt 11 Invoice Format](202602151000-bolt-11-invoice-format.md)
