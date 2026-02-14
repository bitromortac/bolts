# Commitment Tx Represents Channel State

The commitment transaction is the central mechanism of the Lightning Network's
trustless model. It holds the current state of the channel funds, including
settled balances and pending HTLCs.

## Structure
Each peer holds a *different* version of the commitment transaction.
- **Asymmetry:** To enforce the channel state, a peer's version allows the
  *other* peer to spend the funds immediately if the transaction is broadcast
  unilaterally, while the broadcaster must wait (time-lock).
- **Revocability:** Each commitment transaction is tied to a specific
  [[202602131218-per-commitment-secret-derives-keys.md]]. Revealing this key
  invalidates the state.

## Updates
State updates involve creating a new commitment transaction and revoking the old
one. This process relies on the
[[202602131214-commitment-number-tracks-updates.md]].

Tags: #protocol #transaction #channel-state

## References
- Uses: [[202602131209-htlc-enables-trustless-payments.md]]
- Uses: [[202602131218-per-commitment-secret-derives-keys.md]]
- Uses: [[202602131214-commitment-number-tracks-updates.md]]

## Backlinks
- [[202602131202-channels-facilitate-mutual-exchange.md]]
- [[202602131208-funding-tx-locks-channel-funds.md]]
- [[202602131214-commitment-number-tracks-updates.md]]
- [[202602131219-penalty-tx-punishes-cheating.md]]
- [[202602131223-revocation-key-enforces-state.md]]
