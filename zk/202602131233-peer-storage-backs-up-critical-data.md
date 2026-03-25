# Peer Storage Backs Up Critical Data

Nodes that advertise `option_provide_storage` offer to store arbitrary data for
their peers. This service allows nodes to safeguard important information,
enhancing network resilience and providing a recovery path in case of data loss.

## Mechanism
Nodes use [peer_storage](202602131236-07-peer-storage-message-transfers-blobs.md)
to request storage and [peer_storage_retrieval](202602131237-09-peer-storage-retrieval-message-recovers-blobs.md)
to retrieve it. The data stored is limited to 65,531 bytes to fit within a
single Lightning message.

## Security and Privacy
The sender MUST encrypt the data to ensure its integrity and SHOULD pad the blob
to the maximum size to obscure the actual data length from the storage provider.
Providers MUST replace old blobs with the latest received to maintain current
backups.

Tags: #protocol #backup #peer-storage #redundancy

## References
- Option: [BOLT #9](202602131238-16-init-message-reveals-features.md)
- Message: [Storage transfer](202602131236-07-peer-storage-message-transfers-blobs.md)
- Retrieval: [Storage retrieval](202602131237-09-peer-storage-retrieval-message-recovers-blobs.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [07 Peer Storage Message Transfers Blobs](202602131236-07-peer-storage-message-transfers-blobs.md)
- [09 Peer Storage Retrieval Message Recovers Blobs](202602131237-09-peer-storage-retrieval-message-recovers-blobs.md)
