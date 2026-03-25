# Accept Channel Acknowledges Open Request

The `accept_channel` message (Type 33) signifies the responder's agreement to
the channel establishment. Unlike the opening message, this response primarily
locks in the responder's side of the cryptographic and economic parameters.

## Parameter Confirmation
The responder provides its own `funding_pubkey` and basepoints to complete the
key exchange. Crucially, the `minimum_depth` field sets the security
threshold—how many confirmations the funding transaction must have before the
channel is considered usable. The `to_self_delay` parameter defines the timelock
for the responder's unilateral close transaction.

## Message Structure
- `32*byte`: `temporary_channel_id`
- `u64`: `dust_limit_satoshis`
- `u64`: `max_htlc_value_in_flight_msat`
- `u64`: `channel_reserve_satoshis`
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
- `accept_channel_tlvs`: `tlvs`

### TLV Types
- `0`: `upfront_shutdown_script` (...*byte)
- `1`: `channel_type` (...*byte)

Tags: #protocol #message #channel-establishment #v1

## References
- Workflow: [v1 establishment](202602131226-v1-workflow-locks-parameters.md)
- Constraints: [Accept channel constraints](202602141505-accept-channel-requirements.md)
- Responds to: [Open channel message](202602131273-32-open-channel-message-proposes-parameters.md)

## Backlinks
- [V1 Workflow Locks Parameters](202602131226-v1-workflow-locks-parameters.md)
- [Channel Id Uniquely Identifies Channels](202602131259-channel-id-uniquely-identifies-channels.md)
- [32 Open Channel Message Proposes Parameters](202602131273-32-open-channel-message-proposes-parameters.md)
- [Accept Channel Requirements](202602141505-accept-channel-requirements.md)
