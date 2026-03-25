# DNS Bootstrap Resolves Initial Nodes

To join the Lightning Network, a node needs to discover at least one existing
peer. DNS bootstrapping provides a method to retrieve a list of active node
IP addresses via a DNS query.

## Mechanism
- **Seeds:** The software includes a list of trusted DNS seeds.
- **Query:** The node queries the seed (e.g., `nodes.lightning.directory`).
- **Response:** The DNS server responds with `A` (IPv4) or `AAAA` (IPv6) records
  corresponding to stable Lightning nodes.

## Fallback
If DNS fails, hardcoded node addresses or manual peer entry can be used.

Tags: #protocol #discovery #bootstrapping #dns

## References
- Used for: [Nodes discovery](202602131205-nodes-discover-topology-via-gossip.md)

## Backlinks
- [Nodes Discover Topology Via Gossip](202602131205-nodes-discover-topology-via-gossip.md)
