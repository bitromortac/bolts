# BOLT 11 Invoice Format Encodes Payment Requests

The BOLT #11 invoice protocol defines a simple, extendable, QR-code-ready format
for requesting Lightning payments. It uses Bech32 encoding and consists of a
human-readable part and a data part.

## Human-Readable Part
The human-readable part contains:
1. `prefix`: `ln` + BIP-0173 currency prefix (e.g., `lnbc` for Bitcoin mainnet).
2. `amount`: Optional number in that currency, followed by an optional
   multiplier letter (`m`, `u`, `n`, `p`). The unit encoded is the 'social'
   convention (e.g., 'bitcoin', not satoshis).

## Data Part
The data part contains:
1. `timestamp`: Seconds since 1970 (35 bits, big-endian).
2. **Tagged parts**: Zero or more tagged fields.
3. `signature`: Compact ECDSA/secp256k1 signature over the human-readable and
   data parts (520 bits: 64-byte R||S + 1-byte recovery id).

### Tagged Fields
Each tagged field consists of a `type` (5 bits), `data_length` (10 bits,
big-endian), and `data` (`data_length` x 5 bits). Maximum length is 639 bytes.

Defined types include:
- `p` (1): `payment_hash` (256-bit). Preimage provides proof of payment.
- `s` (16): `payment_secret` (256-bit). Prevents probing.
- `d` (13): Short description of purpose (UTF-8).
- `h` (23): Hashed description (256-bit SHA256).
- `n` (19): Payee public key (33-byte).
- `x` (6): Expiry time in seconds (default 3600).
- `c` (24): `min_final_cltv_expiry_delta` (default 18).
- `f` (9): Fallback on-chain address.
- `r` (3): Routing information for private routes.
- `9` (5): Feature bits.
- `m` (27): Additional metadata.

Tags: #bolt-11 #invoices #payment-request #encoding #protocol

## References
- Parent: [Layer 2 protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- Context: [Invoices](202602131206-invoices-encode-payment-purpose.md)

## Backlinks
- [Invoices Encode Payment Purpose](202602131206-invoices-encode-payment-purpose.md)
- [Bolt 11 Writer Encoding Requirements](202602151005-bolt-11-writer-rules.md)
- [Bolt 11 Reader Parsing Requirements](202602151006-bolt-11-reader-rules.md)
- [Bolt 11 Requirements](202602151010-Bolt-11-requirements.md)
- [Bolt 11 Payer Payee Interactions Define Payment Lifecycle](202603251200-bolt-11-payment-lifecycle.md)
