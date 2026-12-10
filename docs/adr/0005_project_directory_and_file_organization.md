# ADR 0005 — Project Directory and File Organization

- **Status:** Accepted
- **Date:** 2026-12-10
- **Decision Date:** 2026-12-10
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree adopts a modular Cargo workspace architecture consisting of eight specialized crates, as established by ADR 0002.

Individual crate responsibilities and architectural ownership boundaries are established by ADR 0003, while permitted dependency relationships and interoperability boundaries are established by ADR 0004.

As the project evolves, each crate will contain source implementations, module hierarchies, tests, examples, benchmarks, documentation, configuration, and supporting resources.

Without consistent organizational conventions, the repository may accumulate inconsistent directory structures, fragmented implementations, ambiguous resource ownership, unnecessary organizational layers, and poorly discoverable functionality.

An excessively rigid organizational structure may also introduce unnecessary complexity by requiring crates with fundamentally different responsibilities to maintain identical internal layouts.

A standardized but responsibility-oriented organizational convention is therefore required to establish predictable repository, crate, source, testing, resource, and documentation structures while preserving the flexibility required by individual components.

## Decision Drivers

- Architectural integrity.
- Alignment with accepted workspace architecture.
- Alignment with accepted crate responsibilities.
- Preservation of established dependency boundaries.
- Repository consistency.
- Source code discoverability.
- Responsibility-oriented organization.
- Modularity and encapsulation.
- Maintainability.
- Readability.
- Testability.
- Extensibility.
- Idiomatic Rust and Cargo organization.
- Explicit documentation ownership.
- Explicit resource ownership.
- Minimal unnecessary organizational complexity.
- Prevention of premature abstraction.
- Protection of sensitive development resources.
- Long-term project sustainability.

## Considered Alternatives

### Unrestricted Directory and File Organization

Individual crates establish their own directory structures, module conventions, testing organization, and documentation placement without project-wide organizational requirements.

**Advantages:**

- Maximum organizational flexibility.
- Minimal initial governance overhead.
- Individual components may independently adapt their structures.

**Disadvantages:**

- Inconsistent repository organization.
- Reduced source code discoverability.
- Increased contributor onboarding effort.
- Potential duplication of organizational patterns.
- Ambiguous resource ownership.
- Increased risk of architectural drift.

### Uniform and Rigid Directory Organization

All crates follow an identical predefined directory hierarchy, module structure, file granularity, and resource organization regardless of their individual responsibilities.

**Advantages:**

- Highly predictable directory structures.
- Consistent initial repository appearance.
- Simplified structural comparisons between crates.

**Disadvantages:**

- Unnecessary directories and placeholder files.
- Organizational structures may not reflect actual responsibilities.
- Increased risk of premature abstraction.
- Excessive source file fragmentation.
- Reduced flexibility when implementing specialized capabilities.
- Additional maintenance overhead.

### Consistent and Responsibility-Oriented Organization

All crates follow common repository, source, testing, documentation, and resource organization conventions while retaining responsibility-specific internal structures.

Directories and source modules are introduced incrementally according to actual architectural and implementation requirements.

**Advantages:**

- Consistent fundamental organizational conventions.
- Responsibility-oriented internal structures.
- Improved source code discoverability.
- Reduced unnecessary organizational complexity.
- Compatibility with idiomatic Rust and Cargo practices.
- Explicit resource and documentation ownership.
- Support for incremental implementation and architectural evolution.

**Disadvantages:**

- Requires deliberate organizational judgment.
- Internal structures may differ between crates.
- Requires architectural review when significant organizational changes are introduced.
- Requires consistent enforcement of established conventions.

## Decision

SQTree shall adopt consistent and responsibility-oriented directory and file organization throughout the repository.

Repository and crate organization shall follow conventional Rust and Cargo practices where applicable.

Individual crates shall organize their internal implementations according to their established responsibilities rather than being required to maintain identical internal directory hierarchies.

Directories, modules, files, and supporting resources shall be introduced according to actual architectural and implementation requirements.

### Repository Organization

The repository organization established by ADR 0002 shall remain authoritative.

