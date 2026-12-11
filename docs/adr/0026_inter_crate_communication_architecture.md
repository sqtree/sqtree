# ADR 0026 — Inter-Crate Communication Architecture

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires explicit communication contracts between independently owned components.

Inter-crate communication shall preserve architectural responsibilities, dependency boundaries, data ownership, security guarantees, error semantics, and public API conventions without introducing unnecessary coupling or premature abstractions.

## Decision Drivers

- Strong component independence.
- Explicit and strongly typed communication.
- Preservation of dependency boundaries.
- Justified shared contract ownership.
- Predictable data ownership and conversion.
- Strict database dialect compatibility.
- Secure execution and resource management.
- Verifiable cross-crate collaboration.

## Considered Alternatives

| Alternative                                         | Assessment                                                     |
| --------------------------------------------------- | -------------------------------------------------------------- |
| Direct implementation coupling                      | Compromises component independence.                            |
| Centralized communication framework                 | Introduces unnecessary abstraction and coupling.               |
| Event-driven communication                          | Adds unjustified coordination complexity.                      |
| Explicit typed contracts with distributed ownership | Preserves component independence and architectural boundaries. |

Explicit typed contracts with distributed ownership are preferred.

## Decision

### 1. Communication Principles

Inter-crate communication shall use explicit, strongly typed, predictable, and documented contracts.

Ordinary Rust types, functions, and justified traits shall be preferred.

Implicit dependencies, undocumented communication mechanisms, hidden global state, and unnecessary shared mutable state shall be prohibited.

Communication shall not introduce new dependency edges without architectural approval.

### 2. Dependency and Communication Boundaries

The dependency architecture established by ADR 0004 shall remain authoritative.

| Crate            | Permitted internal dependencies      |
| ---------------- | ------------------------------------ |
| `sqtree-core`    | None.                                |
| `sqtree-query`   | Core.                                |
| `sqtree-pgsql`   | Core.                                |
| `sqtree-mysql`   | Core.                                |
| `sqtree-orm`     | Core and Query.                      |
| `sqtree-migrate` | Core and Query.                      |
| `sqtree`         | Six component libraries, optionally. |
| `sqtree-cli`     | SQTree orchestrator.                 |

Runtime collaboration through approved shared contracts shall not require direct dependencies between otherwise independent components.

Permitted dependencies shall not independently authorize their introduction.

### 3. Shared Contract Ownership

`sqtree-core` shall own only justified, reusable contracts required by multiple components.

| Contract category                          | Architectural owner |
| ------------------------------------------ | ------------------- |
| Shared database values and parameters      | Core.               |
| Database identity and capabilities         | Core.               |
| Shared execution and transaction contracts | Core.               |
| Query AST and compilation                  | Query.              |
| Native protocol and connection state       | Respective driver.  |
| Object mapping and persistence semantics   | ORM.                |
| Migration definitions and planning         | Migrate.            |
| Ecosystem composition                      | SQTree.             |

Shared contracts shall remain independent of concrete driver implementations.

Core shall not become a repository for unrelated utilities or component-specific abstractions.

### 4. Request and Response Contracts

Communication shall use explicit, purpose-specific request and response representations.

Existing domain types and focused function parameters should be preferred where sufficient.

Dedicated request and response types shall require justification based on complexity, invariants, or interface evolution.

Universal message envelopes, string-keyed communication structures, and unnecessary serialization between crates shall be avoided.

Communication representations shall preserve meaningful type information, validation requirements, and applicable security guarantees.

### 5. Query-to-Execution Communication

Query construction and database execution shall remain architecturally independent.

Query compilation shall produce execution-ready representations preserving:

- Compiled SQL.
- Separate bound parameters.
- Database dialect identity.

Drivers shall consume approved execution representations without requiring access to the Query AST or depending on `sqtree-query`.

ORM, Migrate, and the orchestrator shall coordinate compilation and execution through approved interfaces.

Dialect compatibility shall be established before database submission.

Incompatible execution shall fail explicitly. Cross-dialect execution shall require appropriate recompilation from the source representation rather than relabeling compiled SQL.

Concrete compiled statement types and execution signatures shall require subsequent architectural approval.

### 6. Execution and Resource Contracts

Execution contracts shall explicitly establish applicable responsibilities for:

- Statement execution and result retrieval.
- Connection ownership and lifecycle.
- Transaction scope and state.
- Cancellation and timeouts.
- Resource cleanup.
- Safe connection reuse.

