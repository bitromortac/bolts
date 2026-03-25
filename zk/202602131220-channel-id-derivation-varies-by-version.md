# Channel ID Derivation Varies by Version

The method for generating the 32-byte `channel_id` depends on the protocol
version used to establish the channel.

## Methods
- **v1 (Legacy):** `XOR(funding_txid, funding_output_index)`. This binds the ID
  directly to the on-chain funding transaction.
- **v2 (Dual Funded):** `SHA256(lesser_basepoint || greater_basepoint)`. This
  decouples the ID from the specific transaction, allowing the funding
  transaction to be replaced (RBF) without changing the channel ID.

## Stability
The v2 method is preferred as it provides a stable identifier early in the
process, before the funding transaction is finalized or confirmed.

Tags: #protocol #identifier #channel #v1 #v2

## References
- Used in: [Channel identification](202602131259-channel-id-uniquely-identifies-channels.md)

## Backlinks
- [35 Funding Signed Message Completes Signatures](202602131243-35-funding-signed-message-completes-signatures.md)
