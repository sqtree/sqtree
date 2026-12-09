# ADR 0002 — Workspace Architecture

- **Status:** Accepted
- **Date:** 2026-12-09
- **Decision Date:** 2026-12-09
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree is a modular, production-oriented SQL toolkit for Rust, designed to provide a unified, dependable, secure, and extensible ecosystem for relational database development.

The project encompasses several specialized capabilities, including structured SQL construction, database connectivity, object-relational mapping, database migration, public orchestration, and command-line tooling.

These capabilities require a workspace architecture that establishes clear organizational boundaries while allowing individual components to operate independently where appropriate and cohesively as an integrated ecosystem.

The workspace architecture must accommodate the initial product scope without introducing unnecessary architectural layers, speculative abstractions, or excessive coupling between components.

A standardized workspace organization is therefore required to establish the project's structural foundation, crate composition, consumption models, development environment, licensing model, and versioning strategy.

## Decision Drivers

- Architectural integrity.
- Separation of concerns.
- Explicit responsibility ownership.
- Independent component usability.
- Component composability.
- Dependency discipline.
- Extensibility.
- Maintainability.
- Testability.
- Build reproducibility.
- Development environment consistency.
- Release management consistency.
- Developer experience.
- Long-term project sustainability.
- Alignment with SQTree's product philosophy.

## Considered Alternatives

### Monolithic Crate Architecture

All SQTree capabilities are implemented within a single Rust crate and organized through internal modules.

**Advantages:**

- Simplified initial project organization.
- Reduced inter-crate dependency management.
- Simplified package versioning and publication.
- Straightforward internal communication.

**Disadvantages:**

- Reduced isolation between specialized capabilities.
- Greater potential for responsibility overlap.
- More difficult independent consumption of specialized functionality.
- Increased risk of unnecessary dependencies.
- Greater potential for architectural coupling as the project grows.

### Independently Managed Repositories

Each specialized SQTree component is maintained as an independent Rust package within its own repository.

**Advantages:**

- Strong repository-level isolation.
- Independent development and release lifecycles.
- Independent repository configuration.
- Clear separation between individual components.

**Disadvantages:**

- Increased cross-repository coordination.
- More complex compatibility management.
- Fragmented architectural documentation.
- Increased development and release overhead.
- More difficult cross-component integration and verification.
- Potential inconsistencies in engineering standards.

### Modular Cargo Workspace Architecture

All SQTree components are maintained as specialized Rust packages within a single Cargo workspace.

**Advantages:**

- Centralized repository and workspace management.
- Explicit crate-level boundaries.
- Independent consumption of specialized components.
- Coordinated cross-crate development.
- Centralized architectural documentation.
- Consistent development tooling.
- Simplified cross-component integration and verification.
- Coordinated versioning and release management.

**Disadvantages:**

- Requires disciplined inter-crate dependency management.
- Introduces additional package and manifest management.
- Requires coordination of public contracts between components.
- Requires explicit feature and compatibility policies.
- Workspace-wide changes may affect multiple components.

## Decision

SQTree shall adopt a modular Cargo workspace architecture consisting of specialized, composable, and independently maintainable Rust crates within a single repository.

### Workspace Organization

The repository root shall define a virtual Cargo workspace.

The root `Cargo.toml` shall contain workspace-level configuration and shall not define a root-level Rust package.

All SQTree packages shall reside within the `crates/` directory and shall be explicitly registered as workspace members.

The repository root shall serve as the centralized location for workspace configuration, project documentation, development tooling configuration, licensing information, and repository-level governance.

Workspace-level configuration shall be centralized where appropriate to maintain consistency and reduce unnecessary duplication.

Individual crates shall retain ownership of their package-specific configuration, dependencies, features, and implementation details, subject to accepted architectural decisions.

### Crate Composition

The initial workspace shall consist of the following eight crates:

