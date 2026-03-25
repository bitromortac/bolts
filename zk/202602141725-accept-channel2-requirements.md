# Accept Channel 2 Requirements

The `accept_channel2` message (Type 65) is the responder's acknowledgement in
the Dual-Funded (v2) channel establishment flow.

## Sending Node Constraints
- **Temporary ID:** MUST use the `temporary_channel_id` received from the
  `open_channel2` message.
- **Channel Type:** MUST set `channel_type` to exactly match the value from
  `open_channel2`.
- **Funding Amount:** MAY respond with a `funding_satoshis` value of zero if it
  does not wish to contribute funds to the channel.
- **Confirmed Inputs:** If it requires the opener to use only confirmed inputs,
  it MUST set the `require_confirmed_inputs` TLV.

## Receiving Node Constraints
- **Validation:** MUST fail the negotiation if `channel_type` is not set or if
  `require_confirmed_inputs` is requested but cannot be fulfilled.

## Rationale
The `funding_satoshis` field allows the accepter to contribute liquidity to the
channel immediately. Like the opener's message, the explicit channel reserve is
omitted in favor of a fixed 1% total balance reserve.

Tags: #requirement #bolt-2 #dual-funding #establishment

## References
- Defined in: [Accept channel v2](202602131264-65-accept-channel2-acknowledges-dual-funding.md)
- Protocol: [Channel v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)
- Response to: [Open channel v2 requirements](202602141720-open-channel2-requirements.md)

## Backlinks
- [65 Accept Channel2 Acknowledges Dual Funding](202602131264-65-accept-channel2-acknowledges-dual-funding.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
