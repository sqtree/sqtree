# ADR 0025 — Public API Design Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent, intuitive, composable, and maintainable public APIs across its ecosystem.

Public API design shall preserve architectural boundaries, strong typing, encapsulation, security guarantees, and predictable behavior without introducing premature abstractions or unnecessary compatibility obligations.

## Decision Drivers

- Idiomatic Rust API design.
- Correctness and security.
- Strong typing and compile-time guarantees.
- Encapsulation and controlled public exposure.
- Explicit ownership and behavior.
- Composability and discoverability.
- Compatibility and maintainability.
- Documented and verifiable public contracts.

## Considered Alternatives

| Alternative                                               | Assessment                                                      |
| --------------------------------------------------------- | --------------------------------------------------------------- |
| Maximum public exposure                                   | Introduces unnecessary compatibility obligations.               |
| Independent crate-specific API conventions                | Risks inconsistent developer experience.                        |
| Strict universal API patterns                             | Introduces unnecessary abstraction and rigidity.                |
| Minimal, explicit, idiomatic APIs with shared conventions | Preserves usability, correctness, and architectural boundaries. |

Minimal, explicit, idiomatic APIs with shared conventions are preferred.

## Decision

### 1. Public API Principles

Public APIs shall prioritize correctness, security, explicit behavior, strong typing, composability, discoverability, and long-term maintainability.

Implementations shall prefer idiomatic Rust conventions and compile-time guarantees where practical.

Public exposure shall be limited to justified contracts.

Convenience APIs shall preserve the guarantees of their underlying contracts without introducing alternative implementations or undocumented behavior.

### 2. Visibility and Encapsulation

Implementations shall use the narrowest appropriate visibility.

| Visibility   | Responsibility                          |
| ------------ | --------------------------------------- |
| Private      | Internal implementation details.        |
| `pub(super)` | Parent module collaboration.            |
| `pub(crate)` | Internal crate collaboration.           |
| `pub`        | Deliberately approved public contracts. |

Public fields, methods, traits, modules, and re-exports shall require architectural justification.

Types with important invariants shall protect their internal state through encapsulation and controlled construction.

`#[doc(hidden)]` shall not substitute for private visibility.

### 3. Public API Organization

Each crate shall expose a coherent public interface corresponding to its approved architectural responsibilities.

Public module paths and re-exports shall be intentionally designed.

Implementations shall avoid indiscriminate re-exports, unnecessarily deep public module hierarchies, and premature prelude modules.

The `sqtree` crate shall provide unified access to approved component interfaces without replacing component ownership.

Concrete orchestrator exports, feature architecture, and public module inventories shall require subsequent approval.

### 4. Construction and Configuration

Construction mechanisms shall reflect actual requirements.

| Mechanism          | Responsibility                            |
| ------------------ | ----------------------------------------- |
| `new()`            | Straightforward, infallible construction. |
| `try_new()`        | Fallible construction.                    |
| `Default`          | Meaningful and safe default state.        |
| Builder            | Complex or incremental construction.      |
| Configuration type | Explicit configurable behavior.           |
| Factory function   | Justified construction abstraction.       |

Builders shall not be mandatory for every type.

Invalid states should be prevented during construction where practical.

Required configuration shall not be concealed behind undocumented defaults.

Security-sensitive defaults shall comply with ADR 0023.

### 5. Ownership and Conversion

Public APIs shall communicate ownership, borrowing, mutation, and consumption explicitly.

| Mechanism   | Responsibility                          |
| ----------- | --------------------------------------- |
| `&self`     | Shared access.                          |
| `&mut self` | Exclusive mutable access.               |
| `self`      | Consumption of the receiver.            |
| `as_*`      | Borrowed or inexpensive representation. |
| `to_*`      | Conversion to another representation.   |
| `into_*`    | Consuming conversion.                   |
| `From`      | Appropriate infallible conversion.      |
| `TryFrom`   | Fallible conversion.                    |

Implementations shall avoid unnecessary cloning, allocation, reference counting, and restrictive lifetime requirements.

Conversions shall preserve documented semantics and invariants.

Concrete ownership and lifetime strategies shall require capability-specific architectural approval.

### 6. Traits and Abstraction

Traits shall represent meaningful behavioral contracts rather than speculative abstractions.

