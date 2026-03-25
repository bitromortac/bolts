# Interactive Transaction Construction Enables Collaboration

The interactive transaction construction protocol allows two peers to
collaboratively build a Bitcoin transaction. This is the foundation for
[dual-funded
establishment](202602131222-dual-funded-establishment-allows-collaboration.md).

## Vocabulary
- **Initiator:** The peer who starts the protocol (e.g., sends `open_channel2`).
- **Non-Initiator:** The peer who responds.
- **Serial ID:** A unique identifier for inputs and outputs used for sorting
  and deduplication.

## Process
Peers exchange messages to add inputs
([tx_add_input](202602131244-66-tx-add-input-message-contributes-utxos.md)) and
outputs
([tx_add_output](202602131258-67-tx-add-output-message-contributes-outputs.md)).
They can remove them if needed
([tx_remove_input](202602131246-68-tx-remove-input-message-modifies-proposal.md)).
The process concludes when both peers send
[tx_complete](202602131248-70-tx-complete-message-concludes-contributions.md).

## Safety
To prevent stalling and liquidity attacks, the protocol enforces strict rules
regarding input locking and fees.

## Parallelism
The protocol supports parallel, multi-party sessions, allowing multiple channels
to be opened in a single transaction.

Tags: #protocol #transaction #collaboration #dual-funding

## References
- Used in: [Channel v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)
- Uses: [Griefing mitigation](202602131224-liquidity-griefing-mitigation-protects-funds.md)
- Uses: [Deadlock prevention](202602131225-signing-order-prevents-deadlocks.md)
- Uses: [Adding outputs](202602131258-67-tx-add-output-message-contributes-outputs.md)
- Uses: [Removing inputs](202602131246-68-tx-remove-input-message-modifies-proposal.md)
- Uses: [Removing outputs](202602131247-69-tx-remove-output-message-modifies-proposal.md)
- Uses: [Concluding contributions](202602131248-70-tx-complete-message-concludes-contributions.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Interactive Construction Builds Txs Collaborative](202602131221-interactive-construction-builds-txs-collaborative.md)
- [Interactive Updates Enable Replacement](202602131229-interactive-updates-enable-replacement.md)
- [66 Tx Add Input Message Contributes Utxos](202602131244-66-tx-add-input-message-contributes-utxos.md)
- [68 Tx Remove Input Message Modifies Proposal](202602131246-68-tx-remove-input-message-modifies-proposal.md)
- [69 Tx Remove Output Message Modifies Proposal](202602131247-69-tx-remove-output-message-modifies-proposal.md)
- [70 Tx Complete Message Concludes Contributions](202602131248-70-tx-complete-message-concludes-contributions.md)
- [71 Tx Signatures Message Exchanges Witnesses](202602131249-71-tx-signatures-message-exchanges-witnesses.md)
- [74 Tx Abort Message Cancels Negotiation](202602131252-74-tx-abort-message-cancels-negotiation.md)
- [67 Tx Add Output Message Contributes Outputs](202602131258-67-tx-add-output-message-contributes-outputs.md)
- [Channel Establishment V2 Supports Collaboration](202602131262-channel-establishment-v2-supports-collaboration.md)
- [64 Open Channel2 Message Proposes Dual Funding](202602131263-64-open-channel2-message-proposes-dual-funding.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [Interactive Tx Requirements](202602141740-interactive-tx-requirements.md)
