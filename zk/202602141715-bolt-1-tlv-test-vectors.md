# BOLT 1 TLV Test Vectors

Appendix B of BOLT #1 defines a set of test vectors to verify Type-Length-Value
(TLV) decoding implementations. These tests use two distinct namespaces (`n1`
and `n2`) to ensure parsers handle unknown types and ordering correctly.

## Namespace `n1` Definitions
This namespace supports the following TLV types:
- **Type 1 (`tlv1`):** `tu64` (`amount_msat`)
- **Type 2 (`tlv2`):** `short_channel_id` (`scid`)
- **Type 3 (`tlv3`):** `point` (`node_id`) + `u64` (`amount_msat_1`) + `u64`
  (`amount_msat_2`)
- **Type 254 (`tlv4`):** `u16` (`cltv_delta`)

## Namespace `n2` Definitions
This namespace demonstrates how different contexts use different type mappings:
- **Type 0 (`tlv1`):** `tu64` (`amount_msat`)
- **Type 11 (`tlv2`):** `tu32` (`cltv_expiry`)

## Validation Constraints
Implementations MUST pass tests for:
- **Decoding Failures:** Truncated types/lengths/values, non-minimal encoding,
  and not strictly-increasing type order.
- **Unknown Types:** Correctly ignoring unknown odd types and failing on unknown
  even types.

Tags: #requirement #bolt-1 #tlv #testing

## References
- Format Definition: [TLV format](202602131212-tlv-ensures-backward-compatibility.md)
- Requirements: [BOLT #1 TLV requirements](202602141705-bolt-1-tlv-requirements.md)

## Backlinks
- [Bolt 1 Tlv Requirements](202602141705-bolt-1-tlv-requirements.md)
