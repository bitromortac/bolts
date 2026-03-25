# BOLT 12 Offer Message Initiates Negotiation

The `offer` message (prefix `lno`) acts as a static precursor to a Lightning
Network payment negotiation. Unlike BOLT 11 invoices, an offer is often
long-lived and can be used to request multiple unique invoices from a merchant
or tipping service.

## Purpose and Mechanism
An offer is designed for extreme compactness to facilitate easy sharing via QR
codes or short text strings. It provides the necessary parameters for a payer to
construct an `invoice_request`. Because it does not contain a signature or a
unique payment hash, it is inherently stateless for the issuer; all relevant
data from the offer is reflected back to the issuer in the subsequent request.

## Core Capabilities
- **Currency Flexibility:** Offers can specify amounts in non-lightning
  currencies (ISO 4217), with the conversion to millisatoshis occurring at the
  time of invoice generation.
- **Blinded Routing:** By including `offer_paths`, an issuer can receive
  requests without revealing their node ID or network topology.
- **Quantity Selection:** Offers can specify maximum quantities, allowing for
  simple "shopping cart" or stock-limited logic.

Tags: #protocol #message #bolt-12 #offer

## References
- Structure: [BOLT 12 TLV Message Structures](202603251250-bolt-12-tlv-message-structures.md)
- Requirements: [BOLT 12 Offer Reader Requirements](202603251320-bolt-12-offer-reader-requirements.md)
- Requirements: [BOLT 12 Offer Writer Requirements](202603251315-bolt-12-offer-writer-requirements.md)
- Workflow: [BOLT 12 Payment Flows](202603251220-bolt-12-payment-flow-scenarios.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Offer Writer Requirements](202603251315-bolt-12-offer-writer-requirements.md)
- [Bolt 12 Offer Reader Requirements](202603251320-bolt-12-offer-reader-requirements.md)
