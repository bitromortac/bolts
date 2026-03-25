# Max Dust HTLC Exposure Protects Channels

When `option_anchors` is used, HTLCs below the dust limit are turned into miner
fees if the channel is force-closed. This creates a risk where a large number of
dust HTLCs can expose a significant amount of funds to miner fee extraction or
griefing attacks.

## Mechanism
To mitigate this, nodes enforce a `max_dust_htlc_exposure_msat` limit. This cap
restricts the total value of outstanding dust HTLCs.

## Enforcement
- **Receiving:** If an incoming HTLC would exceed the exposure limit, the node
  SHOULD fail it.
- **Offering:** A node SHOULD NOT offer an HTLC if it would exceed the limit.
- **Fee Updates:** If a fee update would cause existing HTLCs to become dust and
  exceed the limit, the update may be rejected.

Tags: #protocol #security #htlc #dust-limit

## References
- Protects against: [Normal operation](202602131245-normal-operation-uses-htlcs.md)

## Backlinks
- [Normal Operation Uses Htlcs](202602131245-normal-operation-uses-htlcs.md)