| Crate            | Preliminary Responsibility          |
| ---------------- | ----------------------------------- |
| `sqtree`         | Public-facing orchestrator          |
| `sqtree-cli`     | Command-line interface              |
| `sqtree-core`    | Shared foundational component       |
| `sqtree-mysql`   | MySQL database driver               |
| `sqtree-pgsql`   | PostgreSQL database driver          |
| `sqtree-migrate` | Database migration engine           |
| `sqtree-orm`     | Object-relational mapping engine    |
| `sqtree-query`   | Prepared AST-based SQL construction |

Each crate shall have an explicitly defined purpose, responsibility boundary, public contract, and dependency relationship.

Detailed crate responsibilities and dependency boundaries shall be established through subsequent ADRs.

Additional crates shall not be introduced without documented architectural justification and explicit approval.

### Database Driver Organization

Database-specific driver crates shall be organized within the `crates/sqtree-engine/` directory.

The initial database driver organization shall consist of:

| Directory                     | Cargo Package  |
| ----------------------------- | -------------- |
| `crates/sqtree-engine/mysql/` | `sqtree-mysql` |
| `crates/sqtree-engine/pgsql/` | `sqtree-pgsql` |

The `sqtree-engine/` directory shall serve exclusively as an organizational grouping for database driver crates.

It shall not constitute an independent Cargo package, workspace member, runtime component, or intermediate architectural layer.

Database driver crates shall preserve their individual package identities and database-specific responsibilities.

Future database driver crates may be introduced within this grouping following architectural evaluation and explicit approval.

### Repository Directory Organization

The initial repository-level directory organization shall follow the structure below.

```text
sqtree/
├── .cargo/
├── .github/
├── .vscode/
├── crates/
│   ├── sqtree/
│   ├── sqtree-cli/
│   ├── sqtree-core/
│   ├── sqtree-engine/
│   │   ├── mysql/
│   │   └── pgsql/
│   ├── sqtree-migrate/
│   ├── sqtree-orm/
│   └── sqtree-query/
└── docs/
    └── adr/
```

The primary directory responsibilities shall be:

| Directory               | Responsibility                                                                                                  |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| `.cargo/`               | Centralized Cargo configuration, standardized command aliases, and applicable workspace-specific Cargo settings |
| `.github/`              | GitHub-specific repository configuration and automation                                                         |
| `.vscode/`              | Visual Studio Code workspace configuration                                                                      |
| `crates/`               | SQTree workspace packages                                                                                       |
| `crates/sqtree-engine/` | Organizational grouping of database driver crates                                                               |
| `docs/`                 | Project-level documentation                                                                                     |
| `docs/adr/`             | Centralized Architecture Decision Records                                                                       |

Repository-level files and development tool configurations shall be introduced according to their respective requirements and approved conventions.

Internal crate directory and module organization shall be established through subsequent architectural decisions.

### Independent Specialized Crate Consumption

SQTree shall support independent consumption of specialized library crates.

Consumers shall be able to depend directly on specialized library crates without requiring the `sqtree` orchestrator.

Independent consumption shall not prohibit justified dependencies between specialized components or shared foundational contracts.

Each specialized library crate shall expose an appropriate public API consistent with its approved responsibilities.

The `sqtree-cli` crate shall serve as the command-line entry point rather than a required library integration component.

Independent consumption shall not require consumers to adopt unrelated SQTree capabilities.

### Public Orchestration

The `sqtree` crate shall serve as the public-facing orchestrator of the SQTree ecosystem.

The orchestrator shall provide a unified integration surface for selected SQTree capabilities without unnecessarily duplicating functionality owned by specialized crates.

The orchestrator shall support feature-based composition through Cargo features and optional dependencies.

Consumers shall be able to select the capabilities required by their applications without unnecessarily including unrelated specialized components.

The orchestrator shall not be a required dependency for the independent operation of specialized library crates.

Feature definitions, default features, dependency activation rules, re-export policies, and public integration contracts shall be established through subsequent ADRs.

### SQL Construction Architecture

The `sqtree-query` crate shall serve as the centralized structured SQL construction component of the SQTree ecosystem.

Its initial scope shall include both Data Manipulation Language (DML) and Data Definition Language (DDL) construction, including data retrieval operations.

SQL construction shall prioritize structured, dialect-aware, prepared AST-based representations.

Query construction and database execution shall remain distinct responsibilities.

