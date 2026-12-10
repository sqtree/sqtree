# ADR 0006 — File Naming Conventions

- **Status:** Accepted
- **Date:** 2026-12-10
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree adopts a modular Cargo workspace architecture consisting of eight specialized crates, as established by ADR 0002.

Individual crate responsibilities and dependency boundaries are established by ADRs 0003 and 0004.

Repository, crate, source module, testing, documentation, and resource organization conventions are established by ADR 0005.

As the project evolves, a consistent naming convention is required to ensure that files and directories remain descriptive, discoverable, maintainable, and compatible with established Rust and Cargo conventions.

Without explicit naming conventions, the repository may accumulate inconsistent naming styles, unnecessary abbreviations, redundant qualifiers, ambiguous filenames, and filesystem portability issues.

An excessively rigid naming convention may also conflict with established tooling requirements or prevent filenames from accurately communicating their respective responsibilities.

A descriptive, contextual, and responsibility-oriented naming convention is therefore required to establish predictable file and directory names throughout the SQTree repository.

## Decision Drivers

- Architectural integrity.
- Alignment with accepted organizational conventions.
- Consistency.
- Discoverability.
- Readability.
- Predictability.
- Responsibility-oriented naming.
- Context awareness.
- Idiomatic Rust conventions.
- Cargo and development tooling compatibility.
- Filesystem portability.
- Maintainability.
- Extensibility.
- Explicit resource identification.
- Preservation of SQL dialect identity.
- Prevention of unnecessary naming redundancy.
- Preservation of public compatibility.
- Long-term project sustainability.

## Considered Alternatives

### Unrestricted File Naming

Individual contributors and crates establish file and directory names according to their respective preferences without project-wide naming requirements.

**Advantages:**

- Maximum naming flexibility.
- Minimal initial governance requirements.
- Individual components may independently establish naming patterns.

**Disadvantages:**

- Inconsistent naming conventions.
- Reduced repository discoverability.
- Increased contributor onboarding effort.
- Potential ambiguity in resource identification.
- Greater risk of unnecessary abbreviations and redundancy.
- Potential filesystem portability issues.
- Increased risk of architectural drift.

### Strictly Uniform File Naming

All files and directories follow a single naming style without exceptions for established ecosystem conventions, tooling requirements, or resource-specific semantics.

**Advantages:**

- Highly predictable naming patterns.
- Simplified mechanical naming verification.
- Consistent repository appearance.

**Disadvantages:**

- Potential incompatibility with Rust, Cargo, and development tooling.
- Unnecessary renaming of conventional repository resources.
- Reduced flexibility for specialized resource identification.
- Potential conflicts with established architectural decisions.
- Naming rules may take precedence over meaningful responsibilities.

### Descriptive and Contextual File Naming

Ordinary files and directories follow a consistent default naming convention while preserving established ecosystem requirements and explicitly justified exceptions.

Names communicate cohesive responsibilities and account for information already established by their surrounding organizational context.

**Advantages:**

- Consistent naming throughout the repository.
- Improved readability and discoverability.
- Compatibility with established Rust and Cargo conventions.
- Reduced unnecessary naming redundancy.
- Explicit identification of specialized resources.
- Improved filesystem portability.
- Flexibility for justified naming exceptions.
- Alignment with responsibility-oriented source organization.

**Disadvantages:**

- Requires deliberate naming judgment.
- Some naming requirements cannot be verified exclusively through automated checks.
- Exceptions require appropriate evaluation.
- Contributors must understand the surrounding architectural context.

## Decision

SQTree shall adopt descriptive, contextual, and responsibility-oriented file and directory naming conventions.

Ordinary files and directories shall use `snake_case` as their default naming style.

Established ecosystem conventions, tooling requirements, and previously accepted architectural naming decisions shall take precedence where applicable.

Names shall communicate the purpose, responsibility, or represented content of their associated resources without introducing unnecessary ambiguity or redundancy.

### General Naming Convention

Ordinary file and directory names shall use lowercase English words separated by single underscores where multiple words are required.

For example:

| Resource                       | Preferred Name         |
| ------------------------------ | ---------------------- |
| Connection pool implementation | `connection_pool.rs`   |
| Statement construction         | `statement_builder.rs` |
| Query validation               | `query_validation.rs`  |
| Parameter binding              | `parameter_binding.rs` |
| Result mapping                 | `result_mapping.rs`    |
| Migration history              | `migration_history.rs` |
| Transaction implementation     | `transaction.rs`       |

Ordinary names shall avoid:

