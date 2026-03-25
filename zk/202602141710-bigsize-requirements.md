# BigSize Requirements and Test Vectors

BigSize is a variable-length integer encoding. Correct implementation requires
strict adherence to minimal encoding and verification against standard test
vectors.

## Minimal Encoding Constraints
- **Canonical Form:** MUST use the smallest possible representation for any
  value.
- **Decoding Failure:** MUST fail to parse if a value is not minimally encoded
  (e.g., a 2-byte encoding for a value < `0xfd`).
- **Trailing Data:** MUST fail to parse if the input buffer has fewer bytes than
  indicated by the BigSize prefix.

## Test Vectors
Logic Implementations should be verified by iterating through the following
logical cases:
- **1-byte:** Values `0x00` to `0xfc`.
- **3-bytes:** Values `0xfd` to `0xffff`. Must not use 3 bytes for values <
  `0xfd`.
- **5-bytes:** Values `0x10000` to `0xffffffff`. Must not use 5 bytes for values
  < `0x10000`.
- **9-bytes:** Values `0x100000000` to `0xffffffffffffffff`. Must not use 9
  bytes for values < `0x100000000`.

Tags: #requirement #serialization #bigsize #test-vector

## References
- Defined in: [BigSize encoding](202602131216-bigsize-optimizes-integer-storage.md)
- Used for: [BOLT #1 TLV requirements](202602141705-bolt-1-tlv-requirements.md)

## Backlinks
- [Bigsize Optimizes Integer Storage](202602131216-bigsize-optimizes-integer-storage.md)
