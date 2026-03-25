# Update Fulfill HTLC Requirements

The `update_fulfill_htlc` message (Type 130) is used to settle an HTLC by
providing the preimage.

## Sending Node Constraints
- **Preimage:** MUST check that the `payment_preimage` hashes to the
  corresponding `payment_hash`.
- **Expiry:** MUST send `update_fulfill_htlc` before the CLTV expiry to claim
  the funds.
- **Shutdown:** MUST NOT send `update_fulfill_htlc` if it has received a
  `shutdown` message (exceptions apply for clearing existing HTLCs).

## Receiving Node Constraints
- **Validation:** MUST check that the preimage corresponds to the `payment_hash`
  of an existing HTLC.
- **State:** MUST update the local state to remove the HTLC and credit the
  sender.
- **Idempotency:** MUST ignore duplicate `update_fulfill_htlc` messages.

Tags: #requirement #bolt-2 #htlc #operation

## References
- Defined in: [HTLC fulfill](202602131265-130-update-fulfill-htlc-supplies-preimage.md)
- Logic: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [130 Update Fulfill Htlc Supplies Preimage](202602131265-130-update-fulfill-htlc-supplies-preimage.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