The initial repository-level directory structure shall remain:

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

Repository-level directories shall retain the responsibilities established by ADR 0002.

The repository root shall remain a virtual Cargo workspace and shall not introduce an independent root-level Rust package.

The `crates/sqtree-engine/` directory shall remain an organizational grouping and shall not define an independent Cargo package.

### Repository-Level Files

The following files shall establish the intended repository-level organization:

| File                  | Responsibility                                                                |
| --------------------- | ----------------------------------------------------------------------------- |
| `README.md`           | Product introduction and repository entry point.                              |
| `CONTRIBUTING.md`     | Contribution and development guidelines.                                      |
| `CHANGELOG.md`        | Maintained release history generated through the approved Git Cliff workflow. |
| `LICENSE-MIT`         | MIT license text.                                                             |
| `LICENSE-APACHE`      | Apache License, Version 2.0 text.                                             |
| `.gitignore`          | Repository-level version control exclusions.                                  |
| `Cargo.toml`          | Virtual workspace configuration.                                              |
| `Cargo.lock`          | Resolved workspace dependency information.                                    |
| `rust-analyzer.toml`  | Rust analyzer declarations.                                                   |
| `rust-toolchain.toml` | Rust toolchain and component declarations.                                    |
| `cliff.toml`          | Git Cliff configuration.                                                      |
| `clippy.toml`         | Applicable Clippy-specific configuration.                                     |
| `rustfmt.toml`        | Applicable Rustfmt configuration.                                             |

Repository-level files shall be introduced according to their respective requirements and approved implementation schedules.

Configuration files shall not be introduced solely for structural completeness when they have no meaningful configuration responsibility.

### Configuration Organization

Configuration files shall remain within their conventional locations.

| Location              | Responsibility                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------- |
| `.cargo/config.toml`  | Standardized Cargo aliases and applicable Cargo-specific configuration.                     |
| `.github/`            | GitHub-specific repository configuration and automation.                                    |
| `.github/workflows/`  | Approved GitHub Actions workflows.                                                          |
| `.vscode/`            | Shared Visual Studio Code workspace configuration.                                          |
| `Cargo.toml`          | Workspace membership, metadata, dependency declarations, lint policies, and build profiles. |
| `rust-toolchain.toml` | Rust toolchain declaration and component selection.                                         |
| `cliff.toml`          | Changelog generation configuration.                                                         |
| `clippy.toml`         | Applicable Clippy configuration.                                                            |
| `rustfmt.toml`        | Applicable Rust formatting configuration.                                                   |

Cargo alias definitions and implementation timing shall conform to ADRs 0002 and 0004.

Configuration organization shall not independently authorize configuration values, additional tools, runtime dependencies, or external development dependencies.

Machine-specific configuration, credentials, authentication tokens, and other sensitive information shall not be committed to shared configuration files.

### Library Crate Organization

Library crates shall follow the conventional Cargo library package structure.

The minimum initialized library crate organization shall consist of:

```text
library-crate/
├── src/
│   └── lib.rs
├── Cargo.toml
└── README.md
```

Additional directories may be introduced when required:

```text
library-crate/
├── src/
├── tests/
├── examples/
├── benches/
├── docs/
├── Cargo.toml
└── README.md
```

The structure shall apply to the seven approved library-oriented workspace packages.

Individual library crates shall retain responsibility-specific internal source organization.

### Executable Crate Organization

The `sqtree-cli` package shall follow the conventional Cargo executable package structure.

The minimum initialized executable crate organization shall consist of:

```text
sqtree-cli/
├── src/
│   └── main.rs
├── Cargo.toml
└── README.md
```

Additional source modules, integration tests, examples, benchmarks, and supporting documentation may be introduced according to approved requirements.

An additional library target or executable target shall not be introduced without architectural justification and appropriate approval.

### Mandatory and Conditional Resources

The following requirements shall govern crate-level directory and file creation:

