# ADR 0017 — Development Tooling Governance

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires a consistent, portable, reproducible, and maintainable development tooling architecture supporting its modular Rust workspace and established engineering governance.

ADR 0002 establishes centralized workspace configuration, shared Cargo tooling, and the foundational development tool set.

ADR 0004 establishes explicit crate dependency boundaries and mandatory architecture and dependency verification commands.

ADR 0005 establishes the organization and ownership of project configuration files.

ADR 0011 establishes Rustdoc conventions and documentation verification requirements.

ADR 0013 establishes an implementation lifecycle requiring approved planning, explicit authorization, objective verification, formal acceptance, and controlled repository integration.

ADR 0014 establishes branching and integration governance.

ADR 0015 establishes commit conventions and prospective automated commit validation requirements.

ADR 0016 establishes unified workspace versioning, compatibility policies, centralized changelog generation, and controlled release governance.

These decisions require complementary development tooling policies defining the authoritative Rust toolchain, Cargo configuration, command aliases, formatting standards, lint enforcement, documentation tooling, development environment integration, changelog tooling, and controlled tooling maintenance.

The tooling architecture shall establish sufficient foundational verification capabilities without introducing unnecessary runtime dependencies, speculative infrastructure, or excessive automation.

Tooling implementation shall remain incremental and subject to the established SQTree implementation governance.

## Decision Drivers

- Consistent development environments.
- Reproducible Rust toolchain selection.
- Portable workspace configuration.
- Centralized development tooling responsibilities.
- Standardized Cargo verification commands.
- Preservation of approved quality gate semantics.
- Explicit architecture and dependency verification.
- Consistent source formatting.
- Proportionate static analysis requirements.
- Controlled unsafe Rust usage.
- Meaningful documentation verification.
- Editor-independent development workflows.
- Compatibility with approved commit conventions.
- Compatibility with approved versioning and release policies.
- Controlled development tool acquisition.
- Protection of credentials and sensitive configuration.
- Incremental automation adoption.
- Maintainable tooling configuration.
- Objective tooling verification.
- Preservation of developer authority.
- Alignment with existing implementation approval gates.

## Considered Alternatives

### Minimal Manual Tooling

Rely primarily on locally installed Rust development tools and manually entered verification commands without establishing comprehensive repository-level tooling conventions.

This approach minimizes initial tooling configuration and installation requirements.

However, inconsistent tool versions, command variations, local configuration differences, and undocumented development practices may reduce reproducibility and verification reliability.

This approach does not adequately satisfy the mandatory centralized configuration and Cargo alias requirements established by ADRs 0002 and 0004.

### Comprehensive Automation From Initialization

Establish a comprehensive development automation environment during workspace initialization, including extensive task orchestration, commit validation frameworks, specialized testing tools, security tooling, continuous integration workflows, and automated release mechanisms.

This approach may provide extensive automation and centralized enforcement.

However, it introduces premature tooling complexity, additional installation requirements, external dependencies, and infrastructure maintenance responsibilities before the corresponding architectural and operational requirements have been established.

This approach does not align with SQTree's incremental implementation and dependency discipline.

### Governed Incremental Tooling

Establish a reproducible foundational Rust toolchain, centralized Cargo configuration, mandatory verification aliases, consistent formatting and linting, documentation verification, and initial changelog tooling.

Introduce specialized tools and automation incrementally when justified by approved architectural, implementation, verification, security, or release requirements.

This approach preserves a consistent development foundation while avoiding unnecessary tooling and infrastructure complexity.

Its disadvantages include initial manual verification responsibilities and the need to plan subsequent tooling improvements deliberately.

This approach provides the preferred balance between reproducibility, verification integrity, maintainability, portability, and incremental development.

## Decision

SQTree shall adopt governed incremental development tooling based on an exact pinned stable Rust toolchain, centralized portable configuration, standardized Cargo aliases, controlled formatting and linting, objective verification, and approved development and release tooling.

Development tooling shall remain subject to the implementation, dependency, security, repository, and release governance established by applicable SQTree architectural decisions.

### 1. Development Tooling Governance Principles

All development tooling activities shall conform to the following principles:

- Establish reproducible foundational development environments.
- Centralize authoritative project-level tooling configuration.
- Preserve portability across approved development environments.
- Maintain standardized verification command semantics.
- Preserve architectural dependency boundaries.
- Introduce tools only where justified by actual requirements.
- Avoid unnecessary runtime and development dependencies.
- Distinguish developer assistance from authoritative verification.
- Preserve objective verification evidence.
- Protect credentials and sensitive environment information.
- Introduce specialized verification tooling incrementally.
- Maintain compatibility with approved versioning and release policies.
- Preserve developer authority over tooling installation and configuration.
- Apply the established implementation approval lifecycle to tooling changes.

Tool availability shall not independently establish its necessity or authorize its introduction.

Successful tooling execution shall not independently establish complete implementation correctness, architectural compliance, security, release readiness, or publication authorization.

### 2. Foundational Development Tools

#### 2.1. Approved Initial Tool Set

SQTree shall establish the following foundational development tool set.

| Tool          | Responsibility                                                       | Requirement                                  |
| ------------- | -------------------------------------------------------------------- | -------------------------------------------- |
| Git           | Repository history and branch management.                            | Required.                                    |
| rustup        | Rust toolchain installation and management.                          | Required for the standard development setup. |
| rustc         | Rust compilation.                                                    | Required.                                    |
| Cargo         | Workspace, dependency, compilation, testing, and package management. | Required.                                    |
| Rustfmt       | Rust source formatting.                                              | Required.                                    |
| Clippy        | Static analysis and lint verification.                               | Required.                                    |
| Rustdoc       | API documentation generation and documentation testing.              | Required.                                    |
| rust-analyzer | Language intelligence and editor integration.                        | Recommended.                                 |
| `git-cliff`   | Changelog generation and version recommendations.                    | Required release tooling.                    |

The required Rust compiler, Cargo, Rustdoc, Rustfmt, and Clippy versions shall remain aligned with the approved development toolchain.

Development executables shall not be introduced as SQTree runtime dependencies solely because they are required for development activities.

#### 2.2. Specialized Tooling

Specialized development and verification tools shall require appropriate justification and approval before introduction.

Potential specialized tooling may include:

- Alternative test execution tools.
- Dependency auditing and licensing tools.
- Undefined behavior detection tools.
- Fuzz-testing tools.
- Code coverage tools.
- Public API compatibility analysis tools.
- Performance benchmarking tools.
- Database service orchestration tools.
- Commit validation tools.
- Task orchestration tools.
- Release automation tools.

These categories shall not independently establish approval for any particular external tool or dependency.

Additional tooling shall be evaluated according to its necessity, maintainability, compatibility, security, licensing, portability, and applicable engineering requirements.

#### 2.3. Task Orchestration

Cargo aliases shall constitute the initial standardized command abstraction for Cargo-based workspace activities.

An additional task runner shall not be introduced solely to duplicate existing Cargo alias responsibilities.

Multi-command orchestration mechanisms may be considered when justified by approved verification or automation requirements.

### 3. Rust Toolchain Architecture

#### 3.1. Pinned Stable Toolchain

SQTree shall use an exact, approved stable Rust release as its authoritative development toolchain.

Floating toolchain identifiers shall not constitute the authoritative development configuration.

The following shall not constitute the default development toolchain policy:

- Floating `stable` channels.
- Floating `beta` channels.
- Floating `nightly` channels.
- Unapproved nightly compiler releases.
- Developer-specific compiler overrides.

