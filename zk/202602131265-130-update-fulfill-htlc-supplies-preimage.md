# Update Fulfill HTLC Supplies Preimage

The `update_fulfill_htlc` message (Type 130) is sent by the receiver of an HTLC
to claim the funds. It provides the payment preimage that corresponds to the
HTLC's payment hash.

## Format
- `channel_id`: `channel_id`
- `u64`: `id`
- `32*byte`: `payment_preimage`
- `update_fulfill_htlc_tlvs`: `tlvs`

### TLV Types
- `1`: `attribution_data`

## Requirements
The sender MUST provide a preimage that hashes to the `payment_hash` of the
referenced HTLC. Once sent, the HTLC is considered irrevocably committed to be
fulfilled. The receiver MUST fulfill the incoming HTLC that corresponds to this
outgoing HTLC if it is forwarding.

Tags: #protocol #message #htlc #payment

## References
- Constraints: [HTLC fulfill constraints](202602141555-update-fulfill-htlc-requirements.md)
- Responds to: [Update add HTLC](202602131275-128-update-add-htlc-proposes-payment.md)
- Part of: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [Update Fulfill Htlc Requirements](202602141555-update-fulfill-htlc-requirements.md)
