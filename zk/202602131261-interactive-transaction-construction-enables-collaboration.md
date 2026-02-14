# Interactive Transaction Construction Enables Collaboration

The interactive transaction construction protocol allows two peers to
collaboratively build a Bitcoin transaction. This is the foundation for
[[202602131222-dual-funded-establishment-allows-collaboration.md]].

## Vocabulary
- **Initiator:** The peer who starts the protocol (e.g., sends `open_channel2`).
- **Non-Initiator:** The peer who responds.
- **Serial ID:** A unique identifier for inputs and outputs used for sorting
  and deduplication.

## Process
Peers exchange messages to add inputs
([[202602131244-66-tx-add-input-message-contributes-utxos.md]]) and outputs
([[202602131258-67-tx-add-output-message-contributes-outputs.md]]). They can remove
them if needed ([[202602131246-68-tx-remove-input-message-modifies-proposal.md]]).
The process concludes when both peers send
[[202602131248-70-tx-complete-message-concludes-contributions.md]].

## Safety
To prevent stalling and liquidity attacks, the protocol enforces strict rules
regarding input locking and fees.

## Parallelism
The protocol supports parallel, multi-party sessions, allowing multiple channels
to be opened in a single transaction.

Tags: #protocol #transaction #collaboration #dual-funding

## References
- Used in: [[202602131262-channel-establishment-v2-supports-collaboration.md]]
- Uses: [[202602131224-liquidity-griefing-mitigation-protects-funds.md]]
- Uses: [[202602131225-signing-order-prevents-deadlocks.md]]
- Uses: [[202602131258-67-tx-add-output-message-contributes-outputs.md]]
- Uses: [[202602131246-68-tx-remove-input-message-modifies-proposal.md]]
- Uses: [[202602131247-69-tx-remove-output-message-modifies-proposal.md]]
- Uses: [[202602131248-70-tx-complete-message-concludes-contributions.md]]

## Backlinks
- [[202602131200-Bolt-Defines-Layer-2-Protocol.md]]
- [[202602131221-interactive-construction-builds-txs-collaborative.md]]
- [[202602131229-interactive-updates-enable-replacement.md]]
- [[202602131244-66-tx-add-input-message-contributes-utxos.md]]
- [[202602131246-68-tx-remove-input-message-modifies-proposal.md]]
- [[202602131247-69-tx-remove-output-message-modifies-proposal.md]]
- [[202602131248-70-tx-complete-message-concludes-contributions.md]]
- [[202602131249-71-tx-signatures-message-exchanges-witnesses.md]]
- [[202602131252-74-tx-abort-message-cancels-negotiation.md]]
- [[202602131258-67-tx-add-output-message-contributes-outputs.md]]
- [[202602131262-channel-establishment-v2-supports-collaboration.md]]
- [[202602131263-64-open-channel2-message-proposes-dual-funding.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- [[202602141740-interactive-tx-requirements.md]]
