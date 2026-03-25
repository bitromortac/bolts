# Update Add HTLC Proposes Payment

The `update_add_htlc` message (Type 128) is used to offer an HTLC to the peer.
It initiates the process of transferring value across the channel.

## Format
- `channel_id`: `channel_id`
- `u64`: `id`
- `u64`: `amount_msat`
- `sha256`: `payment_hash`
- `u32`: `cltv_expiry`
- `1366*byte`: `onion_routing_packet`
- `update_add_htlc_tlvs`: `tlvs`

### TLV Types
- `0`: `blinded_path` (point)

## Requirements
- **Amount:** Must be > 0 and meet the receiver's minimum.
- **Expiry:** Must be reasonable (not too far in the future).
- **Onion:** Must be a valid Sphinx packet.

Tags: #protocol #message #htlc #payment

## References
- Part of: [Normal operation](202602131245-normal-operation-uses-htlcs.md)
- Constraints: [HTLC add constraints](202602141550-update-add-htlc-requirements.md)
- Uses: [Invoices](202602131206-invoices-encode-payment-purpose.md) (payment hash)

## Backlinks
- [Conditional Payments Connect Networks](202602131203-conditional-payments-connect-networks.md)
- [Htlc Enables Trustless Payments](202602131209-htlc-enables-trustless-payments.md)
- [Normal Operation Uses Htlcs](202602131245-normal-operation-uses-htlcs.md)
- [130 Update Fulfill Htlc Supplies Preimage](202602131265-130-update-fulfill-htlc-supplies-preimage.md)
- [131 Update Fail Htlc Reports Failure](202602131266-131-update-fail-htlc-reports-failure.md)
- [Onion Routing Ensures Privacy](202602131285-onion-routing-ensures-privacy.md)
- [Update Add Htlc Requirements](202602141550-update-add-htlc-requirements.md)