- Unnecessary uppercase characters.
- Camel-case naming.
- Pascal-case naming.
- Hyphen-separated words where no established exception applies.
- Whitespace.
- Repeated separators.
- Unnecessary leading or trailing underscores.
- Unnecessary special characters.
- Ambiguous or misleading terminology.

Numbers may be included when they communicate meaningful technical, architectural, or organizational information.

File extensions shall accurately represent their associated resource formats.

### Responsibility-Oriented Naming

Source files and directories shall be named according to their cohesive architectural or implementation responsibilities.

Names shall describe what a resource represents or accomplishes rather than unnecessarily identifying the Rust declaration categories it contains.

The following naming patterns shall be preferred:

| Preferred        | Discouraged              |
| ---------------- | ------------------------ |
| `connection.rs`  | `connection_struct.rs`   |
| `transaction.rs` | `transaction_trait.rs`   |
| `parameter.rs`   | `parameter_enum.rs`      |
| `statement.rs`   | `statement_impl.rs`      |
| `migration.rs`   | `migration_functions.rs` |

Declaration-category qualifiers may be used where they communicate a genuine and necessary responsibility distinction.

A source file shall not be required to correspond to a single struct, enum, trait, function, or implementation block.

File naming shall remain consistent with the cohesive source file granularity established by ADR 0005.

### Context-Aware Naming

File and directory names shall account for information already established by their surrounding organizational context.

Crate names, parent module names, database dialect identifiers, and other architectural qualifiers shall not be unnecessarily repeated.

For example:

```text
sqtree-query/
└── src/
    ├── ast.rs
    ├── dialect.rs
    ├── expression.rs
    └── statement.rs
```

The surrounding crate context eliminates the ordinary need for prefixes such as `sqtree_query_`.

Similarly:

```text
pgsql/
└── src/
    ├── authentication.rs
    ├── connection.rs
    └── protocol.rs
```

The surrounding database driver directory eliminates the ordinary need for a `pgsql_` prefix.

Meaningful qualifiers shall remain permissible when they distinguish responsibilities or resources that would otherwise be ambiguous.

Context-aware naming shall not eliminate information necessary for explicit dialect identification, resource discovery, public compatibility, or correct execution.

### Ambiguous and Generic Names

File and directory names shall communicate meaningful responsibilities.

Generic or ambiguous names shall not be introduced solely because an appropriate responsibility boundary has not been established.

Names such as the following shall be discouraged without appropriate justification:

- `utils`.
- `helpers`.
- `common`.
- `misc`.
- `data`.
- `manager`.
- `handler`.
- `temp`.

Terms such as `manager`, `handler`, `builder`, and `registry` may be used when they accurately describe established architectural responsibilities.

Generic naming shall not be used to conceal unrelated functionality or bypass responsibility ownership requirements.

### Singular and Plural Naming

Singular nouns shall ordinarily be preferred for files and modules representing cohesive architectural concepts, abstractions, or capabilities.

For example:

| Concept        | Preferred Name   |
| -------------- | ---------------- |
| Connection     | `connection.rs`  |
| Statement      | `statement.rs`   |
| Expression     | `expression.rs`  |
| Parameter      | `parameter.rs`   |
| Transaction    | `transaction.rs` |
| Migration      | `migration.rs`   |
| Error handling | `error.rs`       |

Plural names shall remain appropriate for genuine collections of resources.

Examples include:

- `crates/`.
- `tests/`.
- `examples/`.
- `benches/`.
- `fixtures/`.
- `migrations/`.
- `specifications/`.
- `guides/`.

Singular and plural naming shall reflect the meaning of the represented responsibility rather than constitute an inflexible grammatical requirement.

Established ecosystem conventions shall remain authoritative where applicable.

### Abbreviations and Technical Terminology

Established technical abbreviations and domain-specific terminology may be used when they remain widely recognizable and accurately communicate the represented responsibility.

Permitted examples include:

| Abbreviation | Meaning                                   |
| ------------ | ----------------------------------------- |
| `sql`        | Structured Query Language.                |
| `ast`        | Abstract Syntax Tree.                     |
| `dml`        | Data Manipulation Language.               |
| `ddl`        | Data Definition Language.                 |
| `dcl`        | Data Control Language.                    |
| `tcl`        | Transaction Control Language.             |
| `orm`        | Object-Relational Mapping.                |
| `cli`        | Command-Line Interface.                   |
| `tls`        | Transport Layer Security.                 |
| `rls`        | Row-Level Security.                       |
| `pgsql`      | Established SQTree PostgreSQL identifier. |
| `mysql`      | Established SQTree MySQL identifier.      |
| `uuid`       | Universally Unique Identifier.            |
| `json`       | JavaScript Object Notation.               |
| `utf8`       | UTF-8 character encoding.                 |

