# Channel Closure Methods Enforce Integrity

The Lightning Network provides two primary mechanisms for closing a channel:
Mutual Close and Unilateral Close. Each serves a distinct purpose in balancing
efficiency with security.

## Mutual Close (Cooperative)
This is the preferred method, initiated by the `shutdown` message. Both parties
negotiate a final closing fee and sign a `closing_signed` transaction that
immediately disperses funds to their respective on-chain addresses. This method
is efficient because the transaction is valid immediately and incurs lower fees.

## Unilateral Close (Force)
If a peer is unresponsive or malicious, a node can unilaterally close the
channel by broadcasting its latest commitment transaction. This transaction is
subject to a `to_self_delay` (timelock) for the closer's funds, preventing them
from accessing their balance until the dispute period expires. This delay is
critical for allowing the counterparty to detect and punish any potential breach
attempts using a penalty transaction.

Tags: #channel-lifecycle #on-chain #security #dispute-resolution

## References
- Mutual Protocol: [Mutual close](202602131281-mutual-close-allows-immediate-access.md)
- Force Protocol: [Shutdown initiation](202602131267-38-shutdown-message-initiates-channel-close.md)
- Penalty Mechanism: [Penalty transaction](202602131219-penalty-tx-punishes-cheating.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Channels Facilitate Mutual Exchange](202602131202-channels-facilitate-mutual-exchange.md)
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
- [Shutdown Requirements](202602141620-shutdown-requirements.md)
- [Closing Signed Requirements](202602141625-closing-signed-requirements.md)
