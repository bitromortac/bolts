# Penalty Transaction Punishes Cheating

The security of Lightning channels relies on the threat of total loss for a
dishonest participant. If a node attempts to broadcast an old, revoked
commitment transaction (a "breach"), the protocol allows the counterparty to
seize all funds in the channel using a **Penalty Transaction**.

## Mechanism
When a commitment state is revoked, the node reveals a `per_commitment_secret`
to its peer. This secret acts as a "key" that unlocks the outputs of that
specific commitment transaction. If the revoked transaction is later confirmed
on-chain, the peer can use the secret to construct a penalty transaction that
spends the outputs immediately, bypassing the usual timelocks that would
otherwise protect the breacher's funds.

## Economic Deterrent
This mechanism ensures that cheating is always a losing strategy. A rational
actor will not risk their entire channel balance for the chance to steal a
smaller amount, as the probability of detection (and subsequent total loss) is
high. This effectively enforces the integrity of the channel state without
requiring a trusted third party.

Tags: #security #lightning-network #on-chain #dispute-resolution

## References
- Key Derivations: [Per-commitment secrets](202602131218-per-commitment-secret-derives-keys.md)
- Revocation Logic: [Revocation key](202602131223-revocation-key-enforces-state.md)
- Commitment Structure: [Commitment transaction](202602131207-commitment-tx-represents-channel-state.md)

## Backlinks
- [Revocation Key Enforces State](202602131223-revocation-key-enforces-state.md)
- [Channel Closure Methods Enforce Integrity](202602131260-channel-closure-methods-enforce-integrity.md)