An exceptional nightly toolchain requirement shall receive separate justification, compatibility assessment, and explicit approval.

#### 3.2. Authoritative Toolchain Configuration

The authoritative repository-level Rust toolchain configuration shall be:

```text
rust-toolchain.toml
```

The configuration shall establish:

- An exact approved stable Rust release.
- The `minimal` rustup profile.
- Required Rustfmt and Clippy components.
- The `rust-src` component.
- Additional compilation targets or components where explicitly justified.

An illustrative configuration structure is:

```toml
[toolchain]
channel = "<approved-stable-version>"
profile = "minimal"
components = ["rustfmt", "clippy", "rust-src"]
```

The illustrative channel value shall be replaced with an actual approved stable release during workspace initialization planning.

Placeholder versions shall not remain in integration-ready configuration.

#### 3.3. Toolchain Components

The approved development toolchain shall provide the following capabilities.

| Component        | Responsibility                                               |
| ---------------- | ------------------------------------------------------------ |
| rustc            | Compilation of Rust source code.                             |
| Cargo            | Workspace and package management.                            |
| Standard library | Required Rust standard library components.                   |
| Rustdoc          | Documentation generation and documentation testing.          |
| Rustfmt          | Consistent source formatting.                                |
| Clippy           | Static analysis and lint verification.                       |
| `rust-src`       | Rust source availability for applicable development tooling. |

Additional target-specific standard libraries and toolchain components shall be introduced only where required by approved development or compatibility requirements.

rust-analyzer may be obtained through an appropriate rustup component or compatible editor distribution.

Its installation shall remain recommended rather than a mandatory implementation quality gate.

#### 3.4. Exact Toolchain Version Selection

The exact stable Rust version shall be selected during workspace initialization planning.

Selection shall consider:

- Availability of the intended stable release.
- Required language edition support.
- Cargo resolver compatibility.
- Required toolchain component availability.
- Applicable tooling compatibility.
- Known relevant compiler or tooling issues.
- Applicable development environment requirements.

The selected version shall be explicitly approved before the authoritative toolchain configuration is implemented.

#### 3.5. Toolchain Updates

Toolchain upgrades shall constitute focused, authorized maintenance activities.

Applicable toolchain upgrade review shall consider:

- Compiler behavior changes.
- Language compatibility.
- Cargo behavior changes.
- Rustfmt formatting changes.
- Clippy diagnostic changes.
- External dependency compatibility.
- Existing configuration compatibility.
- Applicable verification results.

A development toolchain upgrade shall not independently authorize a change to an established public Minimum Supported Rust Version.

### 4. Rust Edition and Dependency Resolver

#### 4.1. Rust Edition

SQTree shall adopt Rust Edition 2024 across its workspace packages.

The authoritative edition shall be centralized through workspace package configuration.

For example:

```toml
[workspace.package]
edition = "2024"
```

Workspace members shall inherit the approved edition:

```toml
[package]
edition.workspace = true
```

Individual packages shall not independently select a different Rust edition without an approved architectural requirement.

#### 4.2. Cargo Dependency Resolver

SQTree shall explicitly use Cargo dependency resolver version 3.

The virtual workspace shall declare:

```toml
[workspace]
resolver = "3"
```

The resolver configuration shall remain explicit to ensure that the virtual workspace does not rely on implicit package edition inference.

Dependency resolution shall remain subject to the approved crate dependency boundaries, feature governance, internal version requirements, and external dependency policies.

Resolver selection shall not independently establish compliance with those requirements.

### 5. Rust Version and MSRV Governance

#### 5.1. Distinct Version Responsibilities

SQTree shall distinguish the following Rust version concepts.

| Concept                          | Responsibility                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Rust edition                     | Source language edition and associated language behavior.                                                           |
| Development toolchain            | Authoritative compiler and tooling version used during development.                                                 |
| Package Rust version requirement | Minimum Rust version declared through Cargo package metadata.                                                       |
| Public MSRV                      | Minimum supported Rust version established through documented compatibility commitments and objective verification. |

The development toolchain version shall not automatically establish a verified public MSRV commitment.

#### 5.2. Initial Rust Version Requirement

During workspace initialization, the initial package `rust-version` requirement shall align with the selected pinned development compiler.

The requirement shall be centralized through workspace package metadata.

An illustrative configuration structure is:

```toml
[workspace.package]
edition = "2024"
rust-version = "<approved-rust-version>"
```

Workspace members shall inherit the approved requirement:

```toml
[package]
rust-version.workspace = true
```

The actual numerical requirement shall be established during approved workspace initialization planning.

Rust Edition 2024 requires a compatible compiler version. Edition availability alone shall not establish compatibility with every SQTree dependency or implementation capability.

#### 5.3. Public MSRV Establishment

Before the first public release, SQTree shall explicitly review and verify its intended public MSRV commitment.

The verified public MSRV may differ from the authoritative development toolchain version.

Supporting an older compiler shall require objective verification of applicable source code, dependencies, features, and compatibility requirements.

An unverified compiler compatibility range shall not be represented as supported.

#### 5.4. MSRV Changes

Changes to an established public MSRV shall receive applicable compatibility review under ADR 0016.

Increasing the development compiler version shall not independently require increasing the public MSRV.

Changes to public Rust version requirements shall be documented and classified according to their actual compatibility implications.

### 6. Centralized Cargo Configuration

#### 6.1. Authoritative Configuration File

The authoritative repository-level Cargo configuration shall be:

```text
.cargo/config.toml
```

This file shall establish standardized Cargo aliases and approved portable workspace-level Cargo settings.

#### 6.2. Configuration Boundaries

Committed Cargo configuration shall:

- Remain portable across approved development environments.
- Avoid machine-specific absolute filesystem paths.
- Avoid embedded authentication credentials.
- Avoid unnecessary target-specific configuration.
- Avoid undocumented environment assumptions.
- Preserve approved compilation and verification behavior.
- Contain only settings justified by project requirements.

Developer-specific preferences and personal configuration shall remain outside committed project configuration.

#### 6.3. Build Configuration Restrictions

The following shall not constitute default workspace-wide Cargo configuration:

- Unjustified global compilation target overrides.
- Machine-specific linker configuration.
- Native CPU optimization flags.
- Global warning suppression.
- Unapproved unstable compiler flags.
- Arbitrary compilation concurrency limits.
- Unnecessary compiler or documentation tool overrides.

Target-specific or environment-specific requirements may be introduced through appropriately approved configuration.

Build profile optimization, link-time optimization, symbol stripping, panic strategies, and other specialized build requirements shall remain subject to their respective architectural and implementation decisions.

#### 6.4. Effective Configuration Integrity

Cargo configuration may be affected by configuration hierarchy, environment variables, command-line options, and developer-local settings.

Authoritative verification shall use the intended repository configuration, approved toolchain, and appropriate execution environment.

Material configuration overrides affecting verification shall be identified and assessed.

Committed configuration shall not be represented as independently eliminating all environmental differences.

### 7. Cargo Alias Architecture

#### 7.1. Mandatory Alias Governance

SQTree shall establish standardized Cargo aliases satisfying the mandatory verification requirements of ADRs 0002 and 0004.

Aliases shall provide consistent, readable, and portable command identifiers while preserving approved underlying Cargo command behavior.

The initial alias inventory shall contain:

- Six mandatory quality verification aliases.
- Seven mandatory architecture and dependency verification aliases.
- One formatting convenience alias.

#### 7.2. Alias Naming

Workspace-wide Cargo aliases shall use the naming pattern:

