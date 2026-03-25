# BOLT 12 Signature Calculation Using BIP-340 and Merkle Trees

BOLT 12 signatures utilize BIP-340 Schnorr signatures over a Merkle tree root of
the message fields. This construction ensures that signatures are
cryptographically secure while enabling selective revelation of specific TLV
fields.

## Signature Formulation

All signatures are created according to
[BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) and
tagged as recommended. We define `H(tag, msg)` as `SHA256(SHA256(tag) ||
SHA256(tag) || msg)`, and `SIG(tag, msg, key)` as the signature of `H(tag, msg)`
using `key`.

Each message is signed using one or more **signature TLV elements** (TLV types
240 through 1000 inclusive). For these:
- The **tag** is `lightning` || `messagename` || `fieldname`.
- `lightning` is the literal 9-byte ASCII string.
- `messagename` is the name of the TLV stream (e.g., "invoice_request",
  "invoice").
- `fieldname` is the TLV field containing the signature (e.g., "signature").
- The **msg** is the Merkle root of the TLV stream.

## Merkle Tree Construction

The Merkle tree is formulated similarly to
[BIP-341](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki). To
prevent the revelation of adjacent nodes in proofs, each TLV leaf is paired with
a unique nonce leaf.

The leaves of the Merkle tree are processed in ascending TLV order. For each TLV
field, two leaves are created:
1. **Leaf Node:** `L = H("LnLeaf", tlv_content)`
2. **Nonce Node:** `L_nonce = H("LnNonce" || first_tlv, tlv_type)`

These pairs are then sorted and hashed into internal branches (`LnBranch`) until
a single root is reached.

Tags: #bolt-12 #cryptography #signature #protocol #requirement

## References
- Parent: [BOLT 12 Negotiation Protocol Drives Offers and
  Invoices](202603251215-Bolt-12-offers-protocol.md)
- Implementation: [BOLT 12 Merkle Tree Signatures Enable Selective
  Revelation](202603251240-bolt-12-merkle-tree-signatures.md)

## Backlinks
- [Bolt 12 Merkle Tree Signatures](202603251240-bolt-12-merkle-tree-signatures.md)
- [Bolt 12 Invoice Request Writer Requirements](202603251325-bolt-12-invoice-request-writer-requirements.md)
- [Bolt 12 Invoice Request Reader Requirements](202603251330-bolt-12-invoice-request-reader-requirements.md)
- [Bolt 12 Invoice Writer Requirements](202603251335-bolt-12-invoice-writer-requirements.md)
- [Bolt 12 Invoice Reader Requirements](202603251340-bolt-12-invoice-reader-requirements.md)
