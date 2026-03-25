# BOLT 12 Invoice Message Provides Final Payment Parameters

The `invoice` message (prefix `lni`) acts as the final payment request and
cryptographic receipt in the BOLT 12 negotiation protocol. It is sent as a
direct response to an `invoice_request`.

## Purpose and Mechanism
A BOLT 12 invoice serves a similar purpose to its BOLT 11 predecessor but uses
Merkle trees and TLV streams instead of Bech32 tagged fields. It commits to the
parameters originally proposed in the offer and request while adding the
specific `payment_hash` and `invoice_node_id`. Once the payment is fulfilled,
the `payment_preimage` can be combined with the invoice to form a complete
proof of payment.

## Core Capabilities
- **Selective Revelation:** Because the signature is over a Merkle tree of
  message fields, a user can prove specific fields (like description or amount)
  to third parties without revealing their entire message.
- **Blinded Paths:** Every BOLT 12 invoice MUST include `invoice_paths`,
  enabling payment over the network without revealing the recipient's node ID.
- **MPP Logic:** Invoices can specify mandatory or optional multi-part payment
  support through the `invoice_features` TLV.

Tags: #protocol #message #bolt-12 #invoices

## References
- Structure: [BOLT 12 TLV Message Structures](202603251250-bolt-12-tlv-message-structures.md)
- Requirements: [BOLT 12 Invoice Reader Requirements](202603251340-bolt-12-invoice-reader-requirements.md)
- Requirements: [BOLT 12 Invoice Writer Requirements](202603251335-bolt-12-invoice-writer-requirements.md)
- Workflow: [BOLT 12 Payment Flows](202603251220-bolt-12-payment-flow-scenarios.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Invoice Writer Requirements](202603251335-bolt-12-invoice-writer-requirements.md)
- [Bolt 12 Invoice Reader Requirements](202603251340-bolt-12-invoice-reader-requirements.md)
