# Interactive Updates Enable Replacement

In the context of channel funding, interactive updates refer to the ability to
modify the funding transaction before it is broadcast. This is crucial for
fee bumping (RBF) and collaborative construction.

## Mechanism
Peers exchange messages to add or remove inputs and outputs. Since the
`channel_id` in v2 is independent of the transaction hash, these updates do
not disrupt the channel state machine.

## RBF
If network fees rise, peers can use `tx_init_rbf` to restart the negotiation
with a higher fee rate, replacing the previous unbroadcast transaction.

Tags: #protocol #rbf #transaction #collaboration

## References
- Enabled by: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Uses: [RBF initiation](202602131250-72-tx-init-rbf-message-requests-fee-increase.md)

## Backlinks
- [72 Tx Init Rbf Message Requests Fee Increase](202602131250-72-tx-init-rbf-message-requests-fee-increase.md)
