# BOLT 12 Negotiation Protocol Drives Offers and Invoices

The BOLT 12 negotiation protocol provides a flexible, privacy-focused framework
for requesting and sending payments on the Lightning Network using a multi-stage
handshake of Offers, Invoice Requests, and Invoices. It overcomes the
limitations of static BOLT 11 invoices by separating the initial intent from the
final cryptographic payment request.

## Structure
- **Limitations:** The architectural constraints of the predecessor are detailed
  in [BOLT 11 Architectural
  Limitations](202603251400-bolt-11-architectural-limitations.md).

- **Flow Scenarios:** Two primary payment workflows are supported, detailed in
  [BOLT 12 Payment Flows Separate Requesting From
  Invoicing](202603251220-bolt-12-payment-flow-scenarios.md).

- **Messages:** The three core messages defining the negotiation protocol are:
  - [BOLT 12 Offer Message Initiates Negotiation](202603251300-bolt-12-offer-message-initiates-negotiation.md)
  - [BOLT 12 Invoice Request Message Links Payer to Offer](202603251305-bolt-12-invoice-request-links-payer-to-offer.md)
  - [BOLT 12 Invoice Message Provides Final Payment Parameters](202603251310-bolt-12-invoice-message-provides-payment-parameters.md)

- **Offers:** The precursor requirements are split by role:
  - [BOLT 12 Offer Writer Requirements](202603251315-bolt-12-offer-writer-requirements.md)
  - [BOLT 12 Offer Reader Requirements](202603251320-bolt-12-offer-reader-requirements.md)

- **Invoice Requests:** Interaction requirements are split by role:
  - [BOLT 12 Invoice Request Writer Requirements](202603251325-bolt-12-invoice-request-writer-requirements.md)
  - [BOLT 12 Invoice Request Reader Requirements](202603251330-bolt-12-invoice-request-reader-requirements.md)

- **Invoices:** Final payment requirements are split by role:
  - [BOLT 12 Invoice Writer Requirements](202603251335-bolt-12-invoice-writer-requirements.md)
  - [BOLT 12 Invoice Reader Requirements](202603251340-bolt-12-invoice-reader-requirements.md)

- **Privacy & Signatures:** BOLT 12 uses Merkle trees to enable selective
  revelation of message fields, as described in [BOLT 12 Merkle Tree Signatures
  Enable Selective Revelation](202603251240-bolt-12-merkle-tree-signatures.md).

- **Test Vectors:** Comprehensive verification suites for Offers, Invoice
  Requests, and Invoices are documented in [BOLT 12 Test
  Vectors](202603251245-bolt-12-test-vectors.md).

- **TLV Wire Formats:** The literal structures and type mappings for Offers,
  Requests, and Invoices are defined in [BOLT 12 TLV Message Structures Define
  Wire Formats](202603251250-bolt-12-tlv-message-structures.md).

- **Error Mechanisms:** Standardized feedback for failed negotiations is
  documented in [BOLT 12 Invoice Error Requirements Define Feedback
  Mechanisms](202603251255-bolt-12-invoice-error-requirements.md).

- **ASCII Encoding:** The Bech32-based string representation and continuation
  logic is defined in [BOLT 12 Encoding and Bech32
  Usage](202603251260-bolt-12-encoding-and-bech32-usage.md).

Tags: #requirement #bolt-12 #entry-point #protocol

## References

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Bolt 12 Payment Flow Scenarios](202603251220-bolt-12-payment-flow-scenarios.md)
- [Bolt 12 Merkle Tree Signatures](202603251240-bolt-12-merkle-tree-signatures.md)
- [Bolt 12 Test Vectors](202603251245-bolt-12-test-vectors.md)
- [Bolt 12 Tlv Message Structures](202603251250-bolt-12-tlv-message-structures.md)
- [Bolt 12 Invoice Error Requirements](202603251255-bolt-12-invoice-error-requirements.md)
- [Bolt 12 Encoding And Bech32 Usage](202603251260-bolt-12-encoding-and-bech32-usage.md)
- [Bolt 12 Offer Writer Requirements](202603251315-bolt-12-offer-writer-requirements.md)
- [Bolt 12 Offer Reader Requirements](202603251320-bolt-12-offer-reader-requirements.md)
- [Bolt 12 Invoice Request Writer Requirements](202603251325-bolt-12-invoice-request-writer-requirements.md)
- [Bolt 12 Invoice Request Reader Requirements](202603251330-bolt-12-invoice-request-reader-requirements.md)
- [Bolt 12 Invoice Writer Requirements](202603251335-bolt-12-invoice-writer-requirements.md)
- [Bolt 12 Invoice Reader Requirements](202603251340-bolt-12-invoice-reader-requirements.md)
- [Bolt 12 Signature Calculation](202603251350-bolt-12-signature-calculation.md)
- [Bolt 11 Architectural Limitations](202603251400-bolt-11-architectural-limitations.md)
