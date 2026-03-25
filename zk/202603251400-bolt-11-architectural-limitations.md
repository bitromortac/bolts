# BOLT 11 Architectural Limitations

The BOLT 11 invoice format imposes several structural constraints that limit its
flexibility and privacy, directly motivating the BOLT 12 protocol.

First, its encoding and data extraction are problematic. The entangled Bech32
format is awkward to transmit over alternative mediums, such as within the
Lightning Network itself, and has known issues with extensions. Furthermore, the
human-readable amount format proved fraught; handling pico-bitcoin (`p`)
representations is more error-prone than modern satoshi-based counting. Field
extraction for external use is also largely unsupported, save for the boutique
`h` fallback for the `d` field.

Second, the protocol lacks flexibility for cryptographic proofs and backward
compatibility. Because a single signature covers the entire invoice, users
cannot prove specific details (selective revelation) without exposing the whole
message. Additionally, the absence of an "it's OK to be odd" rule makes protocol
upgrades and backward compatibility significantly harder.

Finally, BOLT 11 struggles with routing privacy and multi-use scenarios. The
`payment_secret`, intended to prevent probing by intermediary nodes, only works
if the invoice remains strictly private between the payer and payee. Because of
this and the static nature of the payment hash, invoices must be generated per
user and cannot be safely reused; making two payment attempts for the same user
on the same invoice is actively dangerous.

Tags: #bolt-11 #protocol #design-decision #privacy

## References
- Successor: [BOLT 12 Negotiation Protocol](202603251215-Bolt-12-offers-protocol.md)
- Context: [BOLT 11 Requirements](202602151010-Bolt-11-requirements.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
