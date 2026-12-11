# ADR 0016 — Versioning and Release Strategy

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires a consistent versioning and release strategy that preserves compatibility, architectural integrity, dependency alignment, release traceability, and controlled software distribution throughout its development lifecycle.

ADR 0002 establishes a unified workspace architecture and coordinated package versioning across SQTree's workspace members.

ADR 0004 establishes explicit internal crate dependency boundaries and centralized workspace dependency declarations.

ADR 0013 establishes an implementation lifecycle based on approved requirements, explicit implementation authorization, objective verification, formal acceptance, and controlled repository integration.

ADR 0014 establishes a protected-main branching strategy with conditional release maintenance branches, hotfix procedures, and controlled correction propagation.

ADR 0015 establishes a Conventional Commits profile supporting semantic change classification, architectural traceability, explicit breaking change declarations, and automated changelog generation.

These decisions require complementary versioning and release governance defining how accepted implementation changes become identifiable, compatible, verified, and distributable SQTree releases.

The release strategy shall distinguish workspace initialization, implementation completion, repository integration, release readiness, publication authorization, and confirmed release completion.

The strategy shall accommodate SQTree's initial development period while establishing a sustainable foundation for stable public releases and future release maintenance.

## Decision Drivers

- Unified workspace versioning.
- Predictable semantic version progression.
- Explicit public compatibility commitments.
- Compatibility-preserving patch releases.
- Controlled breaking changes and deprecation.
- Consistent internal dependency version alignment.
- Clear prerelease and stable release distinctions.
- Reproducible release source identification.
- Automated and reviewable changelog generation.
- Coordinated crate publication.
- Dependency-aware publication ordering.
- Objective release verification.
- Prevention of accidental or premature publication.
- Safe handling of partial publication and defective releases.
- Sustainable release maintenance.
- Clear consumer migration guidance.
- Preservation of developer authority.
- Compatibility with established SQTree architectural governance.

## Considered Alternatives

### Independent Crate Versioning

Assign and maintain independent semantic versions for each workspace package.

This approach allows individual packages to evolve and release according to their respective development requirements.

However, independent versioning introduces additional inter-crate compatibility matrices, dependency requirement coordination, release scheduling, and consumer integration complexity.

This approach does not align with the unified workspace versioning model established by ADR 0002.

### Hybrid Workspace Versioning

Maintain coordinated versions for selected workspace packages while allowing other packages to evolve through independent version sequences.

This approach provides flexibility where some components have distinct release requirements.

However, hybrid versioning introduces multiple versioning policies, additional release coordination responsibilities, and potentially inconsistent expectations concerning inter-crate compatibility.

The resulting complexity is not justified by SQTree's current architecture and development requirements.

### Unified Workspace Versioning

Maintain a single coordinated semantic version across all workspace packages within a particular repository state.

Centralize package version declarations and align internal dependency requirements with the coordinated workspace release version.

Publish eligible packages through explicitly approved, dependency-aware release plans.

This approach provides predictable package alignment, consistent release identification, simplified compatibility reasoning, and direct integration with SQTree's existing architectural governance.

Its disadvantages include coordinated release overhead, reduced independent crate upgrade flexibility, and the possibility of publishing new package versions without direct changes to every package.

This approach provides the preferred balance between architectural consistency, compatibility governance, release traceability, and long-term maintainability.

## Decision

SQTree shall adopt unified workspace versioning governed by Semantic Versioning 2.0.0, explicit compatibility requirements, coordinated crate publication, objective release verification, controlled release maintenance, and authorized publication procedures.

### 1. Versioning and Release Governance Principles

All versioning and release activities shall conform to the following principles:

- Maintain coordinated workspace package versions.
- Preserve established compatibility commitments.
- Apply semantic version increments according to actual changes.
- Explicitly declare breaking changes.
- Provide appropriate deprecation and migration guidance.
- Preserve immutable published package version identities.
- Maintain traceable release source references.
- Generate and review meaningful release documentation.
- Publish only eligible and explicitly authorized packages.
- Respect internal crate dependency boundaries.
- Verify release candidates objectively.
- Distinguish release readiness from publication authorization.
- Confirm actual publication outcomes before declaring a release complete.
- Preserve developer authority over release and publication operations.

Implementation acceptance and repository integration shall not independently establish release readiness or authorize publication.

Version assignment shall not independently establish implementation completeness, compatibility, release readiness, or production readiness.

### 2. Unified Workspace Versioning

#### 2.1. Coordinated Package Versions

All eight SQTree workspace packages shall share one coordinated package version within a particular repository state.

| Package          | Versioning Responsibility      |
| ---------------- | ------------------------------ |
| `sqtree`         | Inherit the workspace version. |
| `sqtree-cli`     | Inherit the workspace version. |
| `sqtree-core`    | Inherit the workspace version. |
| `sqtree-query`   | Inherit the workspace version. |
| `sqtree-orm`     | Inherit the workspace version. |
| `sqtree-migrate` | Inherit the workspace version. |
| `sqtree-pgsql`   | Inherit the workspace version. |
| `sqtree-mysql`   | Inherit the workspace version. |

Independent package version sequences shall not constitute part of the approved workspace versioning model.

Different maintained release lines may contain different coordinated workspace versions.

Unified workspace versioning shall not independently require every workspace member to be publicly distributed.

#### 2.2. Authoritative Version Declaration

The root workspace manifest shall provide the authoritative package version through Cargo workspace package inheritance.

An illustrative root manifest declaration is:

```toml
[workspace.package]
version = "0.1.0"
```

Workspace member manifests shall inherit the version through the applicable package configuration.

For example:

```toml
[package]
name = "sqtree-core"
version.workspace = true
```

Individual workspace packages shall not independently duplicate or override the authoritative package version.

Actual manifest creation and configuration shall remain subject to authorized workspace initialization.

#### 2.3. Version Consistency

Applicable release version identifiers shall remain consistent across:

- The authoritative workspace package version.
- Inherited member package versions.
- Internal dependency version requirements.
- Resolved workspace package entries in `Cargo.lock`.
- The designated Git release tag.
- Release-specific changelog entries.
- Package metadata.
- CLI version reporting.
- Supporting release documentation.

Version identifiers should be derived from authoritative package metadata wherever practical.

Unnecessary independent hardcoded software version identifiers shall be avoided.

### 3. Initial Workspace Version

The initial SQTree workspace version shall be:

```text
0.1.0
```

This version shall represent the initial unpublished development state.

The initial version shall be assigned during authorized workspace initialization.

Workspace initialization shall not independently authorize:

- Public package publication.
- Git release tag creation.
- Public release announcements.
- Claims of completed product functionality.
- Claims of stable public API compatibility.

