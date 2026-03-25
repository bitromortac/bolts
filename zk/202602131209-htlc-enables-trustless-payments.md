# HTLC Enables Trustless Payments

A Hashed Time Locked Contract (HTLC) is a script construction that allows
payments to be conditional on the revelation of a cryptographic secret within a
specific timeframe.

## Mechanism
- **Hashlock:** Funds are spendable by revealing the preimage of a hash.
- **Timelock:** If the secret is not revealed by the deadline (`cltv_expiry`),
  the funds can be refunded to the sender.

## Role in Lightning
HTLCs allow payments to be routed across multiple hops without trusting
intermediaries. Each hop has a conditional payment that is atomic: either the
entire path settles, or it fails.

Tags: #concept #payment #security #script

## References
- Used in: [Forwarding logic](202602131204-forwarding-removes-intermediary-trust.md)
- Implemented by: [Update add HTLC](202602131275-128-update-add-htlc-proposes-payment.md)

## Backlinks
- [Conditional Payments Connect Networks](202602131203-conditional-payments-connect-networks.md)
- [Forwarding Removes Intermediary Trust](202602131204-forwarding-removes-intermediary-trust.md)
- [Commitment Tx Represents Channel State](202602131207-commitment-tx-represents-channel-state.md)