```text
ws-<operation>[-<qualifier>]
```

The `ws-` prefix shall identify workspace-wide operations.

Alias identifiers shall use lowercase ASCII terminology and hyphen-separated descriptive components.

Alias identifiers shall communicate their intended responsibility without unnecessary abbreviations or project-name repetition.

Aliases shall not shadow built-in Cargo commands.

#### 7.3. Mandatory Quality Verification Aliases

SQTree shall establish the following mandatory quality verification aliases.

| Alias Invocation     | Exact Underlying Command                                |
| -------------------- | ------------------------------------------------------- |
| `cargo ws-fmt-check` | `cargo fmt --all -- --check`                            |
| `cargo ws-check`     | `cargo check --workspace --all-targets`                 |
| `cargo ws-clippy`    | `cargo clippy --workspace --all-targets -- -D warnings` |
| `cargo ws-test`      | `cargo test --workspace`                                |
| `cargo ws-doc-test`  | `cargo test --workspace --doc`                          |
| `cargo ws-doc`       | `cargo doc --workspace --no-deps`                       |

These aliases shall preserve the baseline quality gate semantics established by ADR 0013.

#### 7.4. Mandatory Architecture and Dependency Verification Aliases

SQTree shall establish the following mandatory architecture and dependency verification aliases.

| Alias Invocation                 | Exact Underlying Command                           |
| -------------------------------- | -------------------------------------------------- |
| `cargo ws-metadata`              | `cargo metadata --format-version 1 --no-deps`      |
| `cargo ws-metadata-all-features` | `cargo metadata --format-version 1 --all-features` |
| `cargo ws-tree`                  | `cargo tree --workspace`                           |
| `cargo ws-tree-normal-build`     | `cargo tree --workspace -e normal,build`           |
| `cargo ws-tree-dev`              | `cargo tree --workspace -e dev`                    |
| `cargo ws-tree-features`         | `cargo tree --workspace -e features`               |
| `cargo ws-tree-duplicates`       | `cargo tree --workspace --duplicates`              |

These aliases shall support verification of the declared and resolved dependency architecture established by ADR 0004.

Successful execution of these commands shall not independently establish dependency boundary compliance.

Applicable dependency declarations, resolved relationships, feature configurations, dependency kinds, and target-specific relationships shall receive appropriate architectural review.

#### 7.5. Formatting Convenience Alias

SQTree shall establish the following formatting convenience alias.

| Alias Invocation | Exact Underlying Command |
| ---------------- | ------------------------ |
| `cargo ws-fmt`   | `cargo fmt --all`        |

This alias shall apply formatting changes.

It shall not be treated as equivalent to the non-mutating formatting compliance check established by `cargo ws-fmt-check`.

Formatting operations modifying repository files shall remain within authorized implementation scope.

#### 7.6. Alias Representation

Cargo aliases shall use TOML argument-array definitions.

The approved initial alias definitions shall be:

```toml
[alias]
ws-fmt = ["fmt", "--all"]
ws-fmt-check = ["fmt", "--all", "--", "--check"]
ws-check = ["check", "--workspace", "--all-targets"]
ws-clippy = ["clippy", "--workspace", "--all-targets", "--", "-D", "warnings"]
ws-test = ["test", "--workspace"]
ws-doc-test = ["test", "--workspace", "--doc"]
ws-doc = ["doc", "--workspace", "--no-deps"]

ws-metadata = ["metadata", "--format-version", "1", "--no-deps"]
ws-metadata-all-features = ["metadata", "--format-version", "1", "--all-features"]
ws-tree = ["tree", "--workspace"]
ws-tree-normal-build = ["tree", "--workspace", "-e", "normal,build"]
ws-tree-dev = ["tree", "--workspace", "-e", "dev"]
ws-tree-features = ["tree", "--workspace", "-e", "features"]
ws-tree-duplicates = ["tree", "--workspace", "--duplicates"]
```

These definitions shall establish the authoritative initial alias identifiers and command arguments.

Their implementation within the actual repository configuration shall remain subject to authorized workspace initialization.

#### 7.7. Alias Behavior Integrity

Cargo aliases shall:

- Preserve the approved underlying command arguments.
- Preserve the intended command scope.
- Preserve relevant diagnostics.
- Preserve success and failure exit behavior.
- Avoid suppressing warnings or verification failures.
- Avoid undocumented shell dependencies.
- Remain portable across approved development environments.

Aliases shall not silently redefine existing architectural or quality gate requirements.

A successful alias execution shall not establish greater assurance than the corresponding underlying command.

#### 7.8. Multi-Command Orchestration

A multi-command verification alias shall not be introduced through unsupported or shell-specific command chaining.

A complete sequence of independent verification commands shall remain explicitly executable and individually reviewable.

Additional orchestration tooling may be introduced when justified through an approved implementation plan.

#### 7.9. Alias Implementation Deadline

All thirteen mandatory aliases shall be implemented and objectively verified before workspace initialization is declared complete.

The formatting convenience alias shall be introduced with the initial alias configuration.

Subsequent aliases required by later implementation responsibilities shall be established before completion of the implementation units requiring them.

Documentation of alias identifiers without functional implementation shall not satisfy this requirement.

### 8. Workspace Verification Governance

#### 8.1. Baseline Quality Verification

The standardized baseline verification sequence shall use:

```bash
cargo ws-fmt-check
cargo ws-check
cargo ws-clippy
cargo ws-test
cargo ws-doc-test
cargo ws-doc
```

These commands shall preserve the quality gate semantics established by ADR 0013.

Architecture and dependency verification shall additionally use the applicable aliases established in Section 7.4.

The complete verification scope shall reflect the requirements, risks, and acceptance criteria of the implementation unit.

#### 8.2. Verification Boundaries

The baseline verification commands shall not independently establish:

- Complete functional correctness.
- Complete test coverage.
- Compatibility with every feature combination.
- Compatibility with every supported platform.
- Compatibility with every supported database version.
- Absence of security vulnerabilities.
- Complete public API compatibility.
- Compliance with every architectural dependency boundary.
- Accuracy of every documentation guarantee.

Additional verification shall be established according to applicable architectural, capability, testing, compatibility, and security requirements.

#### 8.3. Feature Verification

Baseline command semantics shall remain distinct from specialized feature verification requirements.

Feature verification may address:

- Default feature configurations.
- Minimal supported configurations.
- Configurations without default features.
- Individual supported features.
- Supported feature combinations.
- Cross-crate feature interactions.
- Applicable target-specific configurations.

The exact feature verification matrix shall remain subject to its respective architectural and testing decisions.

Successful verification of an all-features configuration shall not independently establish correctness of every supported feature configuration.

#### 8.4. Lockfile Integrity

The tracked root `Cargo.lock` shall remain governed by ADR 0002.

Authoritative CI and release verification shall preserve the intended resolved dependency state.

Cargo's locked dependency resolution mechanisms shall be used where supported and applicable.

The existing mandatory alias definitions shall not be silently modified to introduce additional lockfile restrictions.

Additional locked verification commands or aliases shall be established through their applicable implementation requirements.

Unexpected lockfile changes shall receive review before implementation acceptance or release readiness confirmation.

### 9. Rustfmt Governance

#### 9.1. Authoritative Formatting Configuration

The authoritative repository-level Rustfmt configuration shall be:

```text
rustfmt.toml
```

SQTree shall adopt stable Rustfmt behavior with a limited set of explicit project-level formatting requirements.

#### 9.2. Baseline Formatting Configuration

The initial formatting configuration shall be:

