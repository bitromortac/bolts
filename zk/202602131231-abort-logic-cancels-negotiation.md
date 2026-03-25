# Abort Logic Cancels Negotiation

The `tx_abort` message provides a safe way to cancel an in-progress interactive
transaction negotiation.

## Triggers
- **Feerate Disagreement:** A peer finds the proposed fee unacceptable.
- **Funding Issues:** A peer cannot provide the required inputs.
- **User Action:** A manual cancellation.

## Effect
Upon sending or receiving `tx_abort`, peers should discard the current
negotiation state and return to the previous stable state (or close the
connection if in initial setup).

Tags: #protocol #negotiation #error-handling

## References
- Implemented by: [Transaction abort](202602131252-74-tx-abort-message-cancels-negotiation.md)

## Backlinks
- [74 Tx Abort Message Cancels Negotiation](202602131252-74-tx-abort-message-cancels-negotiation.md)