| Resource            | Requirement                                                            |
| ------------------- | ---------------------------------------------------------------------- |
| `Cargo.toml`        | Mandatory upon crate initialization.                                   |
| `README.md`         | Mandatory for each workspace crate.                                    |
| `src/`              | Mandatory upon crate initialization.                                   |
| `src/lib.rs`        | Mandatory for initialized library crates.                              |
| `src/main.rs`       | Mandatory for the initialized CLI crate.                               |
| `tests/`            | Conditional upon integration testing requirements.                     |
| `examples/`         | Conditional upon example requirements.                                 |
| `benches/`          | Conditional upon benchmarking requirements.                            |
| Crate-level `docs/` | Conditional upon additional crate-specific documentation requirements. |
| `build.rs`          | Conditional upon approved build-time requirements.                     |
| `src/bin/`          | Conditional upon approved additional executable targets.               |

Conditional directories shall not be introduced solely to maintain identical crate structures.

Directories and files introduced during repository scaffolding shall not be interpreted as authorization to implement unapproved functionality.

### Rust Module Organization

SQTree shall prefer named module source files over directory-based `mod.rs` source modules.

A source module without child modules shall ordinarily be represented by a descriptively named Rust source file.

A source module containing child modules shall retain its named parent source file and introduce a corresponding directory containing its child modules.

The preferred organizational pattern shall be:

```text
src/
├── lib.rs
├── parent.rs
└── parent/
    ├── first_child.rs
    └── second_child.rs
```

The parent module shall declare its child modules through the normal Rust module declaration mechanism.

For example:

```rust
mod first_child;
mod second_child;
```

Introducing child modules shall not require relocating the existing parent module into a `mod.rs` file.

The following alternative shall not constitute the default source organization convention:

```text
src/
├── lib.rs
└── parent/
    ├── mod.rs
    ├── first_child.rs
    └── second_child.rs
```

The use of `mod.rs` shall remain permissible where justified by actual organizational or tooling requirements.

Shared integration-test support modules may use directory-based `mod.rs` organization to prevent unintended Cargo integration-test target discovery.

Other significant exceptions shall require appropriate architectural justification.

### Source File Granularity

Source files shall be organized according to cohesive responsibilities.

A source file may contain multiple closely related declarations and implementations when they collectively establish a coherent responsibility.

A source file may contain:

- Related structs, enums, and traits.
- Associated implementations.
- Closely related constants and type aliases.
- Responsibility-specific helper functions.
- Applicable unit tests.
- Other declarations directly associated with its purpose.

SQTree shall not enforce a universal one-declaration-per-file convention.

Unrelated responsibilities shall not be combined solely to reduce the number of source files.

Source modules may be divided into child modules when justified by complexity, readability, maintainability, or responsibility separation.

Arbitrary numerical limits on file length, declaration count, or directory depth shall not independently determine source organization.

Source file boundaries shall remain proportionate to the complexity and cohesion of their responsibilities.

### Utility and Supporting Modules

Private supporting implementations shall remain close to the responsibilities they support.

Shared supporting implementations shall be assigned to an appropriate owning module or crate based on demonstrated requirements.

Generic organizational categories such as `utils`, `helpers`, `common`, and `misc` shall not be introduced solely to accommodate functionality without an established responsibility owner.

Shared functionality shall not automatically be transferred to SQTree Core merely because multiple modules or crates consume it.

Supporting module organization shall preserve the responsibility boundaries established by ADR 0003 and dependency boundaries established by ADR 0004.

### Crate Entry Points

Library crate entry points shall reside in `src/lib.rs`.

Library entry points shall primarily establish crate-level documentation, module declarations, applicable crate-level attributes, selective public re-exports, and genuinely crate-level functionality.

Substantial specialized implementation logic shall reside within its appropriate responsibility-oriented modules.

The CLI executable entry point shall reside in `src/main.rs`.

The executable entry point shall primarily coordinate executable initialization, command dispatch, top-level error handling, and process termination.

Detailed CLI functionality shall remain within appropriate responsibility-oriented modules.

Entry points shall not become miscellaneous containers for unrelated implementations.

### Module Visibility

Source modules and declarations shall remain private by default.

Public visibility shall be introduced intentionally according to approved public API and interoperability requirements.

