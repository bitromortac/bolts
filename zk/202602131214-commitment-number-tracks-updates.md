# Commitment Number Tracks Updates

A commitment number is a 48-bit incrementing counter for each
[commitment transaction](202602131207-commitment-tx-represents-channel-state.md).

## Independence
These counters are managed independently for each peer in the channel and
initially start at 0. This allows each party to maintain a precise record of the
number of state updates that have been signed and exchanged, facilitating
accurate synchronization.

Tags: #counter #commitment #state-tracking

## References
- Container: [Commitment transaction](202602131207-commitment-tx-represents-channel-state.md)

## Backlinks
- [Commitment Tx Represents Channel State](202602131207-commitment-tx-represents-channel-state.md)
- [136 Channel Reestablish Message Synchronizes Reconnection](202602131254-136-channel-reestablish-message-synchronizes-reconnection.md)