The `sqtree-query` crate shall be independently usable without requiring a concrete database driver or an active database connection.

The `sqtree-orm` crate shall depend on `sqtree-query` for structured SQL construction associated with object-relational mapping and persistence operations.

The `sqtree-migrate` crate shall depend on `sqtree-query` for structured SQL construction associated with database schema evolution and migration operations.

The ORM and migration components shall not independently duplicate SQL construction capabilities owned by `sqtree-query`.

Dialect representation, AST organization, parameter binding, identifier handling, SQL compilation, and compiled statement contracts shall be established through subsequent ADRs.

The availability and applicability of prepared statement execution shall account for database-specific capabilities and restrictions, including differences between DML and DDL operations.

### Dependency Architecture

Inter-crate dependencies shall remain explicit, justified, and acyclic.

Dependencies shall respect approved responsibility boundaries and shall not introduce unnecessary coupling between specialized components.

The following dependency relationships and constraints are established at the workspace architecture level:

- `sqtree-orm` shall depend on `sqtree-query` for SQL construction.
- `sqtree-migrate` shall depend on `sqtree-query` for SQL construction.
- `sqtree-query` shall not require a concrete SQTree database driver.
- Specialized library crates shall not require the `sqtree` orchestrator.

The orchestrator shall compose specialized capabilities according to subsequently approved integration and feature contracts.

The complete inter-crate dependency graph, shared abstraction ownership, and communication contracts shall be established through subsequent ADRs before the implementation of cross-crate functionality.

### Architectural Documentation

Significant architectural, technical, and organizational decisions shall be documented centrally within the `docs/adr/` directory.

Architecture Decision Records shall conform to [ADR 0001 — ADR Conventions](0001_adr_conventions.md).

The workspace architecture shall evolve through explicitly reviewed and approved architectural decisions.

Changes affecting established workspace boundaries, crate composition, consumption models, or architectural contracts shall require appropriate architectural review.

### Development Toolchain

SQTree shall adopt the following development tools and toolchain management mechanisms:

| Tool                  | Responsibility                                                 |
| --------------------- | -------------------------------------------------------------- |
| `Cargo.toml`          | Workspace, package, dependency, and build management           |
| `rust-analyzer.toml`  | Rust language analysis and development environment integration |
| `rust-toolchain.toml` | Repository-level Rust toolchain declaration                    |
| `rustfmt.toml`        | Consistent Rust source formatting                              |
| `cliff.toml`          | Changelog generation                                           |
| `clippy.toml`         | Static analysis and linting                                    |

Development tool configurations shall be centralized at the workspace level where appropriate.

Development tooling shall promote consistent engineering practices, reproducible development environments, maintainable source code, and reliable verification.

Toolchain versions, Rust editions, dependency resolver versions, minimum supported Rust versions, lint policies, formatting rules, editor configurations, and changelog generation conventions shall be established through subsequent decisions.

The selection of development tools shall not independently authorize additional runtime dependencies or external library crates.

### Cargo Configuration and Command Aliases

The `.cargo/config.toml` file shall serve as the centralized repository-level configuration for Cargo-specific development settings.

Workspace-level development, build, testing, documentation, and verification commands shall be exposed through standardized Cargo command aliases where applicable.

Command aliases shall provide consistent and discoverable execution interfaces for developers and applicable continuous integration workflows.

The underlying commands and their execution semantics shall remain explicitly documented.

Command aliases shall not obscure verification behavior, suppress execution failures, or bypass established quality requirements.

Additional Cargo configurations may be introduced when justified by project requirements and approved conventions.

Sensitive information, credentials, authentication tokens, and machine-specific configuration shall not be committed to the shared Cargo configuration.

Detailed command alias naming conventions, command definitions, and additional Cargo configuration policies shall be established through subsequent architectural and development tooling decisions.

### Licensing

SQTree shall adopt a dual-licensing model under the MIT License or the Apache License, Version 2.0.

The applicable SPDX license expression shall be:

`MIT OR Apache-2.0`

Consumers shall be permitted to select either license according to its applicable terms and conditions.

