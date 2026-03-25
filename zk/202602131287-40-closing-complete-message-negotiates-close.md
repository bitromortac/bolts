# Closing Complete Message Negotiates Close

The `closing_complete` message (Type 40) is used in the collaborative channel
closing process (negotiated via `option_simple_close`). It allows a peer to
propose a closing transaction with a specific fee and output script.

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
Each peer constructs their own closing transaction and sends it to the other via
this message. The lesser-paid peer can opt to omit their output. The process can
be repeated to RBF the transaction.

Tags: #protocol #message #channel-closing #fee-negotiation

## References
- Responds to: [Shutdown message](202602131267-38-shutdown-message-initiates-channel-close.md)
- Response: [Closing sig](202602131288-41-closing-sig-message-signs-close.md)

## Backlinks
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [41 Closing Sig Message Signs Close](202602131288-41-closing-sig-message-signs-close.md)