Restricted visibility mechanisms, including `pub(crate)` and `pub(super)`, shall be used where appropriate to the required access boundary.

The physical existence of a source file or directory shall not independently establish public visibility.

Public interfaces shall not expose unnecessary internal implementation details.

Directory hierarchies shall not be introduced solely to reproduce visibility boundaries already supported by the Rust language.

Detailed public API exposure, re-export, and visibility conventions shall be established through subsequent architectural decisions.

### Unit Test Organization

Unit tests shall remain associated with the source implementations and architectural responsibilities they verify.

Small and focused unit test suites may reside inline within their respective implementation modules.

Inline unit tests shall use an appropriately conditionally compiled test module.

For example:

```rust
#[cfg(test)]
mod tests {
    // Unit tests
}
```

Substantial unit test suites should reside in dedicated adjacent child test modules.

The preferred organization for an adjacent unit test module shall be:

```text
src/
├── component.rs
└── component/
    └── tests.rs
```

The corresponding implementation module shall declare the adjacent test module:

```rust
#[cfg(test)]
mod tests;
```

More extensive unit test suites may introduce additional child test modules where justified.

The decision to separate inline tests into dedicated source files shall be based on readability, cohesion, complexity, and maintainability rather than an arbitrary numerical threshold.

A centralized crate-level unit test directory shall not constitute the default unit test organization.

Unit test function naming and detailed testing conventions shall be established through subsequent ADRs.

### Integration Test Organization

Integration tests shall ordinarily reside within the `tests/` directory of the crate whose public capabilities they verify.

Integration tests shall interact with the relevant approved public interfaces.

Crate-level integration tests shall not require unnecessary exposure of private implementation details.

Integration test ownership shall follow established crate responsibilities.

| Verification Concern                  | Responsible Location                |
| ------------------------------------- | ----------------------------------- |
| Shared foundational contracts         | `crates/sqtree-core/tests/`         |
| Structured SQL construction           | `crates/sqtree-query/tests/`        |
| PostgreSQL connectivity and execution | `crates/sqtree-engine/pgsql/tests/` |
| MySQL connectivity and execution      | `crates/sqtree-engine/mysql/tests/` |
| Entity mapping and persistence        | `crates/sqtree-orm/tests/`          |
| Migration language and lifecycle      | `crates/sqtree-migrate/tests/`      |
| Integrated ecosystem composition      | `crates/sqtree/tests/`              |
| Command-line behavior                 | `crates/sqtree-cli/tests/`          |

Cross-component integration verification may reside within the public orchestrator where appropriate to its integration responsibilities.

The repository root shall not introduce a conventional Cargo integration-test directory that assumes the existence of a root-level package.

Integration-test dependencies shall conform to ADR 0004.

Additional workspace testing crates shall not be introduced without architectural justification and explicit approval.

### Integration Test Support

Shared integration-test support implementations shall remain local to the relevant test suite.

The preferred organization shall be:

```text
tests/
├── first_integration.rs
├── second_integration.rs
└── support/
    └── mod.rs
```

Additional support modules may be introduced within the supporting directory when required.

Integration-test support files shall be organized to avoid unintended discovery as independent integration-test targets.

The use of `tests/support/mod.rs` shall constitute an approved exception to the preferred named module source file convention.

Test support functionality shall not be transferred into production source modules solely to simplify test access.

Shared test support shall not bypass accepted dependency or responsibility boundaries.

### Test Fixture Organization

File-based test fixtures shall ordinarily reside within the `tests/fixtures/` directory of the responsible crate where applicable.

Test fixtures may include:

- Structured input representations.
- Expected SQL compilation output.
- Valid and invalid input samples.
- Database schema resources.
- Migration definitions.
- Regression resources.
- Other maintained verification inputs and expected outputs.

Fixture subdirectories shall reflect actual verification requirements.

For example:

```text
tests/
└── fixtures/
    ├── valid/
    ├── invalid/
    └── expected/
```

The example fixture categories shall not constitute mandatory directories for every test suite.

