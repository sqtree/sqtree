# ADR 0021 — Testing and Verification Strategy

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

Testing is a fundamental engineering responsibility within SQTree.

Existing architectural decisions establish test organization, naming conventions, documentation testing, implementation acceptance requirements, release verification, and standardized development tooling.

A unified testing and verification strategy is required to establish meaningful behavioral verification, reproducibility, regression protection, actual database compatibility, and objective acceptance evidence.

## Decision Drivers

- Functional correctness and reliability.
- Meaningful contract and invariant verification.
- Deterministic and reproducible tests.
- Failure-path and regression coverage.
- Actual component and database verification.
- Proportionate testing complexity.
- Objective and traceable verification evidence.
- Preservation of architectural and implementation governance.

## Considered Alternatives

| Alternative                           | Assessment                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------ |
| Testing after implementation          | Risks late discovery of design and correctness problems.                                   |
| Universal test-driven development     | Introduces unnecessary restrictions for some implementation activities.                    |
| Risk-based, test-oriented development | Integrates meaningful verification throughout implementation while preserving flexibility. |

Risk-based, test-oriented development is preferred.

## Decision

### 1. Testing Philosophy

Testing shall form an integral part of every applicable implementation unit.

Test-first development should be preferred where expected behavior can be independently specified. Universal Test-Driven Development (TDD) shall not be mandatory.

Tests shall verify actual behavior, contracts, invariants, and failure conditions rather than merely increase coverage statistics.

### 2. Testing Classifications

| Classification        | Responsibility                                            |
| --------------------- | --------------------------------------------------------- |
| Unit testing          | Individual behavior and internal invariants.              |
| Integration testing   | Interactions between actual components.                   |
| Database integration  | Actual database-dependent behavior.                       |
| Regression testing    | Prevention of previously corrected defects.               |
| Documentation testing | Correctness of documented examples.                       |
| Compatibility testing | Supported environments and public contracts.              |
| Specialized testing   | Additional verification justified by complexity and risk. |

Testing classifications may overlap.

Test ownership and organization shall follow ADR 0005. Test naming shall follow ADR 0010.

### 3. Unit Testing

Unit tests shall cover applicable scenarios involving:

- Expected behavior, boundary conditions, empty input, and extreme values.
- Invalid input and error conditions.
- State transitions and data conversions.
- Ownership-sensitive behavior.
- Public API contracts and internal invariants.
- Regression scenarios.

Unit tests should remain deterministic, isolated, readable, and reproducible.

### 4. Integration and Real Database Testing

Integration tests shall verify interactions between actual components.

Real PostgreSQL and MySQL instances shall be used where necessary to establish database-dependent guarantees.

Applicable verification shall cover:

- Query execution, parameter binding, and SQL dialect compatibility.
- Database connectivity, authentication, and connection lifecycle.
- Transactions and database state transitions.
- Database type encoding, decoding, and conversions.
- Schema migrations and migration integrity.
- ORM mapping and persistence.
- Row-Level Security and applicable isolation guarantees.
- Cross-crate integration and CLI behavior.

Mocks shall not substitute for required actual database verification.

Exact database versions and environment provisioning mechanisms shall remain subject to their respective architectural decisions.

### 5. Test Isolation and Reproducibility

Tests shall avoid unnecessary dependencies on execution order, shared mutable state, uncontrolled timing, external services, and developer-specific configuration.

Database integration tests shall use dedicated test environments with appropriate data isolation and cleanup.

Tests shall not modify production databases or expose credentials.

Randomized tests should preserve reproducible seeds or equivalent failure reproduction information.

### 6. Test Fixtures and Test Doubles

Fixtures shall follow the organization established by ADR 0005.

| Mechanism        | Responsibility                                      |
| ---------------- | --------------------------------------------------- |
| Fixtures         | Deterministic and reviewable test inputs.           |
| Expected outputs | Independently established correctness expectations. |
| Mocks            | Controlled interaction verification.                |
| Stubs            | Predetermined behavior.                             |
| Fakes            | Simplified working implementations.                 |
| Snapshots        | Reviewed externally observable representations.     |

Expected results shall not be derived exclusively from the implementation being tested.

Fixture and snapshot updates shall receive meaningful review rather than automatic acceptance.

### 7. Failure-Path and Regression Testing

Applicable failure conditions shall receive explicit verification.

Defect corrections should include regression tests wherever technically practical.

Regression tests should demonstrate the original defect and establish that the corrected implementation prevents its recurrence.

Security-relevant corrections shall include applicable verification of the affected security guarantee.

### 8. Specialized Verification

Additional verification shall be introduced where justified by implementation complexity and risk.

| Technique                   | Responsibility                                    |
| --------------------------- | ------------------------------------------------- |
| Property-based testing      | Invariants across input ranges.                   |
| Concurrency testing         | Concurrent behavior and synchronization.          |
| Compile-fail testing        | Compile-time contract enforcement.                |
| Fuzz testing                | Unexpected and malformed inputs.                  |
| Security testing            | Security boundaries and failure conditions.       |
| Performance benchmarking    | Measurable performance requirements.              |
| Fault-injection testing     | Controlled infrastructure and component failures. |
| Resource exhaustion testing | Behavior under resource constraints.              |

Specialized testing tools and dependencies shall follow ADRs 0017 and 0020.

This ADR shall not independently approve an external testing framework.

### 9. Testing Matrix

Supported feature combinations, database versions, platforms, architectures, and Rust versions shall follow explicitly approved verification matrices.

Verification matrices shall reflect actual compatibility commitments and applicable capability requirements.

An exhaustive combination of every possible configuration shall not be independently required.

