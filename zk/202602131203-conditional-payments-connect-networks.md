# Conditional Payments Connect Networks

A conditional payment allows funds to be transferred between two participants
only if a specific condition is met. This mechanism enables channels to be
connected together to form a network, allowing payments between all members of
the network.

## Hashed Time Locked Contract (HTLC)
The primary technology used is [HTLC
payments](202602131209-htlc-enables-trustless-payments.md). For example, a
payment might stipulate: "you get 0.01 bitcoin if you reveal the secret within 6
hours". Once the recipient presents the secret, the bitcoin transaction is
replaced with one lacking the conditional payment and adding the funds to that
recipient's output.

Tags: #core-concept #payments #htlc

## References
- See protocol: [BOLT #2: Adding an HTLC](202602131275-128-update-add-htlc-proposes-payment.md)
- See format: [BOLT #3: Commitment Transaction](202602131207-commitment-tx-represents-channel-state.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
