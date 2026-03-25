# BOLT 12 Merkle Tree Signatures Enable Selective Revelation

BOLT 12 uses a Merkle tree construction for signing invoices and requests. This
differs from BOLT 11's linear Bech32 signature, allowing a user to selectively
reveal specific fields of an invoice (e.g., for a tax dispute) without
exposing the entire message.

## Merkle Structure
Each TLV field in a BOLT 12 message (like an `invoice`) is hashed and paired
with a unique nonce to prevent adjacent node revelation in proofs.

1. **Leaf Nodes:** For each TLV field, two leaves are created:
   - `L = H("LnLeaf", tlv_content)`
   - `L_nonce = H("LnNonce" || first_tlv, tlv_type)`
2. **Internal Nodes:** Pairs are sorted and hashed:
   - `Internal = H("LnBranch", lesser_hash || greater_hash)`
3. **Root Signature:** The final Merkle root is signed using BIP-340 Schnorr
   signatures.

```mermaid
graph TD
    Root[Merkle Root] --> B1[LnBranch]
    Root --> B2[LnBranch]
    B1 --> L1[LnLeaf: Field A]
    B1 --> N1[LnNonce: Field A]
    B2 --> L2[LnLeaf: Field B]
    B2 --> N2[LnNonce: Field B]

    style Root fill:#f9f,stroke:#333,stroke-width:2px
```

## Privacy Benefits
By revealing only the path to the root for specific fields, a payer can prove
the validity of an invoice's description or amount while keeping their
`payer_note` or `blinded_paths` private.

Tags: #bolt-12 #cryptography #privacy #signature

## References
- Entry Point: [BOLT 12 Negotiation Protocol Drives Offers and Invoices](202603251215-Bolt-12-offers-protocol.md)
- Defined in: [Signature Calculation](202603251350-bolt-12-signature-calculation.md) (Note: BOLT 12 spec defines this for internal structures)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Signature Calculation](202603251350-bolt-12-signature-calculation.md)
