# Tx Signatures Message Exchanges Witnesses

The `tx_signatures` message (Type 71) is used to exchange the witnesses for the
inputs contributed during an interactive transaction construction session.

## Format
- `channel_id`: `channel_id`
- `sha256`: `txid`
- `u16`: `num_witnesses`
- `num_witnesses*witness`: `witnesses`

### Witness Subtype
- `u16`: `len`
- `len*byte`: `witness_data`

## Logic
Witnesses MUST be ordered by the `serial_id` of the input they correspond to.
The protocol enforces a strict ordering for transmission to prevent deadlocks:
the peer with the lowest total satoshis contributed transmits their signatures
first. All signatures MUST use the `SIGHASH_ALL` flag to ensure the entire
transaction is signed.

Tags: #protocol #message #transaction-construction #signing

## References
- Ordering: [Signing order](202602131225-signing-order-prevents-deadlocks.md)
- Protocol: [Interactive construction](202602131261-interactive-transaction-construction-enables-collaboration.md)

## Backlinks
- [Signing Order Prevents Deadlocks](202602131225-signing-order-prevents-deadlocks.md)
- [70 Tx Complete Message Concludes Contributions](202602131248-70-tx-complete-message-concludes-contributions.md)
- [Channel Establishment V2 Supports Collaboration](202602131262-channel-establishment-v2-supports-collaboration.md)