The licensing model shall apply consistently across all SQTree workspace crates.

The repository shall maintain the corresponding license texts at its root.

Workspace-level package metadata shall establish the common license declaration, which individual workspace packages shall inherit where applicable.

The licensing model shall not alter the licensing obligations of third-party dependencies.

### Versioning

SQTree shall adopt a unified versioning strategy across all eight workspace crates.

Workspace crates shall share a common release version to simplify compatibility management, release coordination, and ecosystem maintenance.

Common version metadata shall be maintained centrally at the workspace level and inherited by individual workspace packages where applicable.

Unified versioning shall not prevent consumers from independently selecting specialized SQTree crates.

Detailed versioning conventions, compatibility guarantees, breaking change policies, publication ordering, changelog generation, and release procedures shall be established through subsequent ADRs.

## Rationale

A modular Cargo workspace provides an appropriate architectural foundation for SQTree's intended product scope.

Maintaining specialized capabilities as separate crates establishes explicit organizational boundaries while preserving the benefits of centralized development, documentation, tooling, and release management.

A virtual root workspace ensures that repository-level management remains independent of the implementation and public API of any individual crate.

Grouping database driver crates within a dedicated directory improves organizational clarity and accommodates future database support without introducing an unnecessary intermediate package.

Independent specialized crate consumption allows developers to adopt individual SQTree capabilities without requiring the entire ecosystem.

Feature-based orchestration provides a unified consumption model for developers requiring integrated functionality while allowing unrelated capabilities to remain optional.

Centralized SQL construction reduces duplication between the query, ORM, and migration components and promotes consistency in dialect-aware SQL generation.

Supporting both DML and DDL construction establishes a shared structural foundation for data operations and schema evolution while preserving the separation between SQL construction and database execution.

Centralized development tooling promotes consistent engineering practices and establishes a foundation for reproducible development and verification.

Dual licensing provides flexibility for consumers under two established permissive licensing models.

Unified versioning simplifies release coordination and compatibility management during the evolution of the integrated ecosystem.

The selected architecture balances modularity, independent usability, composability, maintainability, and operational simplicity without introducing unnecessary architectural layers.

## Consequences

### Positive Consequences

- Specialized capabilities have explicit organizational boundaries.
- Workspace packages can be developed and maintained within a coordinated repository.
- Specialized library crates can be consumed independently.
- Integrated consumers can select required capabilities through feature-based orchestration.
- SQL construction capabilities can be reused across ORM and migration operations.
- Database drivers remain individually identifiable and organizationally grouped.
- Architectural documentation remains centralized and discoverable.
- Development tooling and workspace configuration can be consistently maintained.
- Unified versioning simplifies ecosystem release coordination.
- Additional database support can be introduced through explicitly approved architectural evolution.

### Negative Consequences

- Multiple workspace packages require additional manifest and dependency management.
- Public contracts between crates require deliberate design and compatibility management.
- Feature-based orchestration introduces additional configuration and verification requirements.
- Workspace-wide changes may require coordinated updates across multiple crates.
- Unified versioning may require releasing crates whose implementations have not changed.
- Shared SQL construction increases the importance of maintaining stable and appropriate query contracts.
- Database-specific differences require explicit handling within the relevant architectural boundaries.

### Risks and Limitations

The shared foundational component may accumulate unrelated responsibilities if its ownership boundaries are not explicitly established.

Centralized query construction may become excessively broad if AST organization, dialect compilation, parameter representation, and execution boundaries are not carefully designed.

Feature-based orchestration may introduce unintended capability activation or dependency relationships if Cargo feature contracts are not explicitly defined and verified.

Unified versioning increases release coordination requirements when individual components evolve at different rates.

The workspace architecture does not independently establish database protocol compatibility, SQL dialect correctness, security guarantees, or production readiness.

### Trade-offs

SQTree accepts the additional coordination and configuration requirements of a multi-crate workspace in exchange for clearer responsibility boundaries, independent usability, component composability, and long-term maintainability.

The architecture favors a coordinated modular ecosystem over both a monolithic implementation and independently managed repositories.

