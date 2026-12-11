# ADR 0018 — Requirements Documentation Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires clear, approved, and verifiable requirements before implementing significant capabilities.

ADR 0001 governs architectural decision documentation, while ADR 0013 establishes requirements approval, implementation planning, verification, and acceptance.

A complementary requirements documentation convention is necessary to establish consistent scope definition, requirement identification, acceptance criteria, and implementation traceability.

## Decision Drivers

- Clear and verifiable requirements.
- Consistent scope definition.
- Stable requirement identification.
- Architectural and implementation traceability.
- Controlled requirement changes.
- Proportionate documentation overhead.
- Preservation of existing approval governance.

## Considered Alternatives

| Alternative                                | Assessment                                                                          |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| Requirements embedded entirely within ADRs | Mixes architectural decisions with capability requirements.                         |
| External requirements management system    | Introduces unnecessary infrastructure and maintenance.                              |
| Repository-managed Markdown specifications | Provides lightweight, version-controlled, and traceable requirements documentation. |

Repository-managed Markdown specifications are preferred.

## Decision

### 1. Documentation Organization

Significant capability requirements shall be maintained under `docs/requirements/`, with a centralized `README.md` index.

Requirements documents shall follow ADR 0006 file naming conventions.

Each document shall describe one cohesive capability or closely related capability group.

Routine corrections and minor changes may retain their requirements within the corresponding implementation plan.

### 2. Requirement Identification

Requirements shall use stable, unique identifiers following:

```text
REQ-<CAPABILITY>-<NNN>
```

Examples:

- `REQ-WS-001`
- `REQ-CORE-001`
- `REQ-QUERY-001`
- `REQ-MIGRATE-001`

Capability prefixes shall be meaningful and consistently assigned.

Numeric identifiers shall contain at least three digits and be allocated sequentially within their respective capability prefixes.

Established identifiers shall not be reassigned or renumbered.

### 3. Requirement Classification

| Classification | Responsibility                                                                     |
| -------------- | ---------------------------------------------------------------------------------- |
| Functional     | Required capability or behavior.                                                   |
| Nonfunctional  | Security, reliability, performance, compatibility, and other quality requirements. |
| Constraint     | Mandatory architectural or operational restrictions.                               |

Classification shall remain independent of requirement identifiers.

### 4. Document Structure

Significant requirements documents shall contain the following core sections:

```markdown
# <Capability> Requirements

## Objective

## Scope

## Requirements

## Constraints and Dependencies

## Acceptance Criteria

## Exclusions

## Related ADRs
```

Additional sections may be introduced where justified.

Requirements shall describe what must be achieved without prescribing unapproved implementation details.

### 5. Requirement Quality

Requirements shall be necessary, clear, unambiguous, individually identifiable, and objectively verifiable.

Normative terminology shall follow:

| Keyword | Meaning                                                  |
| ------- | -------------------------------------------------------- |
| MUST    | Mandatory requirement.                                   |
| SHOULD  | Recommended requirement permitting justified exceptions. |
| MAY     | Permitted behavior.                                      |

Vague or unverifiable requirements shall be clarified before approval.

### 6. Requirement Lifecycle

Requirements shall use the following lifecycle statuses:

| Status     | Meaning                                                  |
| ---------- | -------------------------------------------------------- |
| Proposed   | Awaiting approval.                                       |
| Approved   | Explicitly accepted as an authoritative requirement.     |
| Superseded | Replaced by another approved requirement.                |
| Withdrawn  | Removed from applicable scope through explicit approval. |

Material changes to approved requirements shall require renewed approval under ADR 0013.

Historical requirements and applicable replacement relationships shall remain traceable.

Requirement approval status shall remain distinct from implementation and verification status.

### 7. Requirements Traceability

Applicable requirement identifiers shall be referenced within implementation plans and verification evidence.

Relevant architectural decisions shall be referenced rather than unnecessarily duplicated.

Commit messages may reference applicable requirement identifiers through the `Refs:` footer established by ADR 0015.

Traceability shall connect requirements, architectural decisions, implementation units, verification evidence, and acceptance outcomes.

No dedicated requirements management platform shall be required.

### 8. Acceptance Criteria

Every significant requirement shall have applicable objective acceptance criteria.

Multiple requirements may share verification activities where appropriate.

Mandatory requirements shall not be declared satisfied without supporting verification evidence.

### 9. Proportionate Documentation

Requirements documentation shall reflect the significance, complexity, and risk of the associated capability.

Formal specifications shall be required for significant capabilities without imposing unnecessary documentation overhead on routine changes.

Existing requirements and architectural decisions shall be referenced where applicable.

### 10. Governance Boundaries

Requirements approval shall satisfy the applicable requirements approval responsibilities of Gate 1 established by ADR 0013.

Requirements approval shall not independently authorize architectural changes, implementation, repository integration, or publication.

This ADR shall become authoritative upon formal acceptance.

Creation and modification of requirements documents shall remain subject to applicable implementation and repository governance.

## Rationale

Repository-managed Markdown specifications provide consistent requirements documentation without introducing additional infrastructure.

Stable identifiers, explicit scope, controlled changes, and objective acceptance criteria establish traceability throughout SQTree's incremental implementation lifecycle.

Separating requirements from architectural decisions preserves their distinct responsibilities while proportionate documentation avoids unnecessary administrative complexity.

## Consequences

### Positive Consequences

- Clear capability objectives and scope.
- Stable requirements traceability.
- Consistent requirements documentation.
- Controlled requirement changes.
- Objective implementation acceptance.
- No additional tooling dependencies.

### Negative Consequences

- Additional documentation maintenance for significant capabilities.
- Requirement identifiers and references require consistent management.

## Implementation Considerations

The requirements documentation directory and index shall be established when the first formal requirements specification is introduced.

Workspace initialization requirements shall follow these conventions before implementation authorization.

Illustrative capability prefixes shall not independently establish an approved capability inventory.

## Verification

Verification shall establish that:

- Significant capabilities have appropriately documented and approved requirements.
- Requirement identifiers remain unique, stable, and traceable.
- Requirements contain clear scope and objective acceptance criteria.
- Material requirement changes receive explicit approval.
- Implementation plans and verification evidence reference applicable requirements.
- Mandatory requirements are not declared satisfied without evidence.
- Existing architectural and implementation approval requirements remain preserved.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0015 — Commit Conventions](0015_commit_conventions.md)