Fixtures shall remain discoverable, maintainable, and associated with the behavior they verify.

Test fixtures shall not contain real credentials, authentication secrets, private keys, or unnecessary sensitive information.

### Dialect-Specific Resource Organization

Database-specific test fixtures shall maintain explicit dialect separation.

PostgreSQL and MySQL fixtures shall be distinguishable through their respective organizational locations and applicable resource representations.

An illustrative organization shall be:

```text
tests/
└── fixtures/
    ├── pgsql/
    │   ├── valid/
    │   ├── invalid/
    │   └── expected/
    └── mysql/
        ├── valid/
        ├── invalid/
        └── expected/
```

The exact fixture categories shall depend on actual verification requirements.

Identical SQL text shall not eliminate the dialect association of compiled statement fixtures.

Dialect-independent source fixtures may be shared when their representation and semantics explicitly permit such reuse.

Dialect-specific resource organization shall preserve the strict dialect isolation requirements established by ADR 0004.

### SQTree Migration Resource Organization

Dedicated SQTree migration files shall use the approved `.sqm` file extension.

Internal migration language examples and test fixtures shall primarily reside within SQTree Migrate.

Migration language implementations shall reside within `crates/sqtree-migrate/src/`.

Migration-specific integration tests and file-based fixtures shall reside within their appropriate crate-level test directories.

Illustrative migration examples shall reside within `crates/sqtree-migrate/examples/migrations/` where applicable.

The following structure illustrates the intended resource organization:

```text
sqtree-migrate/
├── src/
├── examples/
│   └── migrations/
│       ├── pgsql/
│       └── mysql/
├── tests/
│   └── fixtures/
│       └── migrations/
│           ├── pgsql/
│           │   ├── valid/
│           │   └── invalid/
│           └── mysql/
│               ├── valid/
│               └── invalid/
├── Cargo.toml
└── README.md
```

Migration resources used exclusively for approved cross-component integration scenarios may reside within their corresponding integration test or example locations.

A repository-level application migration directory shall not be introduced solely to contain internal SQTree migration examples or fixtures.

Migration grammar, syntax, file naming conventions beyond the approved extension, migration numbering, consumer application directory organization, and migration execution semantics shall remain subject to subsequent architectural decisions.

### Example Organization

Examples shall reside within the `examples/` directory of the responsible crate.

Specialized crate examples shall demonstrate approved public capabilities without requiring unrelated ecosystem components.

Examples involving integrated SQTree capabilities may reside within the public orchestrator where appropriate.

Examples shall use approved public interfaces and shall not depend on undocumented private implementation details.

Examples shall accurately reflect implemented behavior and supported capabilities.

Example dependencies shall conform to ADR 0004.

### Benchmark Organization

Benchmarks shall reside within the `benches/` directory of the crate responsible for the measured capability.

Cross-component benchmarks may reside within the public orchestrator where appropriate.

Benchmark organization shall reflect explicitly defined performance measurement objectives.

Benchmark frameworks, external dependencies, harness configurations, performance metrics, and benchmarking methodologies shall require appropriate evaluation and approval before introduction.

This organizational convention shall not independently authorize benchmarking dependencies or tooling.

### Documentation Organization

SQTree shall maintain three primary documentation scopes:

1. Repository-level documentation.
2. Project-level documentation.
3. Crate-level documentation.

#### Repository-Level Documentation

Repository-level documentation shall establish the primary project introduction, contribution guidance, release history, and licensing information.

Applicable repository documentation shall include:

- `README.md`.
- `CONTRIBUTING.md`.
- `CHANGELOG.md`.
- Repository license files.

#### Project-Level Documentation

Project-level documentation shall reside within the repository's `docs/` directory.

Architecture Decision Records shall remain centralized within `docs/adr/` according to ADR 0001.

Additional documentation directories may be introduced when justified by actual documentation requirements.

Potential organizational destinations include:

| Directory              | Intended Responsibility                                      |
| ---------------------- | ------------------------------------------------------------ |
| `docs/architecture/`   | Architectural descriptions and diagrams.                     |
| `docs/specifications/` | Technical specifications and formal language specifications. |
| `docs/guides/`         | Consumer-facing guides and usage documentation.              |
| `docs/development/`    | Developer workflows and technical contribution guidance.     |

