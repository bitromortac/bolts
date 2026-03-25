# BOLT 12 Invoice Request Writer Requirements

The `invoice_request` message writer MUST ensure that all required fields from
the offer are mirrored and that the request is cryptographically valid.

## Requirements

The writer:
- if it is responding to an offer:
  - MUST copy all fields from the offer (including unknown fields).
  - if `offer_chains` is set:
    - MUST set `invreq_chain` to one of `offer_chains` unless that chain is
      bitcoin, in which case it SHOULD omit `invreq_chain`.
  - otherwise:
    - if it sets `invreq_chain` it MUST set it to bitcoin.
  - MUST set `signature`.`sig` as detailed in [Signature
    Calculation](202603251350-bolt-12-signature-calculation.md) using the `invreq_payer_id`.
  - if `offer_amount` is not present:
    - MUST specify `invreq_amount`.
  - otherwise:
    - MAY omit `invreq_amount`.
    - if it sets `invreq_amount`:
      - MUST specify `invreq_amount`.`msat` as greater or equal to amount
        expected by `offer_amount` (and, if present, `offer_currency` and
        `invreq_quantity`).
  - MUST set `invreq_payer_id` to a transient public key.
  - MUST remember the secret key corresponding to `invreq_payer_id`.
  - if `offer_quantity_max` is present:
    - MUST set `invreq_quantity` to greater than zero.
    - if `offer_quantity_max` is non-zero:
      - MUST set `invreq_quantity` less than or equal to `offer_quantity_max`.
  - otherwise:
    - MUST NOT set `invreq_quantity`
- otherwise (not responding to an offer):
  - MUST set `offer_description` to a complete description of the purpose of
    the payment.
  - MUST set (or not set) `offer_absolute_expiry` and `offer_issuer` as it
    would for an offer.
  - MUST set `invreq_payer_id` (as it would set `offer_issuer_id` for an
    offer).
  - MUST set `invreq_paths` as it would set (or not set) `offer_paths` for an
    offer.
  - MUST NOT include `signature`, `offer_metadata`, `offer_chains`,
    `offer_amount`, `offer_currency`, `offer_features`, `offer_quantity_max`,
    `offer_paths` or `offer_issuer_id`
  - if the chain for the invoice is not solely bitcoin:
    - MUST specify `invreq_chain` the offer is valid for.
  - MUST set `invreq_amount`.
- MUST NOT set any non-signature TLV fields outside the inclusive ranges: 0 to
  159 and 1000000000 to 2999999999
- MUST set `invreq_metadata` to an unpredictable series of bytes.
- if it sets `invreq_amount`:
  - MUST set `msat` in multiples of the minimum lightning-payable unit (e.g.
    milli-satoshis for bitcoin) for `invreq_chain` (or for bitcoin, if there
    is no `invreq_chain`).
- if it supports bolt12 invoice request features:
  - MUST set `invreq_features`.`features` to the bitmap of features.
- if it received the offer from which it constructed this `invoice_request`
  using BIP 353 resolution:
  - MUST include `invreq_bip_353_name` with,
    - `name` set to the post-₿, pre-@ part of the BIP 353 HRN,
    - `domain` set to the post-@ part of the BIP 353 HRN.

Tags: #requirement #bolt-12 #invoice-request #protocol

## References
- Entry Point: [BOLT 12 Negotiation Protocol Drives Offers and
  Invoices](202603251215-Bolt-12-offers-protocol.md)
- Message: [BOLT 12 Invoice Request Message Links Payer to
  Offer](202603251305-bolt-12-invoice-request-links-payer-to-offer.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Tlv Message Structures](202603251250-bolt-12-tlv-message-structures.md)
- [Bolt 12 Invoice Error Requirements](202603251255-bolt-12-invoice-error-requirements.md)
- [Bolt 12 Invoice Request Links Payer To Offer](202603251305-bolt-12-invoice-request-links-payer-to-offer.md)
