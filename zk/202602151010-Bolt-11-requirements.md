# BOLT 11 Requirements

This collection aggregates the mandatory requirements for generating and parsing
Lightning Network payment requests (invoices) as defined in BOLT #11.

## Format & Parsing
- **Format Definition:** [BOLT 11 Format](202602151000-bolt-11-invoice-format.md)
  specifies the Bech32 encoding format for invoices.
- **Writer Requirements:** [BOLT 11 Writer Encoding Requirements](202602151005-bolt-11-writer-rules.md)
  specifies how a node must encode and generate the payment request.
- **Reader Requirements:** [BOLT 11 Reader Parsing Requirements](202602151006-bolt-11-reader-rules.md)
  specifies how a node must parse and validate a received payment request.

Tags: #requirement #bolt-11 #entry-point #invoices

## References
- Parent: [BOLT Protocol Requirements](202602141545-Bolt-protocol-requirements.md)
- Context: [Invoices](202602131206-invoices-encode-payment-purpose.md)

## Backlinks
- [Bolt Protocol Requirements](202602141545-Bolt-protocol-requirements.md)
- [Bolt 11 Architectural Limitations](202603251400-bolt-11-architectural-limitations.md)
