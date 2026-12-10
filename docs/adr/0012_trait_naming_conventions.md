# ADR 0012 — Trait Naming Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent trait naming conventions to ensure that behavioral contracts, implementation responsibilities, and capabilities remain clearly identifiable throughout the workspace.

These conventions shall complement the semantic naming principles established by preceding ADRs.

## Decision Drivers

- Idiomatic Rust naming conventions.
- Clear behavioral contracts and capabilities.
- Consistent technical terminology.
- Context-aware naming.
- Predictable associated item identifiers.
- Public API readability and compatibility.

## Considered Alternatives

### Classification-Oriented Naming

Use mandatory prefixes or suffixes such as `I`, `Trait`, or `Interface` to identify trait declarations.

This explicitly identifies declaration categories but introduces unnecessary redundancy and does not align with conventional Rust naming practices.

### Semantic and Capability-Oriented Naming

Name traits according to their behavioral contracts, responsibilities, and capabilities.

This improves semantic clarity and consistency while retaining appropriate naming flexibility.

## Decision

SQTree shall adopt semantic, contextual, and idiomatic trait naming conventions.

### General Naming

- Trait identifiers shall use `UpperCamelCase`.
- Names shall describe behavioral contracts, implementation roles, or capabilities.
- Technical acronyms and abbreviations shall follow ADR 0007.
- Unnecessary `I` prefixes and `Trait` or `Interface` suffixes shall be discouraged.
- Redundant crate and module qualifiers shall be avoided.
- Naming conventions shall apply consistently across visibility boundaries.

### Semantic Naming Patterns

Recurring naming patterns shall communicate consistent semantic meanings.

| Pattern             | Intended Meaning                          | Example              |
| ------------------- | ----------------------------------------- | -------------------- |
| Role-oriented       | Implementation responsibility.            | `Executor`           |
| Capability-oriented | Supported behavior.                       | `Executable`         |
| `...Provider`       | Provision of resources or information.    | `ConnectionProvider` |
| `...Ext`            | Extension of existing functionality.      | `StatementExt`       |
| `As...`             | Borrowed or inexpensive representation.   | `AsSql`              |
| `To...`             | Conversion to another representation.     | `ToSql`              |
| `Into...`           | Consuming conversion.                     | `IntoParameter`      |
| `From...`           | Construction from another representation. | `FromRow`            |
| `Try...`            | Explicitly fallible alternative.          | `TryFromRow`         |

These patterns shall reflect actual behavioral contracts rather than constitute mandatory naming components.

Conversion and fallibility naming shall remain consistent with ADR 0009.

### Associated Item Naming

Associated items shall follow established Rust naming conventions.

| Associated Item      | Convention             |
| -------------------- | ---------------------- |
| Associated types     | `UpperCamelCase`       |
| Associated functions | `snake_case`           |
| Methods              | `snake_case`           |
| Associated constants | `SCREAMING_SNAKE_CASE` |

For example:

```rust
trait Executor {
    type Output;
    type Error;

    fn execute(&mut self) -> Result<Self::Output, Self::Error>;
}
```

Established standard library and external trait identifiers and associated item names shall be preserved when implementing their respective contracts.

### Database-Specific Naming

Database-specific trait identifiers shall use the established `Pgsql` and `Mysql` terminology where explicit distinctions are required.

Trait naming shall not independently establish dialect identity, capability support, or execution compatibility.

Strict dialect isolation shall remain governed by ADR 0004.

### Naming and Compatibility

Routine internal renaming may occur through the normal reviewed implementation process.

Renaming publicly exposed traits or their associated items shall require appropriate compatibility review.

All illustrative trait identifiers, associated items, and signatures shall remain unapproved implementation details until established through their respective capability architectures.

## Rationale

Semantic trait naming communicates behavioral contracts more effectively than declaration-oriented prefixes and suffixes.

Consistent naming patterns reinforce established Rust practices and improve predictability across SQTree components.

Context-aware naming reduces unnecessary redundancy while preserving meaningful architectural and database-specific distinctions.

## Consequences

### Positive Consequences

- Consistent and descriptive trait identifiers.
- Clearer behavioral contracts and implementation responsibilities.
- Predictable associated item naming.
- Reduced naming redundancy.
- Improved public API readability.

### Negative Consequences

- Semantic naming requires engineering judgment.
- Some naming conventions require manual review.
- Public trait renaming requires compatibility evaluation.

## Implementation Considerations

These conventions shall govern subsequent trait declarations throughout SQTree.

Trait documentation shall follow ADR 0011.

Concrete trait definitions, associated type contracts, generic bounds, dynamic dispatch, asynchronous traits, sealed traits, unsafe traits, and blanket implementations shall remain subject to their respective architectural decisions.

Acceptance of this ADR shall not independently authorize implementation.

## Verification

Compliance shall be evaluated through source review, applicable compiler diagnostics, and Clippy verification.

Verification shall establish that:

- Trait and associated item identifiers follow their respective naming conventions.
- Trait names accurately communicate behavioral contracts.
- Technical terminology and semantic naming patterns remain consistent.
- Unnecessary prefixes, suffixes, and contextual qualifiers are avoided.
- External trait contracts remain preserved.
- Database-specific distinctions remain explicit where required.
- Public renaming receives appropriate compatibility review.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0007 — Struct Naming Conventions](0007_struct_naming_conventions.md)
- [ADR 0009 — Function Naming Conventions](0009_function_naming_conventions.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
