# BOLT 12 Invoice Writer Requirements

The `invoice` message writer MUST correctly represent the negotiated parameters
and provide the necessary routing information via blinded paths.

## Requirements

A writer of an invoice:
- MUST set `invoice_created_at` to the number of seconds since Midnight 1
  January 1970, UTC when the invoice was created.
- MUST set `invoice_amount` to the minimum amount it will accept, in units of
  the minimal lightning-payable unit (e.g. milli-satoshis for bitcoin) for
  `invreq_chain`.
- if the invoice is in response to an `invoice_request`:
  - MUST copy all non-signature fields from the invoice request (including unknown fields).
  - if `invreq_amount` is present:
    - MUST set `invoice_amount` to `invreq_amount`
  - otherwise:
    - MUST set `invoice_amount` to the *expected amount*.
- MUST set `invoice_payment_hash` to the SHA256 hash of the
  `payment_preimage` that will be given in return for payment.
- if `offer_issuer_id` is present:
  - MUST set `invoice_node_id` to the `offer_issuer_id`
- otherwise, if `offer_paths` is present:
  - MUST set `invoice_node_id` to the final `blinded_node_id` on the path it received the invoice request
- MUST specify exactly one signature TLV element: `signature`.
  - MUST set `sig` to the signature using `invoice_node_id` as described in [Signature Calculation](202603251350-bolt-12-signature-calculation.md).
- if it requires multiple parts to pay the invoice:
  - MUST set `invoice_features`.`features` bit `MPP/compulsory`
- or if it allows multiple parts to pay the invoice:
  - MUST set `invoice_features`.`features` bit `MPP/optional`
- if the expiry for accepting payment is not 7200 seconds after `invoice_created_at`:
  - MUST set `invoice_relative_expiry`.`seconds_from_creation` to the number of
    seconds after `invoice_created_at` that payment of this invoice should not be attempted.
- if it accepts onchain payments:
  - MAY specify `invoice_fallbacks`
  - SHOULD specify `invoice_fallbacks` in order of most-preferred to least-preferred
    if it has a preference.
  - for the bitcoin chain, it MUST set each `fallback_address` with
    `version` as a valid witness version and `address` as a valid witness
    program
- MUST include `invoice_paths` containing one or more paths to the node.
  - MUST specify `invoice_paths` in order of most-preferred to least-preferred if it has a preference.
  - MUST include `invoice_blindedpay` with exactly one `blinded_payinfo` for each `blinded_path` in `paths`, in order.
  - MUST set `features` in each `blinded_payinfo` to match `encrypted_data_tlv`.`allowed_features` (or empty, if no `allowed_features`).
  - SHOULD ignore any payment which does not use one of the paths.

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
