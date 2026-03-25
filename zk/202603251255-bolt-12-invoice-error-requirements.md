# BOLT 12 Invoice Error Requirements Define Feedback Mechanisms

Informative errors in BOLT 12 provide a standardized feedback mechanism for
failures in the negotiation protocol. These errors allow nodes to communicate
the exact cause of rejection, such as unsupported chains, invalid amounts, or
missing TLV fields.

## Message Format
The `invoice_error` (Type 17) is sent in response to an `invoice_request` or
`invoice` using the onion `reply_path`.

- **1 (erroneous_field):** tu64 field number of the problematic TLV entry.
- **3 (suggested_value):** Binary blob containing a valid field for that
  number.
- **5 (error):** UTF-8 string containing an explanatory message.

## Writing Requirements
- MUST set `error` to an explanatory string.
- MAY set `erroneous_field` to a specific field number in the original message.
- if `erroneous_field` is set, MAY set `suggested_value` to provide a correction.
- MUST NOT set `suggested_value` if `erroneous_field` is not specified.

## Implementation Benefit
Standardized error feedback enables automated negotiation. For example, if a
payer provides an `invreq_amount` that is rejected due to a currency conversion
disagreement, the merchant can use the `suggested_value` to provide the expected
millisatoshi amount, allowing the payer to automatically retry the request.

Tags: #bolt-12 #requirement #protocol #error-handling

## References
- Parent: [BOLT 12 Negotiation Protocol Drives Offers and Invoices](202603251215-Bolt-12-offers-protocol.md)
- Context: [BOLT 12 Invoice Request Reader Requirements](202603251330-bolt-12-invoice-request-reader-requirements.md)
- Context: [BOLT 12 Invoice Request Writer Requirements](202603251325-bolt-12-invoice-request-writer-requirements.md)
- Context: [BOLT 12 Invoice Reader Requirements](202603251340-bolt-12-invoice-reader-requirements.md)
- Context: [BOLT 12 Invoice Writer Requirements](202603251335-bolt-12-invoice-writer-requirements.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
