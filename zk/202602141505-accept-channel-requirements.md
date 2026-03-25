# Accept Channel Requirements

The `accept_channel` message (Type 33) is the response to an `open_channel`
message, signifying acceptance of the channel parameters.

## Sending Node Constraints
- **Channel Reserve:** MUST set `channel_reserve_satoshis` to be greater than or
  equal to the `dust_limit_satoshis` received in the `open_channel` message.
- **Dust Limit:** MUST set `dust_limit_satoshis` to be less than or equal to the
  `channel_reserve_satoshis` received in the `open_channel` message.
- **Channel Type:** MUST set `channel_type` to the exact value received in
  `open_channel` if the `channel_type` TLV was present.
- **Temporary ID:** MUST use the `temporary_channel_id` from the `open_channel`
  message.
- **Minimum Depth:** SHOULD set `minimum_depth` to a reasonable value (e.g.,
  6 blocks). If `option_zeroconf` is negotiated, MUST set to 0.

## Receiving Node Constraints
- **Validation:** MUST validate that the parameters in `accept_channel` are
  compatible with its own constraints (e.g., reserve vs dust limit).
- **Dust Limit vs Reserve:** MUST fail the channel if `channel_reserve_satoshis`
  is less than `dust_limit_satoshis` within the `open_channel` message or vice
  versa.
- **Channel Type:** MUST fail the channel if `channel_type` does not match the
  type from `open_channel`, or if `channel_type` is entirely missing when expected.
- **Minimum Depth:** MAY fail the channel if `minimum_depth` is unreasonably large.
- **Abort:** MUST send an error and close the connection if parameters are
  invalid or unacceptable.

Tags: #requirement #bolt-2 #channel-establishment #v1

## References
- Defined in: [Accept channel](202602131241-33-accept-channel-acknowledges-open.md)
- Logic: [Open parameters](202602131227-open-parameters-propose-constraints.md)

## Backlinks
- [33 Accept Channel Acknowledges Open](202602131241-33-accept-channel-acknowledges-open.md)
