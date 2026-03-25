# Open Channel 2 Requirements

The `open_channel2` message (Type 64) initiates the Dual-Funded (v2) channel
establishment protocol.

## Protocol Constraints
- **Negotiation:** If `option_dual_fund` is negotiated, the opening node MUST
  NOT send `open_channel` (v1).
- **ID Derivation:** The `temporary_channel_id` MUST be derived using a
  zeroed-out basepoint for the peer's revocation basepoint to allow for early
  error reporting.

## Sending Node Constraints
- **Channel Type:** MUST set the `channel_type` TLV.
- **Feerates:** MUST set `funding_feerate_perkw` to the intended feerate for the
  funding transaction.
- **Confirmed Inputs:** If it requires the receiver to use only confirmed
  inputs, it MUST set the `require_confirmed_inputs` TLV.

## Receiving Node Constraints
- **Validation:** MUST fail the negotiation if `channel_type` is missing or if
  `require_confirmed_inputs` is set but cannot be satisfied.
- **Acceptance:** MAY fail if `locktime` or `funding_feerate_perkw` are outside
  of an acceptable range.
- **Reserve:** Note that the explicit reserve field from v1 is omitted; the
  reserve is fixed at 1% of the total channel balance.

## Rationale
The v2 flow enables both parties to contribute funds, necessitating more complex
feerate and locktime coordination. Deriving the ID with a zeroed basepoint
ensures linkability even before the responder's basepoints are exchanged.

Tags: #requirement #bolt-2 #dual-funding #establishment

## References
- Defined in: [Open channel v2](202602131263-64-open-channel2-message-proposes-dual-funding.md)
- Protocol: [Channel v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)
- Logic: [Open parameters](202602131227-open-parameters-propose-constraints.md)

## Backlinks
- [64 Open Channel2 Message Proposes Dual Funding](202602131263-64-open-channel2-message-proposes-dual-funding.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
- [Accept Channel2 Requirements](202602141725-accept-channel2-requirements.md)