These examples shall not constitute an exhaustive abbreviation allowlist or an approved source module inventory.

Unnecessary shorthand shall be discouraged when a descriptive term provides greater clarity.

| Preferred        | Discouraged |
| ---------------- | ----------- |
| `connection`     | `conn`      |
| `configuration`  | `cfg`       |
| `statement`      | `stmt`      |
| `transaction`    | `txn`       |
| `parameter`      | `param`     |
| `authentication` | `authn`     |
| `authorization`  | `authz`     |
| `migration`      | `mig`       |
| `validation`     | `val`       |
| `response`       | `resp`      |

Established tooling filenames, external interface requirements, and justified technical terminology may require exceptions.

Equivalent internal database-specific resource names shall consistently use the established SQTree identifiers `pgsql` and `mysql` where applicable.

Formal database product names shall remain appropriate in documentation and externally defined interfaces.

### Rust Source File Naming

Rust source files shall ordinarily use descriptive `snake_case` filenames with the `.rs` extension.

The source module naming convention shall remain consistent with the named parent module organization established by ADR 0005.

A named parent module file and its corresponding child module directory shall share the same base name.

For example:

```text
src/
├── lib.rs
├── connection_pool.rs
└── connection_pool/
    ├── acquisition.rs
    ├── lifecycle.rs
    └── recycling.rs
```

Child source files shall communicate their responsibilities within their immediate module context.

Additional parent module prefixes shall not be introduced when the module hierarchy already communicates the relevant context.

The use of directory-based `mod.rs` organization shall remain subject to the exceptions established by ADR 0005.

Custom source file paths and nonstandard module naming arrangements shall require appropriate justification.

### Conventional Rust Source Filenames

The following filenames shall retain their established organizational and tooling purposes:

| Filename   | Purpose                                                        |
| ---------- | -------------------------------------------------------------- |
| `lib.rs`   | Library crate entry point.                                     |
| `main.rs`  | Executable entry point.                                        |
| `mod.rs`   | Directory-based module source file where justified.            |
| `build.rs` | Cargo build script where approved.                             |
| `tests.rs` | Conventional adjacent unit test module filename within SQTree. |

These filenames shall be interpreted according to their applicable directory and module contexts.

Conventional filenames shall not be repurposed in ways that cause misleading organization, unintended target discovery, or conflicts with established tooling behavior.

### Cargo Package and Directory Naming

The Cargo package names and package directory locations established by ADR 0002 shall remain authoritative.

| Cargo Package    | Directory                     |
| ---------------- | ----------------------------- |
| `sqtree`         | `crates/sqtree/`              |
| `sqtree-cli`     | `crates/sqtree-cli/`          |
| `sqtree-core`    | `crates/sqtree-core/`         |
| `sqtree-query`   | `crates/sqtree-query/`        |
| `sqtree-orm`     | `crates/sqtree-orm/`          |
| `sqtree-migrate` | `crates/sqtree-migrate/`      |
| `sqtree-pgsql`   | `crates/sqtree-engine/pgsql/` |
| `sqtree-mysql`   | `crates/sqtree-engine/mysql/` |

Hyphenated Cargo package names and established package directory names shall constitute explicit exceptions to the default `snake_case` convention.

The `crates/sqtree-engine/` grouping directory shall retain its established name and organizational purpose.

Future SQTree package names should ordinarily follow the `sqtree-<capability>` naming pattern, subject to architectural justification and explicit approval.

This naming convention shall not independently authorize additional workspace packages.

### Cargo Package Names and Rust Crate Identifiers

Cargo package names shall remain distinguishable from their corresponding Rust crate identifiers.

Conventional Rust crate identifiers for hyphenated library package names shall use underscore-separated forms.

For example:

| Cargo Package    | Conventional Rust Crate Identifier |
| ---------------- | ---------------------------------- |
| `sqtree-core`    | `sqtree_core`                      |
| `sqtree-query`   | `sqtree_query`                     |
| `sqtree-pgsql`   | `sqtree_pgsql`                     |
| `sqtree-mysql`   | `sqtree_mysql`                     |
| `sqtree-orm`     | `sqtree_orm`                       |
| `sqtree-migrate` | `sqtree_migrate`                   |

Custom library target names and dependency aliases shall require appropriate justification.

Package renaming and dependency aliasing shall not bypass the dependency restrictions established by ADR 0004.

### Unit Test File Naming

Unit test organization shall conform to ADR 0005.

Small unit test suites may remain inline within their associated implementation modules.

Substantial adjacent unit test suites shall ordinarily use the filename `tests.rs`.

