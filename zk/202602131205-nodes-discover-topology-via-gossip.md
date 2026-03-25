# Nodes Discover Topology via Gossip

To make a payment, a participant needs to know what channels it can send
through. Participants utilize a discovery protocol to tell each other about
channel and node creation, as well as updates.

## Information Exchange
Nodes share announcements regarding their own identity and the channels they are
part of. This decentralized approach allows every participant to build a local
map of the network without relying on a central authority.

## Bootstrap
Initial network bootstrap is handled via
[DNS bootstrap](202602131217-dns-bootstrap-resolves-initial-nodes.md) or
assisted node location.

Tags: #topology #discovery #gossip

## References
- See protocol: [BOLT #7: P2P Node and Channel Discovery](202602131271-bolt-1-base-protocol-defines-messaging.md)
- See bootstrap: [BOLT #10: DNS Bootstrap and Assisted Node Location](202602131217-dns-bootstrap-resolves-initial-nodes.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Dns Bootstrap Resolves Initial Nodes](202602131217-dns-bootstrap-resolves-initial-nodes.md)
