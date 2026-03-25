# Update Fail HTLC Reports Failure

The `update_fail_htlc` message (Type 131) is sent when an HTLC cannot be
fulfilled, either due to a timeout, routing failure, or other error.

## Format
- `channel_id`: `channel_id`
- `u64`: `id`
- `u16`: `len`
- `len*byte`: `reason`
- `update_fail_htlc_tlvs`: `tlvs`

### TLV Types
- `1`: `attribution_data`

## Reason
The `reason` field is an opaque encrypted blob intended for the sender of the
HTLC (the origin node). It allows the origin node to understand why the payment
failed without revealing the intermediate nodes.

## Malformed HTLCs
If an onion packet cannot be parsed, the node sends
[update_fail_malformed_htlc](202602131286-135-update-fail-malformed-htlc-reports-parsing-errors.md)
instead, which allows the upstream node to retry or fail the payment with a
specific error code.

Tags: #protocol #message #htlc #error-handling

## References
- Responds to: [Update add HTLC](202602131275-128-update-add-htlc-proposes-payment.md)
- Constraints: [HTLC fail constraints](202602141600-update-fail-htlc-requirements.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
- [135 Update Fail Malformed Htlc Reports Parsing Errors](202602131286-135-update-fail-malformed-htlc-reports-parsing-errors.md)
- [Update Fail Htlc Requirements](202602141600-update-fail-htlc-requirements.md)
