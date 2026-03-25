# Closing Sig Message Signs Close

The `closing_sig` message (Type 41) is the response to `closing_complete`. It
provides the signature required to broadcast the peer's proposed closing
transaction.

## Format
- `channel_id`: `channel_id`
- `u16`: `closer_scriptpubkey_len`
- `closer_scriptpubkey_len*byte`: `closer_scriptpubkey`
- `u16`: `closee_scriptpubkey_len`
- `closee_scriptpubkey_len*byte`: `closee_scriptpubkey`
- `u64`: `fee_satoshis`
- `u32`: `locktime`
- `closing_tlvs`: `tlvs`

### TLV Types
- `1`: `closer_output_only` (signature)
- `2`: `closee_output_only` (signature)
- `3`: `closer_and_closee_outputs` (signature)

## Logic
Upon receiving a valid `closing_complete`, the node signs the transaction and
returns `closing_sig`. This results in two valid, but conflicting, closing
transactions being broadcastable.

Tags: #protocol #message #channel-closing #fee-negotiation

## References
- Responds to: [Closing complete](202602131287-40-closing-complete-message-negotiates-close.md)
- Context: [Mutual close](202602131281-mutual-close-allows-immediate-access.md)

## Backlinks
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [40 Closing Complete Message Negotiates Close](202602131287-40-closing-complete-message-negotiates-close.md)
