# BOLT 12 Offer Reader Requirements

The `offer` message reader MUST validate incoming offers to ensure they are
safe to process and compatible with the node's supported features.

## Requirements

A reader of an offer:
- if the offer contains any TLV fields outside the inclusive ranges: 1 to 79
  and 1000000000 to 1999999999:
  - MUST NOT respond to the offer.
- if `offer_features` contains unknown *odd* bits that are non-zero:
  - MUST ignore the bit.
- if `offer_features` contains unknown *even* bits that are non-zero:
  - MUST NOT respond to the offer.
  - SHOULD indicate the unknown bit to the user.
- if `offer_chains` is not set:
  - if the node does not accept bitcoin invoices:
    - MUST NOT respond to the offer
- otherwise: (`offer_chains` is set):
  - if the node does not accept invoices for at least one of the `chains`:
    - MUST NOT respond to the offer
- if `offer_amount` is set and `offer_description` is not set:
  - MUST NOT respond to the offer.
- if `offer_currency` is set and `offer_amount` is not set:
  - MUST NOT respond to the offer.
- if neither `offer_issuer_id` nor `offer_paths` are set:
  - MUST NOT respond to the offer.
- if `num_hops` is 0 in any `blinded_path` in `offer_paths`:
  - MUST NOT respond to the offer.
- if it uses `offer_amount` to provide the user with a cost estimate:
  - MUST take into account the currency units for `offer_amount`:
    - `offer_currency` field if set
    - otherwise, the minimum lightning-payable unit (e.g. milli-satoshis for
      bitcoin).
  - MUST warn the user if the received `invoice_amount` differs significantly
    from that estimate.
- if the current time is after `offer_absolute_expiry`:
  - MUST NOT respond to the offer.
- if it chooses to send an invoice request, it sends an onion message:
  - if `offer_paths` is set:
    - MUST send the onion message via any path in `offer_paths` to the final
      `onion_msg_hop`.`blinded_node_id` in that path
  - otherwise:
    - MUST send the onion message to `offer_issuer_id`
  - MAY send more than one invoice request onion message at once.

Tags: #requirement #bolt-12 #offer #protocol

## References
- Entry Point: [BOLT 12 Negotiation Protocol Drives Offers and
  Invoices](202603251215-Bolt-12-offers-protocol.md)
- Message: [BOLT 12 Offer Message Initiates
  Negotiation](202603251300-bolt-12-offer-message-initiates-negotiation.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Tlv Message Structures](202603251250-bolt-12-tlv-message-structures.md)
- [Bolt 12 Offer Message Initiates Negotiation](202603251300-bolt-12-offer-message-initiates-negotiation.md)
