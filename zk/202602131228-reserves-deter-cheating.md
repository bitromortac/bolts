# Reserves Deter Cheating

The channel reserve is a minimum balance that each participant must maintain
in the channel at all times.

## Purpose
It ensures that both parties always have something to lose. If a peer attempts
to broadcast a revoked state, they risk losing their entire balance (including
the reserve) via the penalty transaction.

## Calculation
Typically set to 1% of the channel capacity. In v2, it is derived from the
total funding amount.

Tags: #protocol #security #incentives #channel-management

## References
- Used in: [Adding outputs](202602131258-67-tx-add-output-message-contributes-outputs.md)

## Backlinks
- [67 Tx Add Output Message Contributes Outputs](202602131258-67-tx-add-output-message-contributes-outputs.md)
