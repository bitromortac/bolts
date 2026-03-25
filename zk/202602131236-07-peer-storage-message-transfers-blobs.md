# Peer Storage Message Transfers Blobs

The `peer_storage` message (Type 7) is sent by a node to ask a peer to store an
encrypted data blob.

## Format
- `u16`: `length`
- `length*byte`: `blob`

## Requirements
The sender MUST limit the blob to 65,531 bytes and encrypt it to ensure its
integrity. The receiver, if offering `option_provide_storage`, MUST store the
message if they have an open channel with the sender. Storage may be
rate-limited to one update per minute.

Tags: #protocol #message #backup #peer-storage

## References
- Context: [Peer storage](202602131233-peer-storage-backs-up-critical-data.md)
- Retrieval: [Storage retrieval](202602131237-09-peer-storage-retrieval-message-recovers-blobs.md)

## Backlinks
- [Peer Storage Backs Up Critical Data](202602131233-peer-storage-backs-up-critical-data.md)
- [09 Peer Storage Retrieval Message Recovers Blobs](202602131237-09-peer-storage-retrieval-message-recovers-blobs.md)
