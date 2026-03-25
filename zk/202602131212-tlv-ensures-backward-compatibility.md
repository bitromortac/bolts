# TLV Ensures Backward Compatibility

The Type-Length-Value (TLV) format is used throughout the Lightning protocol to
allow for the backwards-compatible addition of new fields to existing message
types and onion payloads.

## Mechanism
A `tlv_record` consists of:
- **Type:** A [BigSize](202602131216-bigsize-optimizes-integer-storage.md) field
  identifying the field.
- **Length:** A BigSize field indicating the size of the value in bytes.
- **Value:** The actual data payload.

A `tlv_stream` is a concatenation of these records.

## Ordering and Uniqueness
Records in a stream MUST be ordered by strictly-increasing type. This ensures
a canonical encoding, which is essential for computing signatures over the
stream. Each type identifier can appear at most once.

## Versioning
TLV follows the [odd rule](202602131211-odd-rule-enables-extensibility.md):
- Unknown **even** types cause a parsing failure.
- Unknown **odd** types are safely discarded.

Tags: #serialization #extensibility #tlv

## References
- Used in: [Base protocol](202602131271-bolt-1-base-protocol-defines-messaging.md)
- Encoding: [BigSize encoding](202602131216-bigsize-optimizes-integer-storage.md)

## Backlinks
- [Odd Rule Enables Extensibility](202602131211-odd-rule-enables-extensibility.md)
- [Bigsize Optimizes Integer Storage](202602131216-bigsize-optimizes-integer-storage.md)
- [Bolt 1 Base Protocol Defines Messaging](202602131271-bolt-1-base-protocol-defines-messaging.md)
- [Bolt 1 Tlv Requirements](202602141705-bolt-1-tlv-requirements.md)
- [Bolt 1 Tlv Test Vectors](202602141715-bolt-1-tlv-test-vectors.md)
