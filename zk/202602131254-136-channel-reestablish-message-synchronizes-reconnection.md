# Channel Reestablish Message Synchronizes Reconnection

The `channel_reestablish` message (Type 136) is sent by both peers immediately
after reconnection to synchronize their view of the channel state. It handles
the uncertainty caused by unreliable transport where acknowledgments might have
been lost.

## Format
- `channel_id`: `channel_id`
- `u64`: `next_commitment_number`
- `u64`: `next_revocation_number`
- `32*byte`: `your_last_per_commitment_secret`
- `point`: `my_current_per_commitment_point`
- `channel_reestablish_tlvs`: `tlvs`

### TLV Types
- `1`: `next_funding` (sha256, byte): Used for interactive transaction
  construction recovery.
- `byte`: `retransmit_flags` (bit 0: `commitment_signed`)

## Logic
Peers exchange their expected commitment and revocation numbers.
- **Commitment Number:** The index of the next `commitment_signed` expected.
- **Revocation Number:** The index of the next `revoke_and_ack` expected.

## State Synchronization
- **Match:** If numbers match, normal operation resumes.
- **Retransmission:** If a peer is ahead, the other must retransmit missing
  messages (`commitment_signed`, `revoke_and_ack`, `shutdown`).
- **Data Loss:** If a node reports a `next_revocation_number` indicating it has
  fallen behind (sent a revocation the peer hasn't seen? No, typically implies
  it lost state), the peer MUST fail the channel to prevent the fallen-behind
  node from broadcasting an old state (which would lead to penalty closure).

## Data Fields
- `your_last_per_commitment_secret`: Proof that the sender is up to date
  regarding revocations.
- `my_current_per_commitment_point`: The key for the next commitment
  transaction.

Tags: #protocol #message #reconnection #state-sync #recovery

## References
- Numbers defined in: [Commitment numbers](202602131214-commitment-number-tracks-updates.md)
- Keys derived in: [Per-commitment secrets](202602131218-per-commitment-secret-derives-keys.md)

## Backlinks
- [Bolt 2 Peer Protocol Manages Channels](202602131272-bolt-2-peer-protocol-manages-channels.md)