The initial intended normal public release version shall be `0.1.0`, subject to successful completion of its approved release requirements.

Any subsequent adjustment to the first intended release version shall receive appropriate release planning approval.

### 4. Semantic Versioning

#### 4.1. Version Specification

SQTree shall adopt Semantic Versioning 2.0.0.

Normal versions shall follow the structure:

```text
<major>.<minor>.<patch>
```

Version components shall follow the applicable Semantic Versioning numerical and formatting requirements.

Version progression shall reflect the compatibility implications and semantic outcomes of the complete release change set.

#### 4.2. Stable Version Progression

Beginning with version `1.0.0`, the following version increment requirements shall apply.

| Increment | Required Condition                                                                     | Illustrative Progression |
| --------- | -------------------------------------------------------------------------------------- | ------------------------ |
| MAJOR     | Incompatible public contract changes.                                                  | `1.4.2` to `2.0.0`       |
| MINOR     | Backward-compatible public functionality or public API deprecation.                    | `1.4.2` to `1.5.0`       |
| PATCH     | Backward-compatible defect corrections and appropriate compatible maintenance changes. | `1.4.2` to `1.4.3`       |

The highest applicable compatibility requirement shall determine the minimum version increment for a release.

Lower-order version components shall be reset according to Semantic Versioning requirements when a higher-order component is incremented.

#### 4.3. Pre-1.0 Version Progression

SQTree shall apply a stricter compatibility policy during major version zero development.

| Change Classification                                        | Required Progression               | Illustrative Progression |
| ------------------------------------------------------------ | ---------------------------------- | ------------------------ |
| New public functionality                                     | MINOR                              | `0.3.2` to `0.4.0`       |
| Breaking change                                              | MINOR                              | `0.3.2` to `0.4.0`       |
| Public API deprecation                                       | MINOR                              | `0.3.2` to `0.4.0`       |
| Backward-compatible defect correction                        | PATCH                              | `0.3.2` to `0.3.3`       |
| Appropriate compatibility-preserving performance improvement | PATCH                              | `0.3.2` to `0.3.3`       |
| Internal maintenance only                                    | No independently required release. | May remain at `0.3.2`.   |
| Approved stable maturity milestone                           | Explicit transition to `1.0.0`.    | `0.x.y` to `1.0.0`       |

Patch releases shall preserve applicable compatibility commitments during pre-1.0 development.

Breaking changes shall not be introduced through ordinary patch releases.

A breaking change during major version zero development shall not independently require transition to `1.0.0`.

Internal maintenance changes may be included in an authorized release without independently determining its version increment.

#### 4.4. Release Version Determination

Version changes shall ordinarily occur through authorized release preparation rather than after every implementation unit.

The release version shall be determined through review of:

- The previous applicable released version.
- The complete intended release change set.
- New public functionality.
- Defect corrections.
- Public deprecations.
- Compatibility implications.
- Breaking change declarations.
- Applicable release line requirements.

Commit classifications and automated version recommendations shall support version determination but shall not independently authorize or conclusively determine a release version.

Unpublished development builds may temporarily share the numerical version of an existing published release.

Such builds shall remain distinguishable from the official release through their repository state and source revision where necessary.

Modified development builds shall not be distributed or represented as the original immutable published release.

### 5. Stable Version 1.0.0

The transition to version `1.0.0` shall constitute an explicitly approved stability milestone.

The transition shall not be triggered automatically by:

- A particular development duration.
- A particular number of commits.
- A particular number of implementation units.
- An arbitrary implementation completion percentage.
- A breaking change classification.
- An automated version recommendation.

The first stable release shall require:

- Completion of the approved initial stable product scope.
- Explicitly documented public API contracts.
- Established compatibility boundaries for supported public interfaces.
- Established CLI and migration language contracts where applicable.
- Verified supported database versions and capabilities.
- Verified supported platforms, feature configurations, and Rust toolchain requirements.
- Completed applicable functional, integration, regression, and security verification.
- Complete public documentation and usage examples.
- Established compatibility and deprecation procedures.
- Appropriate consumer migration guidance.
- Verified packaging, installation, and distribution procedures.
- Explicit stability review and release authorization.

The exact initial stable capability baseline shall be established through its respective approved product and release planning activities.

### 6. Prerelease Versions

#### 6.1. Prerelease Classification

SQTree may publish prereleases through the following approved stages.

| Stage             | Naming Pattern             | Responsibility                                         |
| ----------------- | -------------------------- | ------------------------------------------------------ |
| Alpha             | `<version>-alpha.<number>` | Early evaluation of evolving functionality.            |
| Beta              | `<version>-beta.<number>`  | Evaluation of substantially implemented release scope. |
| Release Candidate | `<version>-rc.<number>`    | Final release stabilization and verification.          |

Illustrative versions include:

```text
0.2.0-alpha.1
0.2.0-alpha.2
0.2.0-beta.1
0.2.0-rc.1
0.2.0
```

Prerelease stages shall remain optional.

A normal release shall not be required to pass through every prerelease stage.

#### 6.2. Prerelease Naming and Progression

Prerelease identifiers shall use the approved lowercase stage identifiers.

Numeric sequences shall begin at `1` for each stage and target version.

Subsequent published prereleases within the same stage and target version shall increment their numeric identifier.

All workspace packages shall share the corresponding coordinated prerelease version.

Previously published prerelease versions shall not be overwritten or reused for modified contents.

#### 6.3. Prerelease Verification

Prereleases may have a narrower approved capability scope than their intended normal release.

However, each prerelease shall satisfy its own approved acceptance criteria and applicable verification requirements.

Known limitations, incomplete target-release capabilities, and compatibility restrictions shall be communicated accurately.

Prerelease classification shall not independently authorize publication or permit bypassing required verification.

#### 6.4. Build Metadata

Semantic Versioning build metadata may be introduced through separately approved build identification requirements.

Build metadata shall not constitute part of SQTree's ordinary public release numbering convention.

Different build metadata identifiers shall not be used to circumvent published version immutability or replace required version increments.

### 7. Internal Dependency Version Requirements

#### 7.1. Exact Internal Version Alignment

Dependencies between SQTree workspace packages shall use exact version requirements aligned with the coordinated workspace package version.

Internal version requirements shall be centralized through workspace dependency declarations established by ADR 0004.

Local path dependencies may be combined with exact registry version requirements.

For example:

```toml
[workspace.dependencies]
sqtree-core = { path = "crates/sqtree-core", version = "=0.1.0" }
```

The illustrated dependency declaration shall not independently authorize its introduction during workspace initialization or capability implementation.

Only dependencies permitted by the approved crate dependency architecture shall be introduced.

#### 7.2. Coordinated Version Updates

