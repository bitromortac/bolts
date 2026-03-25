# Peer Storage Retrieval Message Recovers Blobs

The `peer_storage_retrieval` message (Type 9) is used by a peer to return the
latest encrypted data blob it has stored for a node.

## Format
- `u16`: `length`
- `length*byte`: `blob`

## Requirements
The sender MUST include the last blob it stored for that peer. If all channels
with that peer are closed, the provider SHOULD wait at least 2,016 blocks before
deleting the blob. This message allows nodes to recover their latest state after
reconnection, following the initial feature negotiation.

Tags: #protocol #message #recovery #peer-storage

## References
- Context: [Peer storage](202602131233-peer-storage-backs-up-critical-data.md)
- Storage: [Storage transfer](202602131236-07-peer-storage-message-transfers-blobs.md)

## Backlinks
- [Peer Storage Backs Up Critical Data](202602131233-peer-storage-backs-up-critical-data.md)
- [07 Peer Storage Message Transfers Blobs](202602131236-07-peer-storage-message-transfers-blobs.md)
