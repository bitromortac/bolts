# BOLT 12 TLV Message Structures Define Wire Formats

The BOLT 12 protocol uses Type-Length-Value (TLV) streams to represent Offers,
Invoice Requests, and Invoices. These structures provide a compact, extensible
wire format that supports optional fields and future protocol upgrades.

## TLV Fields for Offers
1. `tlv_stream`: `offer`
2. types:
   1. type: 2 (`offer_chains`)
   2. data:
      * [`...*chain_hash`:`chains`]
   3. type: 4 (`offer_metadata`)
   4. data:
      * [`...*byte`:`data`]
   5. type: 6 (`offer_currency`)
   6. data:
      * [`...*utf8`:`iso4217`]
   7. type: 8 (`offer_amount`)
   8. data:
      * [`tu64`:`amount`]
   9. type: 10 (`offer_description`)
   10. data:
       * [`...*utf8`:`description`]
   11. type: 12 (`offer_features`)
   12. data:
       * [`...*byte`:`features`]
   13. type: 14 (`offer_absolute_expiry`)
   14. data:
       * [`tu64`:`seconds_from_epoch`]
   15. type: 16 (`offer_paths`)
   16. data:
       * [`...*blinded_path`:`paths`]
   17. type: 18 (`offer_issuer`)
   18. data:
       * [`...*utf8`:`issuer`]
   19. type: 20 (`offer_quantity_max`)
   20. data:
       * [`tu64`:`max`]
   21. type: 22 (`offer_issuer_id`)
   22. data:
       * [`point`:`id`]

## TLV Fields for `invoice_request`
1. `tlv_stream`: `invoice_request`
2. types:
   1. type: 0 (`invreq_metadata`)
   2. data:
      * [`...*byte`:`blob`]
   3. type: 2 (`offer_chains`)
   4. data:
      * [`...*chain_hash`:`chains`]
   5. type: 4 (`offer_metadata`)
   6. data:
      * [`...*byte`:`data`]
   7. type: 6 (`offer_currency`)
   8. data:
      * [`...*utf8`:`iso4217`]
   9. type: 8 (`offer_amount`)
   10. data:
       * [`tu64`:`amount`]
   11. type: 10 (`offer_description`)
   12. data:
       * [`...*utf8`:`description`]
   13. type: 12 (`offer_features`)
   14. data:
       * [`...*byte`:`features`]
   15. type: 14 (`offer_absolute_expiry`)
   16. data:
       * [`tu64`:`seconds_from_epoch`]
   17. type: 16 (`offer_paths`)
   18. data:
       * [`...*blinded_path`:`paths`]
   19. type: 18 (`offer_issuer`)
   20. data:
       * [`...*utf8`:`issuer`]
   21. type: 20 (`offer_quantity_max`)
   22. data:
       * [`tu64`:`max`]
   23. type: 22 (`offer_issuer_id`)
   24. data:
       * [`point`:`id`]
   25. type: 80 (`invreq_chain`)
   26. data:
       * [`chain_hash`:`chain`]
   27. type: 82 (`invreq_amount`)
   28. data:
       * [`tu64`:`msat`]
   29. type: 84 (`invreq_features`)
   30. data:
       * [`...*byte`:`features`]
   31. type: 86 (`invreq_quantity`)
   32. data:
       * [`tu64`:`quantity`]
   33. type: 88 (`invreq_payer_id`)
   34. data:
       * [`point`:`key`]
   35. type: 89 (`invreq_payer_note`)
   36. data:
       * [`...*utf8`:`note`]
   37. type: 90 (`invreq_paths`)
   38. data:
       * [`...*blinded_path`:`paths`]
   39. type: 91 (`invreq_bip_353_name`)
   40. data:
       * [`u8`:`name_len`]
       * [`name_len*byte`:`name`]
       * [`u8`:`domain_len`]
       * [`domain_len*byte`:`domain`]
   41. type: 240 (`signature`)
   42. data:
       * [`bip340sig`:`sig`]

## TLV Fields for `invoice`
1. `tlv_stream`: `invoice`
2. types:
   1. type: 0 (`invreq_metadata`)
      ... (Mirrored Fields 2..91)
   2. type: 160 (`invoice_paths`)
   3. data:
      * [`...*blinded_path`:`paths`]
   4. type: 162 (`invoice_blindedpay`)
   5. data:
      * [`...*blinded_payinfo`:`payinfo`]
   6. type: 164 (`invoice_created_at`)
   7. data:
      * [`tu64`:`timestamp`]
   8. type: 166 (`invoice_relative_expiry`)
   9. data:
      * [`tu32`:`seconds_from_creation`]
   10. type: 168 (`invoice_payment_hash`)
   11. data:
       * [`sha256`:`payment_hash`]
   12. type: 170 (`invoice_amount`)
   13. data:
       * [`tu64`:`msat`]
   14. type: 172 (`invoice_fallbacks`)
   15. data:
       * [`...*fallback_address`:`fallbacks`]
   16. type: 174 (`invoice_features`)
   17. data:
       * [`...*byte`:`features`]
   18. type: 176 (`invoice_node_id`)
   19. data:
       * [`point`:`node_id`]
   20. type: 240 (`signature`)
   21. data:
       * [`bip340sig`:`sig`]

## Subtypes
1. subtype: `blinded_payinfo`
2. data:
   * [`u32`:`fee_base_msat`]
   * [`u32`:`fee_proportional_millionths`]
   * [`u16`:`cltv_expiry_delta`]
   * [`u64`:`htlc_minimum_msat`]
   * [`u64`:`htlc_maximum_msat`]
   * [`u16`:`flen`]
   * [`flen*byte`:`features`]

3. subtype: `fallback_address`
4. data:
   * [`byte`:`version`]
   * [`u16`:`len`]
   * [`len*byte`:`address`]

Tags: #bolt-12 #protocol #encoding #tlv

## References
- Parent: [BOLT 12 Negotiation Protocol Drives Offers and
  Invoices](202603251215-Bolt-12-offers-protocol.md)
- Offer Reader: [BOLT 12 Offer Reader
  Requirements](202603251320-bolt-12-offer-reader-requirements.md)
- Offer Writer: [BOLT 12 Offer Writer
  Requirements](202603251315-bolt-12-offer-writer-requirements.md)
- Inv. Req. Reader: [BOLT 12 Invoice Request Reader
  Requirements](202603251330-bolt-12-invoice-request-reader-requirements.md)
- Inv. Req. Writer: [BOLT 12 Invoice Request Writer
  Requirements](202603251325-bolt-12-invoice-request-writer-requirements.md)
- Invoice Reader: [BOLT 12 Invoice Reader
  Requirements](202603251340-bolt-12-invoice-reader-requirements.md)
- Invoice Writer: [BOLT 12 Invoice Writer
  Requirements](202603251335-bolt-12-invoice-writer-requirements.md)

## Backlinks
- [Bolt 12 Offers Protocol](202603251215-Bolt-12-offers-protocol.md)
- [Bolt 12 Offer Message Initiates Negotiation](202603251300-bolt-12-offer-message-initiates-negotiation.md)
- [Bolt 12 Invoice Request Links Payer To Offer](202603251305-bolt-12-invoice-request-links-payer-to-offer.md)
- [Bolt 12 Invoice Message Provides Payment Parameters](202603251310-bolt-12-invoice-message-provides-payment-parameters.md)
