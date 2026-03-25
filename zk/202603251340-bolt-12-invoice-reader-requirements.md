# BOLT 12 Invoice Reader Requirements

The `invoice` message reader MUST validate the final payment parameters and
enforce constraints on multi-part payments and expiry.

## Requirements

A reader of an invoice:
- MUST reject the invoice if `invoice_amount` is not present.
- MUST reject the invoice if `invoice_created_at` is not present.
- MUST reject the invoice if `invoice_payment_hash` is not present.
- MUST reject the invoice if `invoice_node_id` is not present.
- if `invreq_chain` is not present:
  - MUST reject the invoice if bitcoin is not a supported chain.
- otherwise:
  - MUST reject the invoice if `invreq_chain`.`chain` is not a supported chain.
- if `invoice_features` contains unknown *odd* bits that are non-zero:
  - MUST ignore the bit.
- if `invoice_features` contains unknown *even* bits that are non-zero:
  - MUST reject the invoice.
- if `invoice_relative_expiry` is present:
  - MUST reject the invoice if the current time since 1970-01-01 UTC is greater than `invoice_created_at` plus `seconds_from_creation`.
- otherwise:
  - MUST reject the invoice if the current time since 1970-01-01 UTC is greater than `invoice_created_at` plus 7200.
- MUST reject the invoice if `invoice_paths` is not present or is empty.
- MUST reject the invoice if `num_hops` is 0 in any `blinded_path` in `invoice_paths`.
- MUST reject the invoice if `invoice_blindedpay` is not present.
- MUST reject the invoice if `invoice_blindedpay` does not contain exactly one `blinded_payinfo` per `invoice_paths`.`blinded_path`.
- For each `invoice_blindedpay`.`payinfo`:
  - MUST NOT use the corresponding `invoice_paths`.`path` if `payinfo`.`features` has any unknown even bits set.
  - MUST reject the invoice if this leaves no usable paths.
- if the invoice is a response to an `invoice_request`:
  - MUST reject the invoice if all fields in ranges 0 to 159 and 1000000000 to 2999999999 (inclusive) do not exactly match the invoice request.
  - if `offer_issuer_id` is present (invoice_request for an offer):
    - MUST reject the invoice if `invoice_node_id` is not equal to `offer_issuer_id`
  - otherwise, if `offer_paths` is present (invoice_request for an offer without id):
    - MUST reject the invoice if `invoice_node_id` is not equal to the final `blinded_node_id` it sent the invoice request to.
  - otherwise (invoice_request without an offer):
    - MAY reject the invoice if it cannot confirm that `invoice_node_id` is correct, out-of-band.
- MUST reject the invoice if `signature` is not a valid signature using `invoice_node_id` as described in [Signature Calculation](202603251350-bolt-12-signature-calculation.md).
- SHOULD prefer to use earlier `invoice_paths` over later ones if it has no other reason for preference.
- if `invoice_features` contains the MPP/compulsory bit:
  - MUST pay the invoice via multiple separate blinded paths.
- otherwise, if `invoice_features` contains the MPP/optional bit:
  - MAY pay the invoice via multiple separate payments.
- otherwise:
  - MUST NOT use multiple parts to pay the invoice.
- if `invreq_amount` is present:
  - MUST reject the invoice if `invoice_amount` is not equal to `invreq_amount`
- otherwise:
  - SHOULD confirm authorization if `invoice_amount`.`msat` is not within the amount range authorized.
- for the bitcoin chain, if the invoice specifies `invoice_fallbacks`:
  - MUST ignore any `fallback_address` for which `version` is greater than 16.
  - MUST ignore any `fallback_address` for which `address` is less than 2 or greater than 40 bytes.
  - MUST ignore any `fallback_address` for which `address` does not meet known requirements for the given `version`
- if `invreq_paths` is present:
  - MUST reject the invoice if it did not arrive via one of those paths.
- otherwise, neither `offer_issuer_id` nor `offer_paths` are present (not derived from an offer):
  - MUST reject the invoice if it arrived via a blinded path.
- otherwise (derived from an offer):
  - MUST reject the invoice if it did not arrive via invoice request `onionmsg_tlv` `reply_path`.

Tags: #requirement #bolt-12 #invoices #protocol

## References
- Entry Point: [BOLT 12 Negotiation Protocol Drives Offers and
  Invoices](202603251215-Bolt-12-offers-protocol.md)
- Message: [BOLT 12 Invoice Message Provides Final Payment
  Parameters](202603251310-bolt-12-invoice-message-provides-payment-parameters.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Tlv Message Structures](202603251250-bolt-12-tlv-message-structures.md)
- [Bolt 12 Invoice Error Requirements](202603251255-bolt-12-invoice-error-requirements.md)
- [Bolt 12 Invoice Message Provides Payment Parameters](202603251310-bolt-12-invoice-message-provides-payment-parameters.md)
