# ADR 0001 — ADR Conventions

- **Status:** Accepted
- **Date:** 2026-12-09
- **Decision Date:** 2026-12-09
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree is a modular, production-oriented SQL toolkit consisting of multiple specialized and interoperable crates.

The project's development requires numerous architectural, technical, and organizational decisions. These decisions must remain explicit, consistent, traceable, reviewable, and maintainable throughout the project's lifecycle.

Without standardized decision documentation, architectural knowledge may become fragmented, inconsistent, difficult to discover, or dependent on undocumented assumptions.

A formal convention is therefore required to govern the creation, organization, review, acceptance, maintenance, and evolution of Architecture Decision Records (ADRs).

## Decision Drivers

- Architectural integrity.
- Decision traceability.
- Documentation consistency.
- Explicit decision ownership.
- Historical preservation.
- Reviewability and maintainability.
- Prevention of architectural drift.
- Compatibility with the project's approval-gate governance.
- Minimal unnecessary documentation overhead.
- Independence from external documentation platforms.

## Considered Alternatives

### Informal Decision Documentation

Architectural decisions are documented through commit messages, pull requests, repository discussions, and general documentation without a dedicated ADR convention.

**Advantages:**

- Minimal documentation overhead.
- Flexible documentation practices.

**Disadvantages:**

- Fragmented architectural knowledge.
- Inconsistent decision documentation.
- Limited discoverability.
- Difficult historical tracking.
- Increased risk of architectural drift.

### Minimal Architecture Decision Records

Architectural decisions are documented using a limited structure consisting primarily of context, decision, and consequences.

**Advantages:**

- Simple and lightweight.
- Low documentation overhead.
- Easy to maintain.

**Disadvantages:**

- Limited representation of decision drivers.
- Potentially insufficient documentation of alternatives and rationale.
- Inconsistent treatment of implementation and verification requirements.

### Standardized Architecture Decision Records

Architectural decisions are documented using a consistent structure, sequential identifiers, explicit lifecycle statuses, documented alternatives, decision rationale, and historical relationships.

**Advantages:**

- Consistent and discoverable documentation.
- Explicit architectural authority.
- Improved decision traceability.
- Preservation of historical decisions.
- Support for structured architectural reviews.
- Compatibility with incremental development governance.

**Disadvantages:**

- Additional documentation and maintenance effort.
- Requires consistent adherence to established conventions.

## Decision

SQTree shall adopt standardized Architecture Decision Records as the authoritative documentation mechanism for significant architectural, technical, and organizational decisions.

### Location

All ADRs shall be maintained in the `docs/adr/` directory at the repository root.

The directory shall contain a `README.md` file serving as the centralized index of ADRs.

### Identification

Each ADR shall receive a unique, sequential, four-digit numerical identifier, beginning with `0001`.

Identifiers shall represent record introduction order rather than decision priority or approval order.

An identifier assigned to an ADR merged into the repository shall not be reassigned, reused, or renumbered.

Identifier conflicts arising during concurrent development shall be resolved before the affected records are merged.

### File Naming

ADR filenames shall follow the format:

`<identifier>_<subject>.md`

The identifier shall contain four numerical digits, including leading zeros.

The subject shall use lowercase `snake_case` and clearly communicate the architectural decision being documented.

All ADR files shall use the `.md` extension.

### Document Title

Each ADR shall begin with a level-one Markdown heading using the format:

`ADR <identifier> — <title>`

The title shall be concise, descriptive, and consistent with the subject represented by the filename.

### Metadata

Each ADR shall contain the following metadata immediately after its title:

- **Status:** Current lifecycle status.
- **Date:** Original proposal date.
- **Decision Date:** Formal acceptance or rejection date.
- **Supersedes:** References to previous ADRs replaced by the decision.
- **Superseded By:** References to accepted ADRs replacing the decision.

Dates shall follow the ISO 8601 calendar date format, `YYYY-MM-DD`.

An unresolved decision date shall be represented by `Pending`.

An absent supersession relationship shall be represented by `None`.

The original proposal date and formal decision date shall remain historically preserved.

### Document Structure

Each ADR shall contain the following mandatory sections in the specified order:

1. Context
2. Decision Drivers
3. Considered Alternatives
4. Decision
5. Rationale
6. Consequences

The following sections shall be included when applicable:

7. Implementation Considerations
8. Verification
9. References

Additional subsections may be introduced where necessary to communicate the decision clearly.

Mandatory sections shall not be omitted.

Conditional sections shall not be included solely for structural completeness when they provide no meaningful information.

### Lifecycle Status

An ADR shall have exactly one of the following statuses:

| Status     | Description                                                                                                          |
| ---------- | -------------------------------------------------------------------------------------------------------------------- |
| Proposed   | The decision is under discussion or awaiting explicit approval.                                                      |
| Accepted   | The decision has been explicitly approved and is authoritative.                                                      |
| Rejected   | The proposed decision has been evaluated and rejected.                                                               |
| Deprecated | The previously accepted decision is no longer applicable and has not been formally replaced by another accepted ADR. |
| Superseded | The previously accepted decision has been replaced by one or more accepted ADRs.                                     |

The permitted status transitions shall be:

- Proposed to Accepted.
- Proposed to Rejected.
- Accepted to Deprecated.
- Accepted to Superseded.

