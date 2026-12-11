# ADR 0023 — Security Architecture

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent security guarantees across SQL construction, database connectivity, persistence, migrations, orchestration, and command-line interfaces.

Security responsibilities shall be established before implementing the corresponding capabilities while preserving existing crate boundaries and dependency governance.

## Decision Drivers

- Security by design and secure defaults.
- SQL injection prevention.
- Authenticated and encrypted communication.
- Authorization and tenant isolation.
- Sensitive information protection.
- Defensive resource management.
- Verifiable security guarantees.
- Architectural separation of responsibilities.

## Considered Alternatives

| Alternative                                          | Assessment                                                             |
| ---------------------------------------------------- | ---------------------------------------------------------------------- |
| Component-specific security policies                 | Risks inconsistent security guarantees.                                |
| Dedicated security crate or framework                | Introduces premature abstraction and coupling.                         |
| Unified security policy with distributed enforcement | Preserves consistent guarantees and existing architectural boundaries. |

Unified security policy with distributed enforcement is preferred.

## Decision

### 1. Security by Design

Significant capabilities shall consider relevant threats, trust boundaries, attack surfaces, sensitive information, and failure conditions during implementation planning.

Implementations shall prioritize secure defaults, least privilege, defense in depth, and explicit failure when required security guarantees cannot be established.

### 2. Security Responsibilities

| Crate            | Responsibility                                                        |
| ---------------- | --------------------------------------------------------------------- |
| `sqtree-core`    | Shared security-related contracts where justified.                    |
| `sqtree-query`   | Structured SQL construction and safe compilation boundaries.          |
| `sqtree-pgsql`   | PostgreSQL authentication, transport, protocol, and session security. |
| `sqtree-mysql`   | MySQL authentication, transport, protocol, and session security.      |
| `sqtree-orm`     | Persistence and authorization-context preservation.                   |
| `sqtree-migrate` | Migration integrity and controlled privileged operations.             |
| `sqtree`         | Secure orchestration without bypassing component guarantees.          |
| `sqtree-cli`     | Secure input, credential handling, and output.                        |

No dedicated security crate shall be introduced by this ADR.

### 3. SQL Injection Prevention

SQL structure, identifiers, and runtime values shall remain conceptually distinct.

- SQL structure shall use validated structured representations where applicable.
- Identifiers shall receive dialect-aware validation and quoting.
- Runtime values shall use parameter binding wherever supported.
- Untrusted values shall not be interpolated directly into SQL syntax.
- Non-parameterizable contexts shall require explicitly designed and verified dialect-specific handling.

Strict dialect separation established by ADR 0004 shall remain authoritative.

### 4. Raw SQL Boundaries

Raw SQL and SQL fragments shall constitute explicit escape hatches with documented limitations.

They shall not silently bypass dialect identity, parameter binding requirements, or applicable execution restrictions.

Prepared statements shall not independently establish the safety of arbitrary user-supplied SQL.

Raw SQL interfaces shall not inherently constitute Rust `unsafe` interfaces.

Concrete raw SQL contracts shall require subsequent architectural approval.

### 5. Authentication and Transport Security

Database connectivity shall default to authenticated, encrypted network transport with server identity verification.

Applicable certificate validation and supported authentication mechanisms shall be required.

Silent plaintext fallback and security downgrades shall be prohibited.

Plaintext transport or relaxed verification shall require explicit configuration and documented risks.

Security-sensitive primitives shall follow ADR 0020 dependency governance. Concrete authentication mechanisms, TLS implementations, and protocol requirements remain deferred to driver architecture.

### 6. Row-Level Security

Database-native Row-Level Security shall be supported where provided by the database.

PostgreSQL RLS support shall preserve native policy, role, ownership, privilege, and enforcement semantics.

Authorization mechanisms for databases without equivalent native RLS capabilities shall require separate design.

ORM-generated filters shall not be represented as equivalent to database-enforced security policies.

SQTree shall not claim independent enforcement of database-native RLS.

### 7. Tenant and Session Isolation

Security context shall be explicitly established from appropriate trusted sources.

Transaction-scoped context should be preferred where supported and appropriate.

Connections shall not be reused across security contexts unless the previous context has been reliably cleared or isolated.

Failed or uncertain cleanup shall prevent connection reuse until safety is established.

Concrete security context, pooling, and transaction lifecycle contracts shall require subsequent architectural approval.

### 8. Sensitive Information Protection

Credentials, connection strings, tokens, encryption keys, session information, personal data, and sensitive query parameters shall receive appropriate protection.

Sensitive information shall not be exposed by default through:

- `Debug` and `Display` representations.
- Errors, logging, and telemetry.
- Command-line output.
- Documentation and test fixtures.
- Repository contents and CI execution.

Documentation and fixtures shall use synthetic sensitive data.

Concrete secret representations, memory protection, and diagnostic contracts shall require subsequent architectural approval.

### 9. Defensive Implementation

External inputs, database responses, migration inputs, and protocol messages shall be treated as potentially untrusted.

Implementations shall establish appropriate validation, resource limits, timeouts, cancellation behavior, and predictable cleanup.

Recoverable security-related failures shall use explicit error handling rather than panics.

Default unsafe-code denial established by ADR 0017 shall remain authoritative.

### 10. Security Verification and Maintenance

Applicable security verification shall address:

- SQL injection prevention.
- Authorization and cross-tenant isolation.
- Sensitive information leakage.
- Malformed inputs and protocol messages.
- Resource exhaustion.
- Transaction isolation and connection state leakage.
- Dependency vulnerabilities.

Real database verification shall be required where guarantees depend on actual database behavior.

Security verification, dependency auditing, vulnerability remediation, and security-related releases shall follow applicable accepted ADRs.

Security guarantees and limitations shall be documented and supported by observed evidence.

Absolute security shall not be promised.

This ADR shall become authoritative upon formal acceptance without independently authorizing implementation, dependency introduction, or concrete public contracts.

## Rationale

Unified security principles with distributed enforcement preserve existing crate responsibilities while establishing consistent ecosystem-wide guarantees.

Structured SQL construction, explicit security boundaries, authenticated communication, controlled session state, and sensitive information protection reduce preventable security risks.

Risk-based verification ensures security claims remain proportionate to actual implementation behavior.

## Consequences

### Positive Consequences

- Consistent security requirements across components.
- Secure database connectivity defaults.
- Explicit SQL injection prevention boundaries.
- Controlled authorization and session isolation.
- Improved sensitive information protection.
- Verifiable security guarantees.

### Negative Consequences

- Additional validation and security review responsibilities.
- Increased database integration testing requirements.
- Additional security-context and resource management complexity.

No additional crate or external dependency is required solely to adopt this architecture.

## Verification

Verification shall establish that applicable security requirements, trust boundaries, validation rules, isolation guarantees, and failure conditions are documented and tested.

Required database-dependent guarantees shall be verified against actual database behavior.

Security exceptions and limitations shall receive appropriate justification and approval.

## References

- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0017 — Development Tooling Governance](0017_development_tooling_governance.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [ADR 0020 — External Dependency Governance](0020_external_dependency_governance.md)
- [ADR 0021 — Testing and Verification Strategy](0021_testing_and_verification_strategy.md)
- [ADR 0022 — Continuous Integration Governance](0022_continuous_integration_governance.md)