```toml
edition = "2024"
style_edition = "2024"
max_width = 100
hard_tabs = false
tab_spaces = 4
newline_style = "Unix"
```

| Configuration   | Responsibility                             |
| --------------- | ------------------------------------------ |
| `edition`       | Rust source syntax interpretation.         |
| `style_edition` | Consistent formatting style edition.       |
| `max_width`     | Preferred maximum formatted line width.    |
| `hard_tabs`     | Space-based indentation.                   |
| `tab_spaces`    | Four-space indentation width.              |
| `newline_style` | LF line endings for formatted Rust source. |

The preferred maximum line width shall not constitute a guarantee that every formatted source line will remain within the configured width.

#### 9.3. Stable Formatting Requirements

Unstable Rustfmt settings shall not constitute part of the default formatting configuration.

Nightly Rust shall not be introduced solely to enable additional formatting customization.

Additional formatting options shall require appropriate justification and approved configuration changes.

#### 9.4. Formatting Operations

Formatting changes shall remain focused on the authorized implementation responsibility.

Substantial unrelated repository-wide formatting changes shall be separately planned where appropriate.

Formatting shall not conceal behavioral modifications or introduce unrelated changes.

Formatting application and formatting verification shall remain distinct operations.

### 10. Clippy and Shared Lint Governance

#### 10.1. Standard Clippy Verification

SQTree shall enforce standard Clippy verification through:

```bash
cargo clippy --workspace --all-targets -- -D warnings
```

The corresponding standardized invocation shall be:

```bash
cargo ws-clippy
```

Applicable Clippy warnings shall be treated as verification failures under the established baseline quality gate.

#### 10.2. Shared Lint Configuration

Applicable workspace-wide lint levels shall be centralized through Cargo workspace lint configuration.

Workspace member packages shall explicitly inherit the shared lint policy.

For example:

```toml
[lints]
workspace = true
```

Shared lint configuration shall preserve consistent engineering requirements across workspace packages.

Crate-specific or source-specific lint adjustments shall remain subject to the applicable exception policy.

#### 10.3. Default Unsafe Code Denial

SQTree shall deny unsafe Rust code by default.

The initial workspace Rust lint configuration shall include:

```toml
[workspace.lints.rust]
unsafe_code = "deny"
```

The `deny` level shall establish an enforceable default restriction while retaining the ability to introduce narrowly scoped, explicitly approved exceptions where architecturally justified.

Unsafe code exceptions shall require:

- Explicit architectural justification.
- Appropriate risk assessment.
- Clearly established safety invariants.
- Appropriate safety documentation.
- Applicable verification requirements.
- Explicit implementation authorization.

An available lint-level override shall not independently authorize unsafe Rust code.

The workspace unsafe-code restriction shall apply to SQTree-authored code governed by the shared lint policy.

It shall not be represented as proving that external dependencies contain no unsafe code.

Successful unsafe-code lint verification shall not independently establish overall memory safety or application security.

#### 10.4. Additional Clippy Lints

SQTree shall adopt standard enabled Clippy lints as its initial verification baseline.

Additional lint groups or individual lints may be introduced where justified.

| Lint Category          | Treatment                                |
| ---------------------- | ---------------------------------------- |
| Standard enabled lints | Mandatory baseline verification.         |
| `clippy::pedantic`     | Selective evaluation and adoption.       |
| `clippy::nursery`      | Selective evaluation and adoption.       |
| `clippy::restriction`  | Individual lint evaluation and adoption. |

Entire optional lint groups shall not be enabled solely to increase the number of enforced lint rules.

Additional lint requirements shall reflect approved engineering, maintainability, correctness, or security objectives.

Production panic handling, `unwrap()` and `expect()` restrictions, and other specialized implementation requirements shall remain subject to their respective Rust implementation and error-handling decisions.

#### 10.5. Clippy Configuration File

The conventional repository-level Clippy configuration file shall be:

```text
clippy.toml
```

This file shall be introduced when actual approved Clippy-specific configuration requirements exist.

An empty configuration file shall not be introduced solely to satisfy a proposed directory inventory.

Applicable Clippy MSRV behavior should derive from authoritative Cargo package requirements wherever supported.

Unnecessary duplication of the authoritative Rust version requirement shall be avoided.

#### 10.6. Lint Suppression and Exceptions

Lint suppressions shall remain narrow, justified, and reviewable.

Lint failures should ordinarily be resolved through appropriate implementation corrections.

Workspace-wide warning suppression shall not be used to conceal localized implementation deficiencies.

Applicable lint exceptions shall identify their justification and scope.

Exceptions affecting approved architectural or security requirements shall additionally receive the corresponding architectural approval.

Automatic source modification mechanisms, including Cargo and Clippy fix operations, shall remain subject to authorized implementation scope.

### 11. Rustdoc Tooling Governance

#### 11.1. Documentation Verification

SQTree shall preserve the Rustdoc conventions established by ADR 0011.

Documentation verification shall include the standardized commands:

```bash
cargo ws-doc-test
cargo ws-doc
```

These commands shall respectively preserve workspace documentation testing and workspace documentation generation without dependency documentation.

#### 11.2. Documentation Integrity

Documentation verification and review shall consider applicable requirements concerning:

- Documentation example correctness.
- Broken intra-documentation links.
- Accurate public API descriptions.
- Documented behavioral guarantees.
- Error and panic documentation.
- Safety requirements.
- Important invariants.
- Compatibility information.
- Relevant implementation limitations.

Significant unresolved documentation warnings shall require correction or explicit resolution before the affected implementation is declared complete.

Additional strict Rustdoc lint configuration may be introduced through approved implementation planning.

The mandatory documentation alias definitions shall remain unchanged unless modified through appropriate governance.

#### 11.3. Generated Documentation

Generated Rustdoc output shall ordinarily remain within Cargo's designated build output directory.

Generated documentation shall not ordinarily be committed as source documentation.

Documentation publication and hosting shall remain subject to their respective distribution and release requirements.

### 12. Development Environment and rust-analyzer

#### 12.1. Editor Independence

SQTree shall preserve developer choice of editor and development environment.

rust-analyzer shall constitute the recommended Rust language intelligence tool.

Editor-specific configuration shall support the authoritative Rust toolchain, Cargo configuration, formatting requirements, and verification conventions.

Editor diagnostics shall not independently replace standardized Cargo verification commands.

#### 12.2. Visual Studio Code Integration

SQTree may provide portable Visual Studio Code configuration under:

```text
.vscode/
```

Applicable configuration files may include:

| File              | Responsibility                                    |
| ----------------- | ------------------------------------------------- |
| `settings.json`   | Portable project-level editor settings.           |
| `extensions.json` | Recommended development extensions.               |
| `tasks.json`      | Approved editor task integration where justified. |
| `launch.json`     | Approved debugging configuration where justified. |

Editor tasks and debugging configuration shall not be introduced before their actual requirements are established.

Visual Studio Code shall not constitute a mandatory development environment.

#### 12.3. Recommended Editor Behavior

Recommended editor integration shall support:

- Rust formatting through the approved Rustfmt configuration.
- Format-on-save behavior for Rust source files.
- Rust language diagnostics.
- Check-on-save behavior.
- Clippy-based development diagnostics.
- Approved Cargo feature configuration.
- Portable project-level settings.

Editor configuration shall not automatically enable every Cargo feature without applicable requirements.

The exact editor setting identifiers, extension identifiers, and supported configuration values shall be validated during their authorized implementation.

#### 12.4. Personal Configuration Boundaries

