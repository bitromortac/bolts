# BOLT 11 Writer Encoding Requirements

The BOLT #11 protocol specifies strict constraints for generating the payment
requests (invoices) to ensure cross-compatibility.

## General & Human-Readable Part
- MUST encode the payment request in Bech32 (see BIP-0173).
- SHOULD use upper case for QR codes.
- MAY exceed the 90-character limit specified in BIP-0173.
- MUST encode `prefix` using the required currency.
- MUST include the `amount` if a specific minimum is required.
- MUST encode `amount` as a positive decimal integer with no leading 0s.
- If the `p` multiplier is used, the last decimal of `amount` MUST be `0`.
- SHOULD use the shortest representation possible.

## Data Part Requirements
- MUST set `timestamp` to the number of seconds since Midnight 1 January 1970,
  UTC in big-endian.
- MUST set `signature` to a valid compact ECDSA signature over secp256k1 of
  the SHA-256 hash of the human-readable part and data part (with 0-bit
  padding).
- MUST include exactly one `p` field (payment hash).
- MUST set `payment_hash` to the SHA2 256-bit hash of the `payment_preimage`
  that will be given in return for payment.
- MUST include exactly one `s` field (payment secret).
- MUST include either exactly one `d` or exactly one `h` field.
  - If `d` is included, MUST set `d` to a valid UTF-8 string and SHOULD use a
    complete description.
  - If `h` is included, MUST make the preimage of the hashed description
    available through some unspecified means.
- MAY include one `x` field. If included, MUST use the minimum `data_length`.
- SHOULD include one `c` field (`min_final_cltv_expiry_delta`). If included,
  MUST set `c` to the minimum `cltv_expiry` accepted for the last HTLC in the
  route, and MUST use the minimum `data_length`.
- MAY include one `n` field to specify the public key used for the signature.
- MAY include one or more `f` fields for on-chain fallback (e.g., valid
  witness version and program, or pubkey/script hash).
- MUST use the minimum `data_length` possible for `x`, `c`, and `9` fields
  (no leading 0s).
- MUST pad field data to a multiple of 5 bits, using 0s.
- MUST specify the most-preferred field first if offering multiple of any type.
- MUST include at least one `r` field if there is NO public channel associated
  with its public key. The `r` field MUST contain ordered entries indicating
  the forward route. MAY include more than one `r` field for multiple options.

## Feature Bits Requirements
- MUST set the `9` field to a feature vector compliant with the BOLT 9 origin
  node requirements.
- MUST use the minimum `data_length` possible to encode non-zero bits with no
  0 field-elements at the start. Otherwise, MUST omit the `9` field altogether.

Tags: #bolt-11 #requirement #invoices

## References
- Format: [BOLT 11 Invoice Format Encodes Payment Requests](202602151000-bolt-11-invoice-format.md)

## Backlinks
- [Bolt 11 Requirements](202602151010-Bolt-11-requirements.md)
