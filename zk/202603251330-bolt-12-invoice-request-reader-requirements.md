# BOLT 12 Invoice Request Reader Requirements

The `invoice_request` message reader MUST validate the request against the
original offer and ensure the cryptographic signature is correct.

## Requirements

The reader:
- MUST reject the invoice request if `invreq_payer_id` or `invreq_metadata` are
  not present.
- MUST reject the invoice request if any non-signature TLV fields are outside
  the inclusive ranges: 0 to 159 and 1000000000 to 2999999999
- if `invreq_features` contains unknown *odd* bits that are non-zero:
  - MUST ignore the bit.
- if `invreq_features` contains unknown *even* bits that are non-zero:
  - MUST reject the invoice request.
- MUST reject the invoice request if `signature` is not correct as detailed in
  [Signature Calculation](202603251350-bolt-12-signature-calculation.md) using the
  `invreq_payer_id`.
- if `num_hops` is 0 in any `blinded_path` in `invreq_paths`:
  - MUST reject the invoice request.
- if `offer_issuer_id` is present, and `invreq_metadata` is identical to a
  previous `invoice_request`:
  - MAY simply reply with the previous invoice.
- otherwise:
  - MUST NOT reply with a previous invoice.
- if `offer_issuer_id` or `offer_paths` are present (response to an offer):
  - MUST reject the invoice request if the offer fields do not exactly match a
    valid, unexpired offer.
  - if `offer_paths` is present:
    - MUST ignore the invoice_request if it did not arrive via one of those
      paths.
  - otherwise:
    - MUST ignore any invoice_request if it arrived via a blinded path.
  - if `offer_quantity_max` is present:
    - MUST reject the invoice request if there is no `invreq_quantity` field.
    - if `offer_quantity_max` is non-zero:
      - MUST reject the invoice request if `invreq_quantity` is zero, OR
        greater than `offer_quantity_max`.
  - otherwise:
    - MUST reject the invoice request if there is an `invreq_quantity` field.
  - if `offer_amount` is present:
    - MUST calculate the *expected amount* using the `offer_amount`:
      - if `offer_currency` is not the `invreq_chain` currency, convert to the
        `invreq_chain` currency.
      - if `invreq_quantity` is present, multiply by
        `invreq_quantity`.`quantity`.
    - if `invreq_amount` is present:
      - MUST reject the invoice request if `invreq_amount`.`msat` is less than
        the *expected amount*.
      - MAY reject the invoice request if `invreq_amount`.`msat` greatly
        exceeds the *expected amount*.
  - otherwise (no `offer_amount`):
    - MUST reject the invoice request if it does not contain `invreq_amount`.
  - SHOULD send an invoice in response using the `onionmsg_tlv` `reply_path`.
- otherwise (no `offer_issuer_id` or `offer_paths`, not a response to our
  offer):
  - MUST reject the invoice request if any of the following are present:
    - `offer_chains`, `offer_features` or `offer_quantity_max`.
  - MUST reject the invoice request if `invreq_amount` is not present.
  - MAY use `offer_amount` (or `offer_currency`) for informational display to
    user.
  - if it sends an invoice in response:
    - MUST use `invreq_paths` if present, otherwise MUST use
      `invreq_payer_id` as the node id to send to.
- if `invreq_chain` is not present:
  - MUST reject the invoice request if bitcoin is not a supported chain.
- otherwise:
  - MUST reject the invoice request if `invreq_chain`.`chain` is not a
    supported chain.
- if `invreq_bip_353_name` is present:
  - MUST reject the invoice request if `name` or `domain` contain any bytes
    which are not `0`-`9`, `a`-`z`, `A`-`Z`, `-`, `_` or `.`.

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
