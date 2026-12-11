# ADR 0027 — Database Identity and Dialect Architecture

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires shared database identity and dialect representations to support database-specific SQL compilation and compatible execution across independent components.

## Decision Drivers

- Strong typing.
- Strict dialect compatibility.
- Clear component responsibilities.
- Minimal dependencies and abstractions.

## Considered Alternatives

| Alternative                 | Assessment                       |
| --------------------------- | -------------------------------- |
| String-based identification | Weak type safety.                |
| Trait-based identification  | Premature abstraction.           |
| Enum-based identification   | Simple, explicit, and type-safe. |

## Decision

1. `sqtree-core` shall own shared database identity and dialect representations.
2. Database identity and dialect representations shall use strongly typed enums rather than arbitrary strings or dynamic registries.
3. Initial support shall cover PostgreSQL and MySQL.
4. Database identity, SQL dialect, server version, and database capabilities shall remain conceptually distinct.
5. Exact dialect compatibility shall be established before database execution. Incompatible execution shall fail explicitly.
6. `sqtree-query` shall own dialect-specific compilation. Database drivers shall own native protocol behavior.
7. No external dependencies or speculative abstractions shall be introduced by this decision.
8. Identity semantics, dialect compatibility, and unsupported cases shall receive applicable verification.

Concrete public identifiers, enum variants, module paths, extensibility policies, server version representations, and capability contracts shall require subsequent approval.

## Rationale

Strongly typed enums provide explicit database identification and compile-time guarantees without unnecessary abstraction.

Separating database identity from dialect behavior, server versions, and capabilities preserves clear responsibilities and prevents incompatible execution.

## Consequences

### Positive Consequences

- Strongly typed database identification.
- Explicit dialect compatibility.
- Clear architectural ownership.
- No additional external dependencies.

### Negative Consequences

- Additional database support requires deliberate API evolution.
- Compatibility validation remains necessary at execution boundaries.

## Verification

Applicable implementations shall verify supported database identities, dialect compatibility, mismatch rejection, and architectural boundaries.

Database-dependent guarantees shall receive real database verification where applicable.

## References

- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [ADR 0025 — Public API Design Conventions](0025_public_api_design_conventions.md)
- [ADR 0026 — Inter-Crate Communication Architecture](0026_inter_crate_communication_architecture.md)
