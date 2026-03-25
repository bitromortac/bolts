# Accept Channel2 Message Acknowledges Dual Funding

The `accept_channel2` message (Type 65) is the critical response in the
dual-funding workflow that enables the "funding contribution" phase. Unlike the
v1 `accept_channel`, which simply acknowledges parameters, this message empowers
the responder to become a co-funder.

## Responder Contribution
The `funding_satoshis` field is the pivotal element here. By setting this value
greater than zero, the responder commits to adding inputs to the funding
transaction. This transforms the channel from a unilateral "opener-pays-all"
structure to a shared resource.

## Key Derivations
The message exchanges the second half of the cryptographic material. The
`first_per_commitment_point` and `second_per_commitment_point` are provided to
allow for the immediate construction of the initial commitment transactions once
the funding transaction is built.

## Payload
- `channel_id`: `temporary_channel_id`
- `u64`: `funding_satoshis`
- `u64`: `dust_limit_satoshis`
- `u64`: `max_htlc_value_in_flight_msat`
- `u64`: `htlc_minimum_msat`
- `u32`: `minimum_depth`
- `u16`: `to_self_delay`
- `u16`: `max_accepted_htlcs`
- `point`: `funding_pubkey`
- `point`: `revocation_basepoint`
- `point`: `payment_basepoint`
- `point`: `delayed_payment_basepoint`
- `point`: `htlc_basepoint`
- `point`: `first_per_commitment_point`
- `point`: `second_per_commitment_point`
- `accept_tlvs`: `tlvs`

### TLV Types
- `0`: `upfront_shutdown_script`
- `1`: `channel_type`
- `2`: `require_confirmed_inputs`

Tags: #protocol #message #channel-establishment #v2

## References
- Responds to: [Open channel v2](202602131263-64-open-channel2-message-proposes-dual-funding.md)
- Constraints: [Accept channel constraints](202602141725-accept-channel2-requirements.md)
- Part of: [Channel v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)

## Backlinks
- [Channel Establishment V2 Supports Collaboration](202602131262-channel-establishment-v2-supports-collaboration.md)
- [64 Open Channel2 Message Proposes Dual Funding](202602131263-64-open-channel2-message-proposes-dual-funding.md)
- [Accept Channel2 Requirements](202602141725-accept-channel2-requirements.md)
