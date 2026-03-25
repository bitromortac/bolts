# Signing Order Prevents Deadlocks

In collaborative transaction construction, a strict ordering is enforced for
exchanging signatures to prevent deadlocks.

## Rule
The peer with the lowest total satoshis contributed (or lowest node_id if tied)
MUST transmit their `tx_signatures` first.

## Rationale
This ensures that one peer always knows they are responsible for advancing the
state, preventing a situation where both peers are waiting for the other to
sign.

Tags: #protocol #transaction #signing #concurrency

## References
- Used in: [Witness exchange](202602131249-71-tx-signatures-message-exchanges-witnesses.md)

## Backlinks
- [71 Tx Signatures Message Exchanges Witnesses](202602131249-71-tx-signatures-message-exchanges-witnesses.md)
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
