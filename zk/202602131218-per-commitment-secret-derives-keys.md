# Per-Commitment Secret Derives Keys

A per-commitment secret is a 32-byte value generated for each commitment
transaction. These secrets are generated using a shachain structure, allowing
a single 32-byte seed to generate all secrets.

## Key Derivation
The secret is used to derive all keys for a specific commitment transaction,
including the revocation key. Revealing the secret for a previous state is the
act of revoking that state.

## Storage Optimization
Thanks to the shachain structure, nodes only need to store a logarithmic number
of secrets to be able to reconstruct any previous secret revealed by the peer.

Tags: #cryptography #derivation #storage #revocation

## References
- Used for: [Revocation key](202602131223-revocation-key-enforces-state.md)
- Exchanged in: [Revoke and ack](202602131276-133-revoke-and-ack-syncs-state.md)

## Backlinks
- [Commitment Tx Represents Channel State](202602131207-commitment-tx-represents-channel-state.md)
- [Penalty Tx Punishes Cheating](202602131219-penalty-tx-punishes-cheating.md)
- [Revocation Key Enforces State](202602131223-revocation-key-enforces-state.md)
- [136 Channel Reestablish Message Synchronizes Reconnection](202602131254-136-channel-reestablish-message-synchronizes-reconnection.md)