For example:

```text
src/
├── connection.rs
├── connection/
│   └── tests.rs
├── transaction.rs
└── transaction/
    └── tests.rs
```

Adjacent unit test filenames shall not unnecessarily repeat the name of their owning implementation module.

The following patterns shall be discouraged:

| Preferred              | Discouraged                             |
| ---------------------- | --------------------------------------- |
| `connection/tests.rs`  | `connection/connection_tests.rs`        |
| `transaction/tests.rs` | `transaction/transaction_unit_tests.rs` |
| `statement/tests.rs`   | `statement/statement_tests.rs`          |

Substantial unit test hierarchies may introduce additional responsibility-oriented child test modules.

For example:

```text
src/
├── statement.rs
└── statement/
    ├── tests.rs
    └── tests/
        ├── compilation.rs
        ├── construction.rs
        └── validation.rs
```

Test function naming conventions shall be established through subsequent architectural decisions.

### Integration Test File Naming

Integration test files shall use descriptive, behavior-oriented `snake_case` filenames.

Names shall communicate the capability, behavior, or architectural guarantee being verified.

Examples include:

- `connection_lifecycle.rs`.
- `statement_execution.rs`.
- `transaction_isolation.rs`.
- `parameter_binding.rs`.
- `error_propagation.rs`.
- `dialect_isolation.rs`.
- `migration_rollback.rs`.

Mandatory `_test` or `_tests` suffixes shall not constitute the default integration test naming convention.

The surrounding `tests/` directory shall ordinarily provide sufficient context to identify integration test resources.

Additional test qualifiers may be used where they communicate meaningful distinctions.

Integration test naming shall preserve responsibility ownership and dependency restrictions established by ADRs 0003 and 0004.

### Integration Test Support Naming

Integration test support files shall be named according to the supporting responsibilities they provide.

The conventional shared integration-test support location established by ADR 0005 shall remain:

```text
tests/
└── support/
    └── mod.rs
```

Additional supporting files may use descriptive names.

For example:

```text
tests/
└── support/
    ├── mod.rs
    ├── assertions.rs
    ├── database_setup.rs
    └── test_environment.rs
```

Support filenames shall not introduce unintended integration-test targets.

Generic support categories shall not replace appropriate responsibility separation.

### Test Fixture Naming

Test fixture files shall use descriptive names that communicate the represented verification scenario, input, expected output, or resource purpose.

Related input and expected-output fixtures should use corresponding base names where appropriate.

For example:

```text
tests/
└── fixtures/
    ├── input/
    │   ├── basic_select.json
    │   └── nested_expression.json
    └── expected/
        ├── basic_select.sql
        └── nested_expression.sql
```

These resource formats are illustrative and shall not independently establish serialization contracts.

Fixture filenames shall distinguish verification scenarios where directory context alone is insufficient.

Fixture naming shall support clear associations between test resources and the behaviors they verify.

Fixture renaming shall preserve applicable test references and expected-output associations.

### Dialect-Specific Resource Naming

Dialect-specific resources shall maintain explicit and unambiguous dialect associations.

PostgreSQL-specific and MySQL-specific fixtures shall use their established SQTree dialect identifiers where identification is required.

Dialect-specific directory organization may establish the relevant resource context.

For example:

```text
tests/
└── fixtures/
    ├── pgsql/
    │   └── expected/
    │       └── basic_select.sql
    └── mysql/
        └── expected/
            └── basic_select.sql
```

Redundant dialect prefixes shall not be required when the surrounding directory already provides an explicit dialect association.

When dialect-specific resources coexist within the same directory, meaningful dialect qualifiers shall distinguish them.

For example:

```text
basic_select_pgsql.sql
basic_select_mysql.sql
```

Identical SQL text shall not eliminate the explicit dialect association of compiled statement resources.

File and directory naming shall not independently establish runtime dialect identity or execution compatibility.

Strict dialect validation shall remain governed by ADR 0004.

### Example File Naming

Example files shall use descriptive, usage-oriented `snake_case` filenames.

Names shall communicate the demonstrated use case or public capability.

Examples include:

- `basic_connection.rs`.
- `parameterized_query.rs`.
- `transaction_rollback.rs`.
- `entity_persistence.rs`.
- `migration_execution.rs`.

Generic or sequential example names shall be discouraged when they fail to communicate meaningful usage scenarios.

Mandatory `_example` suffixes shall not constitute the default naming convention.

Complex examples may use descriptively named directories containing their appropriate executable entry points and supporting source files.

For example:

```text
examples/
├── basic_connection.rs
├── parameterized_query.rs
└── entity_persistence/
    ├── main.rs
    └── model.rs
```

