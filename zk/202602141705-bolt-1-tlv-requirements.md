# BOLT 1 TLV Requirements

The Type-Length-Value (TLV) format in BOLT #1 enables backward-compatible
protocol extensions.

## Encoding Constraints
- **Ordering:** MUST order `tlv_record`s in a `tlv_stream` by
  strictly-increasing `type`.
- **Uniqueness:** MUST NOT produce more than a single TLV record with the same
  `type`.
- **Minimal Encoding:** MUST minimally encode `type` and `length` using the
  BigSize format.
- **Custom Identifiers:** SHOULD pick random `type` identifiers for custom
  records (>= 2^16).

## Decoding Constraints
- **Ordering Check:** MUST fail to parse if records are not in
  strictly-increasing `type` order.
- **Minimal Encoding Check:** MUST fail to parse if `type` or `length` are not
  minimally encoded.
- **Trailing Data:** MUST fail to parse if the `tlv_stream` contains trailing
  data after the last record.
- **Unknown Types:** MUST stop parsing and ignore any unknown even `type`
  identifiers (if specified by the context) or skip unknown odd identifiers.

- **Test Vectors:** [TLV vectors](202602141715-bolt-1-tlv-test-vectors.md)
  defines the specific types (`tlv1`..`tlv4`) and scenarios used for
  verification.

Tags: #requirement #bolt-1 #tlv #encoding

## References
- Format Definition: [TLV definition](202602131212-tlv-ensures-backward-compatibility.md)
- Base Protocol: [Base messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- Test Vectors: [Test vectors](202602141715-bolt-1-tlv-test-vectors.md)

## Backlinks
- [Bolt 1 Requirements](202602141540-Bolt-1-requirements.md)
- [Bigsize Requirements](202602141710-bigsize-requirements.md)
- [Bolt 1 Tlv Test Vectors](202602141715-bolt-1-tlv-test-vectors.md)