Release preparation shall coordinate applicable internal dependency version requirements with the authoritative workspace version.

Prerelease dependency requirements shall identify the corresponding exact prerelease version.

Version alignment shall be verified before release publication.

Internal dependency declarations shall not retain obsolete exact version requirements that conflict with their intended coordinated workspace release.

#### 7.3. Dependency Resolution Boundaries

Exact internal dependency requirements shall intentionally prioritize coordinated SQTree package compatibility over independent crate upgrade flexibility.

Consumers may be required to align multiple directly selected SQTree package versions to satisfy the resulting dependency graph.

The possibility of downstream dependency resolution conflicts shall remain an acknowledged consequence of this policy.

Exact internal version requirements shall not automatically apply to third-party dependencies.

External dependency version requirements shall remain subject to their respective dependency governance.

This ADR shall not introduce or authorize additional crate dependency edges.

### 8. Public Compatibility Architecture

#### 8.1. Compatibility Domains

Compatibility assessment shall consider applicable established public contracts across the following domains.

| Domain             | Compatibility Responsibility                                              |
| ------------------ | ------------------------------------------------------------------------- |
| Rust APIs          | Public types, traits, functions, methods, and documented behavior.        |
| Cargo features     | Supported feature names, availability, and behavior.                      |
| Crate integration  | Established public inter-crate contracts.                                 |
| CLI                | Supported commands, arguments, exit codes, and documented output formats. |
| Migration language | Supported `.sqm` syntax and semantic behavior.                            |
| Migration state    | Documented migration history and integrity representations.               |
| SQL behavior       | Documented query compilation and execution guarantees.                    |
| Database support   | Established supported database versions and capabilities.                 |
| Platform support   | Established operating system and architecture support.                    |
| Rust toolchain     | Published Minimum Supported Rust Version requirements.                    |
| Configuration      | Documented user-facing configuration contracts.                           |

Concrete compatibility commitments within these domains shall be established through their applicable architectural and public contract decisions.

#### 8.2. Compatibility Boundaries

Compatibility governance shall protect established public contracts and documented guarantees.

Ordinary private implementation details shall not automatically constitute public compatibility commitments.

Compatibility assessment shall consider the actual externally observable implications of a change.

A defect correction shall not automatically be classified as compatibility-preserving merely because the previous behavior was unintended.

Changes affecting established consumer expectations shall receive appropriate compatibility review.

Undocumented behavior shall not be assumed safe to modify where doing so could materially affect an established public contract.

#### 8.3. Independent Format Versioning

Workspace software versions shall remain conceptually distinct from independently versioned data, language, metadata, or protocol formats.

Potential independently versioned formats may include:

- Migration language versions.
- Migration history schema versions.
- Persisted metadata format versions.
- Serialized configuration format versions.

Concrete format identifiers, compatibility policies, versioning algorithms, and transition mechanisms shall remain subject to their respective capability-specific architectural decisions.

### 9. Breaking Change Governance

#### 9.1. Breaking Change Approval

Breaking changes shall receive applicable architectural, public contract, implementation, verification, acceptance, and release approval.

Breaking change declarations shall follow ADR 0015.

A breaking change commit shall contain both the approved header indicator and explanatory `BREAKING CHANGE:` footer.

A breaking change declaration shall not independently authorize an incompatible modification.

#### 9.2. Breaking Change Version Progression

Breaking changes shall require:

- A MINOR increment during ordinary pre-1.0 development.
- A MAJOR increment beginning with stable version `1.0.0`.

Breaking changes shall not be silently introduced into patch releases.

Security urgency or correction priority shall not independently exempt an incompatible change from its required version progression.

#### 9.3. Breaking Change Documentation

Applicable breaking change documentation shall identify:

- The affected public contract.
- The nature of the incompatibility.
- Affected consumers or usage scenarios.
- Applicable replacement functionality.
- Required migration actions.
- Relevant compatibility restrictions.
- Known migration limitations.

Breaking changes shall remain visible within the corresponding release documentation and changelog.

### 10. Deprecation Governance

#### 10.1. Staged Deprecation

Established public functionality should ordinarily be deprecated before removal.

The deprecation lifecycle shall include:

1. Identification of the public contract proposed for deprecation.
2. Assessment of the rationale and compatibility implications.
3. Approval of the deprecation and applicable replacement approach.
4. Publication of the deprecated contract with appropriate documentation.
5. Provision of a reasonable migration opportunity.
6. Removal through an authorized compatibility-breaking release.

Deprecation shall not independently authorize removal.

#### 10.2. Deprecation Documentation

Deprecation documentation shall identify applicable information concerning:

- The affected public contract.
- The reason for deprecation.
- The recommended replacement.
- The version introducing the deprecation.
- The intended removal milestone, where established.
- Required migration instructions.
- Relevant limitations.

Rust APIs should use the standard deprecation attribute and appropriate Rustdoc documentation where applicable.

#### 10.3. Minimum Deprecation Lifecycle

During pre-1.0 development, deprecated functionality should ordinarily remain available through at least one prior published release containing its deprecation before removal, where reasonably practical.

Beginning with stable version `1.0.0`, public functionality shall ordinarily remain available through at least one backward-compatible minor release containing its deprecation before removal in a subsequent authorized major release.

Pre-1.0 removal shall occur through an appropriate compatibility-breaking minor release.

Stable removal shall occur through an appropriate compatibility-breaking major release.

The minimum deprecation lifecycle shall not prevent longer migration periods where justified by consumer requirements.

No universal calendar-based deprecation period shall be established by this ADR.

#### 10.4. Exceptional Removal

Exceptional immediate removal may be considered where justified by serious security, correctness, or legal requirements.

Such removal shall require explicit approval, appropriate version classification, and applicable migration or mitigation guidance.

Exceptional removal shall not independently authorize release publication.

### 11. Git Release Tags

#### 11.1. Release Tag Naming

Git release tags shall follow the pattern:

```text
v<major>.<minor>.<patch>[-<prerelease>]
```

Illustrative release tags include:

```text
v0.1.0
v0.2.0-alpha.1
v0.2.0-beta.1
v0.2.0-rc.1
v0.2.0
v1.0.0
```

The `v` prefix shall belong to the Git release tag rather than the package semantic version.

#### 11.2. Release Tag Identity

Release tags shall use annotated Git tags.

Each release tag shall identify the exact verified and accepted release source revision.

Established release tags shall remain immutable during ordinary release operations.

Release tags shall not be:

- Moved to different source revisions.
- Reused for modified release contents.
- Created solely because a package version exists.
- Used to identify source contents differing from the corresponding release candidate.

Exceptional repository recovery shall remain subject to separately authorized recovery procedures.

Cryptographic tag signing requirements shall remain subject to subsequent identity and security governance.