Example names shall accurately represent the implemented behaviors they demonstrate.

### Benchmark File Naming

Benchmark files shall use descriptive, capability-oriented `snake_case` filenames.

Names shall communicate the implementation concern or performance characteristic being measured.

Examples include:

- `statement_compilation.rs`.
- `parameter_encoding.rs`.
- `result_decoding.rs`.
- `entity_mapping.rs`.

Mandatory `_bench` or `_benchmark` suffixes shall not constitute the default benchmark naming convention.

Additional qualifiers may be used when they distinguish meaningful benchmark scenarios.

Benchmark naming shall not independently authorize benchmark frameworks, performance requirements, external dependencies, or benchmark implementations.

### Documentation File Naming

General documentation files shall use descriptive `snake_case` filenames with appropriate file extensions.

For example:

```text
docs/
├── architecture/
│   ├── dependency_graph.md
│   └── workspace_overview.md
├── specifications/
│   └── migration_language.md
├── guides/
│   ├── database_connection.md
│   └── getting_started.md
└── development/
    └── verification_workflow.md
```

The illustrated filenames shall not independently authorize the creation of the represented documentation.

Established repository and crate documentation filenames shall retain their conventional forms.

| Filename             | Purpose                                       |
| -------------------- | --------------------------------------------- |
| `README.md`          | Repository, crate, or directory introduction. |
| `CONTRIBUTING.md`    | Contribution guidelines.                      |
| `CHANGELOG.md`       | Release history.                              |
| `LICENSE-MIT`        | MIT license text.                             |
| `LICENSE-APACHE`     | Apache License, Version 2.0 text.             |
| `SECURITY.md`        | Security policy where introduced.             |
| `CODE_OF_CONDUCT.md` | Contributor conduct policy where introduced.  |

Conventional documentation filenames shall constitute explicit exceptions to the default lowercase naming style.

Documentation naming shall remain consistent with the documentation ownership hierarchy established by ADR 0005.

### Architecture Decision Record Naming

Architecture Decision Record filenames shall conform to the conventions established by ADR 0001.

The required ADR filename pattern shall remain:

```text
<four_digit_id>_<snake_case_subject>.md
```

For example:

```text
0001_adr_conventions.md
0002_workspace_architecture.md
0003_crate_responsibilities.md
0004_crate_dependency_boundaries.md
0005_project_directory_and_file_organization.md
0006_file_naming_conventions.md
```

The centralized ADR index shall retain its established filename:

```text
docs/adr/README.md
```

Accepted ADR filenames, identifiers, and references shall remain subject to established ADR governance.

### Configuration and Tooling File Naming

Established configuration and development tooling filenames shall retain their conventional forms.

| File or Location          | Convention                                              |
| ------------------------- | ------------------------------------------------------- |
| `Cargo.toml`              | Cargo manifest convention.                              |
| `Cargo.lock`              | Cargo lockfile convention.                              |
| `rust-analyzer.toml`      | Rust analyzer convention.                               |
| `rust-toolchain.toml`     | Rust toolchain convention.                              |
| `.cargo/config.toml`      | Cargo configuration convention.                         |
| `rustfmt.toml`            | Rustfmt configuration convention.                       |
| `clippy.toml`             | Clippy configuration convention.                        |
| `cliff.toml`              | Git Cliff configuration convention.                     |
| `.gitignore`              | Git exclusion convention.                               |
| `.gitkeep`                | Temporary scaffolding convention.                       |
| `.vscode/settings.json`   | Visual Studio Code configuration convention.            |
| `.vscode/extensions.json` | Visual Studio Code extension recommendation convention. |

Tool-specific naming requirements shall take precedence over the general naming convention where necessary.

Project-defined configuration filenames should follow the default naming convention when the associated tooling permits such naming.

Configuration naming shall not independently authorize configuration values, additional tools, external dependencies, or development environment requirements.

Cargo alias identifiers and command specifications shall remain subject to their dedicated development tooling conventions and the implementation deadlines established by ADR 0004.

### GitHub Workflow File Naming

Project-defined GitHub workflow filenames should use descriptive `snake_case` names where supported by the applicable tooling.

Workflow filenames shall communicate their respective automation responsibilities.

Illustrative examples include:

```text
.github/
└── workflows/
    ├── continuous_integration.yml
    ├── dependency_verification.yml
    ├── documentation.yml
    └── release.yml
```

These examples shall not independently establish approved workflows or a mandatory YAML file extension preference.

Workflow naming, configuration, and automation behavior shall remain subject to subsequent continuous integration and development governance decisions.

### SQTree Migration File Naming

