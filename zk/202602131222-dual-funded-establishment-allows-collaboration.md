# Dual-Funded Establishment Allows Collaboration

This revised channel establishment protocol (v2) enables the responder
(non-initiator) to contribute inputs to the funding transaction, unlike the
legacy v1 protocol.

## Process
The workflow begins with
[[202602131263-64-open-channel2-message-proposes-dual-funding.md]] and involves the
[[202602131221-interactive-construction-builds-txs-collaborative.md]]. This
allows for more efficient use of UTXOs and collaborative liquidity management.

## RBF Support
Dual-funded channels explicitly support fee bumping via RBF, allowing the
funding transaction to be updated if it remains unconfirmed.

Tags: #protocol #dual-funding #channel-establishment

## References
- Initiation: [[202602131263-64-open-channel2-message-proposes-dual-funding.md]]
- Construction:
  [[202602131221-interactive-construction-builds-txs-collaborative.md]]

## Backlinks
- [[202602131259-channel-id-uniquely-identifies-channels.md]]
- [[202602131261-interactive-transaction-construction-enables-collaboration.md]]
