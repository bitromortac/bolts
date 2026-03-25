# Zettel Specification Mapping Rules

To maintain a 1:1 mapping with the Lightning Network Specifications (BOLTs),
specific structural and semantic rules must be followed when creating Zettels.

## Naming Conventions
- **Message Zettels:** Must adhere to `[Message-Type-ID]-[Slug].md`.
  - Example: `16-init-message-reveals-features.md`.
  - This ensures messages are sorted by their protocol ID.

## Two-Part Zettelization Strategy
A single protocol message or complex concept from the specification MUST be split
into at least two distinct Zettels to separate concerns:
- **Format / Concept Zettel:** Defines *what* the concept is, its high-level
  intent, and its exact wire format or structure (if applicable).
- **Requirements Zettel:** Extracts and lists all the constraints (RFC 2119
  keywords) that implementations must follow. These SHOULD be categorized by role
  (e.g., "Sending Node", "Receiving Node" or "Writer", "Reader"). Extremely long
  requirement lists MAY be split into multiple Zettels.

## Content Precision
- **Exact Fields:** Message definitions MUST list fields in the exact order
  defined in the specification.
- **Data Types:** MUST use the exact data types (e.g., `u16`, `chain_hash`,
  `point`).
- **Padding:** If the spec requires padding (e.g., to bytes or specific lengths),
  this requirement MUST be explicitly stated.

## Requirement Translation
- **RFC 2119 Compliance:**
  - **MUST:** Translates to a mandatory constraint. Zettels should use strong
    language ("MUST", "Required").
  - **SHOULD:** Translates to a recommendation. Zettels should allow flexibility
    but note the recommended path ("SHOULD", "Recommended").
  - **MAY:** Translates to optionality.
- **Missing Constraints:** If the spec defines a conditional constraint (e.g.,
  "if option X is set..."), it MUST be captured. Generalizing or omitting the
  condition creates a discrepancy.

Tags: #zettelkasten #rules #mapping #best-practices

## References
- Parent: [Layer 2 protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)

## Backlinks
- [Bolt Defines Layer 2 Protocol](202602131200-Bolt-Defines-Layer-2-Protocol.md)