Dedicated SQTree migration files shall use the `.sqm` file extension established by ADR 0004.

Migration resource names shall remain descriptive and consistent with their intended migration responsibilities.

Migration-specific naming semantics shall be established through subsequent migration language and lifecycle architecture decisions.

The following concerns shall remain deferred:

- Migration identifier representation.
- Sequential or timestamp-based numbering.
- Migration filename ordering.
- Dialect qualifier placement.
- Forward and rollback filename conventions.
- Migration version representation.
- Relationships between filenames and internal migration metadata.
- Migration discovery requirements.
- Migration filename immutability and integrity requirements.

A filename such as:

```text
0001_create_users.sqm
```

shall remain illustrative until the applicable migration naming and lifecycle conventions are approved.

The `.sqm` extension shall not independently establish migration grammar, syntax, metadata, ordering, or execution behavior.

### Filesystem Portability

File and directory naming shall support portability across the intended development environments.

Ordinary project-defined names shall use lowercase ASCII characters, meaningful numeric characters, and single underscores unless an established convention or justified requirement applies.

File and directory names shall avoid:

- Whitespace.
- Unnecessary special characters.
- Unnecessary leading or trailing separators.
- Repeated separators.
- Trailing spaces or periods.
- Names that differ only by letter casing within the same directory.
- Operating-system-reserved names.
- Naming patterns that introduce avoidable filesystem incompatibilities.

For example, the following names shall not coexist within the same directory:

```text
statement.rs
Statement.rs
```

Names shall remain distinguishable on case-insensitive filesystems.

Operating-system-reserved names, including applicable Windows device names, shall not be used even when accompanied by file extensions.

Conventional dotfiles, ecosystem-defined filenames, approved resource formats, and justified external interface requirements shall remain permissible exceptions where appropriate.

Filename and directory name lengths shall remain proportionate to their descriptive requirements and applicable filesystem limitations.

Arbitrary project-specific maximum filename lengths shall not be imposed solely for stylistic uniformity.

### File and Directory Renaming

File and directory renaming shall preserve applicable architectural responsibilities, resource associations, references, and public compatibility requirements.

Routine internal renaming may occur through the normal reviewed implementation process when it remains consistent with accepted architectural boundaries.

Renaming shall account for:

- Rust module declarations.
- Source file references.
- Cargo package and target configuration.
- Public module paths.
- Documentation references.
- Test fixture associations.
- Example and benchmark references.
- Tooling configuration.
- Migration resource identity where applicable.

Renaming public modules or other resources forming part of a public contract shall require appropriate compatibility review.

Renaming approved Cargo packages, established architectural directories, or other resources governed by accepted architectural decisions shall require appropriate architectural evaluation and explicit approval where applicable.

ADR renaming shall remain subject to ADR 0001.

Migration file renaming shall remain subject to subsequently approved migration integrity and lifecycle requirements.

Tooling configuration renaming shall preserve applicable tooling compatibility.

Case-only renaming shall be handled in a manner that preserves version control consistency across supported filesystems.

### Naming Exceptions

Naming exceptions shall be permitted when required by:

- Established Rust and Cargo conventions.
- Development tooling requirements.
- Previously accepted architectural decisions.
- External format or interface requirements.
- Filesystem compatibility requirements.
- Demonstrated responsibility distinctions.
- Other explicitly justified technical requirements.

Exceptions shall remain proportionate to their actual requirements.

Naming exceptions shall not introduce inconsistent terminology, unnecessary ambiguity, responsibility violations, or unauthorized dependency relationships.

Significant exceptions affecting accepted architectural conventions or public contracts shall require appropriate architectural evaluation.

Routine naming decisions that conform to accepted conventions shall not independently require a new ADR.

### Naming Scope

This ADR shall govern physical file and directory naming throughout the SQTree repository.

The following naming concerns shall remain subject to separate architectural decisions:

- Struct identifiers.
- Enum and variant identifiers.
- Trait identifiers.
- Function and method identifiers.
- Constants and static identifiers.
- Type parameters and lifetime identifiers.
- Test function identifiers.
- Public API naming.
- Cargo feature identifiers.
- Cargo command aliases.
- CLI command names and options.
- Migration language identifiers and metadata.

Physical file naming shall remain consistent with subsequently established identifier naming conventions where their responsibilities intersect.

## Rationale

A descriptive and contextual naming convention provides a consistent foundation for repository discoverability and long-term maintainability.

Using `snake_case` as the default naming style aligns ordinary source filenames with established Rust module naming practices.

Preserving ecosystem-specific naming conventions prevents unnecessary conflicts with Cargo, Rust tooling, version control, development environments, and repository documentation conventions.

