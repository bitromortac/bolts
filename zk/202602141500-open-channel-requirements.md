# Open Channel Requirements

The `open_channel` message MUST be the first message sent to initiate a channel,
but only after authentication is complete.

## Sending Node Constraints
- **Chain Hash:** MUST set `chain_hash` to the genesis block hash of the chain
  the channel will reside on.
- **Funding Amount:** MUST set `funding_satoshis` to be less than 2^24 satoshis
  (approx 0.16 BTC) for standard channels, unless
  `option_support_large_channel` is negotiated.
- **Push Amount:** MUST set `push_msat` to be less than or equal to
  `funding_satoshis` * 1000.
- **Dust Limit:** MUST set `dust_limit_satoshis` to a value sufficient to
  propagate transactions on the network (e.g., 546 satoshis for Bitcoin).
- **Reserve:** MUST set `channel_reserve_satoshis` to be greater than or
  equal to `dust_limit_satoshis` (1% of funding is suggested).
- **TLV & Feature Bits:** If `option_upfront_shutdown_script` is negotiated,
  MUST include `upfront_shutdown_script`. If `open_channel_tlvs` is included,
  MUST set `channel_type` to a negotiated type.

## Receiving Node Constraints
- **Chain Hash:** MUST reject the channel if `chain_hash` is unknown.
- **Funding Amount:** MUST reject if `funding_satoshis` is too low (e.g., below
  dust limit) or if `option_dual_fund` has been negotiated (fail the channel).
- **Push Amount:** MUST reject if `push_msat` exceeds `funding_satoshis` *
  1000.
- **Dust Limit:** MUST reject if `dust_limit_satoshis` is unreasonably high.
- **Channel Type:** MUST fail the channel if a `channel_type` is missing when
  expected, or if the connection was re-established before `funding_created`.

Tags: #requirement #bolt-2 #channel-establishment #v1

## References
- Defined in: [Open channel message](202602131273-32-open-channel-message-proposes-parameters.md)
- Constraint Logic: [Open parameters](202602131227-open-parameters-propose-constraints.md)

## Backlinks
- [32 Open Channel Message Proposes Parameters](202602131273-32-open-channel-message-proposes-parameters.md)
