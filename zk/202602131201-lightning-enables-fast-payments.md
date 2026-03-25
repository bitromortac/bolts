# Lightning Enables Fast Bitcoin Payments

Lightning is a layer-2 protocol built on top of Bitcoin that enables
near-instant, low-fee payments. It achieves this by creating a network of
[payment channels](202602131202-channels-facilitate-mutual-exchange.md) between
users. These channels allow participants to transact privately and securely
without broadcasting every transaction to the blockchain.

## Mechanism
Transactions within a channel are essentially just updated balance sheets signed
by both parties. Because these updates happen off-chain, they are limited only
by network latency, not block times. The blockchain is used only for two events:
opening the channel (funding) and closing it (settlement).

## Scalability
By moving the vast majority of transactions off-chain, Lightning dramatically
increases Bitcoin's throughput. It transforms Bitcoin from a settlement layer
into a medium for high-frequency commerce.

Tags: #protocol #definition #layer-2

## References
- Network Structure: [Payment channels](202602131202-channels-facilitate-mutual-exchange.md)
- Defined in: [Layer 2 protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