Committed editor configuration shall avoid:

- Hardcoded machine-specific paths.
- Personal appearance preferences.
- Theme and font preferences.
- Personal keyboard shortcut requirements.
- User-specific credentials.
- Unnecessary global editor configuration changes.

Optional editor integration shall not constitute an independent mandatory implementation quality gate.

### 13. git-cliff Governance

#### 13.1. Tooling Responsibility

SQTree shall use `git-cliff` as its approved changelog generation and release version recommendation tool.

Its behavior shall remain aligned with the commit conventions established by ADR 0015 and the versioning and release strategy established by ADR 0016.

The authoritative repository-level configuration shall be:

```text
cliff.toml
```

#### 13.2. Tool Version Selection

SQTree shall use an exact approved `git-cliff` version for authoritative changelog generation and version recommendations.

The selected version shall be documented and objectively verified.

Version selection shall consider:

- Compatibility with the intended configuration.
- Required commit parsing capabilities.
- Required version recommendation behavior.
- Prerelease and maintenance history handling.
- Installation requirements.
- Applicable platform support.
- Security and maintenance considerations.

The exact version shall be selected during approved tooling implementation planning.

#### 13.3. Installation

`git-cliff` shall be installed as a development executable rather than introduced as a SQTree runtime dependency.

An illustrative version-pinned installation command is:

```bash
cargo install git-cliff --version "=<approved-version>" --locked
```

The illustrative version placeholder shall be replaced before execution.

The selected distribution's lockfile availability, compiler requirements, and applicable installation prerequisites shall be verified.

An appropriate verified prebuilt distribution may alternatively be approved where justified.

Actual tool installation shall require applicable authorization.

#### 13.4. Version Recommendation Configuration

The baseline version recommendation configuration shall preserve the version progression policy established by ADR 0016.

The intended configuration shall include:

```toml
[bump]
features_always_bump_minor = true
breaking_always_bump_major = false
initial_tag = "0.1.0"
```

The configuration shall support the following intended behavior:

- New public functionality requires a MINOR increment during pre-1.0 development.
- Breaking changes require a MINOR increment during ordinary pre-1.0 development.
- Breaking changes require a MAJOR increment beginning with stable version `1.0.0`.
- Compatible defect corrections ordinarily require a PATCH increment.
- Transition to version `1.0.0` remains explicitly authorized.
- Initial version recommendations remain consistent with the approved initial version of `0.1.0`.

The exact interpretation of release tags, including the approved `v` prefix, shall be verified against the selected tool version.

Automated version recommendations shall remain advisory.

#### 13.5. Conventional Commit Parsing

The intended baseline Git history parsing configuration shall include:

```toml
[git]
conventional_commits = true
filter_unconventional = false
split_commits = false
protect_breaking_commits = true
```

The configuration shall support structured Conventional Commits parsing while retaining appropriate visibility of historical unconventional commits.

Commit messages shall not be split into independent changelog entries solely because they contain multiple lines.

Breaking changes shall remain protected against ordinary changelog filtering rules.

Actual parser behavior, filtering precedence, and resulting changelog output shall be verified before the configuration is accepted.

#### 13.6. Changelog Classification

Changelog classification shall preserve the release documentation requirements established by ADR 0016.

| Change Classification                | Intended Treatment                                       |
| ------------------------------------ | -------------------------------------------------------- |
| Breaking changes                     | Explicit breaking change visibility.                     |
| New functionality                    | Features.                                                |
| Defect corrections                   | Bug Fixes.                                               |
| Performance improvements             | Performance.                                             |
| Public deprecations                  | Deprecations.                                            |
| Security-relevant corrections        | Appropriate security information.                        |
| User-facing documentation            | Documentation where meaningful.                          |
| Relevant internal restructuring      | Refactoring where externally relevant.                   |
| Relevant build or dependency changes | Build and Dependencies where externally relevant.        |
| Reverts                              | Classification according to actual release implications. |
| Internal maintenance                 | Normally excluded from public release entries.           |

Commit classification alone shall not determine whether significant release information may be omitted.

Changelog parsing and filtering shall preserve applicable breaking changes, public deprecations, security-relevant information, and other meaningful user-visible changes.

Exact parser expressions, grouping rules, templates, and release reference selection shall remain subject to authorized tooling implementation.

#### 13.7. Automated Recommendation Boundaries

Automated version recommendations shall not independently establish the correct release version.

Public deprecations, compatibility-sensitive dependency changes, reverts, and externally significant maintenance changes may require additional review beyond ordinary semantic commit classification.

Broad version-increment suppression rules shall not be introduced before their interaction with approved release requirements has been verified.

Where an automated recommendation differs from the required SQTree versioning policy, the discrepancy shall be documented and resolved through the approved release review process.

#### 13.8. Tool Invocation

Representative `git-cliff` review commands shall include:

```bash
git-cliff --unreleased
git-cliff --bumped-version
```

These commands shall support changelog preview and advisory version determination.

Generating or updating the tracked project changelog shall remain an authorized repository modification.

`git-cliff` shall not independently authorize:

- Workspace version changes.
- Release tag creation.
- Git commit creation.
- Release branch creation.
- Registry publication.
- Release announcements.
- Release completion declarations.

#### 13.9. Configuration Verification

The selected `git-cliff` version and initial configuration shall be verified through appropriate controlled Git history fixtures.

Applicable verification scenarios shall include:

| Scenario                                        | Expected Policy Outcome                                  |
| ----------------------------------------------- | -------------------------------------------------------- |
| No existing release tags.                       | Initial `0.1.0` recommendation.                          |
| Feature following `0.3.2`.                      | MINOR progression to `0.4.0`.                            |
| Compatible fix following `0.3.2`.               | PATCH progression to `0.3.3`.                            |
| Breaking change following `0.3.2`.              | MINOR progression to `0.4.0`.                            |
| Breaking change following `1.3.2`.              | MAJOR progression to `2.0.0`.                            |
| Breaking change matching an ordinary skip rule. | Breaking change remains visible.                         |
| Internal maintenance only.                      | No independently required release.                       |
| Public deprecation.                             | Reviewed MINOR version progression.                      |
| Maintenance branch history.                     | Appropriate release history selection.                   |
| Prerelease sequence.                            | Appropriate identification without unwanted duplication. |

Where a policy outcome cannot be determined exclusively through automated parsing, the verification shall establish the required manual review procedure.

Tool-generated output shall not be misrepresented as satisfying policy requirements that it cannot independently determine.

Controlled fixture tags and example release histories shall not constitute actual SQTree releases.

### 14. Commit Validation Tooling

#### 14.1. Initial Manual Validation

SQTree shall initially preserve manual commit message validation under ADR 0015.

Manual validation shall assess the proposed commit message and its actual associated changes.

Automated validation shall not be required before developers can comply with the accepted commit conventions.

#### 14.2. Automated Validation

Automated commit validation may be introduced through separately approved tooling and continuous integration implementation.

Potential automated validation responsibilities include:

- Approved commit type recognition.
- Approved scope recognition.
- Commit header structure.
- Required breaking change declaration syntax.
- Applicable correction reference footer syntax.
- Advisory commit description length checks.
- Rejection of temporary messages entering protected integration history.

Automated validation shall not independently establish:

- Accurate semantic change classification.
- Appropriate architectural references.
- Correct compatibility assessment.
- Meaningful commit atomicity.
- Implementation acceptance.
- Integration authorization.

#### 14.3. Additional Validation Dependencies

