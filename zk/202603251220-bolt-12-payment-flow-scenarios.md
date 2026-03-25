# BOLT 12 Payment Flows Separate Requesting From Invoicing

Unlike BOLT 11, where an invoice is tied strictly to an end user and a fixed
payment flow, BOLT 12 defines a multi-stage negotiation protocol. This separates
the *offer* to pay (or receive payment) from the specific *invoice* that acts
as the final cryptographic receipt.

```mermaid
sequenceDiagram
    participant U as User (Payer)
    participant M as Merchant (Payee)
    Note over M: Publishes Offer (Static)
    U->>M: onion_message(invoice_request)
    M-->>U: onion_message(invoice)
    U->>M: make_payment(invoice)
```

## User-Pays-Merchant Flow
In this standard flow, the merchant initiates the process statically.
1. The merchant publishes an `offer` (e.g., as a QR code or on a webpage).
2. The user sends an `invoice_request` message over the Lightning Network to the
   merchant, containing the details from the offer.
3. The merchant responds with a unique `invoice`.
4. The user pays the invoice.

## Merchant-Pays-User Flow
This flow is used for refunds or ATM-like withdrawals where the merchant needs
to push funds to a user based on an initial request.

```mermaid
sequenceDiagram
    participant M as Merchant (Payer)
    participant U as User (Payee)
    Note over M: Publishes Invoice Request (Static)
    U->>M: onion_message(invoice)
    Note over M: Confirms invoice_node_id
    M->>U: make_payment(invoice)
```

1. The merchant publishes an `invoice_request` that includes an amount it wishes
   to send.
2. The user generates and sends an `invoice` over the network for the specified
   amount.
3. The merchant confirms the `invoice_node_id` to ensure correct attribution and
   then pays the invoice.

## Proof of Request
Because `invoice_request` contains a cryptographic key (`invreq_payer_id`) and a
signature, the payer can prove they were the entity that originally requested
the invoice. This extends the standard "proof of payment" provided by the
`payment_hash` preimage to also include a "proof of payer."

Tags: #bolt-12 #protocol #workflow #offer

## References
- Entry Point: [BOLT 12 Negotiation Protocol Drives Offers and Invoices](202603251215-Bolt-12-offers-protocol.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Offer Message Initiates Negotiation](202603251300-bolt-12-offer-message-initiates-negotiation.md)
- [Bolt 12 Invoice Request Links Payer To Offer](202603251305-bolt-12-invoice-request-links-payer-to-offer.md)
- [Bolt 12 Invoice Message Provides Payment Parameters](202603251310-bolt-12-invoice-message-provides-payment-parameters.md)
