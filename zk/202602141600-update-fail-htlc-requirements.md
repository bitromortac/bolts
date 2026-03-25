# Update Fail HTLC Requirements

The `update_fail_htlc` message (Type 131) is used to fail an existing HTLC.

## Sending Node Constraints
- **Reason:** MUST include an encrypted `onion_packet` (via `reason` field) that
  tells the sender why the payment failed.
- **Reference:** MUST include the `id` of the HTLC being failed.
- **Shutdown:** MUST NOT send `update_fail_htlc` if the channel has been
  shutdown, unless it is clearing pending HTLCs.

## Receiving Node Constraints
- **Validation:** MUST check that the `id` corresponds to an existing incoming
  HTLC.
- **State:** MUST update local state to remove the HTLC and restore the funds to
  the sender's balance.
- **Forwarding:** MUST fail the corresponding incoming HTLC (if this was a
  forwarded payment) using the decrypted reason.

Tags: #requirement #bolt-2 #htlc #operation

## References
- Defined in: [HTLC fail](202602131266-131-update-fail-htlc-reports-failure.md)
- Logic: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [131 Update Fail Htlc Reports Failure](202602131266-131-update-fail-htlc-reports-failure.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
