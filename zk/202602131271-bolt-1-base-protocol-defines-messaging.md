# BOLT #1: Base Protocol defines Messaging

BOLT #1 defines the base protocol for Lightning Network messaging, assuming an
underlying authenticated and ordered transport mechanism.

## Connection Handling
Implementations MUST use a single connection per peer. Channel messages are
multiplexed over this single connection.

## Lightning Message Format
All Lightning messages follow a consistent structure:
1. `type`: 2-byte big-endian field.
2. `payload`: Variable-length data matching the type.
3. `extension`: Optional [[202602131212-tlv-ensures-backward-compatibility.md]]
   stream.

The protocol follows the [[202602131211-odd-rule-enables-extensibility.md]].

## Message Groups
Messages are grouped by their most significant bit:
- **Setup & Control (0-31):**
  [[202602131213-setup-messages-coordinate-connection.md]].
- **Channel (32-127):** Defined in
  [[202602131272-bolt-2-peer-protocol-manages-channels.md]].
- **Commitment (128-255):** Defined in
  [[202602131272-bolt-2-peer-protocol-manages-channels.md]].
- **Routing (256-511):** Defined in BOLT #7.
- **Custom (32768-65535):** Experimental messages.

## Size Constraints
The maximum message size is 65,535 bytes, limited by the 2-byte length field in
the cryptographic transport layer.

Tags: #bolt #specification #messaging #protocol

## References
- Requirements: [[202602141540-Bolt-1-requirements.md]]
- Uses: [[202602131216-bigsize-optimizes-integer-storage.md]]
- Setup: [[202602131238-16-init-message-reveals-features.md]] and
  [[202602131240-17-error-message-reports-fatal-failures.md]]
- Control: [[202602131280-18-ping-probes-liveness-and-obfuscates-traffic.md]] and
  [[202602131256-19-pong-message-acknowledges-liveness.md]]

## Backlinks
- [[202602131200-Bolt-Defines-Layer-2-Protocol.md]]
- [[202602131211-odd-rule-enables-extensibility.md]]
- [[202602131212-tlv-ensures-backward-compatibility.md]]
- [[202602131213-setup-messages-coordinate-connection.md]]
- [[202602131239-warning-message-alerts-anomalies.md]]
- [[202602131272-bolt-2-peer-protocol-manages-channels.md]]
- [[202602131280-18-ping-probes-liveness-and-obfuscates-traffic.md]]
- [[202602141535-init-message-requirements.md]]
- [[202602141540-Bolt-1-requirements.md]]
- [[202602141700-bolt-1-message-requirements.md]]
- [[202602141705-bolt-1-tlv-requirements.md]]