These additional directories shall remain conditional until their respective documentation requirements are established.

Architecture descriptions and technical specifications shall remain consistent with accepted ADRs.

Supporting documentation shall not silently introduce architectural requirements that contradict or bypass accepted decisions.

#### Crate-Level Documentation

Each workspace crate shall maintain a `README.md` describing its purpose and applicable usage.

Rustdoc shall document approved crate-level, module-level, and public implementation contracts.

Additional crate-specific documentation may reside within a crate-local `docs/` directory when justified.

Documentation shall remain associated with the component or architectural concern it describes.

Detailed Rustdoc conventions and documentation writing standards shall be established through subsequent ADRs.

### Generated Artifact Organization

Generated build, documentation, benchmarking, and temporary verification artifacts shall remain separate from maintained source implementations.

Generated artifacts shall ordinarily reside within Cargo-managed output directories or appropriate temporary locations.

Generated artifacts shall not be committed solely because they are produced during development or verification.

Intentionally maintained generated resources may be committed when they serve an approved repository responsibility.

Such resources may include:

- The workspace `Cargo.lock`.
- The maintained `CHANGELOG.md`.
- Approved expected-output test fixtures.
- Other explicitly approved maintained resources.

Generated source implementations and code generation workflows shall require appropriate architectural evaluation before introduction.

### Version Control Organization

Version control shall retain maintained project resources required for development, documentation, verification, and reproducibility.

Tracked resources shall include, where applicable:

- Rust source implementations.
- Workspace and crate manifests.
- The root workspace lockfile.
- Architectural documentation.
- Shared development configurations.
- Maintained examples and benchmarks.
- Approved test fixtures.
- Dedicated `.sqm` migration resources.
- Maintained release documentation.
- Repository license files.

The following resources shall ordinarily remain excluded:

- Cargo build output.
- Generated Rustdoc output.
- Generated benchmark output.
- Temporary test resources.
- Local environment files containing sensitive information.
- Developer-specific machine configuration.
- Operating system-generated temporary files.

Database credentials, authentication tokens, private keys, and other sensitive information shall not be committed to the repository.

Repository-wide exclusions shall be maintained through the approved `.gitignore` configuration.

Detailed exclusion patterns and development environment policies shall be established according to actual project requirements.

### Temporary Scaffolding Resources

Temporary placeholder files introduced during repository scaffolding shall not become permanent organizational requirements.

A `.gitkeep` file may be retained temporarily when necessary to preserve an otherwise empty directory within version control.

Temporary placeholders shall be removed when their directories contain appropriate tracked resources and their preservation purpose no longer exists.

Empty source modules and speculative directory hierarchies shall not be introduced solely to represent anticipated future capabilities.

### Organizational Evolution

Internal module and directory structures shall evolve according to actual architectural and implementation requirements.

Significant organizational changes affecting responsibility ownership, public contracts, dependency boundaries, or accepted organizational conventions shall require appropriate architectural review.

Routine file and module organization changes that conform to accepted conventions shall not independently require a new ADR.

Organizational changes shall preserve established architectural responsibilities and dependency restrictions.

Accepted organizational conventions shall not be silently bypassed, reinterpreted, or replaced.

## Rationale

A consistent and responsibility-oriented organizational convention provides a predictable repository structure without requiring specialized crates to maintain identical internal hierarchies.

Conventional Cargo package organization reduces unnecessary tooling configuration and aligns repository structure with established Rust development practices.

Named parent module source files improve source discoverability and allow modules to introduce child implementations without relocating their existing parent source files.

Responsibility-oriented file granularity balances cohesion, readability, and maintainability without creating unnecessary source file fragmentation.

Focused crate entry points and private-by-default visibility preserve encapsulation and establish deliberate public architectural boundaries.

Keeping unit tests associated with their implementations supports discoverability and verification of implementation-specific behavior.

Crate-level integration testing preserves verification ownership while allowing appropriate cross-component integration testing within the public orchestrator.

