# ADR 0008 — Enum Naming Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent naming conventions for Rust enums and their variants to ensure semantic clarity, readability, and predictable public interfaces.

The naming conventions established by ADRs 0006 and 0007 provide the foundation for consistent terminology and responsibility-oriented identifier naming.

## Decision Drivers

- Idiomatic Rust naming conventions.
- Semantic clarity and consistency.
- Context-aware naming.
- Explicit database-specific distinctions.
- Public API readability and compatibility.
- Avoidance of unnecessary naming redundancy.

## Considered Alternatives

### Unrestricted Naming

Allow individual crates to establish independent enum and variant naming conventions.

This provides flexibility but may introduce inconsistent terminology and ambiguous identifiers.

### Semantic and Contextual Naming

Apply consistent Rust naming conventions while naming enums and variants according to their represented concepts, conditions, and responsibilities.

This improves readability, predictability, and architectural consistency while retaining appropriate naming flexibility.

## Decision

SQTree shall adopt semantic and contextual enum naming conventions based on idiomatic Rust practices.

### General Naming

- Enum identifiers and variants shall use `UpperCamelCase`.
- Enum names shall ordinarily use singular nouns describing their represented concepts.
- Technical acronyms and abbreviations shall follow ADR 0007.
- Unnecessary suffixes such as `Enum` shall be discouraged.
- Naming conventions shall apply consistently across visibility boundaries.

### Semantic Qualifiers

Recurring qualifiers shall communicate consistent semantic meanings.

| Qualifier | Intended Meaning                        | Example           |
| --------- | --------------------------------------- | ----------------- |
| `State`   | Current condition or lifecycle stage.   | `ConnectionState` |
| `Kind`    | Classification of a concept.            | `StatementKind`   |
| `Type`    | Represented data or domain type.        | `DataType`        |
| `Mode`    | Selected operating behavior.            | `TransactionMode` |
| `Status`  | Observed progress or outcome condition. | `MigrationStatus` |
| `Level`   | Degree or ordered classification.       | `IsolationLevel`  |
| `Error`   | Representation of failure conditions.   | `ExecutionError`  |

Qualifiers shall reflect actual semantic requirements rather than constitute mandatory suffixes.

### Variant Naming

Variants shall describe their represented conditions, classifications, values, or behaviors.

Variant identifiers shall not unnecessarily repeat information established by their containing enum.

For example:

```rust
enum ConnectionState {
    Connecting,
    Connected,
    Disconnected,
}
```

Names such as `ConnectionConnecting` and `ConnectionConnected` shall ordinarily be discouraged within `ConnectionState`.

### Database and Dialect Naming

Database-specific enum identifiers and variants shall use consistent SQTree terminology.

```rust
enum Dialect {
    Pgsql,
    Mysql,
}
```

Database-specific naming shall not independently establish dialect identity or execution compatibility.

Strict dialect isolation shall remain governed by ADR 0004.

### Error Variant Naming

Error variants shall communicate their represented failure conditions without unnecessarily repeating the containing enum name or the `Error` suffix.

```rust
enum ExecutionError {
    ConnectionClosed,
    DialectMismatch,
    InvalidParameter,
    PermissionDenied,
}
```

Concrete error representations and propagation mechanisms shall remain subject to subsequent architectural decisions.

### Naming and Compatibility

Routine internal renaming may occur through the normal reviewed implementation process.

Renaming publicly exposed enums or variants shall require appropriate compatibility review, including consideration of external representations where applicable.

All illustrative identifiers and variants presented within this ADR shall remain unapproved implementation details until established through their respective capability architectures.

## Rationale

Semantic enum naming aligns with idiomatic Rust practices and reinforces the naming principles established by ADR 0007.

Context-aware variant naming eliminates unnecessary redundancy while preserving clarity.

Consistent semantic qualifiers and database terminology improve predictability across specialized SQTree components.

## Consequences

### Positive Consequences

- Consistent and descriptive enum identifiers.
- Improved variant readability.
- Reduced naming redundancy.
- Consistent technical terminology.
- Clearer public interfaces.

### Negative Consequences

- Semantic naming requires engineering judgment.
- Public enum and variant renaming requires compatibility evaluation.
- Some naming requirements cannot be verified exclusively through automated checks.

## Implementation Considerations

These conventions shall govern subsequent enum declarations throughout SQTree.

Concrete enum representations, variants, discriminants, serialization contracts, and error architecture shall remain subject to their respective architectural decisions.

Acceptance of this ADR shall not independently authorize implementation.

## Verification

Compliance shall be evaluated through source review, applicable compiler diagnostics, and Clippy verification.

Verification shall establish that:

- Enum identifiers and variants follow `UpperCamelCase`.
- Names and semantic qualifiers accurately communicate their responsibilities.
- Technical terminology remains consistent.
- Unnecessary variant prefixes and suffixes are avoided.
- Database-specific naming preserves explicit distinctions.
- Public renaming receives appropriate compatibility review.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0007 — Struct Naming Conventions](0007_struct_naming_conventions.md)
