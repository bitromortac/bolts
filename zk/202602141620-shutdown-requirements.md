# Shutdown Requirements

The `shutdown` message (Type 38) initiates the channel closing negotiation.

## Sending Node Constraints
- **State Check:** MUST NOT send `shutdown` if it hasn't finished the initial
  handshake (sent `funding_created`/`funding_signed`).
- **Pending Updates:** MUST NOT send `shutdown` if there are updates pending on
  the receiver's commitment transaction.
- **Uniqueness:** MUST NOT send multiple `shutdown` messages.
- **HTLC Restriction:** MUST NOT send any `update_add_htlc` after sending
  `shutdown`.
- **Final Update:** Once all HTLCs are resolved and no `revoke_and_ack` is
  pending, MUST NOT send any further `update` messages.
- **Script Consistency:** If `upfront_shutdown_script` was negotiated, MUST send
  the exact same `scriptpubkey`.
- **Script Form:** MUST set `scriptpubkey` to a supported Bitcoin script form
  (P2WPKH, P2WSH, or negotiated Segwit/Simple Close versions).

## Receiving Node Constraints
- **Handshake Check:** SHOULD fail the channel if `shutdown` is received before
  the initial handshake is complete.
- **Script Validation:** SHOULD warn if the `scriptpubkey` is not in a
  recognized form.
- **Automatic Reply:** MUST reply with its own `shutdown` once its own updates
  are clear, unless it has already sent one.
- **Upfront Script Check:** MUST fail the connection if `scriptpubkey` differs
  from a previously negotiated `upfront_shutdown_script`.

## Rationale
Ensuring the state is "clean" (no pending updates) before starting shutdown
avoids complex edge cases during closing negotiation.

Tags: #requirement #bolt-2 #closing #lifecycle

## References
- Defined in: [Shutdown message](202602131267-38-shutdown-message-initiates-channel-close.md)
- Logic: [Closure methods](202602131260-channel-closure-methods-enforce-integrity.md)

## Backlinks
- [38 Shutdown Message Initiates Channel Close](202602131267-38-shutdown-message-initiates-channel-close.md)
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
- [Closing Signed Requirements](202602141625-closing-signed-requirements.md)
