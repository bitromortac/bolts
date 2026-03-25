# Open Parameters Propose Constraints

The channel opening messages (`open_channel` and `accept_channel`) allow peers
to propose and negotiate the operating parameters of the channel.

## Critical Parameters
- **Funding Amount:** How much capacity the channel will have.
- **Dust Limit:** The threshold below which outputs are not created on-chain.
- **Channel Reserve:** The minimum balance each side must maintain to
  disincentivize cheating.
- **HTLC Limits:** Caps on the number and value of in-flight payments.

## Negotiation
The initiator proposes values in `open_channel`. The responder accepts them in
`accept_channel` or rejects the channel. In v2, negotiation is more flexible.

Tags: #protocol #negotiation #channel-establishment

## References
- Used in: [v1 establishment](202602131226-v1-workflow-locks-parameters.md)
- Defined by: [Open channel message](202602131273-32-open-channel-message-proposes-parameters.md)

## Backlinks
- [32 Open Channel Message Proposes Parameters](202602131273-32-open-channel-message-proposes-parameters.md)
- [Open Channel Requirements](202602141500-open-channel-requirements.md)
- [Accept Channel Requirements](202602141505-accept-channel-requirements.md)
- [Open Channel2 Requirements](202602141720-open-channel2-requirements.md)
