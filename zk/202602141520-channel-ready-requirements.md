# Channel Ready Requirements

The `channel_ready` message (Type 36) is sent after the funding transaction has
reached sufficient depth.

## Sending Node Constraints
- **Depth:** SHOULD wait until the funding transaction has reached the
  `minimum_depth` agreed upon in `accept_channel`. The channel opener MAY send
  it earlier.
- **Content:** MUST provide the `second_per_commitment_point` for the next state
  updates.
- **SCID Alias:** If `option_scid_alias` was negotiated, MUST set the
  `short_channel_id` `alias`. The alias MUST NOT collide with existing aliases,
  and SHOULD be unrelated to the real `short_channel_id` if the channel was
  announced.

## Receiving Node Constraints
- **Validation:** MUST check that the `second_per_commitment_point` is a valid
  point.
- **State Transition:** Upon receiving `channel_ready` from the peer, the
  channel transitions to normal operation.
- **Announcement:** If `announce_channel` bit was set, SHOULD send
  `announcement_signatures` to exchange signatures for gossip.

Tags: #requirement #bolt-2 #channel-establishment

## References
- Defined in: [Channel ready](202602131230-36-channel-ready-activates-operation.md)
- Workflow: [v1 establishment](202602131226-v1-workflow-locks-parameters.md)

## Backlinks
- [36 Channel Ready Activates Operation](202602131230-36-channel-ready-activates-operation.md)
