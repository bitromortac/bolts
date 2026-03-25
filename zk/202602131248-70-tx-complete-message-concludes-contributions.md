# Tx Complete Message Concludes Contributions

The `tx_complete` message (Type 70) signals the conclusion of a peer's
contributions to an interactive transaction construction session.

## Format
- `channel_id`: `channel_id`

## Logic
The protocol is concluded when both nodes have sent and received a consecutive
`tx_complete` message. Upon receiving this message, a node MUST verify that the
peer's total input satoshis meet or exceed their output obligations (including
their share of fees and the funding output). If verification passes, the nodes
proceed to the next phase of the channel establishment or RBF update.

Tags: #protocol #message #transaction-construction

## References
- Protocol: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Next: [Witness exchange](202602131249-71-tx-signatures-message-exchanges-witnesses.md)

## Backlinks
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
