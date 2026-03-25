# Update Add HTLC Requirements

The `update_add_htlc` message (Type 128) allows a node to add an HTLC to the
commitment transaction.

## Sending Node Constraints
- **Shutdown:** MUST NOT send `update_add_htlc` after sending or receiving
  `shutdown`.
- **Value:** MUST set `amount_msat` greater than 0.
- **Expiry:** MUST set `cltv_expiry` to a valid block height (not too far in the
  future, nor in the past).
- **ID:** MUST strictly increase `id` for each new HTLC offer.
- **Dust:** SHOULD NOT add an HTLC if it would result in a dust output in the
  commitment transaction, unless the channel reserve covers it.

## Receiving Node Constraints
- **Validation:** MUST check that `amount_msat` is not larger than the remaining
  capacity of the channel.
- **Limit:** MUST fail the channel if the number of concurrent HTLCs exceeds
  `max_accepted_htlcs`.
- **Duplicate ID:** MUST fail the channel if `id` is not strictly increasing (or
  is a duplicate).
- **Unknown Payment Hash:** MAY reject the HTLC if the `payment_hash` is unknown
  (though typically this is forwarded).

Tags: #requirement #bolt-2 #htlc #operation

## References
- Defined in: [Add HTLC message](202602131275-128-update-add-htlc-proposes-payment.md)
- Logic: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [128 Update Add Htlc Proposes Payment](202602131275-128-update-add-htlc-proposes-payment.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
