# Interactive Transaction Construction Requirements

Interactive transaction construction allows nodes to collaboratively build a
Bitcoin transaction by exchanging inputs and outputs.

## General Requirements
- **Input Confirmation:** If `require_confirmed_inputs` (Type 2) was negotiated,
  nodes MUST NOT add unconfirmed inputs.
- **Opener's Role:** The opener MUST add at least one output containing the
  channel's funding output.
- **RBF Attempts:** RBF transactions MUST share at least one input with previous
  attempts and MUST pay higher total fees. Use `funding_output_contribution`
  (Type 0) to adjust contributions.

## Message Requirements
- **tx_add_input:** MUST include a valid outpoint and serial ID.
- **tx_add_output:** MUST include a valid script and amount.
- **tx_complete:** Nodes MUST signal completion consecutively. Accepters MUST
  validate the funding output's existence and value.
- **tx_signatures:** MUST only be sent after a valid `commitment_signed`
  exchange. MUST NOT lower the feerate below the opener's requirement.

## Rationale
Collaborative construction ensures both parties contribute liquidity while
preventing fee-griefing by ensuring only confirmed or specific inputs are used.

Tags: #requirement #bolt-2 #dual-funding #establishment

## References
- Defined in: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)
- Protocol: [Channel v2 establishment](202602131262-channel-establishment-v2-supports-collaboration.md)

## Backlinks
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
