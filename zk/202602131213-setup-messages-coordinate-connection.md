# Setup Messages Coordinate Connection

Connection setup involves an initial handshake to establish feature support and
operating parameters. This ensures that both nodes are compatible before
exchanging channel-related messages.

## Sequence
1. **Init:** The first message sent. It reveals supported features (e.g.,
   `option_static_remotekey`). See
   [[202602131238-16-init-message-reveals-features.md]].
2. **Error:** If a fatal incompatibility or issue arises, an `error` message is
   sent to fail the connection. See
   [[202602131240-17-error-message-reports-fatal-failures.md]].

## Role
This phase effectively acts as a capability negotiation layer, preventing
protocol mismatches that could lead to stuck channels or invalid transactions.

Tags: #protocol #connection #handshake #setup

## References
- Defined in: [[202602131271-bolt-1-base-protocol-defines-messaging.md]]

## Backlinks
- [[202602131238-16-init-message-reveals-features.md]]
- [[202602131240-17-error-message-reports-fatal-failures.md]]
- [[202602131256-19-pong-message-acknowledges-liveness.md]]
- [[202602131271-bolt-1-base-protocol-defines-messaging.md]]
- [[202602141540-Bolt-1-requirements.md]]