Concrete types should be preferred where abstraction provides no demonstrated benefit.

Generics, associated types, static dispatch, and dynamic dispatch shall be introduced according to justified requirements.

Public traits shall document behavioral contracts and implementation obligations.

Trait sealing may be used where external implementation must be restricted.

Thread-safety bounds, dynamic dispatch compatibility, and lifetime constraints shall require justification.

Asynchronous execution models and runtime-specific contracts remain deferred.

### 7. Explicit Behavior and Composability

Public APIs shall make significant behavior and side effects apparent.

Database-related interfaces shall preserve the architectural distinction between:

- Construction of structured representations.
- Validation and dialect-specific compilation.
- Database execution.
- Result processing.

Undocumented network operations, implicit retries, unexpected transaction changes, and hidden global state shall be prohibited.

Convenience interfaces may combine operations when their behavior, failure conditions, and side effects are explicitly documented.

### 8. Error and Security Contracts

Public APIs shall comply with ADRs 0023 and 0024.

Applicable failure conditions, validation requirements, security boundaries, resource ownership, cleanup behavior, and limitations shall be documented.

Recoverable failures shall use structured errors.

Security-sensitive operations, raw SQL escape hatches, and privileged actions shall remain explicit.

Convenience interfaces shall not weaken established security guarantees.

### 9. Compatibility and Evolution

Public APIs shall constitute compatibility commitments governed by ADR 0016.

Compatibility assessment shall consider changes to:

- Public identifiers, module paths, and re-exports.
- Function signatures and trait requirements.
- Public fields and enum variants.
- Default behavior and documented guarantees.
- Feature flags and supported configurations.

`#[non_exhaustive]` may be used selectively where future extension is justified.

Deprecations shall identify supported alternatives where available.

Breaking changes shall follow approved pre-1.0 and stable versioning policies.

Pre-1.0 status shall not justify undocumented compatibility changes.

### 10. Documentation and Verification

Significant public contracts shall receive approval before implementation and meaningful documentation according to ADR 0011.

Verification shall address applicable construction requirements, ownership semantics, compile-time guarantees, error handling, security boundaries, side effects, resource management, compatibility, and documented behavior.

Compile-fail tests should be used where important compile-time guarantees require explicit verification.

Undocumented experimental APIs and unsupported production-readiness claims shall not be introduced.

This ADR shall become authoritative upon formal acceptance without independently authorizing implementation, dependency introduction, or concrete public contracts.

## Rationale

Minimal and intentional public interfaces reduce unnecessary compatibility obligations while preserving usability and architectural separation.

Strong typing, encapsulation, explicit ownership, and meaningful abstractions improve correctness and maintainability.

Documented behavior, structured errors, security guarantees, and compatibility assessment establish predictable contracts for consumers.

## Consequences

### Positive Consequences

- Consistent developer experience.
- Strong encapsulation and type safety.
- Predictable and composable public contracts.
- Reduced unnecessary compatibility obligations.
- Improved API discoverability.
- Preservation of security and architectural guarantees.

### Negative Consequences

- Additional public API design and review responsibilities.
- Deliberate visibility and abstraction decisions.
- Increased compatibility assessment requirements.
- Explicit ownership and lifetime design.
- Additional public contract verification.

No additional crate or external dependency is required solely to adopt these conventions.

## Verification

Applicable implementations shall verify public visibility, construction invariants, ownership semantics, behavioral contracts, error handling, security guarantees, and compatibility requirements.

Documentation examples and applicable compile-time guarantees shall receive appropriate verification.

Public API changes shall be reviewed against approved naming, implementation, security, error-handling, and versioning conventions.

## References

- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0007 — Struct Naming Conventions](0007_struct_naming_conventions.md)
- [ADR 0008 — Enum Naming Conventions](0008_enum_naming_conventions.md)
- [ADR 0009 — Function Naming Conventions](0009_function_naming_conventions.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0012 — Trait Naming Conventions](0012_trait_naming_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [ADR 0021 — Testing and Verification Strategy](0021_testing_and_verification_strategy.md)
- [ADR 0023 — Security Architecture](0023_security_architecture.md)
- [ADR 0024 — Error-Handling Architecture](0024_error_handling_architecture.md)
