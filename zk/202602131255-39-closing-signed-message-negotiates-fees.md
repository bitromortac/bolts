# Closing Signed Message Negotiates Legacy Fees

The `closing_signed` message (Type 39) is used in the legacy channel closure
negotiation to agree on the fee for the final closing transaction.

## Format
- `channel_id`: `channel_id`
- `u64`: `fee_satoshis`
- `signature`: `signature`
- `closing_signed_tlvs`: `tlvs`

### TLV Types
- `1`: `fee_range` (u64, u64)

## Logic
The funder proposes a fee, and the other node responds. This exchange continues
until both nodes agree on the same fee. In the modern method, the funder sends a
permissible fee range, and the non-funder picks a value within that range,
reducing the number of required messages. This ensures that the closing
transaction has sufficient fees to propagate and confirm on the network.

Tags: #protocol #message #closure #fees

## References
- Context: [Mutual close](202602131281-mutual-close-allows-immediate-access.md)
- Constraints: [Closing signed constraints](202602141625-closing-signed-requirements.md)
- Initiation: [Shutdown message](202602131267-38-shutdown-message-initiates-channel-close.md)

## Backlinks
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [Mutual Close Allows Immediate Access](202602131281-mutual-close-allows-immediate-access.md)
- [Closing Signed Requirements](202602141625-closing-signed-requirements.md)
