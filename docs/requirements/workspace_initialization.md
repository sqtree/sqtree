# Workspace Initialization Requirements

- **Status:** Approved
- **Date:** 2026-12-11
- **Approval Date:** 2026-12-11
- **Requirement Prefix:** `REQ-WS`

## Objective

Establish a minimal, compilable, documented, and verified Rust workspace that satisfies applicable architectural decisions and provides the foundation for subsequent SQTree capability development.

## Scope

Workspace initialization covers structural organization, package configuration, development tooling, dependency governance, documentation, continuous integration, and foundational verification.

The workspace shall contain the following packages:

| Package          | Directory                     | Target  |
| ---------------- | ----------------------------- | ------- |
| `sqtree`         | `crates/sqtree/`              | Library |
| `sqtree-cli`     | `crates/sqtree-cli/`          | Binary  |
| `sqtree-core`    | `crates/sqtree-core/`         | Library |
| `sqtree-query`   | `crates/sqtree-query/`        | Library |
| `sqtree-orm`     | `crates/sqtree-orm/`          | Library |
| `sqtree-migrate` | `crates/sqtree-migrate/`      | Library |
| `sqtree-pgsql`   | `crates/sqtree-engine/pgsql/` | Library |
| `sqtree-mysql`   | `crates/sqtree-engine/mysql/` | Library |

The `sqtree-engine` directory shall remain a grouping directory rather than a workspace package.

## Requirements

### Structural Requirements

| Identifier | Classification | Requirement                                                                                      |
| ---------- | -------------- | ------------------------------------------------------------------------------------------------ |
| REQ-WS-001 | Functional     | MUST establish a virtual Cargo workspace containing exactly eight approved packages.             |
| REQ-WS-002 | Constraint     | MUST preserve approved package identities, directory organization, and crate responsibilities.   |
| REQ-WS-003 | Functional     | MUST provide minimal compilable library and binary entry points without speculative public APIs. |
| REQ-WS-004 | Constraint     | MUST centralize applicable workspace metadata, configuration, and dependency governance.         |

### Configuration and Tooling Requirements

| Identifier | Classification | Requirement                                                                                                                                   |
| ---------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-WS-005 | Constraint     | MUST establish Rust Edition 2024, resolver 3, coordinated version `0.1.0`, approved Rust version metadata, and dual MIT/Apache-2.0 licensing. |
| REQ-WS-006 | Constraint     | MUST establish the exact approved Rust toolchain and required components.                                                                     |
| REQ-WS-007 | Functional     | MUST configure and verify all mandatory Cargo aliases established by ADR 0017.                                                                |
| REQ-WS-008 | Constraint     | MUST establish approved Rustfmt, Clippy, Rustdoc, and workspace lint conventions.                                                             |
| REQ-WS-009 | Functional     | MUST configure and verify the approved `git-cliff` version and changelog generation policy.                                                   |
| REQ-WS-010 | Constraint     | MUST establish a tracked workspace lockfile and appropriate generated-file exclusions.                                                        |

### Dependency and Security Requirements

| Identifier | Classification | Requirement                                                                                                   |
| ---------- | -------------- | ------------------------------------------------------------------------------------------------------------- |
| REQ-WS-011 | Constraint     | MUST preserve approved crate dependency boundaries without introducing unused internal dependencies.          |
| REQ-WS-012 | Constraint     | MUST remain free of external Cargo dependencies during structural initialization.                             |
| REQ-WS-013 | Nonfunctional  | MUST enforce default unsafe-code denial and exclude credentials, secrets, and machine-specific configuration. |
| REQ-WS-014 | Constraint     | MUST prevent package publication during initialization.                                                       |

### Documentation Requirements

| Identifier | Classification | Requirement                                                                                                                     |
| ---------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| REQ-WS-015 | Nonfunctional  | MUST maintain accurate root and crate-level documentation reflecting responsibilities and actual implementation status.         |
| REQ-WS-016 | Functional     | MUST establish contribution documentation, license files, and the centralized changelog.                                        |
| REQ-WS-017 | Functional     | MUST establish the requirements directory, centralized requirements index, and approved workspace initialization specification. |
| REQ-WS-018 | Constraint     | MUST preserve all accepted ADRs and existing relevant documentation.                                                            |

### Verification and Governance Requirements

