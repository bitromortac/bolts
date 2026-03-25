## Rationale for Protections
The protocol employs a "Cost-of-Attack" model to defend against these DoS
vectors. By forcing the attacker to incur on-chain fees or lock up their own
capital (e.g., via dual-funding inputs), the system makes griefing economically
irrational.

## Countermeasures
- **Non-locking Inputs:** Implementations should keep UTXOs unlocked and usable
  for other transactions until the funding transaction is fully negotiated and
  signed.
- **Fees:** Requiring the initiator to pay fees for the common transaction
  fields.
- **Timeouts:** Strict timeouts on negotiation steps prevent indefinite
  stalling.

Tags:

## References

## Backlinks
- [66 Tx Add Input Message Contributes Utxos](202602131244-66-tx-add-input-message-contributes-utxos.md)
- [Interactive Transaction Construction Enables Collaboration](202602131261-interactive-transaction-construction-enables-collaboration.md)
