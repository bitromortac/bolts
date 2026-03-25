# Update Fee Message Synchronizes Rates

The `update_fee` message (Type 134) is sent by the node responsible for paying
the Bitcoin fee (the funder) to ensure that the commitment transaction fee rate
is sufficient for timely processing.

## Format
- `channel_id`: `channel_id`
- `u32`: `feerate_per_kw`

## Requirements
- **Responsibility:** Only the fee-paying node MUST send this message.
- **Affordability:** The sender MUST be able to afford the new fee rate while
  maintaining their channel reserve.

## Race Conditions
If the recipient adds new HTLCs before receiving `update_fee`, the sender might
temporarily be unable to afford the fee on their own commitment transaction. The
protocol handles this by allowing the fee to be less than the rate until
acknowledge.

Tags: #protocol #message #fee #management

## References
- Part of: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [Normal Operation Uses Htlcs](202602131245-normal-operation-uses-htlcs.md)
