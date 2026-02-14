# Open Channel2 Message Proposes Dual Funding

The `open_channel2` message (Type 64) signals the start of the "Dual Funding"
workflow (v2), where both peers can contribute to the channel's initial
capacity. This contrasts with the v1 protocol, where only the opener provided
funds.

## Interactive Construction
This message triggers the
[[202602131261-interactive-transaction-construction-enables-collaboration.md]]
protocol. The opener specifies the `funding_feerate_perkw` and
`commitment_feerate_perkw` to ensure the resulting transaction is valid and
propagates. The message also introduces the `locktime` field, allowing for
time-locked funding transactions.

## Field Specifications
- `chain_hash`: `chain_hash`
- `channel_id`: `temporary_channel_id`
- `u32`: `funding_feerate_perkw`
- `u32`: `commitment_feerate_perkw`
- `u64`: `funding_satoshis`
- `u64`: `dust_limit_satoshis`
- `u64`: `max_htlc_value_in_flight_msat`
- `u64`: `htlc_minimum_msat`
- `u16`: `to_self_delay`
- `u16`: `max_accepted_htlcs`
- `u32`: `locktime`
- `point`: `funding_pubkey`
- `point`: `revocation_basepoint`
- `point`: `payment_basepoint`
- `point`: `delayed_payment_basepoint`
- `point`: `htlc_basepoint`
- `point`: `first_per_commitment_point`
- `point`: `second_per_commitment_point`
- `byte`: `channel_flags`
- `opening_tlvs`: `tlvs`

### TLV Types
- `0`: `upfront_shutdown_script`
- `1`: `channel_type`
- `2`: `require_confirmed_inputs`

Tags: #protocol #message #channel-establishment #v2

## References
- Initiates: [[202602131262-channel-establishment-v2-supports-collaboration.md]]
- Constraints: [[202602141720-open-channel2-requirements.md]]
- Response: [[202602131264-65-accept-channel2-acknowledges-dual-funding.md]]

## Backlinks
- [[202602131222-dual-funded-establishment-allows-collaboration.md]]
- [[202602131262-channel-establishment-v2-supports-collaboration.md]]
- [[202602131264-65-accept-channel2-acknowledges-dual-funding.md]]
- [[202602141720-open-channel2-requirements.md]]