Explicit fixture ownership and dialect-specific resource separation reinforce the established SQL dialect isolation requirements.

Maintaining dedicated migration resources within SQTree Migrate preserves migration language ownership without introducing unrelated repository-level application infrastructure.

Separating repository, project, and crate documentation improves discoverability and reduces ambiguity concerning documentation responsibilities.

Explicit generated artifact and version control policies reduce repository noise and protect sensitive development information.

Incremental directory creation prevents speculative organizational complexity and supports the project's capability-based implementation approach.

The selected convention balances consistency, flexibility, architectural integrity, and long-term maintainability.

## Consequences

### Positive Consequences

- Repository organization remains predictable.
- Crates follow consistent fundamental organizational conventions.
- Internal source structures reflect actual crate responsibilities.
- Source implementations remain discoverable.
- Modules can evolve incrementally.
- Unnecessary source file fragmentation is reduced.
- Public visibility remains intentional.
- Unit tests remain associated with their implementations.
- Integration tests retain explicit responsibility ownership.
- Test support remains isolated from unrelated production functionality.
- Dialect-specific fixtures remain distinguishable.
- Dedicated migration resources remain appropriately organized.
- Documentation ownership becomes clearer.
- Generated artifacts remain separate from maintained source resources.
- Unnecessary placeholder files and directories are minimized.
- Sensitive development resources receive explicit protection.

### Negative Consequences

- Responsibility-oriented organization requires deliberate engineering judgment.
- Internal directory structures may differ between workspace crates.
- Source organization may require refinement as individual capabilities evolve.
- Adjacent unit test modules introduce additional files and directories for substantial test suites.
- Dialect-specific fixture separation may require maintaining similar resources independently.
- Documentation placement and generated artifact policies require consistent maintenance.
- Significant organizational exceptions require architectural evaluation.

### Risks and Limitations

Responsibility-oriented source organization may become inconsistent if module and file boundaries are not reviewed carefully.

Generic supporting modules may accumulate unrelated responsibilities if ownership requirements are not consistently enforced.

Named module organization may become unnecessarily complex if child directories are introduced before their requirements are established.

Public visibility may expand unintentionally if encapsulation requirements are not maintained.

Integration testing may introduce unauthorized dependency relationships if development dependency governance is not followed.

Dialect-specific fixture separation may become inconsistent if explicit dialect associations are not preserved.

Documentation may become fragmented or contradictory if its ownership boundaries are not consistently maintained.

Generated artifact exclusion policies may be insufficient if sensitive resources are not appropriately identified and reviewed.

This ADR establishes organizational conventions rather than the concrete internal architecture of each workspace crate.

### Trade-offs

SQTree accepts the need for deliberate organizational judgment in exchange for flexible, cohesive, and maintainable internal structures.

Consistency shall take precedence over arbitrary organizational variation, while actual responsibility requirements shall take precedence over unnecessary structural uniformity.

Source code cohesion shall take precedence over rigid declaration-count or file-length restrictions.

Incremental directory creation shall take precedence over speculative organizational completeness.

Explicit dialect separation shall take precedence over deduplication of compiled dialect-specific resources where such deduplication would compromise their identity.

## Implementation Considerations

The organizational conventions established by this ADR shall govern subsequent workspace initialization and incremental capability implementation.

The existing repository scaffold shall be maintained and extended according to approved requirements.

Workspace initialization shall introduce the mandatory crate manifests and appropriate Rust entry points when authorized.

Conditional directories, source modules, test resources, examples, benchmarks, and supporting documentation shall be introduced incrementally.

Internal module hierarchies shall follow capability-specific architecture decisions rather than speculative implementation structures.

The following concerns shall receive further architectural evaluation before their respective implementation activities:

- General file and directory naming conventions.
- Rust identifier naming conventions.
- Test function naming conventions.
- Rustdoc and documentation writing conventions.
- Concrete crate module hierarchies.
- Public API exposure and re-export policies.
- Detailed testing and verification architecture.
- Migration language grammar and file naming conventions.
- Consumer application migration directory organization.
- Benchmarking methodologies and tooling.
- Generated source and code generation policies.
- Development environment and configuration policies.
- Continuous integration organization and enforcement.