| Identifier | Classification | Requirement                                                                                                                              |
| ---------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-WS-019 | Nonfunctional  | MUST pass all six baseline quality gates.                                                                                                |
| REQ-WS-020 | Nonfunctional  | MUST verify workspace membership, dependency boundaries, configuration inheritance, and applicable tooling success and failure behavior. |
| REQ-WS-021 | Functional     | MUST implement and verify the initial GitHub Actions baseline workflow.                                                                  |
| REQ-WS-022 | Constraint     | MUST activate applicable verified CI checks as required branch protection checks before workspace integration.                           |
| REQ-WS-023 | Nonfunctional  | MUST provide objective, requirement-traceable verification evidence and documented limitations.                                          |
| REQ-WS-024 | Constraint     | MUST follow ADR 0013 approval gates, protected topic branch development, commit conventions, and explicit integration authorization.     |

## Constraints and Dependencies

- ADRs 0001–0022 shall remain authoritative.
- Repository governance and applicable branch protection shall remain active.
- Exact tool versions, configuration details, and implementation scope shall follow approved implementation planning.
- External development tools and GitHub Actions dependencies shall remain subject to applicable tooling and dependency governance.
- Structural initialization shall not establish unapproved public contracts or compatibility guarantees.
- Requirement approval shall not independently authorize implementation, repository integration, or publication.

## Acceptance Criteria

| Identifier | Requirements   | Acceptance Criterion                                                                                                                       |
| ---------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| AC-01      | REQ-WS-001–004 | Cargo metadata confirms exactly eight approved packages with correct identities, targets, paths, and applicable centralized configuration. |
| AC-02      | REQ-WS-005–006 | Manifest configuration and observed toolchain information match approved metadata, versions, and required components.                      |
| AC-03      | REQ-WS-007–008 | All mandatory Cargo aliases and applicable formatting, lint, and documentation settings are verified.                                      |
| AC-04      | REQ-WS-009     | Git-cliff passes approved controlled history fixture scenarios.                                                                            |
| AC-05      | REQ-WS-010–012 | Lockfile, exclusions, and declared and resolved dependency graphs satisfy approved requirements without external Cargo dependencies.       |
| AC-06      | REQ-WS-013–014 | Unsafe-code restrictions, configuration security, and package publication restrictions are verified.                                       |
| AC-07      | REQ-WS-015–018 | Required documentation, license files, changelog, requirements records, and accepted ADRs exist and accurately reflect project state.      |
| AC-08      | REQ-WS-019–020 | All applicable baseline and foundational tooling verification activities pass.                                                             |
| AC-09      | REQ-WS-021–022 | Initial CI succeeds and applicable mandatory status checks are enforced before integration.                                                |
| AC-10      | REQ-WS-023–024 | Verification evidence is reviewed and accepted, and repository integration is explicitly authorized and confirmed.                         |

Acceptance shall follow ADRs 0013 and 0021.

All acceptance criteria remain pending until supported by observed verification evidence.

## Exclusions

Workspace initialization shall not introduce:

- SQL ASTs, query builders, dialect compilers, or SQL execution.
- Database connectivity, authentication, transactions, or connection pooling.
- ORM functionality, migrations, or `.sqm` parsing.
- Shared public types, traits, errors, or execution contracts.
- Functional CLI commands or orchestration features.
- External Cargo dependencies or speculative feature flags.
- Database test infrastructure or advanced verification frameworks.
- Release tags, crate publication, or automated release workflows.

Capability-specific requirements and architectural decisions shall be established before their corresponding implementations.

## Related ADRs

All accepted ADRs 0001–0022 remain applicable where relevant. Principal references include:

- [ADR 0002 — Workspace Architecture](../adr/0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](../adr/0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](../adr/0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](../adr/0005_project_directory_and_file_organization.md)
- [ADR 0013 — Implementation Flow](../adr/0013_implementation_flow.md)
- [ADR 0014 — Branching Strategy](../adr/0014_branching_strategy.md)
- [ADR 0015 — Commit Conventions](../adr/0015_commit_conventions.md)
- [ADR 0016 — Versioning and Release Strategy](../adr/0016_versioning_and_release_strategy.md)
- [ADR 0017 — Development Tooling Governance](../adr/0017_development_tooling_governance.md)
- [ADR 0018 — Requirements Documentation Conventions](../adr/0018_requirements_documentation_conventions.md)
- [ADR 0019 — Rust Implementation Standards](../adr/0019_rust_implementation_standards.md)
- [ADR 0020 — External Dependency Governance](../adr/0020_external_dependency_governance.md)
- [ADR 0021 — Testing and Verification Strategy](../adr/0021_testing_and_verification_strategy.md)
- [ADR 0022 — Continuous Integration Governance](../adr/0022_continuous_integration_governance.md)
