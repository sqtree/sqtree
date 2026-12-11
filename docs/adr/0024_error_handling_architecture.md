# ADR 0024 — Error-Handling Architecture

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent, structured, and secure error handling across query construction, database connectivity, persistence, migrations, orchestration, and command-line interfaces.

Error handling shall preserve meaningful failure semantics, underlying causes, and architectural boundaries without introducing unnecessary coupling or premature shared abstractions.

## Decision Drivers

- Idiomatic Rust error handling.
- Explicit and meaningful failure semantics.
- Crate ownership and dependency isolation.
- Preservation of relevant underlying causes.
- Sensitive information protection.
- Predictable recovery and resource cleanup.
- Database-specific failure semantics.
- Documented and verifiable public contracts.

## Considered Alternatives

| Alternative                                           | Assessment                                                              |
| ----------------------------------------------------- | ----------------------------------------------------------------------- |
| Single universal error type                           | Introduces excessive coupling and weakens component-specific semantics. |
| Independent crate-specific error policies             | Risks inconsistent handling and propagation.                            |
| External error-handling framework                     | Introduces an unnecessary initial dependency.                           |
| Structured crate-owned errors with shared conventions | Preserves architectural boundaries and consistent error semantics.      |

Structured crate-owned errors with shared conventions are preferred.

## Decision

### 1. Error-Handling Principles

Recoverable failures shall use Rust's standard `Result` type.

Expected absence that does not constitute failure shall use `Option` where appropriate.

Implementations shall prefer compile-time prevention of invalid states over runtime error handling where practical.

Errors shall be explicit, structured, meaningful, and predictable.

### 2. Error Ownership

Each crate shall own errors associated with its architectural responsibilities.

| Crate            | Responsibility                                                 |
| ---------------- | -------------------------------------------------------------- |
| `sqtree-core`    | Shared contract failures and justified common error semantics. |
| `sqtree-query`   | Query construction, validation, and compilation.               |
| `sqtree-pgsql`   | PostgreSQL connectivity, protocol, and execution.              |
| `sqtree-mysql`   | MySQL connectivity, protocol, and execution.                   |
| `sqtree-orm`     | Mapping, persistence, and ORM operations.                      |
| `sqtree-migrate` | Parsing, planning, validation, and migration execution.        |
| `sqtree`         | Orchestration and public integration boundaries.               |
| `sqtree-cli`     | Command processing, configuration, and presentation.           |

`sqtree-core` shall not become a centralized repository for component-specific error types.

### 3. Error Classification

Errors shall distinguish applicable failure categories, including:

- Invalid input and validation failures.
- Unsupported capabilities.
- Connectivity failures.
- Authentication and authorization failures.
- Protocol and execution failures.
- Transaction failures.
- Resource failures, timeouts, and cancellation.
- Internal invariant violations.

These categories establish conceptual classifications rather than a universal error representation.

Each crate shall adopt only classifications justified by its responsibilities.

### 4. Standard Rust Error Contracts

Implementations shall prefer standard Rust error mechanisms.

| Mechanism           | Responsibility                                                   |
| ------------------- | ---------------------------------------------------------------- |
| `Result<T, E>`      | Explicit success or failure.                                     |
| `Option<T>`         | Expected absence.                                                |
| `std::fmt::Debug`   | Safe developer diagnostics.                                      |
| `std::fmt::Display` | Meaningful human-readable messages.                              |
| `std::error::Error` | Standard error interoperability.                                 |
| `Error::source()`   | Preservation of relevant underlying causes.                      |
| `From`              | Lossless or semantically faithful conversions where appropriate. |
| `?`                 | Error propagation through compatible contracts.                  |

Manual trait implementations should be preferred where practical.

External error-handling frameworks and derive macros shall remain subject to ADR 0020.

### 5. Cross-Crate Error Propagation

Errors shall propagate through approved dependency and communication boundaries.

Consuming components shall preserve relevant underlying causes and introduce additional context only where meaningful.

Implementations shall avoid:

- Silent error suppression.
- Unnecessary error wrapping.
- Premature conversion into strings.
- Exposure of unrelated implementation details.

