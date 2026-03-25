# BigSize Optimizes Integer Storage

BigSize is a variable-length, unsigned integer encoding used throughout the
Lightning protocol. It is similar to Bitcoin's CompactSize but uses big-endian
byte ordering.

## Encoding Rules
- Value < `0xfd`: Encoded as a single `u8`.
- `0xfd` <= Value <= `0xffff`: Encoded as `0xfd` followed by a 2-byte `u16`.
- `0x10000` <= Value <= `0xffffffff`: Encoded as `0xfe` followed by a 4-byte
  `u32`.
- Value > `0xffffffff`: Encoded as `0xff` followed by an 8-byte `u64`.

## Strictness
BigSize requires minimal encoding. For example, the value `0` must be encoded as
a single byte `0x00`, not as a `u16` with value 0.

Tags: #serialization #encoding #bigsize

## References
- Used in: [TLV format](202602131212-tlv-ensures-backward-compatibility.md)
- Requirements: [BigSize constraints](202602141710-bigsize-requirements.md)

## Backlinks
- [Tlv Ensures Backward Compatibility](202602131212-tlv-ensures-backward-compatibility.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [Bigsize Requirements](202602141710-bigsize-requirements.md)