Responsibility-oriented filenames reinforce the cohesive source organization established by ADR 0005.

Avoiding redundant qualifiers allows surrounding crate and module contexts to contribute meaningful information without unnecessarily expanding filenames.

Preferring singular names for architectural concepts and plural names for resource collections promotes consistent semantic organization.

Allowing established technical abbreviations preserves recognizable database and software engineering terminology while discouraging unnecessary shorthand.

Matching parent module filenames with corresponding child directories reinforces the approved named module organization convention.

Behavior-oriented integration test filenames improve verification discoverability by identifying the behaviors being tested rather than repeating their test classification.

Descriptive example and benchmark filenames improve discoverability of supported usage scenarios and performance measurement responsibilities.

Explicit dialect-specific resource naming supports the strict SQL dialect isolation requirements established by ADR 0004 without confusing physical resource organization with runtime validation.

Preserving the `.sqm` migration extension while deferring migration-specific naming semantics prevents premature decisions concerning migration identity, ordering, and integrity.

Portable filesystem naming practices reduce avoidable development environment incompatibilities.

Controlled renaming governance preserves architectural continuity, resource associations, and public compatibility.

The selected naming convention balances consistency, clarity, contextual meaning, tooling compatibility, and architectural flexibility.

## Consequences

### Positive Consequences

- File and directory naming becomes predictable.
- Source responsibilities become easier to identify.
- Repository discoverability improves.
- Naming remains consistent across specialized crates.
- Unnecessary prefixes and declaration-category suffixes are reduced.
- Established ecosystem filenames remain compatible with their associated tooling.
- Module filenames remain aligned with their directory structures.
- Integration test names communicate verified behaviors.
- Examples and benchmarks remain descriptively identifiable.
- Dialect-specific resources remain distinguishable.
- Documentation filenames remain consistent with their ownership scopes.
- Filesystem portability receives explicit consideration.
- Renaming preserves applicable architectural and public compatibility requirements.
- Future identifier naming decisions have an established physical resource naming foundation.

### Negative Consequences

- Descriptive naming requires deliberate engineering judgment.
- Naming decisions may require knowledge of surrounding architectural context.
- Some semantic naming requirements cannot be enforced exclusively through automated verification.
- Established ecosystem exceptions prevent complete mechanical uniformity.
- Renaming existing resources may require coordinated reference updates.
- Specialized resource naming requires additional evaluation when its semantics differ from ordinary source naming.

### Risks and Limitations

Responsibility-oriented names may become inaccurate if implementation responsibilities evolve without corresponding naming review.

Context-aware naming may become ambiguous when resources are moved outside their original organizational context.

Permitted technical abbreviations may become inconsistent if equivalent concepts use multiple naming forms.

Excessively descriptive names may reduce readability if contextual information is unnecessarily repeated.

Generic names may accumulate unrelated responsibilities if ownership requirements are not consistently enforced.

Dialect-specific resource names may be incorrectly interpreted as sufficient evidence of execution compatibility.

Case-sensitive naming differences may introduce portability problems if filesystem constraints are not consistently considered.

Renaming publicly exposed modules or established resources may introduce compatibility issues if their dependencies and references are not appropriately evaluated.

This ADR establishes naming conventions rather than concrete internal module names, public Rust identifiers, migration numbering semantics, or tooling configuration values.

### Trade-offs

SQTree accepts the need for semantic naming judgment in exchange for descriptive and responsibility-oriented file organization.

Contextual clarity shall take precedence over unnecessary naming repetition.

Established ecosystem compatibility shall take precedence over complete stylistic uniformity.

Meaningful responsibility distinctions shall take precedence over rigid singular or plural naming requirements.

Filesystem portability shall take precedence over avoidable stylistic variation.

Public compatibility and architectural integrity shall take precedence over convenience-oriented renaming.

## Implementation Considerations

The naming conventions established by this ADR shall govern subsequent repository organization, workspace initialization, source implementation, verification resources, examples, benchmarks, documentation, and configuration files.

Existing repository resources shall retain their approved names where they already conform to established architectural and ecosystem conventions.

New files and directories shall be introduced according to the incremental organization requirements established by ADR 0005.

Concrete source module names shall be established according to their respective capability architectures.

Naming conventions shall not independently authorize source module creation, responsibility expansion, additional workspace crates, external dependencies, or implementation activities.

The following concerns shall receive further architectural evaluation before their respective implementation activities:

- Struct naming conventions.
- Enum and variant naming conventions.
- Function and method naming conventions.
- Trait naming conventions.
- Test function naming conventions.
- Other Rust identifier naming conventions.
- Public API naming and exposure.
- Documentation and Rustdoc conventions.
- Migration-specific filename semantics.
- Migration language grammar and identifiers.
- Cargo feature naming.
- Cargo alias naming.
- CLI command naming.
- Automated naming verification.

Cargo alias naming and implementation shall remain subject to the deadlines established by ADR 0004.

Potential automated naming verification mechanisms shall account for approved ecosystem conventions and justified exceptions.

Acceptance of this ADR shall not independently authorize workspace initialization, source implementation, mass renaming, additional tooling, or external dependencies.

## Verification

Compliance with the established naming conventions shall be evaluated through repository inspection, source review, manifest inspection, resource inspection, documentation review, and applicable automated verification.

### General Naming Verification

- Ordinary files and directories follow the default `snake_case` convention.
- Names remain descriptive and understandable.
- Unnecessary separators and special characters are avoided.
- Technical abbreviations remain recognizable and consistently applied.
- Naming exceptions have appropriate justification.
- Established ecosystem naming conventions are preserved.

### Responsibility and Context Verification

- Source filenames reflect cohesive responsibilities.
- Declaration-category qualifiers are not unnecessarily introduced.
- Redundant crate and parent module prefixes are avoided.
- Generic filenames have meaningful and justified responsibilities.
- Singular and plural names reflect their represented concepts or collections.
- Names remain appropriate within their surrounding organizational contexts.

### Rust Module Verification

- Rust source files use appropriate descriptive filenames.
- Named parent modules and corresponding child directories share their base names.
- Conventional entry point filenames retain their established purposes.
- Exceptions to the preferred module organization conform to ADR 0005.
- Source naming does not introduce unintended module or Cargo target discovery behavior.

### Cargo Package Verification

- Existing package names conform to ADR 0002.
- Existing crate directory names remain unchanged unless appropriately authorized.
- Conventional Rust crate identifiers remain consistent with their package names.
- Package aliases and renaming do not bypass ADR 0004.
- Additional package names are not introduced without architectural approval.

### Testing Resource Verification

- Adjacent unit test modules follow the approved `tests.rs` convention.
- Integration test filenames communicate verified capabilities or behaviors.
- Test support filenames communicate their supporting responsibilities.
- Test support files do not introduce unintended integration-test targets.
- Related fixture names maintain clear input and expected-output associations.
- Test resource naming remains consistent with ADR 0005.

### Dialect-Specific Resource Verification

- PostgreSQL and MySQL resources retain explicit dialect associations.
- Dialect qualifiers remain consistent with established SQTree terminology.
- Directory context or explicit filename qualifiers distinguish dialect-specific resources.
- Identical SQL text does not eliminate dialect-specific resource identity.
- Physical resource naming is not treated as a substitute for runtime dialect validation.

### Example and Benchmark Verification

- Example filenames communicate demonstrated usage scenarios.
- Benchmark filenames communicate measured capabilities.
- Unnecessary example and benchmark suffixes are avoided.
- Names accurately represent implemented and verified behavior.

### Documentation Verification

- General documentation filenames follow descriptive naming conventions.
- Conventional repository and crate documentation filenames remain preserved.
- ADR filenames and identifiers conform to ADR 0001.
- Documentation references remain consistent with actual resource filenames.

### Configuration and Migration Verification

- Development tooling filenames remain compatible with their applicable tooling requirements.
- Project-defined configuration and workflow filenames remain descriptive.
- Dedicated migration files use the `.sqm` extension.
- Migration-specific naming semantics are not prematurely assumed.
- Cargo alias naming remains subject to the established development tooling schedule.

### Portability Verification

- Names remain compatible with intended development environments.
- Case-only filename collisions are prohibited.
- Operating-system-reserved filenames are avoided.
- Unnecessary whitespace, special characters, and trailing periods are avoided.
- Naming exceptions do not introduce avoidable filesystem incompatibilities.

### Renaming Verification

- Renamed resources retain their appropriate responsibility ownership.
- Applicable source, configuration, documentation, and resource references are updated.
- Public compatibility requirements are preserved or appropriately reviewed.
- Architectural resource renaming receives required approval.
- Migration resource renaming conforms to applicable integrity requirements when established.

### Architectural Compliance

Naming compliance shall preserve the workspace architecture, crate responsibilities, dependency boundaries, and organizational conventions established by ADRs 0002, 0003, 0004, and 0005.

Verification shall be based on observed repository and implementation evidence.

Applicable naming requirements shall be evaluated during their corresponding authorized implementation stages.

Successful naming verification shall not independently establish functional correctness, security, or production readiness.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
