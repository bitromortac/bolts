# BOLT 11 Payer and Payee Interactions Define Payment Lifecycle

The BOLT #11 specification outlines the lifecycle for interactions between
payers and payees during the invoice payment process. The overarching intent is
that a payer recovers the payee's node ID from the signature and verifies that
conditions such as fees, expiry, and block timeouts are acceptable before
attempting a payment.

To successfully reach the final node, a payer can augment its routing
information using `r` fields provided in the invoice. Additionally, a payee
may accept up to twice the expected amount, which allows the payer to add small
variations to make payments harder to track (as specified in BOLT #4). If a
payment succeeds and is later disputed, the payer can use both the signed offer
from the payee and proof of successful payment to resolve the dispute.

Tags: #bolt-11 #protocol #lifecycle #invoices

## References
- Requirements: [BOLT 11 Payer and Payee Requirements](202603251205-bolt-11-payer-payee-rules.md)
- Invoice Format: [BOLT 11 Invoice Format Encodes Payment Requests](202602151000-bolt-11-invoice-format.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Bolt 11 Payer Payee Rules](202603251205-bolt-11-payer-payee-rules.md)
