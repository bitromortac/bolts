# Mutual Close Allows Immediate Access

A mutual close is a collaborative process where both peers agree to close the
channel. Unlike unilateral closes, this allows for immediate access to funds
without waiting for time-locks.

## Workflow
1. **Shutdown:** Both peers send `shutdown` to stop new HTLCs.
2. **Negotiation:** Peers negotiate the closing fee using `closing_signed` (v1)
   or `closing_complete` (v2/simple).
3. **Broadcast:** The final closing transaction is broadcast.

## Requirements
- No pending HTLCs.
- Both peers must be online and cooperative.

Tags: #protocol #channel-closing #mutual-close

## References
- Initiated by: [[202602131267-38-shutdown-message-initiates-channel-close.md]]
- Uses: [[202602131255-39-closing-signed-message-negotiates-fees.md]]

## Backlinks
- [[202602131255-39-closing-signed-message-negotiates-fees.md]]
- [[202602131260-channel-closure-methods-enforce-integrity.md]]
- [[202602131288-41-closing-sig-message-signs-close.md]]
