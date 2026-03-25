# STFU Initiates Quiescence

The `stfu` message (Type 2) is used to initiate the quiescence protocol, which
pauses channel updates. This is necessary for executing complex state
transitions that require a stable, non-updating channel state, such as splicing
or protocol upgrades.

## Mechanism
A peer sends `stfu` to request that the other peer stops sending updates. Once
both peers have exchanged `stfu` and all pending updates are resolved, the
channel is considered quiescent.

## Requirements
- **No Pending Updates:** A node MUST NOT send `stfu` if it has pending updates
  (add, fail, fulfill HTLCs, fee updates).
- **Disconnect:** If the protocol stalls or fails, nodes MUST disconnect to
  force a re-sync and clear the state.

Tags: #protocol #message #quiescence #state-machine

## References
- Part of: [Quiescence protocol](202602131257-quiescence-freezes-channel-updates.md)

## Backlinks
- [Quiescence Freezes Channel Updates](202602131257-quiescence-freezes-channel-updates.md)
- [Quiescence Requirements](202602141745-quiescence-requirements.md)