#### 11.3. Relationship with Release Branches

Release branches shall remain governed by ADR 0014.

Release branches shall identify development or maintenance lines.

Release tags shall identify particular release source revisions.

A release branch shall not substitute for an exact release source reference.

Creation of a release branch or release tag shall not independently establish successful package publication.

### 12. Changelog Governance

#### 12.1. Centralized Changelog

SQTree shall maintain one authoritative project-level changelog:

```text
CHANGELOG.md
```

The changelog shall document meaningful release changes across the coordinated workspace.

Crate-specific documentation may provide additional relevant detail but shall not replace the authoritative project release changelog.

#### 12.2. Changelog Generation

SQTree shall use the planned `git-cliff` tooling for structured changelog generation.

Changelog generation shall consume applicable repository history and semantic commit classifications established by ADR 0015.

Generated changelog contents shall receive review before release acceptance.

Automated changelog generation shall not independently establish release accuracy, compatibility, or publication authorization.

Automated version recommendations shall be reviewed against the actual release change set and applicable Semantic Versioning requirements.

#### 12.3. Changelog Organization

The changelog shall distinguish unreleased changes from versioned releases.

Versioned entries shall identify their corresponding release version and release date.

An illustrative changelog organization is:

```markdown
# Changelog

## Unreleased

## 0.2.0 — YYYY-MM-DD

### Breaking Changes

### Features

### Bug Fixes

### Performance

### Deprecations

## 0.1.0 — YYYY-MM-DD

### Features
```

The illustrated categories shall not independently establish the final `git-cliff` template or require empty sections.

#### 12.4. Changelog Inclusion Policy

| Change Classification                 | Required Treatment                                             |
| ------------------------------------- | -------------------------------------------------------------- |
| Breaking changes                      | Preserve explicit visibility.                                  |
| Security-relevant corrections         | Represent appropriately.                                       |
| User-visible functionality            | Include.                                                       |
| User-visible defect corrections       | Include.                                                       |
| User-visible performance improvements | Include.                                                       |
| Public deprecations                   | Include.                                                       |
| User-facing documentation changes     | Include where meaningful.                                      |
| Refactoring                           | Include where externally relevant.                             |
| Dependency changes                    | Include when behavior, compatibility, or security is affected. |
| Internal testing and formatting       | Normally exclude from public release entries.                  |
| Internal CI and maintenance           | Normally exclude from public release entries.                  |
| Reverts                               | Evaluate their actual effect on released functionality.        |

Commit types shall not independently determine whether important compatibility, security, or behavioral information may be omitted.

Breaking changes shall not be silently excluded through changelog filtering.

Security-related release documentation shall remain accurate while respecting applicable security disclosure requirements.

#### 12.5. Release History Integrity

Changelog generation shall:

- Select the appropriate previous release reference for the affected release line.
- Distinguish release maintenance from unrelated development history.
- Avoid unnecessary duplication of changes across prerelease iterations.
- Preserve historical released entries.
- Identify applicable compatibility implications.
- Preserve meaningful migration guidance.
- Avoid representing unpublished versions as completed releases.

Historical release documentation shall not be silently rewritten to conceal previous compatibility changes or release failures.

#### 12.6. Deferred Changelog Configuration

The following requirements shall remain subject to subsequent tooling and release implementation decisions:

- Exact `cliff.toml` configuration.
- Final commit parsing and grouping rules.
- Changelog formatting templates.
- Release reference selection mechanisms.
- Prerelease handling.
- Version recommendation configuration.
- Changelog generation commands.
- Automated validation and enforcement.

This ADR shall not independently authorize installation or configuration of `git-cliff`.

### 13. Crate Publication Architecture

#### 13.1. Intended Public Registry

The intended primary public Rust package registry shall be `crates.io`.

Alternative registry distribution shall require separate justification and authorization.

Package name availability, ownership, and publication permissions shall be verified before actual publication.

Packages shall not be published solely to reserve their intended names.

CLI binary distribution mechanisms shall remain subject to their respective architectural and distribution decisions.

#### 13.2. Initial Publication Restrictions

Workspace initialization shall explicitly prevent accidental publication of SQTree packages.

The following package configuration may be used to establish publication restrictions:

```toml
[package]
publish = false
```

Equivalent approved workspace-inherited configuration may be considered where appropriate.

Publication restrictions shall be changed only for packages included in an explicitly approved release plan.

Incomplete scaffolding or placeholder functionality shall not be published as an implemented and usable SQTree capability.

#### 13.3. Publication Eligibility

Workspace membership shall not independently establish publication eligibility.

A package shall become eligible for publication only when:

- Its approved release capability scope is complete.
- Its applicable architectural requirements are satisfied.
- Required public contracts are documented.
- Applicable verification requirements have passed.
- Required internal registry dependencies are available or included in an approved coordinated publication plan.
- Package metadata and licensing requirements are satisfied.
- Package contents have been reviewed.
- Publication eligibility has been explicitly approved.

Actual publication shall require separate publication authorization.

#### 13.4. Publication Set Closure

The approved publication package set shall remain dependency-closed.

Internal registry dependencies required by published packages shall either:

- Be included in the coordinated publication set; or
- Already be available at their required version.

Publication eligibility shall consider the actual packaged dependency declarations, including applicable optional and target-specific dependencies.

Disabling a feature shall not independently establish that a corresponding packaged registry dependency can be ignored.

Development and build dependency requirements shall be evaluated according to their actual packaging and verification implications.

The publication plan shall preserve the dependency boundaries established by ADR 0004.

#### 13.5. Partial Workspace Publication

The first public release shall not be required to include every workspace member.

Packages that are not eligible for publication may remain unpublished.

Unpublished packages shall retain their coordinated workspace versions and applicable publication restrictions.

A package shall not be excluded from the publication set where doing so would make an approved published package's required registry dependencies unavailable.

The first public publication set shall be established through its respective approved release plan.

#### 13.6. Coordinated Maintained Package Releases

Once a package becomes part of the maintained public SQTree package set, it shall ordinarily participate in subsequent normal coordinated releases.

Coordinated publication may introduce a new package version even when that package has no direct functional changes.

This requirement shall preserve unified workspace versioning and exact internal dependency alignment.

Permanent withdrawal of a previously maintained public package shall require a separately approved compatibility and lifecycle decision.

### 14. Crate Publication Ordering

#### 14.1. Dependency-First Publication

SQTree packages shall be published in an order consistent with their applicable registry dependency requirements.

The default publication tiers derived from the accepted normal internal dependency architecture shall be:

