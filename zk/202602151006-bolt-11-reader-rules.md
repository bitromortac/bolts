# BOLT 11 Reader Parsing Requirements

The BOLT #11 protocol specifies strict constraints for parsing Lightning Network
payment requests (invoices) to ensure correct processing.

## General & Human-Readable Part
- MUST parse the address as Bech32, handling uppercase and unlimited length.
- MUST fail the payment if the checksum is incorrect.
- MUST fail the payment if it does NOT understand the `prefix`.
- SHOULD indicate to the payer if the `amount` is empty.
- MUST fail the payment if `amount` contains a non-digit or is followed by
  anything except a valid multiplier.
- MUST multiply `amount` by the `multiplier` value if present.
- MUST fail the payment if multiplier is `p` and the last decimal of `amount`
  is not 0.

## Data Part Requirements
- MUST check that the `signature` is valid.
- MUST skip over `f` fields that use an unknown `version`.
- MUST fail the payment if any field with fixed `data_length` (`p` 52, `h` 52,
  `s` 52, `n` 53) does not have the correct length.
- MUST fail the payment if neither a `d` field nor an `h` field is present, or
  if both are present.
- MUST verify that the SHA-256 hash in the `h` field matches the description.
- MUST use the `n` field to validate the signature if a valid `n` field is
  provided.
- MUST fail the payment if the signature is not compliant with the low-S
  standard rule when an `n` field is provided.
- MUST perform ECDSA public-key recovery and accept both high-S and low-S
  signatures if an `n` field is NOT provided.
- MUST fail the payment if a valid `s` field is not provided. Otherwise, MUST
  use the `s` field as the `payment_secret`.
- MUST use an expiry delta of at least 18 if the `c` field is not provided.
- MUST use the `m` field as the `payment_metadata` if provided.
- SHOULD treat the invoice as invalid if a `c`, `x`, or `9` field is provided
  with a non-minimal `data_length` (i.e., begins with 0 field elements).

## Feature Bits Requirements
- MUST ignore unknown odd bits in the `9` field.
- MUST fail the payment if the `9` field contains unknown even bits, and
  SHOULD indicate the unknown bit to the user.
- MUST NOT attempt the payment if the feature vector does not set all known,
  transitive feature dependencies.
- MAY pay using Basic multi-part payments if the `basic_mpp` feature is
  offered in the invoice.
- MUST NOT use Basic multi-part payments otherwise.

## Security and Sanitization Requirements
- SHOULD always sanitize payment descriptions before displaying them in
  HTML/Javascript contexts to prevent reflected XSS attacks.
- SHOULD avoid optimistically rendering the contents of the payment request
  until all validation, verification, and sanitization processes have been
  successfully completed.
- SHOULD consider using prepared statements, input validation, and/or
  escaping to protect against injection vulnerabilities in persistence engines.

Tags: #bolt-11 #requirement #invoices #security

## References
- Format: [BOLT 11 Invoice Format Encodes Payment Requests](202602151000-bolt-11-invoice-format.md)

## Backlinks
- [Bolt 11 Requirements](202602151010-Bolt-11-requirements.md)
