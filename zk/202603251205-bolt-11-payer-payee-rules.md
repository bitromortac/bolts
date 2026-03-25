# BOLT 11 Payer and Payee Requirements

This Zettel defines the behavioral constraints for payers and payees
interacting with BOLT #11 invoices.

## Payer Requirements
- SHOULD NOT attempt a payment after the `timestamp` plus `expiry` has passed.
- MAY attempt to use the address given in the first `f` field that it
  understands for payment if a Lightning payment fails.
- MAY use the sequence of channels, specified by the `r` field, to route to
  the payee.
- SHOULD consider the fee amount and payment timeout before initiating payment.
- SHOULD use the first `p` field as the payment hash.

## Payee Requirements
- SHOULD NOT accept a payment after the `timestamp` plus `expiry` has passed.
- SHOULD accept up to twice the expected `amount` so the payer can make
  payments harder to track by adding small variations (as specified in BOLT
  #4).

Tags: #bolt-11 #requirement #invoices #lifecycle

## References
- Interaction Lifecycle: [BOLT 11 Payer and Payee Interactions Define Payment Lifecycle](202603251200-bolt-11-payment-lifecycle.md)

## Backlinks
- [Bolt 11 Payer Payee Interactions Define Payment Lifecycle](202603251200-bolt-11-payment-lifecycle.md)