| Tier | Packages                                       |
| ---- | ---------------------------------------------- |
| 1    | `sqtree-core`                                  |
| 2    | `sqtree-query`, `sqtree-pgsql`, `sqtree-mysql` |
| 3    | `sqtree-orm`, `sqtree-migrate`                 |
| 4    | `sqtree`                                       |
| 5    | `sqtree-cli`                                   |

Packages within a tier shall not require an arbitrary ordering where no applicable dependency relationship exists between them.

The publication tiers shall represent the intended architectural ordering rather than a permanently hardcoded publication command sequence.

#### 14.2. Actual Dependency Verification

The release plan shall inspect the actual dependency graph and packaged dependency requirements.

Applicable optional, target-specific, development, and build dependencies shall be evaluated.

The resulting publication order shall ensure that required registry dependencies become available before their dependents require them.

A conceptual publication tier diagram shall not independently establish that a particular package set can be successfully published.

#### 14.3. Publication Confirmation

Individual package publication shall initially be confirmed before progressing to dependent package publication.

Required registry availability shall be verified where subsequent package publication depends on it.

Automated multi-package publication may be introduced through separately approved release tooling.

Automation shall preserve dependency ordering, verification requirements, failure handling, and developer authorization.

### 15. Release Lifecycle

#### 15.1. Release Milestones

SQTree shall establish the following coordinated release lifecycle.

| Milestone                 | Required Responsibility                                                                                |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| Release proposal          | Establish the intended release objective, version, scope, and package set.                             |
| Release planning          | Approve compatibility assessment and verification requirements.                                        |
| Release preparation       | Coordinate package versions, dependency requirements, manifests, changelog, and release documentation. |
| Release verification      | Verify the intended release candidate and applicable package contents.                                 |
| Release acceptance        | Review verification evidence and approve release readiness.                                            |
| Release integration       | Authorize and integrate verified release preparation changes.                                          |
| Publication authorization | Explicitly authorize applicable tag creation, package publication, and public release operations.      |
| Publication               | Execute authorized dependency-ordered distribution activities.                                         |
| Release confirmation      | Confirm all required publication and release documentation outcomes.                                   |

These milestones shall complement rather than replace the implementation approval gates established by ADR 0013.

Release preparation involving repository changes shall remain subject to applicable implementation planning, authorization, verification, acceptance, and integration requirements.

#### 15.2. Release Planning Requirements

An approved release plan shall establish applicable information concerning:

- Release objective.
- Intended semantic version.
- Previous applicable released version.
- Intended capability scope.
- Included corrections and improvements.
- Approved publication package set.
- Intended integration or maintenance branch.
- Compatibility assessment.
- Breaking changes and deprecations.
- Consumer migration requirements.
- Required verification strategy.
- Changelog and release documentation.
- Package contents and metadata review.
- Publication ordering.
- Registry prerequisites.
- Publication authentication requirements.
- Partial publication and recovery considerations.
- Required publication confirmation activities.

The intended release source revision shall be established and confirmed before publication.

#### 15.3. Release Preparation Scope

Release preparation shall not introduce unrelated capabilities or unauthorized architectural changes.

Version updates, dependency alignment, release metadata, changelog changes, and publication configuration shall remain within the approved release preparation scope.

Newly discovered defects or compatibility issues shall return to their applicable implementation approval requirements.

A release preparation activity shall not independently authorize an unrelated correction.

### 16. Definition of Release Ready

#### 16.1. Release Readiness Requirements

A release shall satisfy its applicable Definition of Release Ready before receiving publication authorization.

The Definition of Release Ready shall establish that:

- The release objective and intended version are approved.
- The release scope and publication package set are approved.
- Included implementation units satisfy their applicable Definition of Done.
- Architectural requirements remain satisfied.
- Workspace versions and internal dependency requirements are aligned.
- Applicable baseline quality gates have passed.
- Applicable feature, database, platform, and toolchain checks have passed.
- Applicable compatibility requirements are satisfied.
- Applicable security and dependency requirements are satisfied.
- Package contents, metadata, and licensing requirements have been reviewed.
- Available prepublication package verification has been completed.
- Dependency ordering and remaining registry prerequisites are established.
- Changelog, release documentation, and migration guidance are complete and accurate.
- The intended release candidate has been objectively verified.
- Known limitations are consistent with the approved release scope.
- Release readiness has been formally accepted.

Publication-stage checks that necessarily depend on newly published registry dependencies shall be explicitly identified within the approved release plan.

Such checks shall not be represented as passed before their results are observed.

Required publication-stage checks shall be completed before the affected package or coordinated release is declared successfully published.

Satisfying the Definition of Release Ready shall not replace explicit publication authorization.

#### 16.2. Release Candidate Integrity

The final integrated source revision intended for publication shall be confirmed against the verified release candidate.

Where integration or subsequent repository changes invalidate verification evidence, affected verification requirements shall be repeated before publication.

Release acceptance shall not permit distribution of materially different, unverified source contents.

### 17. Release Verification

#### 17.1. Baseline Quality Gates

The applicable baseline quality gates established by existing ADRs shall remain mandatory.

```bash
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo test --workspace --doc
cargo doc --workspace --no-deps
```

Corresponding Cargo aliases shall be established and used according to the applicable workspace and development tooling governance.

Architectural dependency verification requirements established by ADR 0004 shall remain applicable.

Successful baseline verification shall not independently establish complete release readiness.

#### 17.2. Release-Specific Verification

Release verification shall address applicable requirements across the following categories.

| Verification Category | Required Responsibility                                                   |
| --------------------- | ------------------------------------------------------------------------- |
| Architecture          | Preserve accepted architectural decisions.                                |
| Workspace versions    | Validate coordinated package version alignment.                           |
| Internal dependencies | Validate dependency requirements and boundaries.                          |
| Lockfile              | Confirm consistency with the intended release state.                      |
| Cargo features        | Verify approved supported feature configurations.                         |
| Database integration  | Verify applicable real database behavior.                                 |
| Platforms             | Verify approved supported targets.                                        |
| Rust compatibility    | Verify applicable toolchain and MSRV requirements.                        |
| Security              | Verify applicable security and dependency requirements.                   |
| Public compatibility  | Assess established public contract implications.                          |
| Packaging             | Review package contents, metadata, and packaging results.                 |
| Registry resolution   | Establish required registry dependency availability and resolution.       |
| Documentation         | Verify Rustdoc, changelog, release documentation, and migration guidance. |
| Repository state      | Confirm the exact intended release source revision.                       |

Exact supported feature combinations, database versions, platforms, Rust toolchain requirements, and security verification mechanisms shall remain subject to their respective architectural decisions.

Applicable verification requirements shall not be silently omitted merely because their implementation or execution is difficult.

#### 17.3. Package Verification

Applicable packages shall receive packaging and publication verification before actual distribution.

Representative Cargo verification commands include:

```bash
cargo package -p sqtree-core --list
cargo package -p sqtree-core
cargo publish -p sqtree-core --dry-run
```

The commands above shall constitute illustrative verification mechanisms rather than an approved universal publication sequence.

The approved verification workflow shall account for coordinated internal dependency versions that are not yet available in the public registry.

Where necessary, suitable approved workspace packaging or staging mechanisms shall establish prepublication verification of the candidate package set.

Checks requiring newly published registry dependencies shall be performed at their appropriate publication stage.

Required package verification shall not be bypassed to resolve publication ordering difficulties.

#### 17.4. Verification Evidence

Release verification status shall follow the evidence integrity requirements established by ADR 0013.

Required checks shall not be reported as passed without supporting evidence.

Unavailable verification shall remain pending or blocked unless the requirement is genuinely inapplicable.

Failed verification shall prevent the affected release activity from progressing until its requirements have been satisfied.

### 18. Release Integration and Publication Authorization

#### 18.1. Release Preparation Commits

Release preparation commits shall comply with ADR 0015.

A representative release preparation message is:

```text
chore(release): prepare version 0.2.0

Coordinate workspace package versions, internal dependency
requirements, and release documentation.

ADR: 0016
```

Release preparation classification shall not conceal independently significant functionality changes, defect corrections, architectural changes, or breaking changes.

Such changes shall retain their applicable semantic classification and architectural traceability.

#### 18.2. Publication Authorization

Actual release publication shall require explicit developer authorization.

Authorization shall identify applicable publication responsibilities, including:

- The intended release version.
- The exact intended source revision.
- The approved package set.
- The intended registry.
- Applicable release tag creation.
- Registry publication activities.
- Remote tag publication.
- Public release documentation and announcements.

Release readiness acceptance shall not independently authorize publication.

#### 18.3. Publication Sequence

Following applicable release acceptance, integration, verification confirmation, and publication authorization, the ordinary publication sequence shall be:

1. Confirm the exact verified release source revision and repository state.
2. Confirm registry prerequisites, package ownership, version availability, and the approved package set.
3. Create the authorized annotated release tag identifying the release source revision.
4. Publish eligible packages in verified dependency order.
5. Confirm individual package publication and required registry availability.
6. Complete applicable dependent package verification and publication.
7. Publish the release tag and final release documentation as authorized.
8. Confirm all required release outcomes.

The release tag should ordinarily remain local during coordinated package publication and be published to the remote repository after the required registry publication outcomes have been confirmed.

The exact Git and Cargo command sequence shall be established through the approved release plan.

#### 18.4. Publication Security

Publication credentials shall remain protected.

Authentication secrets, registry tokens, and equivalent sensitive credentials shall not be stored in repository source files, committed configuration, documentation examples, release logs, or commit messages.

Authentication mechanisms, credential storage, trusted publishing, and related publication security requirements shall remain subject to applicable security and tooling governance.

The engineering assistant shall not claim successful publication without supporting evidence.

### 19. Partial Publication and Release Recovery

#### 19.1. Non-Atomic Coordinated Publication

Coordinated publication of multiple SQTree packages shall not be assumed to constitute one atomic registry transaction.

Individual packages may become publicly available before all packages in the approved publication set have been successfully published.

The release process shall account for this possibility.

A partially published release shall not be represented as successfully completed.

#### 19.2. Publication Failure Handling

| Failure Condition                                                                       | Required Treatment                                                                                   |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Failure before registry publication                                                     | Correct the affected candidate through applicable authorization and repeat invalidated verification. |
| Failure after some packages have been published                                         | Record partial publication and stop uncontrolled progression.                                        |
| Transient publication failure                                                           | Investigate and resume from the same verified source revision where appropriate and authorized.      |
| Source correction required after publication                                            | Prepare an appropriately incremented release version.                                                |
| Significantly defective published package                                               | Evaluate an authorized corrective release or exceptional yanking.                                    |
| Registry publication completed but final documentation or remote tag publication failed | Preserve release identity and complete outstanding authorized operations.                            |

Recovery decisions shall consider actual registry state, published versions, package dependencies, compatibility implications, and consumer impact.

Recovery operations shall not silently substitute different source contents for the established release identity.

#### 19.3. Published Version Immutability

Previously published package versions shall not be overwritten or reused for modified package contents.

When a source correction is required after publication, an appropriate new version shall be established through approved release preparation.

The corrected coordinated release shall account for all affected published packages and exact internal dependency requirements.

A previously published subset shall not be silently ignored when evaluating recovery and subsequent coordinated publication.

#### 19.4. Yank Governance

Yanking shall constitute an exceptional release recovery operation rather than a routine rollback mechanism.

Yanking may be considered for:

- Accidental publication.
- Severe compatibility violations.
- Significantly defective packages.
- Serious security or correctness concerns.

Yanking shall not be represented as deleting the published package version or reversing every consequence of its publication.

Existing dependency resolutions may continue to reference a yanked version.

Yanking, unyanking, corrective publication, and exceptional repository recovery shall require explicit authorization.

Applicable consumer guidance shall accompany significant release withdrawal or correction decisions.

### 20. Release Status Lifecycle

Release status shall remain independent of ADR status and implementation unit status.

| Status              | Meaning                                                                            |
| ------------------- | ---------------------------------------------------------------------------------- |
| Proposed            | A release objective and candidate version have been introduced.                    |
| Planned             | Release scope, package set, and verification planning have been approved.          |
| Prepared            | Required release preparation deliverables have been produced.                      |
| Verified            | Applicable release-candidate verification has been completed.                      |
| Ready               | Release readiness has been formally accepted.                                      |
| Authorized          | Explicit publication authorization has been granted.                               |
| Publishing          | Authorized publication activities are underway.                                    |
| Partially Published | Some required publication outcomes have succeeded, while others remain incomplete. |
| Released            | All required publication and release confirmation outcomes have succeeded.         |
| Blocked             | A material prerequisite or unresolved failure prevents progression.                |
| Withdrawn           | A release has been explicitly withdrawn from recommended use.                      |

The ordinary release status progression shall be:

```text
Proposed
    ↓
Planned
    ↓
Prepared
    ↓
Verified
    ↓
Ready
    ↓
Authorized
    ↓
Publishing
    ↓
Released
```

Partially Published and Blocked statuses shall represent applicable incomplete or interrupted release conditions.

The release record shall preserve observed publication outcomes when a partially published release also becomes blocked.

Withdrawn status may apply following an explicitly authorized release withdrawal decision.

Withdrawal shall not independently establish that previously distributed artifacts have ceased to exist.

Failed verification, material release preparation changes, or unresolved publication problems shall require appropriate status reassessment.

Release status shall reflect actual completed activities and approved outcomes.