Shared error contracts shall require architectural justification and preserve ADRs 0003 and 0004.

### 6. Panics and Invariants

Recoverable failures, invalid external inputs, and unsupported operations shall receive explicit error handling.

Programmer misuse should be prevented through compile-time guarantees or explicit errors where practical.

Panics shall be reserved for justified exceptional circumstances, including unrecoverable internal invariant violations.

Unnecessary `unwrap()`, `expect()`, and `panic!()` calls shall be prohibited in production execution paths.

Mandatory validation shall not depend solely on debug assertions.

Public panic conditions shall be documented according to ADR 0011.

### 7. Security and Diagnostics

Error handling shall comply with ADR 0023.

Sensitive information shall be protected throughout error messages, structured fields, source chains, debugging representations, and diagnostic output.

Credentials, tokens, sensitive connection information, and sensitive query parameters shall not be exposed by default.

Database error messages and underlying errors shall receive appropriate sensitive information assessment and sanitization.

Preservation of underlying causes shall not override sensitive information protection.

Meaningful error classifications and safe operational context shall remain available.

Error construction and propagation shall not automatically introduce logging side effects.

### 8. Database Failure Semantics

Database-specific error information shall be preserved where meaningful and safe.

Applicable information includes:

- Database identity.
- SQLSTATE and native error codes.
- Constraint violation semantics.
- Connection usability.
- Transaction state.
- Known or uncertain execution outcomes.

PostgreSQL and MySQL failures shall not be treated as semantically identical without justification.

Timeouts, cancellation, and connection failures shall not automatically establish that an operation was never executed.

Concrete database error mappings and state representations shall require subsequent architectural approval.

### 9. Recovery, Cancellation, and Cleanup

Error handling shall preserve meaningful distinctions between known and uncertain outcomes.

Automatic retries shall require separately approved policies addressing idempotency, transaction state, and operation safety.

Cleanup failures shall not silently replace the original failure or disappear without appropriate representation.

Connections with uncertain security or operational state shall not be reused until safety is established.

Recovery shall not silently introduce additional execution.

### 10. Public Contracts and Verification

Public error contracts shall be documented, independently testable, and governed by applicable versioning policies.

Verification shall address applicable error classifications, propagation, conversions, diagnostics, sensitive information protection, recovery, database semantics, and resource cleanup.

Real database verification shall be required where error semantics depend on actual database behavior.

Concrete error identifiers, types, variants, fields, visibility, extensibility, and conversion interfaces shall require subsequent architectural approval.

This ADR shall become authoritative upon formal acceptance without independently authorizing implementation, dependency introduction, or concrete public contracts.

## Rationale

Structured crate-owned errors preserve component responsibilities while providing consistent and idiomatic Rust error handling.

Standard Rust error contracts minimize unnecessary dependencies and support meaningful propagation across approved architectural boundaries.

Explicit database failure semantics, secure diagnostics, and controlled recovery improve reliability without concealing uncertain execution outcomes.

## Consequences

### Positive Consequences

- Consistent and meaningful error semantics.
- Preservation of crate ownership and dependency boundaries.
- Standard Rust error interoperability.
- Secure diagnostic reporting.
- Predictable recovery and cleanup.
- Verifiable public error contracts.

### Negative Consequences

- Additional manual trait implementations.
- Explicit error conversion responsibilities.
- Increased failure-path verification requirements.
- Database-specific error mapping complexity.

No additional crate or external dependency is required solely to adopt this architecture.

## Verification

Applicable implementations shall verify error classification, cause preservation, semantic conversions, diagnostic safety, recovery behavior, and resource cleanup.

Database-dependent failure semantics shall be verified against actual database behavior.

Error contracts, justified panic conditions, security limitations, and recovery guarantees shall be documented.

## References

- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0007 — Struct Naming Conventions](0007_struct_naming_conventions.md)
- [ADR 0008 — Enum Naming Conventions](0008_enum_naming_conventions.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [ADR 0020 — External Dependency Governance](0020_external_dependency_governance.md)
- [ADR 0021 — Testing and Verification Strategy](0021_testing_and_verification_strategy.md)
- [ADR 0023 — Security Architecture](0023_security_architecture.md)