SQTree shall not introduce an additional runtime environment, commit validation framework, external scripting dependency, or internal tooling crate solely to satisfy initial manual commit validation requirements.

An additional internal tooling package shall require applicable architectural approval and preservation of established workspace dependency boundaries.

#### 14.4. Git Hooks

Local Git hooks may be introduced through separately approved implementation.

Hook installation shall not silently modify developer-global Git configuration.

Local hooks shall not be treated as independently guaranteeing equivalent validation of all commits entering hosted protected branches.

Future automated commit validation shall preserve ADR 0015's authorized temporary working commit exceptions while preventing unresolved temporary messages from entering protected integration history.

### 15. Continuous Integration Boundaries

#### 15.1. Shared Verification Semantics

Future continuous integration shall reuse the approved authoritative development toolchain, centralized Cargo configuration, applicable command aliases, and established verification requirements.

Continuous integration shall not introduce competing definitions of architectural compliance or implementation correctness.

CI-specific verification requirements may extend baseline verification when appropriately approved.

#### 15.2. Deferred Continuous Integration Architecture

The following shall remain subject to their respective architectural and implementation decisions:

- CI provider selection.
- Workflow architecture.
- Protected branch check requirements.
- Operating system and compilation target matrices.
- Database service orchestration.
- Feature verification matrices.
- Dependency auditing.
- Security verification.
- Build caching.
- Automated compatibility assessment.
- Publication authentication.
- Automated release and publication mechanisms.

The presence of proposed CI-related repository directories shall not independently authorize implementation of CI workflows.

#### 15.3. Automation Evidence

Automated execution shall remain subject to the verification evidence requirements established by ADR 0013.

Automated success shall not independently establish satisfaction of requirements outside the actual automated verification scope.

Failed or unavailable mandatory CI verification shall not be silently bypassed.

### 16. Tooling Reproducibility, Security, and Maintenance

#### 16.1. Reproducibility Requirements

SQTree shall support development and verification reproducibility through:

- An exact pinned stable Rust development toolchain.
- Approved Rust toolchain components.
- Centralized portable repository configuration.
- Standardized Cargo aliases.
- A tracked workspace lockfile.
- Approved development executable versions.
- Documented environment prerequisites.
- Documented optional editor integration.
- Objective verification evidence.

These measures shall improve development reproducibility.

They shall not independently establish byte-identical artifact reproduction across different platforms or execution environments.

Deterministic binary builds, supply-chain attestations, and specialized artifact reproducibility requirements shall remain subject to their applicable architectural and verification decisions.

#### 16.2. Tool Acquisition

Development tools shall be acquired from appropriate trusted distribution sources.

Applicable tool evaluation shall consider:

- Actual necessity.
- Maintenance status.
- Licensing.
- Relevant security history.
- Platform compatibility.
- Rust toolchain compatibility.
- Installation requirements.
- Additional dependencies.
- Long-term sustainability.

Unreviewed remote installation scripts, unnecessary privileged installation, and undocumented global environment modifications shall not constitute default tooling installation practices.

Tool acquisition and installation shall remain within authorized development activities.

#### 16.3. Credential Protection

Committed tooling configuration shall not contain:

- Database credentials.
- Registry authentication tokens.
- Personal access tokens.
- Private signing keys.
- Machine-specific secret paths.
- Sensitive development environment configuration.

Tooling diagnostics and verification evidence shall avoid exposing sensitive information.

Credential storage and authentication mechanisms shall remain subject to applicable security governance.

#### 16.4. Tooling Maintenance

Tooling updates shall follow the implementation governance established by ADR 0013.

Applicable tooling maintenance shall include:

- Identification of the intended change.
- Review of necessity and compatibility.
- Review of affected configuration.
- Appropriate implementation authorization.
- Objective verification.
- Updated development documentation.
- Formal acceptance and authorized integration.

Tooling changes shall comply with the branching and commit conventions established by ADRs 0014 and 0015.

Tooling upgrades shall not silently redefine approved compatibility requirements, lint policies, feature requirements, architectural boundaries, or release behavior.

### 17. Authoritative Configuration Ownership

Tooling configuration shall remain organized according to its actual responsibility.

| Configuration File        | Authoritative Responsibility                                                                                                           |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `Cargo.toml`              | Workspace metadata, package edition, Rust version requirements, dependency resolver, centralized dependencies, and shared lint policy. |
| `Cargo.lock`              | Resolved workspace dependency state.                                                                                                   |
| `rust-toolchain.toml`     | Pinned development toolchain and required components.                                                                                  |
| `.cargo/config.toml`      | Standardized Cargo aliases and portable Cargo configuration.                                                                           |
| `rustfmt.toml`            | Authoritative Rust formatting configuration.                                                                                           |
| `clippy.toml`             | Approved Clippy-specific parameters where required.                                                                                    |
| `cliff.toml`              | Changelog generation and advisory version recommendation configuration.                                                                |
| `CONTRIBUTING.md`         | Development prerequisites and standardized development workflow documentation.                                                         |
| `.vscode/settings.json`   | Optional portable editor integration.                                                                                                  |
| `.vscode/extensions.json` | Optional recommended editor extensions.                                                                                                |
| `.vscode/tasks.json`      | Conditional approved editor task integration.                                                                                          |
| `.vscode/launch.json`     | Conditional approved debugging configuration.                                                                                          |

Configuration responsibilities shall not be unnecessarily duplicated across unrelated files.

Conditional configuration files shall be introduced only when their applicable requirements exist.

Generated build and documentation outputs shall remain subject to the repository organization and generated artifact requirements established by ADR 0005.

The configuration ownership model shall not independently authorize immediate creation of every identified file.

### 18. Tooling Implementation Sequence

#### 18.1. Implementation Stages

The initial tooling establishment shall follow the applicable dependency ordering below.

| Stage                          | Responsibility                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------ |
| T1 — Environment inspection    | Inspect the existing development environment, installed tools, and repository state. |
| T2 — Toolchain establishment   | Select and establish the exact approved Rust toolchain and required components.      |
| T3 — Workspace foundation      | Establish the approved Cargo workspace, shared metadata, and member configuration.   |
| T4 — Verification tooling      | Implement and verify the mandatory Cargo aliases and formatting convenience alias.   |
| T5 — Engineering configuration | Establish formatting, shared lint policy, and documentation verification.            |
| T6 — Release tooling           | Establish the approved `git-cliff` version and verified initial configuration.       |
| T7 — Developer experience      | Establish development documentation and applicable optional editor integration.      |
| T8 — Foundation acceptance     | Review applicable verification evidence and confirm authorized integration.          |

These stages shall represent implementation dependency ordering rather than additional independent approval gates.

Applicable stages may be decomposed into cohesive implementation units governed by ADR 0013.

#### 18.2. Mandatory Completion Boundaries

The following implementation deadlines shall apply.

| Responsibility                                             | Required Milestone                                                       |
| ---------------------------------------------------------- | ------------------------------------------------------------------------ |
| Exact Rust toolchain selection                             | Before authoritative workspace implementation verification.              |
| Rust edition and Cargo resolver                            | Workspace manifest initialization.                                       |
| Initial package Rust version requirement                   | Workspace manifest initialization.                                       |
| Mandatory Cargo aliases                                    | Before workspace initialization completion.                              |
| Formatting convenience alias                               | Initial Cargo alias implementation.                                      |
| Rustfmt configuration                                      | Before workspace initialization completion.                              |
| Baseline shared lint configuration                         | Before workspace initialization completion.                              |
| Documentation verification                                 | Before workspace initialization completion.                              |
| Initial `git-cliff` configuration and fixture verification | Before workspace initialization completion.                              |
| Development prerequisites documentation                    | Before workspace initialization completion.                              |
| Optional editor integration                                | Recommended during initialization where appropriate.                     |
| Automated commit validation                                | Before its explicitly approved enforcement milestone.                    |
| CI workflows                                               | According to approved CI implementation requirements.                    |
| Specialized testing and security tools                     | Before completion of the implementation responsibilities requiring them. |