The selected crate composition shall remain proportionate to actual product requirements. Additional abstraction and architectural decomposition shall require demonstrated necessity and explicit approval.

## Implementation Considerations

The repository shall be initialized incrementally according to the project's architectural and implementation governance.

Repository scaffolding may precede Cargo workspace initialization to establish the directory structure and architectural documentation foundation.

The eventual workspace initialization shall include:

- A virtual root Cargo manifest.
- Explicit registration of all eight workspace packages.
- Individual package manifests.
- Minimal package entry points.
- Centralized workspace package metadata.
- Applicable workspace-level configuration.
- A centralized `.cargo/config.toml` file containing approved Cargo command aliases and applicable Cargo-specific workspace configuration.
- The corresponding MIT and Apache-2.0 license texts.
- Approved development tool configurations.

The root `Cargo.lock` shall be retained under version control once generated.

Workspace initialization shall not introduce unapproved functionality, external dependencies, public contracts, or internal architectural abstractions.

Detailed crate responsibilities, inter-crate dependency boundaries, Cargo feature definitions, development toolchain versions, naming conventions, and implementation standards shall be established before their respective implementation activities.

Acceptance of this ADR shall not independently authorize Cargo workspace initialization or implementation of the specialized crates.

## Verification

The workspace architecture shall be considered compliant when the applicable requirements below are satisfied.

### Structural Verification

- The repository contains the approved workspace directory organization.
- The repository root defines a virtual Cargo workspace.
- Exactly eight approved packages are registered as initial workspace members.
- All workspace packages reside within the `crates/` directory.
- Database driver packages reside within `crates/sqtree-engine/`.
- The database driver grouping directory does not define an additional package.
- Architectural documentation is centralized within `docs/adr/`.

### Dependency Verification

- Inter-crate dependencies are explicit and acyclic.
- `sqtree-orm` depends on `sqtree-query` for SQL construction.
- `sqtree-migrate` depends on `sqtree-query` for SQL construction.
- `sqtree-query` does not require a concrete database driver.
- Specialized library crates do not require the public orchestrator.
- The complete dependency graph conforms to subsequently accepted dependency boundary decisions.

### Consumption Verification

- Specialized library crates can be consumed independently where applicable.
- The orchestrator supports the subsequently approved feature-based composition model.
- Unrelated capabilities are not included solely because a consumer adopts an independent specialized crate.
- SQL construction remains independent of active database connectivity.
- Supported feature combinations conform to the approved verification matrix.

### Configuration Verification

- Workspace packages use the approved common version metadata.
- Workspace packages declare the approved dual-licensing expression.
- The corresponding license texts exist at the repository root.
- Development tool configurations conform to their subsequently approved conventions.
- The generated workspace lockfile is retained under version control.

### Build Verification

Following authorized workspace initialization, standardized workspace build and verification commands shall be exposed through Cargo aliases defined in `.cargo/config.toml`.

The aliases shall cover the following applicable operations:

| Operation                       | Underlying Command                                      |
| ------------------------------- | ------------------------------------------------------- |
| Workspace metadata inspection   | `cargo metadata --format-version 1 --no-deps`           |
| Workspace dependency inspection | `cargo tree --workspace`                                |
| Formatting verification         | `cargo fmt --all -- --check`                            |
| Compilation verification        | `cargo check --workspace --all-targets`                 |
| Static analysis                 | `cargo clippy --workspace --all-targets -- -D warnings` |
| Workspace testing               | `cargo test --workspace`                                |
| Documentation testing           | `cargo test --workspace --doc`                          |
| Documentation generation        | `cargo doc --workspace --no-deps`                       |

The underlying commands establish the baseline verification requirements independently of their eventual alias names.

Alias definitions shall preserve the intended execution semantics, arguments, and failure behavior of their underlying commands.

Applicable command aliases shall be verified before being adopted as standardized development or continuous integration interfaces.

Additional feature-specific, integration, compatibility, security, and publication verification shall follow subsequently accepted ADRs.

Successful execution of workspace-level build verification shall not independently establish functional completeness or production readiness.

Verification results shall be based on observed execution outcomes rather than intended implementation behavior.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
