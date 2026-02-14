# TLV Ensures Backward Compatibility

The Type-Length-Value (TLV) format is used throughout the Lightning protocol to
allow for the backwards-compatible addition of new fields to existing message
types and onion payloads.

## Mechanism
A `tlv_record` consists of:
- **Type:** A [[202602131216-bigsize-optimizes-integer-storage.md]] field
  identifying the field.
- **Length:** A BigSize field indicating the size of the value in bytes.
- **Value:** The actual data payload.

A `tlv_stream` is a concatenation of these records.

## Ordering and Uniqueness
Records in a stream MUST be ordered by strictly-increasing type. This ensures
a canonical encoding, which is essential for computing signatures over the
stream. Each type identifier can appear at most once.

## Versioning
TLV follows the [[202602131211-odd-rule-enables-extensibility.md]]:
- Unknown **even** types cause a parsing failure.
- Unknown **odd** types are safely discarded.

Tags: #serialization #extensibility #tlv

## References
- Used in: [[202602131271-bolt-1-base-protocol-defines-messaging.md]]
- Encoding: [[202602131216-bigsize-optimizes-integer-storage.md]]

## Backlinks
- [[202602131211-odd-rule-enables-extensibility.md]]
- [[202602131216-bigsize-optimizes-integer-storage.md]]
- [[202602131271-bolt-1-base-protocol-defines-messaging.md]]
- [[202602141705-bolt-1-tlv-requirements.md]]
