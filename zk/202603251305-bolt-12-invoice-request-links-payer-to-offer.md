# BOLT 12 Invoice Request Message Links Payer to Offer

The `invoice_request` message (prefix `lnr`) acts as a bridge between an
existing offer (or an initial payment request) and a dynamic invoice. It
identifies the payer to the issuer and provides the specific parameters for a
single payment.

## Purpose and Mechanism
A request is typically sent over an onion message to the issuer identified in the
offer. It contains the transient `invreq_payer_id`, which allows the payer to
prove they were the requester of the specific invoice that follows. By copying
the fields from the original offer, the request ensures that the merchant can
remain stateless or verify that its original constraints are being met.

## Core Capabilities
- **Payer Proof:** The inclusion of a transient public key and a signature over
  the request TLVs allows for cryptographic proof of request, preventing third
  parties from claiming the invoice.
- **Quantity & Metadata:** The request can specify a specific quantity of items
  from an offer and include `invreq_metadata` (nonces) to ensure signature
  entropy.
- **Static Requesting:** In cases where no offer exists (e.g., a "pay-to-me"
  link), the `invoice_request` can contain the necessary offer fields (like
  description and issuer id) to initiate the flow.

Tags: #protocol #message #bolt-12 #invoice-request

## References
- Structure: [BOLT 12 TLV Message Structures](202603251250-bolt-12-tlv-message-structures.md)
- Requirements: [BOLT 12 Invoice Request Reader Requirements](202603251330-bolt-12-invoice-request-reader-requirements.md)
- Requirements: [BOLT 12 Invoice Request Writer Requirements](202603251325-bolt-12-invoice-request-writer-requirements.md)
- Workflow: [BOLT 12 Payment Flows](202603251220-bolt-12-payment-flow-scenarios.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Invoice Request Writer Requirements](202603251325-bolt-12-invoice-request-writer-requirements.md)
- [Bolt 12 Invoice Request Reader Requirements](202603251330-bolt-12-invoice-request-reader-requirements.md)
