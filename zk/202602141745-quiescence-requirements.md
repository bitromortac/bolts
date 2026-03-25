# Channel Quiescence Requirements

Channel Quiescence is a state where no updates are in flight, allowing for safe
protocol upgrades or structural changes.

## Protocol Constraints
- **Negotiation:** MUST NOT use quiescence unless `option_quiesce` is
  negotiated.
- **Pending Updates:** MUST NOT initiate quiescence if any HTLC additions,
  removals, or fee updates are pending.
- **Timeout:** Nodes MUST disconnect if HTLCs remain pending after 60 seconds of
  initiated quiescence.

## stfu Message
- **Uniqueness:** MUST NOT send `stfu` twice.
- **Initiator Flag:** The first sender MUST set `initiator=1`. The replier MUST
  set `initiator=0`.
- **Termination:** Quiescence is considered complete (channel is quiescent) once
  both nodes have sent `stfu`.
- **Restriction:** MUST NOT send any update messages (HTLCs, fees) after sending
  `stfu`.

## Rationale
Quiescence provides a "clean slate" for fundamental changes, avoiding the need
to handle complex race conditions between protocol upgrades and active HTLC
updates.

Tags: #requirement #bolt-2 #quiescence #protocol

## References
- Defined in: [STFU message](202602131284-02-stfu-initiates-quiescence.md)
- Logic: [Quiescence protocol](202602131257-quiescence-freezes-channel-updates.md)

## Backlinks
- [Bolt 2 Requirements](202602141530-Bolt-2-requirements.md)
