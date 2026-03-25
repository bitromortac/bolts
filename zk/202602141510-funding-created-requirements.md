# Commitment Transaction Signaling (Funder)

The `funding_created` message (Type 34) is the commitment mechanism used by the
channel funder. After constructing the funding transaction, the funder shares the
outpoint and a signature for the responder's initial commitment transaction.

## Funder Responsibilities
- **Outpoint Specification:** The funder MUST set `funding_txid` and
  `funding_output_index` to reference the 2-of-2 multisig output in the
  unbroadcast funding transaction.
- **Remote Signature:** The funder MUST provide a valid `signature` for the
  responder's first commitment transaction.
- **Protocol Sequencing:** The funder MUST NOT send this message until the
  `accept_channel` phase is successfully validated.

## Responder Verification
- **Signature Audit:** The responder MUST verify the signature against the local
  commitment transaction.
- **Negotiation Failure:** Any signature mismatch MUST result in channel
  failure.

Tags: #requirement #bolt-2 #channel-establishment #v1

## References
- Defined in: [Funding created](202602131242-34-funding-created-message-identifies-outpoint.md)
- Workflow: [v1 establishment](202602131226-v1-workflow-locks-parameters.md)

## Backlinks
- [34 Funding Created Message Identifies Outpoint](202602131242-34-funding-created-message-identifies-outpoint.md)