Acceptance, rejection, deprecation, and supersession shall require explicit authorization.

Proposed and rejected ADRs shall not establish authoritative architectural requirements.

An accepted ADR shall remain authoritative until it is explicitly deprecated or superseded.

An accepted architectural decision shall not independently constitute implementation authorization.

### Decision Granularity

Each ADR shall address one cohesive architectural, technical, or organizational decision.

Closely related decisions may be documented together when they collectively establish a single architectural contract, convention, or responsibility boundary.

Unrelated decisions shall be documented in separate ADRs.

Routine implementation activities that comply with existing accepted ADRs shall not require additional ADRs unless they introduce a significant decision or alter an established architectural contract.

### Decision Integrity

Accepted ADRs shall preserve the original meaning, context, decision, and rationale.

Non-semantic corrections, including spelling, formatting, and reference corrections, may be applied without introducing a replacement ADR.

Any modification that changes the meaning, scope, requirements, constraints, or architectural contract of an accepted decision shall require a new ADR.

When an accepted decision is replaced:

1. A replacement ADR shall be proposed.
2. The replacement shall identify the affected ADRs.
3. The architectural consequences shall be evaluated.
4. Explicit approval shall be obtained.
5. The replacement ADR shall be marked as Accepted.
6. The replaced ADRs shall be marked as Superseded.
7. Supersession metadata and the centralized ADR index shall be updated.

The original records shall remain in the repository.

When an accepted decision is retired without replacement, its status shall be changed to Deprecated following explicit approval. The reason for deprecation shall be documented without altering the original decision.

Rejected, deprecated, and superseded records shall be preserved for historical reference.

### Cross-Referencing

References to other ADRs shall include their identifier and descriptive title.

References between ADR files shall use relative Markdown links.

Supersession relationships shall be recorded in both the replacement ADR and the replaced ADR.

External references may be included where necessary to support the decision.

### Indexing

Every ADR maintained in the repository shall be registered in `docs/adr/README.md`.

The index shall contain the following information:

- ADR identifier.
- ADR title with a relative link to the record.
- Current lifecycle status.
- Original proposal date.

Index entries shall be ordered by their numerical identifiers.

The index shall be updated whenever an ADR is introduced or its lifecycle status changes.

### Writing Conventions

All ADRs shall be written in English using Markdown.

Documentation shall be clear, professional, technically accurate, explicit, and sufficiently detailed to communicate the decision and its rationale.

Facts, assumptions, proposals, constraints, and accepted decisions shall be clearly distinguishable.

The consequences section shall identify relevant benefits, disadvantages, trade-offs, risks, and limitations.

Implementation details shall only be included when necessary to establish architectural requirements, constraints, or verification criteria.

Documentation shall not misrepresent proposed or accepted capabilities as implemented or verified capabilities.

## Rationale

Standardized ADRs provide an explicit and sustainable mechanism for preserving architectural knowledge.

Sequential identifiers and centralized organization improve discoverability and cross-referencing.

Defined lifecycle statuses distinguish proposed decisions from authoritative decisions and historical records.

Mandatory documentation sections ensure that decisions are supported by context, requirements, evaluated alternatives, rationale, and consequences.

Conditional sections accommodate complex architectural decisions without introducing unnecessary documentation overhead for simpler decisions.

Historical preservation prevents accepted architectural decisions from being silently modified, removed, or reinterpreted.

The selected approach balances architectural discipline, documentation quality, maintainability, and development efficiency.

## Consequences

### Positive Consequences

- Architectural decisions become consistently documented.
- Accepted decisions establish explicit architectural authority.
- Architectural knowledge remains discoverable and traceable.
- Decision history is preserved throughout the project lifecycle.
- Architectural reviews become more structured and consistent.
- Architectural drift becomes easier to identify and manage.
- Contributors gain a reliable reference for established decisions.

### Negative Consequences

- Significant decisions require additional documentation effort.
- Contributors must understand and follow the ADR conventions.
- The centralized index and supersession relationships require maintenance.
- Architectural changes require formal review and approval before implementation.

### Trade-offs

The project accepts additional documentation and review effort in exchange for improved architectural integrity, historical traceability, maintainability, and consistency.

The ADR process shall remain proportionate to the significance and complexity of the decision being documented.

## Implementation Considerations

The ADR conventions established by this record shall apply to all subsequent SQTree ADRs upon formal acceptance.

This record serves as the initial governing ADR and follows its proposed conventions for bootstrapping purposes.

Existing architectural agreements that have not yet been formally documented shall be recorded in subsequent ADRs.

Automated ADR validation may be introduced through a separately approved decision when justified by project requirements.

## Verification

An ADR shall be considered compliant when:

- Its identifier is unique and correctly formatted.
- Its filename follows the established naming convention.
- Its title corresponds to its identifier and subject.
- All mandatory metadata fields are present.
- Its lifecycle status is valid.
- Its mandatory sections are complete and correctly ordered.
- Its decision and rationale are explicitly documented.
- Its consequences and relevant trade-offs are identified.
- Its internal references resolve correctly.
- Its supersession relationships are accurate, where applicable.
- Its entry exists in the centralized ADR index.
- Its acceptance or other authoritative lifecycle transition has received explicit approval.
