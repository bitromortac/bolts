# Open Channel Message Proposes Parameters

The `open_channel` message (Type 32) is the primary initiator in the v1 channel
establishment workflow. It serves a dual purpose: identifying the opening node
and proposing the fundamental economic and security parameters for the channel.

## Parameter Proposal
The opener suggests values that define the channel's capacity
(`funding_satoshis`) and operational constraints (e.g., `dust_limit_satoshis`,
`htlc_minimum_msat`). The `push_msat` field allows for an initial transfer of
value to the peer, though this is typically zero.

## Security & Routing
Critical security keys are exchanged upfront. The `funding_pubkey` is used to
construct the funding transaction, while the various basepoints (`revocation`,
`payment`, `htlc`) derive the keys for commitment transactions. The
`channel_flags` byte dictates public visibility, controlling whether the channel
is announced to the network.

## Message Format
- `chain_hash`: `chain_hash`
- `32*byte`: `temporary_channel_id`
- `u64`: `funding_satoshis`
- `u64`: `push_msat`
- `u64`: `dust_limit_satoshis`
- `u64`: `max_htlc_value_in_flight_msat`
- `u64`: `channel_reserve_satoshis`
- `u64`: `htlc_minimum_msat`
- `u32`: `feerate_per_kw`
- `u16`: `to_self_delay`
- `u16`: `max_accepted_htlcs`
- `point`: `funding_pubkey`
- `point`: `revocation_basepoint`
- `point`: `payment_basepoint`
- `point`: `delayed_payment_basepoint`
- `point`: `htlc_basepoint`
- `point`: `first_per_commitment_point`
- `byte`: `channel_flags`
- `open_channel_tlvs`: `tlvs`

### TLV Types
- `0`: `upfront_shutdown_script` (...*byte)
- `1`: `channel_type` (...*byte)

Tags: #protocol #message #channel-establishment #v1

## References
- Workflow: [v1 establishment](202602131226-v1-workflow-locks-parameters.md)
- Parameters: [Open parameters](202602131227-open-parameters-propose-constraints.md)
- Constraints: [Open channel constraints](202602141500-open-channel-requirements.md)
- Response: [Accept channel](202602131241-33-accept-channel-acknowledges-open.md)

## Backlinks
- [V1 Workflow Locks Parameters](202602131226-v1-workflow-locks-parameters.md)
- [Open Parameters Propose Constraints](202602131227-open-parameters-propose-constraints.md)
- [33 Accept Channel Acknowledges Open](202602131241-33-accept-channel-acknowledges-open.md)
- [Channel Id Uniquely Identifies Channels](202602131259-channel-id-uniquely-identifies-channels.md)
- [Open Channel Requirements](202602141500-open-channel-requirements.md)
