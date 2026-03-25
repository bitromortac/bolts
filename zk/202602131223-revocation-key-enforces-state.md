# Revocation Key Enforces State

Every [commitment transaction](202602131207-commitment-tx-represents-channel-state.md)
possesses a unique commitment revocation private-key. Revealing this key is the
mechanism by which old commitment transactions are invalidated.

## Punishment Mechanism
If a peer attempts to broadcast an old commitment transaction, the other peer
can use the revealed revocation key to spend all outputs immediately. To support
this, each output refers to a commitment revocation public key. This system
ensures that only the latest negotiated state is broadcast without risk of
total loss of funds.

Tags: #revocation #enforcement #security

## References
- Originator: [Commitment secrets](202602131218-per-commitment-secret-derives-keys.md)
- Punished by: [Penalty transaction](202602131219-penalty-tx-punishes-cheating.md)

## Backlinks
- [Per Commitment Secret Derives Keys](202602131218-per-commitment-secret-derives-keys.md)
- [Penalty Tx Punishes Cheating](202602131219-penalty-tx-punishes-cheating.md)