Cargo alias configuration shall follow the implementation deadlines established by ADR 0004.

Acceptance of this ADR shall not independently authorize workspace initialization, concrete module implementation, additional crates, external dependencies, or development tooling configuration values.

## Verification

Compliance with the organizational conventions shall be evaluated through repository inspection, source code review, manifest inspection, resource inspection, documentation review, and applicable architectural verification.

### Repository Verification

- The repository retains the approved workspace directory organization.
- All eight approved packages reside within their established locations.
- The database driver grouping directory does not define an additional package.
- The repository root remains a virtual Cargo workspace.
- Repository-level configuration and documentation files occupy their approved locations.
- Conditional directories are introduced according to actual requirements.
- Unnecessary permanent placeholder resources are not retained.

### Crate Structure Verification

- Initialized library crates contain their required manifests, README files, and library entry points.
- The initialized CLI crate contains its required manifest, README file, and executable entry point.
- Internal directory organization reflects individual crate responsibilities.
- Additional package targets and build scripts have appropriate architectural authorization.
- Conditional crate resources serve established requirements.

### Source Organization Verification

- Named parent module files constitute the preferred source module organization.
- Exceptions to the preferred module organization have appropriate justification.
- Source files maintain cohesive responsibilities.
- Unrelated implementations are not unnecessarily combined.
- Generic supporting modules have justified ownership.
- Source modules and directories are introduced according to actual implementation requirements.
- Crate entry points remain focused on their established responsibilities.
- Public visibility is introduced intentionally.

### Testing Organization Verification

- Unit tests remain associated with their responsible implementations.
- Substantial unit test suites use appropriate adjacent test organization.
- Integration tests reside within responsible crate-level test directories.
- Cross-component integration tests preserve approved architectural boundaries.
- Shared integration-test support remains appropriately isolated.
- Test support files do not introduce unintended integration-test targets.
- Test dependencies conform to ADR 0004.

### Fixture and Migration Resource Verification

- Test fixtures remain associated with their responsible verification suites.
- PostgreSQL and MySQL fixtures retain explicit dialect associations.
- Dialect-independent fixture reuse does not compromise dialect identity.
- Dedicated migration files use the `.sqm` extension.
- Internal migration examples and fixtures occupy appropriate resource locations.
- Migration resources do not introduce unauthorized repository-level application infrastructure.
- Test resources do not expose sensitive information.

### Example and Benchmark Verification

- Examples remain associated with their responsible crates or approved integrated use cases.
- Examples use approved public interfaces.
- Examples accurately represent supported behavior.
- Benchmarks remain associated with their measured capabilities.
- Benchmarking dependencies and configurations have appropriate approval.

### Documentation Verification

- Repository-level documentation occupies its intended locations.
- Architecture Decision Records remain centralized within `docs/adr/`.
- Project-level documentation directories serve justified requirements.
- Crate-level documentation remains associated with its owning component.
- Supporting documentation remains consistent with accepted architectural decisions.
- Documentation does not misrepresent proposed functionality as implemented behavior.

### Configuration and Artifact Verification

- Cargo aliases and configuration remain within their established organizational boundaries.
- Required Cargo aliases follow their approved implementation deadlines.
- Shared development configuration does not contain sensitive or machine-specific information.
- Generated build, documentation, benchmark, and temporary artifacts remain appropriately excluded.
- Intentionally maintained generated resources have justified repository responsibilities.
- Repository credentials, tokens, and private keys are not committed.
- Temporary scaffolding placeholders are removed when no longer necessary.

### Architectural Compliance

Organizational compliance shall preserve the workspace architecture, crate responsibilities, and dependency boundaries established by ADRs 0002, 0003, and 0004.

Verification shall be based on observed repository and implementation evidence.

Applicable verification requirements shall be evaluated during their corresponding authorized implementation stages.

Successful organizational verification shall not independently establish functional correctness, security, or production readiness.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
