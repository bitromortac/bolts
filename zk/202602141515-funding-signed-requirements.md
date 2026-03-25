# Commitment Transaction Acceptance (Responder)

The `funding_signed` message (Type 35) is the second half of the channel funding
handshake. It is transmitted by the responder to provide the funder with the
necessary witness data to spend the funding transaction into the funder's
initial commitment state.

## Responder Duties
- **Counterparty Signature:** The responder MUST generate a valid `signature`
  for the funder's specific initial commitment transaction.
- **Workflow Dependency:** This message MUST NOT be dispatched before the
  responder has successfully parsed and validated the funder's `funding_created`
  packet.

## Funder Execution
- **Final Audit:** The funder MUST confirm the responder's signature is
  cryptographically sound for the starting commitment state.
- **Blockchain Broadcast:** Once signatures are exchanged and verified, the
  funder MUST broadcast the funding transaction to the network.
- **Error Handling:** Any validation failure MUST terminate the channel
  establishment process.

Tags: #requirement #bolt-2 #channel-establishment #v1

## References
- Defined in: [Funding signed](202602131243-35-funding-signed-message-completes-signatures.md)
- Workflow: [v1 establishment](202602131226-v1-workflow-locks-parameters.md)

## Backlinks
- [35 Funding Signed Message Completes Signatures](202602131243-35-funding-signed-message-completes-signatures.md)
