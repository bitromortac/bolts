# Update Fail Malformed HTLC Reports Parsing Errors

The `update_fail_malformed_htlc` message (Type 135) is sent when a node cannot
parse the onion packet associated with an HTLC. This allows the upstream node to
retry or fail the payment with a specific error code.

## Format
- `channel_id`: `channel_id`
- `u64`: `id`
- `sha256`: `sha256_of_onion`
- `u16`: `failure_code`

## Usage
Instead of sending an opaque encrypted failure message (as in
`update_fail_htlc`), this message explicitly signals that the onion itself was
invalid or corrupt. The `sha256_of_onion` allows the upstream node to verify
which onion caused the error.

Tags: #protocol #message #htlc #error-handling

## References
- Alternative to: [HTLC fail](202602131266-131-update-fail-htlc-reports-failure.md)
- Part of: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [131 Update Fail Htlc Reports Failure](202602131266-131-update-fail-htlc-reports-failure.md)