The foundational development tooling shall be usable before significant capability implementation begins.

Acceptance of this ADR shall not independently establish that all other workspace initialization prerequisites have been satisfied.

#### 18.3. Additional Tooling Requirements

Additional aliases, verification commands, configurations, or tools shall be introduced when justified by approved implementation responsibilities.

Required tooling shall be available and verified before completion of the implementation units depending on it.

A planned future tooling implementation shall not independently satisfy a current mandatory verification requirement.

### 19. Tooling Readiness Criteria

#### 19.1. Tooling-Specific Acceptance Criteria

Initial tooling readiness shall be established through applicable implementation acceptance criteria under ADR 0013.

The tooling-specific acceptance criteria shall establish that:

- The exact development toolchain has been approved, selected, and verified.
- Required Rust toolchain components are available.
- Workspace edition, resolver, and initial Rust version requirements are established.
- All thirteen mandatory Cargo aliases are configured.
- The formatting convenience alias is configured.
- Alias definitions preserve approved underlying commands.
- Alias success and failure behavior is appropriately verified.
- The authoritative Rustfmt configuration is established and verified.
- Shared lint configuration is established and inherited.
- Applicable Clippy verification has passed.
- Architecture and dependency verification commands are available and verified.
- Documentation verification is available and has satisfied applicable requirements.
- The approved `git-cliff` version and initial configuration have been verified.
- Development prerequisites and standardized verification commands are documented.
- Applicable implementation acceptance criteria have been satisfied.
- Authorized repository integration has been confirmed.

These criteria shall complement the existing Definition of Done rather than establish an independent implementation approval lifecycle.

#### 19.2. Alias Verification Requirements

Each mandatory Cargo alias shall receive objective verification establishing:

- Correct alias discovery.
- Correct command and argument definition.
- Intended workspace scope.
- Equivalent applicable successful execution behavior.
- Preservation of relevant diagnostics.
- Preservation of applicable failure behavior.

Where negative-path verification is required, an appropriate controlled fixture or disposable verification environment shall be used.

Deliberate verification failures shall not be introduced into protected repository history.

Alias execution shall not independently establish compliance with architectural or implementation requirements beyond the actual verification scope.

#### 19.3. Verification Evidence

Tooling verification shall preserve the evidence integrity requirements of ADR 0013.

Tooling availability, installation, configuration, and successful execution shall not be claimed without supporting evidence.

Required tooling verification that cannot be performed shall remain pending or blocked.

Genuinely inapplicable verification requirements shall be identified and justified.

### 20. Prospective Adoption and Developer Authority

#### 20.1. Policy Adoption

The tooling governance established by this ADR shall become authoritative upon formal acceptance.

Actual tool installation, configuration creation, workspace initialization, tooling updates, and automation implementation shall remain subject to their applicable authorization requirements.

Acceptance of this ADR shall establish authoritative tooling requirements without independently performing or authorizing their implementation.

#### 20.2. Preservation of Existing Governance

Tooling implementation shall preserve:

- ADR 0002 workspace architecture.
- ADR 0004 crate dependency boundaries.
- ADR 0005 configuration file organization.
- ADR 0011 Rustdoc conventions.
- ADR 0013 implementation approval and verification requirements.
- ADR 0014 branching and integration governance.
- ADR 0015 commit conventions.
- ADR 0016 versioning and release requirements.

Operational branching policy activation shall remain governed by ADR 0014.

No additional independent implementation approval gate shall be introduced.

#### 20.3. Developer Authority

The project developer shall retain explicit authority over:

- Exact development toolchain version selection.
- Development tool acquisition and installation.
- Repository configuration changes.
- Development environment modifications.
- Tooling upgrades.
- Additional external tooling introduction.
- Lint policy exceptions.
- Automated commit validation.
- Continuous integration configuration.
- Release automation.
- Repository integration.

The engineering assistant may propose tooling configurations, installation procedures, verification commands, implementation plans, and maintenance approaches.

Proposing such activities shall not independently establish their authorization or execution.

No claim of successful installation, configuration, verification, repository integration, or automation enforcement shall be introduced without supporting evidence.

## Rationale

Governed incremental tooling provides a reproducible development foundation without prematurely introducing specialized automation or unnecessary external dependencies.

An exact pinned stable Rust toolchain improves consistency across compilation, formatting, linting, and documentation verification.

Rust Edition 2024 and explicit Cargo resolver version 3 establish consistent language and dependency resolution behavior across the virtual workspace.

Separating the development compiler from verified public MSRV commitments prevents premature compatibility promises and preserves the release governance established by ADR 0016.

Centralized portable Cargo configuration provides an authoritative location for workspace-wide tooling conventions.

The thirteen mandatory Cargo aliases establish consistent quality, architecture, and dependency verification commands while preserving the requirements of ADRs 0002, 0004, and 0013.

Argument-array alias definitions improve command clarity and avoid unnecessary shell-specific behavior.

Stable Rustfmt configuration establishes consistent source formatting without requiring nightly tooling or extensive stylistic customization.

Shared workspace lint configuration and strict standard Clippy verification provide a consistent static analysis baseline.

Default unsafe-code denial supports SQTree's established safety governance while retaining the possibility of explicitly approved, narrowly scoped exceptions.

Rustdoc tooling preserves the documentation-first engineering requirements established by ADR 0011.

Optional rust-analyzer and portable editor integration improve developer productivity without making a particular editor responsible for authoritative verification.

Version-pinned `git-cliff` tooling connects the semantic commit conventions established by ADR 0015 with the versioning and release requirements established by ADR 0016.

Manual commit validation followed by justified automated enforcement avoids introducing unnecessary infrastructure before its requirements have been established.

Controlled tool acquisition, upgrades, credential protection, and verification evidence preserve maintainability, security, and developer authority.

Explicit tooling implementation deadlines ensure that the foundational verification capabilities are operational before workspace initialization is declared complete.

Together, these decisions establish a consistent, portable, maintainable, and verifiable development tooling architecture supporting SQTree's incremental engineering lifecycle.

## Consequences

### Positive Consequences

- Consistent foundational Rust development environments.
- Reproducible development toolchain selection.
- Unified Rust edition and Cargo resolver configuration.
- Clear separation of development and public Rust compatibility requirements.
- Centralized portable Cargo configuration.
- Standardized quality verification commands.
- Standardized architecture and dependency verification commands.
- Explicit alias implementation and verification deadlines.
- Consistent Rust source formatting.
- Centralized workspace lint requirements.
- Enforced default unsafe-code restrictions.
- Meaningful documentation verification.
- Editor-independent development workflows.
- Optional portable development environment assistance.
- Consistent changelog generation.
- Reviewed automated version recommendations.
- Reduced unnecessary tooling and dependency introduction.
- Incremental adoption of automation.
- Controlled tooling upgrades and maintenance.
- Improved verification evidence integrity.
- Preservation of developer authority.

### Negative Consequences

