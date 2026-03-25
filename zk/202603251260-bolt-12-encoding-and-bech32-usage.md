# BOLT 12 Encoding and Bech32 Usage

BOLT 12 uses a specialized ASCII encoding for its human-readable strings,
based on the Bech32 character set. Unlike BOLT 11, it intentionally omits the
six-character trailing checksum, relying instead on the inherent checksums
provided by QR codes and the cryptographic signatures within the messages.

## Encoding Rules
- **Prefixes:** `lno` (Offer), `lnr` (Invoice Request), `lni` (Invoice).
- **Format:** Prefix followed by `1`, then a Bech32-style data string of the
  serialized TLVs in numerical order.
- **Continuation:** Large strings MAY be split using the `+` character followed
  by optional whitespace. This allows the strings to be transmitted over
  length-limited mediums like Twitter or split across multiple QR codes.

## Writing Requirements
- MUST use all lowercase or all uppercase.
- SHOULD use uppercase for QR codes.
- SHOULD use lowercase otherwise.

## Reading Requirements
- MUST handle both all-lowercase and all-uppercase strings.
- MUST remove `+` and any trailing whitespace when encountered between two
  Bech32 characters before parsing.

Tags: #bolt-12 #encoding #protocol

## References
- Parent: [BOLT 12 Negotiation Protocol Drives Offers and Invoices](202603251215-Bolt-12-offers-protocol.md)
- Test Vectors: [BOLT 12 Test Vectors](202603251245-bolt-12-test-vectors.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
