# Peer Storage Backs Up Critical Data

Nodes that advertise `option_provide_storage` offer to store arbitrary data for
their peers. This service allows nodes to safeguard important information,
enhancing network resilience and providing a recovery path in case of data loss.

## Mechanism
Nodes use the [[202602131236-07-peer-storage-message-transfers-blobs.md]] to
request storage and the
[[202602131237-09-peer-storage-retrieval-message-recovers-blobs.md]] to retrieve
it. The data stored is limited to 65,531 bytes to fit within a single Lightning
message.

## Security and Privacy
The sender MUST encrypt the data to ensure its integrity and SHOULD pad the blob
to the maximum size to obscure the actual data length from the storage provider.
Providers MUST replace old blobs with the latest received to maintain current
backups.

Tags: #protocol #backup #peer-storage #redundancy

## References
- Option: [BOLT #9](09-features.md)
- Message: [[202602131236-07-peer-storage-message-transfers-blobs.md]]
- Retrieval: [[202602131237-09-peer-storage-retrieval-message-recovers-blobs.md]]

## Backlinks
- [[202602131200-Bolt-Defines-Layer-2-Protocol.md]]
- [[202602131236-07-peer-storage-message-transfers-blobs.md]]
- [[202602131237-09-peer-storage-retrieval-message-recovers-blobs.md]]
