# ADR 0019 — Rust Implementation Standards

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent Rust implementation standards to preserve correctness, reliability, maintainability, safety, and architectural integrity.

Existing ADRs establish naming conventions, documentation requirements, implementation governance, dependency boundaries, and development tooling.

Complementary implementation standards are required to govern code quality, type safety, ownership, abstraction, visibility, failure handling, and the remaining general Rust naming conventions.

## Decision Drivers

- Correctness and maintainability.
- Strong typing and explicit invariants.
- Predictable ownership and resource management.
- Controlled abstraction and visibility.
- Explicit failure handling.
- Safe Rust implementation.
- Consistent naming conventions.
- Architectural and verification integrity.

## Considered Alternatives

| Alternative                               | Assessment                                                                 |
| ----------------------------------------- | -------------------------------------------------------------------------- |
| Standard Rust conventions alone           | Insufficient project-specific implementation governance.                   |
| Exhaustive restrictive coding rules       | Introduces unnecessary rigidity and maintenance overhead.                  |
| Rust idioms with focused SQTree standards | Provides consistent, pragmatic, and maintainable implementation practices. |

Rust idioms with focused SQTree standards are preferred.

## Decision

### 1. Code Quality

Implementations shall prioritize correctness, readability, predictability, testability, and maintainability.

Premature optimization, speculative generalization, unnecessary complexity, and abstractions without demonstrated engineering value shall be avoided.

### 2. Strong Typing and Invariants

Rust's type system shall be used to express meaningful domain constraints and prevent invalid states where practical.

Prefer validated construction, encapsulation, exhaustive handling, and compile-time guarantees.

Newtypes shall be preferred where distinct type identity or domain invariants are required. Type aliases shall not be treated as establishing distinct type identity.

### 3. Visibility and Encapsulation

Implementation details shall remain private by default.

| Visibility   | Responsibility                           |
| ------------ | ---------------------------------------- |
| Private      | Internal implementation details.         |
| `pub(super)` | Parent module collaboration.             |
| `pub(crate)` | Internal crate collaboration.            |
| `pub`        | Intentionally exposed public interfaces. |

Use the narrowest visibility appropriate to the implementation responsibility.

Public interfaces shall remain subject to applicable architectural approval and ADR 0016 compatibility requirements.

### 4. Ownership and Resource Management

Implementations shall preserve explicit ownership and predictable resource management.

- Prefer borrowing when ownership transfer is unnecessary.
- Avoid unnecessary cloning, allocations, and conversions.
- Prefer RAII and deterministic resource cleanup where applicable.
- Introduce shared ownership and interior mutability only when justified.
- Avoid uncontrolled global mutable state.

Specialized asynchronous ownership and database resource lifecycle contracts shall remain subject to their respective architectural decisions.

### 5. Abstraction and Composition

Prefer small, cohesive abstractions and composition.

Generics, traits, dynamic dispatch, macros, and advanced language features shall be introduced only where justified by established requirements.

Speculative abstraction layers shall not be introduced solely for hypothetical future functionality.

### 6. Error Propagation and Panic Policy

Recoverable failures and invalid external inputs shall use explicit error handling rather than panics.

| Construct                 | Convention                                                  |
| ------------------------- | ----------------------------------------------------------- |
| `Result`                  | Recoverable failures.                                       |
| `Option`                  | Meaningful absence.                                         |
| `?`                       | Appropriate error propagation.                              |
| `unwrap()` and `expect()` | Avoid in production code; exceptions require justification. |
| `panic!()`                | Exceptional unrecoverable conditions.                       |
| `assert!()`               | Appropriate invariant enforcement.                          |
| `debug_assert!()`         | Development diagnostics, not mandatory runtime validation.  |

Tests may use assertions, `unwrap()`, and `expect()` where they appropriately express expected behavior.

Detailed error types, classifications, conversions, and propagation boundaries shall remain subject to the Error-Handling Architecture.

### 7. Unsafe Rust and Lint Exceptions

The default unsafe-code denial established by ADR 0017 shall remain authoritative.

Unsafe Rust shall require explicit architectural justification, approval, documented safety invariants, and applicable verification.

Lint suppressions shall remain narrowly scoped, justified, and reviewable.

Lint overrides shall not independently authorize exceptions to established architectural requirements.

### 8. Constant Naming

Constants, associated constants, and immutable static identifiers shall use `SCREAMING_SNAKE_CASE`.

Examples:

