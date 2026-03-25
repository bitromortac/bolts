# Shutdown Message Initiates Channel Close

The `shutdown` message (Type 38) initiates the channel closing process. It
signals a desire to terminate the channel and stop accepting new HTLCs.

## Format
- `channel_id`: `channel_id`
- `u16`: `len`
- `len*byte`: `scriptpubkey`

## Requirements
- **No New HTLCs:** Once a shutdown is sent, the node MUST NOT add any new
  HTLCs.
- **Pending HTLCs:** Existing HTLCs must be resolved (fulfilled or failed)
  before the closing negotiation can proceed.
- **Script PubKey:** The sender provides the script where it wants its funds
  sent. This must match any upfront shutdown script negotiated during opening.

## Response
The receiver MUST reply with its own `shutdown` message once there are no
outstanding updates on the peer.

Tags: #protocol #message #channel-closing #lifecycle

## References
- Constraints: [Shutdown constraints](202602141620-shutdown-requirements.md)
- Parent: [Peer protocol](202602131272-bolt-2-peer-protocol-manages-channels.md)

## Backlinks
- [39 Closing Signed Message Negotiates Fees](202602131255-39-closing-signed-message-negotiates-fees.md)
- [Channel Closure Methods Enforce Integrity](202602131260-channel-closure-methods-enforce-integrity.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [Mutual Close Allows Immediate Access](202602131281-mutual-close-allows-immediate-access.md)
- [40 Closing Complete Message Negotiates Close](202602131287-40-closing-complete-message-negotiates-close.md)
- [Shutdown Requirements](202602141620-shutdown-requirements.md)