No dedicated release tracking system shall be required solely by this ADR.

### 21. Release Maintenance

#### 21.1. Default Maintained Release Line

SQTree shall maintain the latest normal major-minor release line by default.

Additional older release lines may receive continued maintenance when explicitly justified and approved.

Prerelease publication shall not independently establish an additional maintained normal release line.

This policy shall not establish a requirement to maintain every historical version.

#### 21.2. Release Branch Integration

Release branches shall follow the branching conventions established by ADR 0014.

For example:

```text
release/0.4
release/1.0
release/1.1
```

Release maintenance branches shall be created only when justified by applicable stabilization or maintenance requirements.

A release branch shall not be required solely because a normal release version exists.

#### 21.3. Maintenance Scope

Maintained release lines may receive:

- Compatible defect corrections.
- Security corrections.
- Compatibility-preserving performance improvements.
- Necessary documentation corrections.
- Approved dependency maintenance.

New unrelated capabilities and breaking changes shall ordinarily target the next appropriate release line.

Maintenance releases shall comply with their applicable Semantic Versioning and compatibility requirements.

#### 21.4. Correction Propagation

Applicable corrections shall be evaluated for propagation to `main` and other affected maintained release lines.

Forward-port and backport activities shall comply with ADRs 0014 and 0015.

Each affected target shall receive applicable independent verification, acceptance, and integration authorization.

Older release version declarations, internal dependency requirements, or changelog changes shall not blindly overwrite corresponding newer development state during correction propagation.

#### 21.5. Maintenance Lifecycle Boundaries

This ADR shall not establish:

- A fixed release cadence.
- A universal maintenance duration.
- A long-term support release designation.
- A guaranteed correction response time.
- A mandatory number of simultaneously maintained release lines.

Additional support commitments shall require justification and explicit approval.

Retirement of a maintained release line shall preserve applicable historical release references and follow approved release and branch cleanup governance.

### 22. Consumer Migration Guidance

Compatibility changes affecting SQTree consumers shall receive appropriate version migration documentation.

| Affected Domain              | Expected Migration Guidance                                         |
| ---------------------------- | ------------------------------------------------------------------- |
| Rust APIs                    | Replacement types, traits, functions, methods, and usage examples.  |
| Cargo features               | Updated feature identifiers or dependency declarations.             |
| CLI                          | Replacement commands, arguments, or documented output expectations. |
| Migration language           | Required `.sqm` syntax or semantic modifications.                   |
| Migration history            | Supported transition procedures and integrity implications.         |
| Configuration                | Updated configuration options or formats.                           |
| Database behavior            | Relevant behavioral and compatibility modifications.                |
| Rust toolchain and platforms | Updated supported environment requirements.                         |

Migration guidance shall identify applicable affected versions, prerequisites, required actions, compatibility risks, and known limitations.

Data and schema transition guidance shall not claim atomicity, reversibility, or lossless migration without established implementation guarantees.

Release migration documentation shall remain distinct from implementing automated migration capabilities within `sqtree-migrate`.

### 23. Prospective Adoption and Developer Authority

#### 23.1. Policy Adoption

The versioning and release policy established by this ADR shall become authoritative upon formal acceptance.

Actual version configuration, release preparation, tag creation, package publication, and release distribution shall remain subject to their applicable authorization requirements.

| Responsibility                               | Adoption Milestone                                                  |
| -------------------------------------------- | ------------------------------------------------------------------- |
| Semantic Versioning and compatibility policy | Formal ADR acceptance.                                              |
| Initial workspace version decision           | Formal ADR acceptance.                                              |
| Actual package version configuration         | Authorized workspace initialization.                                |
| Internal dependency version requirements     | Authorized introduction or modification of applicable dependencies. |
| Publication restrictions                     | Authorized workspace initialization.                                |
| Changelog configuration                      | Authorized development tooling implementation.                      |
| Release tag conventions                      | First applicable authorized release.                                |
| Public package publication                   | Approved and explicitly authorized release.                         |
| Automated release enforcement                | Separately authorized implementation.                               |

Acceptance of this ADR shall not independently require a package version increment or release tag.

#### 23.2. Preservation of Existing Governance

Repository changes introducing this ADR and subsequent release-related implementation shall comply with the accepted commit conventions established by ADR 0015.

Operational branching policy activation shall remain governed by ADR 0014.

Implementation planning, authorization, verification, acceptance, and integration shall remain governed by ADR 0013.

Existing accepted architectural records and legitimate repository history shall remain preserved.

#### 23.3. Developer Authority

The project developer shall retain explicit authority over:

- Release scope and version approval.
- Compatibility and breaking change approval.
- Publication package selection.
- Release readiness acceptance.
- Release tag creation and remote publication.
- Registry publication.
- Release announcements.
- Release maintenance commitments.
- Corrective release authorization.
- Yank and unyank operations.
- Exceptional release recovery procedures.

The engineering assistant may propose release plans, version recommendations, verification commands, changelog structures, publication sequences, and recovery approaches.

Proposing such activities shall not independently authorize or establish their execution.

No claim of release verification, publication, registry availability, or completed release status shall be introduced without supporting evidence.

## Rationale

Unified workspace versioning preserves SQTree's established modular workspace architecture while providing predictable package alignment and coordinated release identification.

Semantic Versioning provides an established mechanism for communicating functionality, corrections, and compatibility implications to consumers.

A stricter pre-1.0 versioning policy preserves patch-level compatibility and provides predictable dependency behavior during initial development without prematurely committing to stable public APIs.

An explicitly approved transition to version `1.0.0` ensures that stable maturity reflects established product scope, compatibility commitments, objective verification, and distribution readiness rather than arbitrary development milestones.

Exact internal dependency version requirements reinforce coordinated package alignment and reduce ambiguity concerning inter-crate version relationships.

Defined compatibility domains, explicit breaking change declarations, staged deprecation, and consumer migration guidance provide a consistent framework for evolving public contracts.

Annotated release tags and immutable published version identities establish traceable relationships between source revisions and distributed artifacts.

Centralized changelog generation through `git-cliff` complements the approved commit conventions while preserving human review of actual release implications.

Explicit publication eligibility and dependency-closed package selection prevent premature distribution of incomplete capabilities.

Dependency-first publication respects the approved crate architecture and supports coordinated registry distribution.

A separate release lifecycle and Definition of Release Ready distinguish implementation completion from coordinated software distribution readiness.

Partial publication recovery and exceptional yank governance address the non-atomic nature of multi-package publication without compromising published version integrity.

Maintaining the latest normal release line by default provides a sustainable initial maintenance model while allowing additional support commitments when justified.

Together, these decisions establish a coherent versioning and release strategy suitable for SQTree's architecture, initial development period, and future stable releases.

