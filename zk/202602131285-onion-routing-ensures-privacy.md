# Onion Routing Ensures Privacy

Onion routing is a technique for anonymous communication over a computer
network. In Lightning, it is used to route payments such that intermediate nodes
know only their immediate predecessor and successor in the route.

## Mechanism
The sender constructs a packet that wraps layers of encryption around the
routing information. Each hop peels off one layer (like an onion) to reveal the
instructions for the next hop.

## Sphinx
Lightning uses the Sphinx packet format, which provides provable security
properties including sender privacy, receiver privacy, and route privacy.

Tags: #protocol #privacy #security #routing

## References
- Used in: [Forwarding logic](202602131204-forwarding-removes-intermediary-trust.md)
- Used in: [Update add HTLC](202602131275-128-update-add-htlc-proposes-payment.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Forwarding Removes Intermediary Trust](202602131204-forwarding-removes-intermediary-trust.md)
