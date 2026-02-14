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
- Constraints: [[202602141620-shutdown-requirements.md]]
- Parent: [[202602131272-bolt-2-peer-protocol-manages-channels.md]]

## Backlinks
- [[202602131255-39-closing-signed-message-negotiates-fees.md]]
- [[202602131260-channel-closure-methods-enforce-integrity.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- [[202602131281-mutual-close-allows-immediate-access.md]]
- [[202602131287-40-closing-complete-message-negotiates-close.md]]
- [[202602141620-shutdown-requirements.md]]
