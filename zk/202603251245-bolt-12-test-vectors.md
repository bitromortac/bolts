# BOLT 12 Test Vectors

BOLT #12 provides a comprehensive suite of test vectors to verify the encoding
and signing of Offers, Invoice Requests, and Invoices. These vectors ensure
cross-implementation compatibility for the Merkle-tree-based TLV structures.

## Test Categories
The test vectors are categorized by their functional purpose:
- **Format String Tests:** Validate the ASCII/Bech32 encoding, including the use
  of the `+` character for string continuation.
- **Offer Encoding Tests:** Verify that static `lno` structures are correctly
  parsed and that invalid TLV ranges or missing mandatory fields (like
  `offer_issuer_id` when paths are absent) are caught.
- **Signature & Merkle Tests:** Verify the specific leaf hashing (`LnLeaf`,
  `LnNonce`), internal branching (`LnBranch`), and root signature (`BIP-340`)
  for complex TLV streams.

## Implementation Validation
Implementations MUST pass the following criteria defined in the vectors:
- **Ordering:** TLV fields MUST be processed in strictly increasing numerical
  order.
- **Merkle Consistency:** Roots MUST be calculated identically across
  implementations, ensuring that selective revelation proofs remain valid.
- **Canonical Representation:** Multipliers and amounts in human-readable
  strings MUST be handled according to the shortest-representation rules.

Tags: #requirement #bolt-12 #testing #protocol

## References
- External Data: [format-string-test.json](../bolt12/format-string-test.json)
- External Data: [offers-test.json](../bolt12/offers-test.json)
- External Data: [signature-test.json](../bolt12/signature-test.json)
- Parent: [BOLT 12 Negotiation Protocol Drives Offers and Invoices](202603251215-Bolt-12-offers-protocol.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Encoding And Bech32 Usage](202603251260-bolt-12-encoding-and-bech32-usage.md)