Concrete supported configurations shall be established before the corresponding compatibility guarantees are accepted.

### 10. Mandatory Quality Gates

The baseline quality gates established by ADR 0013 shall use the standardized Cargo aliases established by ADR 0017.

| Command              | Responsibility            |
| -------------------- | ------------------------- |
| `cargo ws-fmt-check` | Formatting verification.  |
| `cargo ws-check`     | Compilation verification. |
| `cargo ws-clippy`    | Static analysis.          |
| `cargo ws-test`      | Automated testing.        |
| `cargo ws-doc-test`  | Documentation testing.    |
| `cargo ws-doc`       | Documentation generation. |

Applicable architecture and dependency verification shall additionally use the seven mandatory architecture verification aliases established by ADR 0017.

Additional dependency auditing and security checks shall follow approved CI and security governance.

Existing mandatory command semantics shall remain unchanged.

### 11. Coverage and Test Integrity

Testing effectiveness shall be assessed through meaningful requirement, behavior, contract, invariant, boundary, and failure-path coverage.

No universal numerical code coverage threshold shall be imposed by this ADR.

Coverage measurement may be introduced where justified by approved engineering requirements.

Failing tests shall not be weakened, removed, ignored, or repeatedly rerun merely to obtain passing results.

Ignored, skipped, and conditionally excluded tests shall receive explicit justification.

Required but unexecuted tests shall not be represented as passed.

### 12. Verification Evidence and Traceability

Verification statuses shall follow ADR 0013.

| Status         | Meaning                               |
| -------------- | ------------------------------------- |
| Passed         | Successful execution observed.        |
| Failed         | Unsuccessful execution observed.      |
| Pending        | Not executed or not yet confirmed.    |
| Blocked        | Required prerequisite unavailable.    |
| Not Applicable | Genuinely inapplicable and justified. |

Verification evidence shall identify applicable requirements, executed commands, relevant environment configuration, source revision, observed results, and known limitations.

Requirement traceability shall follow ADR 0018.

Material implementation changes shall invalidate affected verification evidence and require appropriate reverification.

### 13. Workspace Initialization Verification

Workspace initialization shall verify the following foundational responsibilities.

| Responsibility         | Required Verification                                   |
| ---------------------- | ------------------------------------------------------- |
| Workspace membership   | Eight approved packages.                                |
| Dependency boundaries  | Declared and resolved dependency review.                |
| Cargo aliases          | Correct invocation, arguments, and failure propagation. |
| Rustfmt                | Approved formatting behavior.                           |
| Shared lints           | Inheritance and applicable enforcement.                 |
| Rustdoc                | Documentation generation and testing.                   |
| `git-cliff`            | Controlled repository history fixtures.                 |
| Baseline quality gates | Observed successful execution.                          |

Negative-path tooling verification shall use controlled disposable fixtures rather than introducing deliberate defects into protected repository history.

Database integration testing shall be inapplicable to strictly structural workspace initialization containing no database functionality.

An empty test suite shall not be represented as evidence of implemented product behavior.

### 14. Governance Boundaries

Testing and verification shall remain governed by ADR 0013.

Implementation plans shall establish applicable testing scope, acceptance criteria, verification commands, and necessary environment prerequisites before implementation authorization.

Testing completion shall not independently authorize repository integration or release publication.

This ADR shall become authoritative upon formal acceptance without independently authorizing implementation, tool installation, or dependency introduction.

## Rationale

Risk-based, test-oriented development integrates meaningful verification throughout implementation without imposing unnecessary procedural restrictions.

Deterministic tests, independently established expectations, controlled fixtures, and explicit failure-path coverage improve verification reliability.

Real database testing is necessary to establish actual database-dependent behavior that isolated tests and mocks cannot independently verify.

Approved verification matrices and traceable evidence preserve compatibility commitments and objective implementation acceptance.

## Consequences

### Positive Consequences

- Meaningful behavioral and contract verification.
- Reproducible and isolated tests.
- Improved regression protection.
- Actual database compatibility verification.
- Controlled fixture maintenance.
- Traceable verification evidence.
- Consistent implementation acceptance requirements.

### Negative Consequences

- Additional test implementation and maintenance effort.
- Database test environment requirements.
- Increased verification costs as supported capabilities expand.

No additional testing framework, external dependency, coverage tool, or database provisioning mechanism is required solely to adopt this policy.

## Implementation Considerations

Exact database versions, platform support, feature combinations, public MSRV, specialized testing tools, and database provisioning mechanisms shall remain subject to their applicable architectural decisions.

Workspace initialization shall establish and verify the applicable foundational tooling without introducing speculative product functionality.

## Verification

Verification shall establish that:

- Applicable implementation behavior, contracts, invariants, and failure conditions are tested.
- Tests and fixtures follow approved organization and naming conventions.
- Required real database verification is performed.
- Test isolation and reproducibility requirements are satisfied.
- Regression and specialized testing requirements are addressed where applicable.
- Verification matrices reflect approved compatibility commitments.
- Applicable mandatory quality gates pass.
- Skipped and inapplicable checks are explicitly justified.
- Verification evidence remains objective, current, and traceable.
- Workspace initialization verification satisfies its approved acceptance criteria.
- Existing implementation, integration, and publication approval requirements remain preserved.

No verification requirement shall be declared satisfied without supporting evidence.

## References

- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0010 — Test Function Naming Conventions](0010_test_function_naming_conventions.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0017 — Development Tooling Governance](0017_development_tooling_governance.md)
- [ADR 0018 — Requirements Documentation Conventions](0018_requirements_documentation_conventions.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [ADR 0020 — External Dependency Governance](0020_external_dependency_governance.md)
