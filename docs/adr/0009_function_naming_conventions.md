# ADR 0009 — Function Naming Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent naming conventions for Rust functions, associated functions, and methods to ensure readability, semantic clarity, and predictable public interfaces.

These conventions shall complement the responsibility-oriented naming principles established by preceding ADRs.

## Decision Drivers

- Idiomatic Rust naming conventions.
- Semantic clarity and consistency.
- Context-aware naming.
- Explicit ownership and conversion semantics.
- Clear fallibility and safety distinctions.
- Public API readability and compatibility.

## Considered Alternatives

### Unrestricted Naming

Allow individual crates to establish independent function naming conventions.

This provides flexibility but may introduce inconsistent terminology and ambiguous behavioral expectations.

### Semantic and Idiomatic Naming

Apply consistent Rust naming conventions while naming functions according to their responsibilities, behavior, and meaningful semantic distinctions.

This improves readability and predictability while preserving implementation flexibility.

## Decision

SQTree shall adopt semantic, contextual, and idiomatic function naming conventions.

### General Naming

- Functions, associated functions, and methods shall use `snake_case`.
- Names shall describe their intended actions, behaviors, or returned properties.
- Action-oriented names shall be preferred for operations.
- Unnecessary abbreviations and contextual prefixes shall be discouraged.
- Naming conventions shall apply consistently across visibility boundaries.

### Semantic Naming Patterns

The following naming patterns shall communicate consistent semantic meanings.

| Pattern     | Intended Responsibility                                             | Example                   |
| ----------- | ------------------------------------------------------------------- | ------------------------- |
| `new`       | Conventional construction.                                          | `new()`                   |
| `try_`      | Explicitly fallible alternative.                                    | `try_new()`               |
| `with_`     | Construction with specific settings or builder-style configuration. | `with_capacity()`         |
| `from_`     | Construction or conversion from another representation.             | `from_bytes()`            |
| `as_`       | Borrowed or inexpensive representation conversion.                  | `as_str()`                |
| `to_`       | Conversion typically producing another representation.              | `to_owned()`              |
| `into_`     | Consuming conversion.                                               | `into_inner()`            |
| `is_`       | Boolean condition or state.                                         | `is_connected()`          |
| `has_`      | Boolean possession or presence.                                     | `has_parameters()`        |
| `can_`      | Boolean capability.                                                 | `can_execute()`           |
| `supports_` | Supported functionality.                                            | `supports_transactions()` |
| `set_`      | Modification of an existing property.                               | `set_timeout()`           |
| `validate_` | Validation against established requirements.                        | `validate_dialect()`      |

Naming patterns shall reflect actual behavioral and ownership semantics.

### Accessor and Mutator Naming

Ordinary accessors shall prefer descriptive property names without unnecessary `get_` prefixes.

Mutable accessors should use the `_mut` suffix where appropriate.

Mutators should use descriptive action-oriented names or the `set_` prefix.

| Preferred    | Discouraged           |
| ------------ | --------------------- |
| `name()`     | `get_name()`          |
| `name_mut()` | `get_mutable_name()`  |
| `set_name()` | `change_name_value()` |
| `is_empty()` | `check_empty()`       |

Mutable access shall remain subject to the representation's established invariants.

### Fallibility and Safety Naming

The `try_` prefix shall be used where it communicates a meaningful fallibility distinction.

Naturally fallible operations, such as `connect()`, `execute()`, and `compile()`, shall not require the `try_` prefix solely because they return `Result`.

Names containing `unchecked` shall accurately communicate omitted validation.

Unchecked naming shall not independently authorize unsafe Rust, validation bypasses, or violations of established architectural invariants.

### Asynchronous Function Naming

Asynchronous functions shall ordinarily omit the `_async` suffix when their asynchronous behavior is already expressed through Rust's `async` declaration.

Additional qualifiers may be used where necessary to distinguish coexisting execution interfaces.

### Context-Aware Naming

Function and method names shall avoid unnecessarily repeating information established by their containing types or modules.

For example, `connection.close()` shall ordinarily be preferred over `connection.close_connection()`.

Meaningful qualifiers shall remain permissible where required for clarity.

Established Rust standard library and external trait method names shall be preserved when implementing their respective contracts.

### Naming and Compatibility

Routine internal renaming may occur through the normal reviewed implementation process.

Renaming publicly exposed functions or methods shall require appropriate compatibility review.

All illustrative function identifiers shall remain unapproved implementation details until established through their respective capability architectures.

## Rationale

Semantic function naming improves readability and communicates behavioral expectations.

Established Rust naming patterns provide predictable construction, conversion, accessor, mutation, and capability interfaces.

Context-aware naming reduces unnecessary redundancy while explicit fallibility and safety distinctions support reliable API usage.

## Consequences

### Positive Consequences

- Consistent and descriptive function identifiers.
- Predictable construction and conversion interfaces.
- Clearer behavioral and ownership expectations.
- Reduced naming redundancy.
- Improved public API readability.

### Negative Consequences

- Semantic naming requires engineering judgment.
- Some conventions require manual review.
- Public renaming requires compatibility evaluation.

## Implementation Considerations

These conventions shall govern subsequent function and method declarations throughout SQTree.

Concrete signatures, ownership requirements, asynchronous execution architecture, error contracts, unsafe Rust policies, and trait contracts shall remain subject to their respective architectural decisions.

Acceptance of this ADR shall not independently authorize implementation.

## Verification

Compliance shall be evaluated through source review, applicable compiler diagnostics, and Clippy verification.

Verification shall establish that:

- Function and method identifiers follow `snake_case`.
- Names accurately communicate their responsibilities.
- Construction, conversion, accessor, and mutation patterns remain consistent.
- Fallibility and safety qualifiers accurately reflect behavior.
- Unnecessary contextual and asynchronous qualifiers are avoided.
- External trait naming requirements remain preserved.
- Public renaming receives appropriate compatibility review.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0007 — Struct Naming Conventions](0007_struct_naming_conventions.md)
- [ADR 0008 — Enum Naming Conventions](0008_enum_naming_conventions.md)
