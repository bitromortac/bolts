# Funding Tx Locks Channel Funds

An irreversible on-chain transaction that pays to both peers on a channel. This
transaction serves as the foundational anchor for the off-chain balance.

## Constraints
The funding transaction can only be spent by mutual consent or through the
unilateral broadcast of a valid commitment transaction. It ensures that the
funds are locked and only accessible according to the agreed-upon protocol
rules.

Tags: #transaction #funding #on-chain

## References
- Spends: [Payment channels](202602131202-channels-facilitate-mutual-exchange.md)
- Spent by: [Commitment transaction](202602131207-commitment-tx-represents-channel-state.md)

## Backlinks
- [Channels Facilitate Mutual Exchange](202602131202-channels-facilitate-mutual-exchange.md)
