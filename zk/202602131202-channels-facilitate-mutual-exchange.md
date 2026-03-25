# Payment Channels Facilitate Mutual Exchange

Channels are the fundamental building blocks of the Lightning Network. Two
participants create a Lightning payment channel by locking up a specific amount
of bitcoin on the Bitcoin network. This locked state allows for a fast,
off-chain method of mutual exchange between the two peers.

## Mechanism
Initially, each party holds a bitcoin transaction that sends all the funds back
to one party. To transact, they sign a new bitcoin transaction that splits these
funds differently and invalidate the previous transaction so it cannot be spent.
These updates are contained within a [commitment
transaction](202602131207-commitment-tx-represents-channel-state.md).

## Funding
The channel is established via a
[funding transaction](202602131208-funding-tx-locks-channel-funds.md) which is
spendable only with both their signatures.

Tags: #core-concept #channels #off-chain

## References
- See protocol: [BOLT #2: Channel Establishment](202602131272-bolt-2-peer-protocol-manages-channels.md)
- See format: [BOLT #3: Funding Transaction Output](202602131208-funding-tx-locks-channel-funds.md)
- See handling: [BOLT #5: On-chain Transaction Handling](202602131260-channel-closure-methods-enforce-integrity.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Lightning Enables Fast Payments](202602131201-lightning-enables-fast-payments.md)
- [Funding Tx Locks Channel Funds](202602131208-funding-tx-locks-channel-funds.md)
- [Lightning Peer Facilitates Communication](202602131235-lightning-peer-facilitates-communication.md)