- Exact toolchain pins require deliberate upgrade maintenance.
- Required development tools introduce installation prerequisites.
- Rust Edition 2024 establishes a newer compiler compatibility baseline.
- Initial Rust version requirements may restrict older compiler usage.
- Mandatory aliases require configuration and verification maintenance.
- Strict Clippy verification may require remediation following compiler upgrades.
- Explicit lint exceptions require additional engineering review.
- Version-pinned `git-cliff` requires independent version maintenance.
- Changelog parsing and version recommendations require fixture verification.
- Manual commit validation remains dependent on consistent developer review.
- Optional editor integrations require maintenance as editor tooling evolves.
- Specialized testing, security, and CI requirements remain separate future implementation responsibilities.

These consequences shall be managed through focused tooling implementation, documented development prerequisites, proportionate verification, controlled maintenance, and explicit developer authorization.

## Implementation Considerations

This ADR shall establish the foundational development tooling requirements before significant SQTree capability implementation begins.

Authorized workspace initialization shall establish the approved Rust toolchain, workspace package metadata, mandatory aliases, formatting configuration, baseline shared lint policy, documentation verification, and applicable development documentation.

The following numerical values shall remain subject to explicit selection during their applicable implementation planning:

- Exact stable Rust development toolchain version.
- Initial numerical package Rust version requirement aligned with the selected development compiler.
- Exact `git-cliff` version.

The public MSRV shall remain subject to appropriate compatibility review and verification before public release.

The initial complete `cliff.toml` configuration shall be established through authorized tooling implementation.

Its behavior shall be verified against controlled histories covering initial version recommendations, stable and pre-1.0 version progression, breaking change preservation, public deprecations, maintenance release lines, and prerelease handling.

The following specialized requirements shall remain subject to their respective architectural decisions:

- Rust implementation standards.
- Production error and panic handling restrictions.
- Additional unsafe Rust architecture and safety requirements.
- External dependency governance.
- Public API compatibility verification.
- Supported database versions and capabilities.
- Supported platform and compilation target matrices.
- Supported Cargo feature combinations.
- Specialized testing frameworks.
- Property-based testing and fuzz testing.
- Code coverage requirements.
- Performance benchmarking requirements.
- Dependency vulnerability auditing.
- Dependency license auditing.
- Database integration environment orchestration.
- Automated commit message validation.
- Git hook implementation.
- Continuous integration workflows.
- Build caching.
- Publication authentication.
- Release automation.
- Reproducible binary artifact requirements.

Before workspace initialization begins, the remaining applicable architectural prerequisites shall receive explicit review.

Tooling requirements shall not be used as justification to bypass unresolved architectural decisions required by the intended implementation scope.

Illustrative configuration placeholders shall be replaced with approved actual values before integration-ready files are produced.

Acceptance of this ADR shall not independently authorize tool installation, environment modifications, workspace initialization, additional dependency introduction, branch operations, automated enforcement, release tag creation, or package publication.

## Verification

Compliance with this ADR shall be evaluated through development environment inspection, toolchain verification, configuration review, alias execution, architecture and dependency review, formatting verification, lint verification, documentation verification, controlled changelog fixture testing, development documentation review, and applicable implementation acceptance evidence.

Verification shall establish that:

- The approved foundational development tool set is available.
- The authoritative development toolchain identifies an exact stable Rust release.
- Required Rust toolchain components are available.
- `rust-toolchain.toml` contains the approved toolchain configuration.
- Rust Edition 2024 is centralized and inherited across workspace packages.
- Cargo resolver version 3 is explicitly configured.
- Initial package Rust version requirements are centralized and inherited.
- Unsupported public MSRV commitments are not introduced.
- `.cargo/config.toml` contains approved portable workspace configuration.
- All thirteen mandatory Cargo aliases are implemented.
- The formatting convenience alias is implemented.
- Alias identifiers follow the approved workspace naming convention.
- Alias definitions use argument arrays.
- Mandatory aliases preserve their exact underlying command semantics.
- Applicable alias success and failure behavior is verified.
- Architecture and dependency verification remains consistent with ADR 0004.
- Baseline quality gate semantics remain consistent with ADR 0013.
- Specialized verification requirements are established where applicable.
- Lockfile consistency is preserved during applicable authoritative verification.
- `rustfmt.toml` contains the approved stable formatting configuration.
- Formatting application remains distinct from formatting verification.
- Shared workspace lint configuration is inherited by applicable packages.
- Standard Clippy verification preserves the approved warning-denial requirement.
- Unsafe Rust code remains denied by default.
- Unsafe code exceptions receive applicable architectural approval.
- Lint suppressions remain justified and narrowly scoped.
- Documentation verification preserves ADR 0011 requirements.
- Optional editor configuration remains portable.
- Editor diagnostics do not replace mandatory workspace verification.
- The selected `git-cliff` version is explicitly approved and documented.
- The initial `cliff.toml` configuration preserves approved commit and release requirements.
- Changelog filtering preserves significant breaking changes.
- Automated version recommendations remain subject to independent review.
- Controlled changelog verification fixtures produce applicable expected outcomes.
- Actual release operations are not triggered by tooling configuration verification.
- Manual commit validation remains operational until approved automated enforcement is introduced.
- Future automation preserves the established semantic and architectural review requirements.
- Tooling configuration does not expose credentials or sensitive environment information.
- Tool installation and upgrades remain authorized and reviewable.
- Configuration responsibilities remain centralized and appropriately organized.
- Mandatory tooling implementation deadlines are satisfied.
- Development prerequisites and verification commands are accurately documented.
- Required tooling remains available before completion of dependent implementation responsibilities.
- Tooling verification results reflect actual observed evidence.
- Developer authority and existing implementation approval gates remain preserved.

Successful execution of individual development commands shall not independently establish complete architectural compliance, functional correctness, security, compatibility, release readiness, or implementation completion.

Initial tooling readiness shall be confirmed only after all applicable mandatory configuration, verification, documentation, acceptance, and integration requirements have been satisfied.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0014 — Branching Strategy](0014_branching_strategy.md)
- [ADR 0015 — Commit Conventions](0015_commit_conventions.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [The Rustup Book — Toolchain Overrides](https://rust-lang.github.io/rustup/overrides.html)
- [The Rustup Book — Profiles](https://rust-lang.github.io/rustup/concepts/profiles.html)
- [The Rust Edition Guide — Rust 2024](https://doc.rust-lang.org/edition-guide/rust-2024/index.html)
- [The Cargo Book — Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- [The Cargo Book — Configuration](https://doc.rust-lang.org/cargo/reference/config.html)
- [The Cargo Book — Dependency Resolver](https://doc.rust-lang.org/cargo/reference/resolver.html)
- [The Cargo Book — Rust Version](https://doc.rust-lang.org/cargo/reference/rust-version.html)
- [The Cargo Book — cargo metadata](https://doc.rust-lang.org/cargo/commands/cargo-metadata.html)
- [The Cargo Book — cargo tree](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)
- [The Cargo Book — cargo install](https://doc.rust-lang.org/cargo/commands/cargo-install.html)
- [Rustfmt Documentation](https://github.com/rust-lang/rustfmt)
- [The Clippy Book](https://doc.rust-lang.org/clippy/)
- [The Rustdoc Book](https://doc.rust-lang.org/rustdoc/)
- [rust-analyzer Documentation](https://rust-analyzer.github.io/book/)
- [Git Hooks Documentation](https://git-scm.com/docs/githooks)
- [git-cliff Documentation](https://git-cliff.org/docs/)
- [git-cliff Git Configuration](https://git-cliff.org/docs/configuration/git/)
- [git-cliff Bump Configuration](https://git-cliff.org/docs/configuration/bump/)
