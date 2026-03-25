# Forwarding Removes Intermediary Trust

Lightning Network payments are routed through a chain of intermediate nodes, but
the sender does not need to trust these intermediaries with their funds. This
trustlessness is achieved through **Hash Time-Locked Contracts (HTLCs)**.

## The Mechanism
A payment is structured as a series of conditional promises. The sender promises
to pay the first hop *if and only if* that hop can reveal a specific secret (the
preimage) within a certain timeframe. This hop makes a similar promise to the
next hop, and so on, until the destination is reached.

## Atomicity
When the destination reveals the secret to claim the funds from the last hop,
that secret propagates backward along the chain. Each participant effectively
"trades" the secret for the funds. If the secret is not revealed before the
timeout, the transaction is cancelled, and funds are returned. This ensures that
the payment is **atomic**: either it completes entirely, or it fails entirely,
with no risk of intermediaries stealing funds.

Tags: #lightning-network #security #routing #trust-minimization

## References
- Implementation: [HTLC payments](202602131209-htlc-enables-trustless-payments.md)
- Routing Logic: [Onion routing](202602131285-onion-routing-ensures-privacy.md)

## Backlinks
- [Htlc Enables Trustless Payments](202602131209-htlc-enables-trustless-payments.md)
- [Onion Routing Ensures Privacy](202602131285-onion-routing-ensures-privacy.md)