## Consequences

### Positive Consequences

- Consistent workspace-wide package versions.
- Predictable semantic version progression.
- Compatibility-preserving pre-1.0 patch releases.
- Explicit stable release maturity requirements.
- Clear prerelease classification.
- Coordinated internal dependency versions.
- Explicit compatibility and deprecation governance.
- Traceable breaking changes and consumer migration guidance.
- Immutable release source and package version identities.
- Centralized and structured changelog documentation.
- Prevention of accidental scaffold publication.
- Controlled publication eligibility.
- Predictable dependency-aware publication ordering.
- Objective release readiness requirements.
- Explicit publication and recovery authorization.
- Sustainable initial release maintenance responsibilities.
- Preservation of developer authority.

### Negative Consequences

- Coordinated release preparation requires additional version alignment activities.
- Unchanged public packages may require new coordinated versions.
- Exact internal dependency requirements reduce independent crate upgrade flexibility.
- Consumers selecting multiple incompatible SQTree package versions may encounter dependency resolution conflicts.
- Release publication requires coordination across multiple registry operations.
- Partial publication may temporarily expose an incomplete coordinated package set.
- Some package verification activities depend on registry availability.
- Compatibility assessment and deprecation requirements introduce additional engineering responsibilities.
- Multiple maintained release lines require correction propagation and independent verification.
- Changelog generation requires configuration and manual review.
- Release tooling and publication security mechanisms require subsequent implementation and maintenance.

These consequences shall be managed through approved release planning, dependency-aware verification, controlled publication, accurate release status reporting, and explicit developer authorization.

## Implementation Considerations

This ADR shall establish the initial versioning and release governance before significant SQTree implementation begins.

Authorized workspace initialization shall establish:

- The initial workspace version of `0.1.0`.
- Centralized workspace package version inheritance.
- Applicable package publication restrictions.
- Consistent resolved workspace version information.

Applicable internal dependency version requirements shall be introduced only when their associated dependency relationships are authorized.

The following specialized requirements shall remain subject to subsequent architectural decisions:

- Exact development and release tooling configuration.
- Cargo alias identifiers and specifications.
- `git-cliff` configuration and changelog templates.
- Automated version recommendation mechanisms.
- Automated release preparation workflows.
- Automated package publication mechanisms.
- Registry authentication and trusted publishing configuration.
- Cryptographic commit and release tag signing.
- Supported database versions and capabilities.
- Supported platform and architecture matrices.
- Supported Cargo feature combinations.
- Minimum Supported Rust Version policy.
- Security auditing and vulnerability management.
- Public API design and compatibility standards.
- Migration language and persistent format versioning.
- Binary distribution mechanisms.
- Long-term release support requirements.
- Continuous integration and release automation.

The approved Cargo toolchain and package publication workflow shall be evaluated before implementing release automation.

Actual package name availability, ownership, publication permissions, packaging behavior, and exact internal dependency resolution shall be verified during their applicable implementation or release preparation activities.

All example version progressions, prerelease identifiers, dependency declarations, release branch names, changelog entries, and publication package selections presented within this ADR shall remain illustrative unless explicitly established as approved policy.

Acceptance of this ADR shall not independently authorize workspace initialization, dependency introduction, release tooling implementation, release tag creation, package publication, release announcements, or production deployment.

## Verification

Compliance with this ADR shall be evaluated through workspace manifest review, internal dependency verification, compatibility assessment, release plan review, changelog inspection, package verification, repository state confirmation, publication evidence, and applicable approval records.

Verification shall establish that:

- All workspace packages inherit their coordinated authoritative version.
- The initial workspace version is configured as `0.1.0` during authorized initialization.
- Version assignment is not confused with public release completion.
- Semantic Versioning requirements are preserved.
- Pre-1.0 patch releases preserve applicable compatibility commitments.
- Stable version progression reflects actual public compatibility implications.
- Transition to version `1.0.0` receives explicit stability review and authorization.
- Prerelease identifiers follow approved stage and sequence conventions.
- Internal SQTree dependency requirements use exact coordinated versions.
- Internal dependency declarations preserve accepted crate dependency boundaries.
- Public compatibility implications are explicitly evaluated.
- Breaking changes receive appropriate version increments and declarations.
- Public deprecations follow applicable lifecycle requirements.
- Required consumer migration guidance is complete and accurate.
- Release tags use approved naming and annotated tag conventions.
- Established release source identities remain immutable.
- The centralized changelog accurately represents applicable release changes.
- Breaking changes and relevant security information remain appropriately visible.
- Automated version recommendations receive independent review.
- Initial package publication restrictions prevent accidental distribution.
- Publication eligibility is explicitly established.
- Publication package sets remain dependency-closed.
- Maintained public packages participate in coordinated release versions.
- Publication ordering respects actual packaged dependency requirements.
- Applicable baseline and release-specific quality gates have passed.
- Required prepublication and publication-stage package verification is completed.
- Verification results accurately reflect observed evidence.
- The exact release source revision is confirmed before publication.
- Release readiness receives explicit acceptance.
- Publication receives separate explicit authorization.
- Partial publication is accurately recorded and managed.
- Previously published versions are not reused for modified contents.
- Exceptional yank and recovery operations receive authorization.
- Release statuses accurately reflect completed activities.
- Release maintenance remains consistent with approved support commitments.
- Correction propagation preserves compatibility and version alignment.
- No unsupported claims of publication, compatibility, security, or release completion are introduced.

Successful compilation, implementation acceptance, repository integration, version assignment, release tag creation, or individual package publication shall not independently establish successful completion of the coordinated release.

A release shall be declared complete only when all required release verification, publication, documentation, and confirmation outcomes have been satisfied.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0014 — Branching Strategy](0014_branching_strategy.md)
- [ADR 0015 — Commit Conventions](0015_commit_conventions.md)
- [Semantic Versioning 2.0.0](https://semver.org/)
- [Cargo Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- [Cargo Manifest Format](https://doc.rust-lang.org/cargo/reference/manifest.html)
- [Cargo Dependency Specifications](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)
- [Cargo SemVer Compatibility](https://doc.rust-lang.org/cargo/reference/semver.html)
- [Publishing on crates.io](https://doc.rust-lang.org/cargo/reference/publishing.html)
- [Cargo Package](https://doc.rust-lang.org/cargo/commands/cargo-package.html)
- [Cargo Publish](https://doc.rust-lang.org/cargo/commands/cargo-publish.html)
- [Cargo Yank](https://doc.rust-lang.org/cargo/commands/cargo-yank.html)
- [git-cliff Documentation](https://git-cliff.org/docs/)
- [git-cliff Bump Configuration](https://git-cliff.org/docs/configuration/bump/)