- `DEFAULT_TIMEOUT`
- `MAX_PARAMETER_COUNT`
- `BUFFER_CAPACITY`
- `TIMEOUT_MS`

Names shall communicate semantic responsibility and include units where necessary to avoid ambiguity.

Unnecessary abbreviations shall be avoided.

### 9. Type Alias Naming

Type aliases shall use `UpperCamelCase` and preserve the acronym conventions established by ADR 0007.

Examples:

- `QueryResult`
- `RowIndex`
- `ParameterList`
- `SqlResult`

Redundant `Alias` and `Type` suffixes shall be avoided unless they communicate an actual domain responsibility.

### 10. Generic Parameter Naming

| Parameter Kind          | Convention                             | Examples                     |
| ----------------------- | -------------------------------------- | ---------------------------- |
| Type parameter          | Concise `UpperCamelCase`               | `T`, `E`, `Item`, `Executor` |
| Lifetime parameter      | Lowercase, descriptive where necessary | `'a`, `'conn`, `'query`      |
| Const generic parameter | `SCREAMING_SNAKE_CASE`                 | `N`, `CAPACITY`, `SIZE`      |

Single-letter identifiers may be used for simple and conventional abstractions.

Descriptive identifiers shall be preferred where parameters represent distinct responsibilities requiring additional clarity.

### 11. Implementation Completeness

Implementation deliverables shall preserve ADR 0013 requirements, including applicable:

- Complete source files and exact file paths.
- Tests and documentation.
- Significant implementation rationale.
- Verification evidence and known limitations.
- Proposed commit messages.

Undocumented placeholders, speculative public APIs, and misleading implementation completion claims shall not be introduced.

Explicitly scoped structural workspace scaffolding shall remain permissible and shall accurately communicate its incomplete capability state.

### 12. Governance Boundaries

These standards shall apply to all SQTree-authored Rust source code, including tests and examples, with context-appropriate exceptions.

Existing naming, documentation, dependency, compatibility, tooling, and verification requirements shall remain authoritative.

Specialized error architecture, public API design, feature flag naming, asynchronous execution, and database-specific implementation contracts shall require their respective architectural decisions.

This ADR shall become authoritative upon formal acceptance and shall not independently authorize implementation.

## Rationale

Focused Rust implementation standards reinforce the language's ownership model, type safety, explicit failure handling, and resource management without imposing unnecessary restrictions.

Strong typing, controlled visibility, and meaningful abstractions improve correctness and maintainability.

Consistent naming conventions complete the general Rust identifier requirements while preserving existing architectural decisions.

Explicit implementation boundaries prevent speculative functionality and preserve SQTree's incremental development lifecycle.

## Consequences

### Positive Consequences

- Consistent and maintainable Rust implementations.
- Stronger domain invariants and encapsulation.
- Predictable ownership and resource management.
- Controlled panic and unsafe-code usage.
- Complete general Rust naming conventions.
- Improved implementation reviewability.

### Negative Consequences

- Additional review requirements for exceptional panic paths, unsafe code, lint suppressions, and abstraction choices.
- Implementation decisions require proportionate consideration of ownership and visibility.

No additional crate, external dependency, or development tool is required.

## Verification

Verification shall establish that:

- Source code follows approved naming and implementation conventions.
- Visibility, ownership, and abstractions reflect actual requirements.
- Applicable domain invariants are preserved.
- Recoverable failures use appropriate explicit error handling.
- Panic paths, unsafe code, and lint exceptions receive applicable justification and approval.
- Implementation deliverables satisfy ADR 0013 requirements.
- Applicable formatting, compilation, linting, testing, and documentation quality gates pass.
- No unauthorized functionality or architectural changes are introduced.

Verification shall remain proportionate to the implementation scope and shall rely on observed evidence.

## References

- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0007 — Struct Naming Conventions](0007_struct_naming_conventions.md)
- [ADR 0008 — Enum Naming Conventions](0008_enum_naming_conventions.md)
- [ADR 0009 — Function Naming Conventions](0009_function_naming_conventions.md)
- [ADR 0010 — Test Function Naming Conventions](0010_test_function_naming_conventions.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0012 — Trait Naming Conventions](0012_trait_naming_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0017 — Development Tooling Governance](0017_development_tooling_governance.md)
- [Rust API Guidelines — Naming](https://rust-lang.github.io/api-guidelines/naming.html)
- [Rust Style Guide](https://doc.rust-lang.org/style-guide/)