Consumers shall not depend on undocumented driver internals.

Connection reuse shall preserve established security and operational guarantees.

Synchronous and asynchronous execution models, runtime selection, streaming, pooling ownership, and concrete transaction interfaces shall require separate architectural decisions.

### 7. Data Ownership and Conversion

Inter-crate contracts shall explicitly communicate whether data is borrowed, owned, mutated, transferred, or shared.

| Conversion boundary                                 | Responsibility     |
| --------------------------------------------------- | ------------------ |
| Native database representations and shared values   | Respective driver. |
| Structured queries and compiled SQL with parameters | Query.             |
| Shared values and application objects               | ORM.               |
| Migration definitions and query operations          | Migrate.           |

Conversions shall preserve applicable semantics, precision, nullability, and validation requirements.

Lossy or unsupported conversions shall not occur silently.

Unnecessary cloning, allocation, serialization, and duplicate conversion logic shall be avoided.

Concrete value representations and borrowing strategies shall require subsequent architectural approval.

### 8. Error and Security Propagation

Inter-crate communication shall comply with ADRs 0023 and 0024.

Shared contracts shall preserve meaningful failure classifications, relevant safe underlying causes, and applicable execution state information.

Security context shall remain explicit across component boundaries.

Communication and conversion shall preserve:

- Parameter separation.
- Database dialect identity.
- Authorization context.
- Sensitive information protection.
- Transaction and session isolation.

No component shall silently bypass or weaken another component's established guarantees.

### 9. Orchestration and Component Independence

`sqtree` shall coordinate approved component interfaces without duplicating their implementations.

Query and database drivers shall remain independently usable within their respective responsibilities.

ORM and Migrate shall operate through approved compilation and shared execution contracts.

The CLI shall consume ecosystem capabilities through the SQTree orchestrator.

Consumers shall not be required to depend on unrelated database drivers or optional capabilities.

Concrete feature selection, initialization, re-exports, and orchestration interfaces shall require subsequent architectural approval.

### 10. Contract Verification and Evolution

Inter-crate contracts shall receive documentation and verification proportionate to their responsibilities.

Verification shall address applicable:

- Dependency boundaries and shared contract invariants.
- Data conversion correctness and failure conditions.
- Database dialect compatibility.
- Error propagation and diagnostic safety.
- Resource ownership and lifecycle management.
- Security context and boundary preservation.
- Cross-crate integration behavior.

Real database verification shall be required where communication guarantees depend on actual database behavior.

Changes to approved shared contracts shall follow ADRs 0013, 0016, 0021, and 0025.

This ADR shall become authoritative upon formal acceptance without independently authorizing implementation, dependency introduction, or concrete public contracts.

## Rationale

Explicit typed contracts with distributed ownership preserve component independence and architectural separation.

Justified shared abstractions enable collaboration without requiring direct dependencies between otherwise independent components.

Explicit ownership, conversion, execution, error, and security contracts establish predictable cross-crate behavior while avoiding premature communication frameworks.

## Consequences

### Positive Consequences

- Strong component independence.
- Explicit communication boundaries.
- Reduced implementation coupling.
- Consistent shared contracts.
- Predictable data conversion and execution semantics.
- Secure cross-crate composition.

### Negative Consequences

- Additional shared contract design responsibilities.
- Explicit data conversion requirements.
- Shared contract compatibility obligations.
- Increased cross-crate integration verification.

No additional crate, communication framework, or external dependency is required solely to adopt this architecture.

## Verification

Applicable implementations shall verify dependency boundaries, shared contract invariants, conversion semantics, dialect compatibility, error propagation, security guarantees, and resource lifecycles.

Cross-crate collaboration shall receive integration verification.

Database-dependent communication guarantees shall be verified against actual database behavior.

Public communication contracts and their limitations shall be documented according to applicable accepted ADRs.

## References

- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [ADR 0020 — External Dependency Governance](0020_external_dependency_governance.md)
- [ADR 0021 — Testing and Verification Strategy](0021_testing_and_verification_strategy.md)
- [ADR 0023 — Security Architecture](0023_security_architecture.md)
- [ADR 0024 — Error-Handling Architecture](0024_error_handling_architecture.md)
- [ADR 0025 — Public API Design Conventions](0025_public_api_design_conventions.md)
