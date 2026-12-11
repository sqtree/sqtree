# ADR 0015 — Commit Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent Git commit conventions to preserve meaningful, reviewable, and traceable repository history throughout its development lifecycle.

ADR 0013 establishes an implementation process based on cohesive implementation units, explicit authorization, objective verification, formal acceptance, and controlled repository integration.

ADR 0014 establishes a protected-main branching strategy supported by short-lived topic branches and squash integration as the default integration method.

These decisions require complementary commit conventions that accurately communicate implementation responsibilities, architectural changes, behavioral modifications, compatibility implications, and correction history.

The commit conventions shall also support automated changelog generation through the planned `git-cliff` tooling established by ADR 0002.

Previously integrated architectural documentation has used provisional commit conventions. A prospective adoption policy is therefore required to establish the new conventions without modifying legitimate existing repository history.

## Decision Drivers

- Consistent and meaningful repository history.
- Compatibility with established commit specifications.
- Semantic change classification.
- Explicit component-level traceability.
- Alignment with approved implementation units.
- Commit atomicity and reviewability.
- Clear architectural references.
- Explicit breaking change declarations.
- Traceable reverts and correction propagation.
- Compatibility with automated changelog generation.
- Proportionate validation requirements.
- Preservation of existing repository history.
- Preservation of developer authority.
- Sustainable development and release governance.

## Considered Alternatives

### Unstructured Descriptive Commits

Allow developers to compose commit messages without a standardized structure or classification vocabulary.

This approach provides natural language flexibility and minimal formatting requirements.

However, inconsistent message structure complicates historical analysis, component identification, automated changelog generation, and compatibility change classification.

This approach does not provide the consistency required by SQTree's architectural and development governance.

### Standard Conventional Commits

Adopt Conventional Commits 1.0.0 without additional project-specific restrictions.

This approach provides an established specification supporting structured change classification, optional scopes, explanatory bodies, footers, and breaking change declarations.

However, optional scopes and unrestricted project-level terminology may produce inconsistent component traceability.

Additional project-specific conventions are required to reflect SQTree's modular workspace architecture and implementation governance.

### SQTree-Specific Conventional Commits Profile

Adopt Conventional Commits 1.0.0 with additional SQTree-specific requirements governing commit classification, mandatory scopes, descriptions, atomicity, bodies, footers, compatibility declarations, and integration history.

This approach preserves compatibility with an established specification while introducing the consistency required by SQTree's architectural responsibilities.

Its disadvantages include additional classification requirements, manual review responsibilities, and the need for appropriately configured future validation tooling.

This approach provides the preferred balance between historical consistency, architectural traceability, automation compatibility, and engineering flexibility.

## Decision

SQTree shall adopt Conventional Commits 1.0.0 through a stricter project-specific profile governing commit structure, semantic classification, scopes, atomicity, architectural traceability, breaking change declarations, and integration history.

### 1. Commit Governance Principles

All commit activities shall conform to the following principles:

- Commits shall represent actual repository changes.
- Commit messages shall accurately describe their associated changes.
- Commits shall remain focused, meaningful, atomic, and reviewable.
- Commit classification shall reflect the primary semantic outcome.
- Commit scopes shall reflect established architectural responsibilities.
- Significant architectural and compatibility changes shall remain traceable.
- Breaking changes shall be explicitly declared.
- Repository history shall preserve legitimate integrated work.
- Commit conventions shall complement existing implementation and branching governance.
- Commit creation shall remain within authorized repository operations.

Commit message compliance shall not independently establish implementation correctness, architectural approval, verification, acceptance, integration authorization, or release readiness.

### 2. Commit Message Structure

SQTree commit messages shall follow the structure:

```text
<type>(<scope>)[!]: <description>

[body]

[footers]
```

Square brackets indicate optional structural components rather than literal message characters.

| Component                | Requirement                           |
| ------------------------ | ------------------------------------- |
| Type                     | Mandatory.                            |
| Scope                    | Mandatory.                            |
| Description              | Mandatory.                            |
| Breaking indicator (`!`) | Mandatory for breaking changes.       |
| Body                     | Mandatory where required by this ADR. |
| Footers                  | Mandatory where applicable.           |

The commit header shall contain the type, scope, optional breaking indicator, and description.

A single space shall separate the header's colon from its description.

Where present, the body shall be separated from the header by a blank line.

Where present, footers shall be separated from the preceding header or body by a blank line.

Mandatory scopes and dual breaking change declarations shall constitute SQTree-specific requirements extending the underlying Conventional Commits specification.

### 3. Commit Type Classification

#### 3.1. Approved Commit Types

SQTree shall adopt the following commit types.

| Type       | Responsibility                                              | Illustrative Example                             |
| ---------- | ----------------------------------------------------------- | ------------------------------------------------ |
| `feat`     | New functionality or capability.                            | `feat(query): introduce select statement AST`    |
| `fix`      | Defect correction.                                          | `fix(core): preserve integer precision`          |
| `docs`     | Documentation-only changes.                                 | `docs(adr): establish commit conventions`        |
| `style`    | Formatting without intended behavioral changes.             | `style(query): normalize source formatting`      |
| `refactor` | Internal restructuring without intended behavioral changes. | `refactor(core): simplify value conversions`     |
| `perf`     | Performance improvements.                                   | `perf(query): reduce parameter allocations`      |
| `test`     | Test-focused changes.                                       | `test(mysql): cover transaction rollback`        |
| `build`    | Build systems, dependencies, or workspace configuration.    | `build(workspace): initialize cargo workspace`   |
| `ci`       | Continuous integration changes.                             | `ci(workspace): verify quality gates`            |
| `chore`    | General repository maintenance.                             | `chore(repo): update gitignore rules`            |
| `revert`   | Reversal of previously integrated changes.                  | `revert(query): remove select expression change` |

Commit type identifiers shall use their established lowercase forms.

#### 3.2. Semantic Classification

The commit type shall reflect the primary semantic outcome of the complete change rather than individual modified files or implementation techniques.

A new capability containing source files, tests, and documentation shall ordinarily use `feat`.

A correction of incorrect behavior shall ordinarily use `fix`, even when its implementation involves internal restructuring.

Standalone test, documentation, formatting, or refactoring changes shall use their corresponding commit types when those changes constitute the primary authorized responsibility.

Dependency changes without an intended feature or defect correction shall ordinarily use `build`.

Release preparation involving version and changelog updates may use `chore(release)`.

Unrelated semantic changes shall not be combined into one commit merely to satisfy a preferred commit classification.

#### 3.3. Additional Commit Types

The following identifiers shall not constitute part of the initial approved commit type vocabulary:

| Type       | Treatment                                                                   |
| ---------- | --------------------------------------------------------------------------- |
| `hotfix`   | Urgency shall remain a branching and implementation workflow concern.       |
| `security` | Security defect corrections shall ordinarily use `fix`.                     |
| `release`  | Release preparation may use `chore(release)`.                               |
| `wip`      | Incomplete work shall not enter protected integration history.              |
| `init`     | Initialization shall use the appropriate `build` or `chore` classification. |
| `misc`     | Insufficiently descriptive classification.                                  |
| `update`   | Insufficiently descriptive classification.                                  |

Introducing additional commit types shall require appropriate justification and approved governance changes.

#### 3.4. Relationship with Branch Categories

Commit types and branch categories shall remain distinct classifications.

Branch categories shall communicate development responsibilities and workflow intent according to ADR 0014.

Commit types shall communicate the semantic outcome of their associated changes.

For example:

| Branch                           | Illustrative Integrated Commit                 |
| -------------------------------- | ---------------------------------------------- |
| `feature/query-select-ast`       | `feat(query): introduce select statement AST`  |
| `hotfix/pgsql-transaction-state` | `fix(pgsql): preserve transaction state`       |
| `build/workspace-initialization` | `build(workspace): initialize cargo workspace` |

Branch category names shall not independently determine commit classifications.

### 4. Commit Scope Architecture

#### 4.1. Scope Requirements

SQTree-authored integrated commits shall contain one approved scope.

Scopes shall identify the primary owning architectural or project-level responsibility.

Scope identifiers shall:

- Use approved lowercase ASCII terminology.
- Remain consistent with established SQTree component names.
- Avoid unnecessary contextual repetition.
- Represent meaningful architectural or organizational responsibilities.
- Avoid uncontrolled scope proliferation.

Future approved multiword scopes may use `kebab-case`.

#### 4.2. Crate-Level Scopes

The following crate-level scopes shall correspond to the workspace architecture established by ADRs 0002 and 0003.

| Scope     | Crate            | Responsibility                                            |
| --------- | ---------------- | --------------------------------------------------------- |
| `sqtree`  | `sqtree`         | Orchestration and component integration.                  |
| `cli`     | `sqtree-cli`     | Command-line interface.                                   |
| `core`    | `sqtree-core`    | Shared contracts and foundational representations.        |
| `query`   | `sqtree-query`   | SQL AST, query construction, validation, and compilation. |
| `orm`     | `sqtree-orm`     | Object-relational mapping.                                |
| `migrate` | `sqtree-migrate` | Migration representation and processing.                  |
| `pgsql`   | `sqtree-pgsql`   | PostgreSQL engine responsibilities.                       |
| `mysql`   | `sqtree-mysql`   | MySQL engine responsibilities.                            |

Crate-level scopes shall identify architectural ownership rather than merely the physical location of modified files.

#### 4.3. Project-Level Scopes

SQTree shall adopt the following project-level scopes.

| Scope       | Responsibility                                             |
| ----------- | ---------------------------------------------------------- |
| `adr`       | Architecture Decision Records and their centralized index. |
| `workspace` | Workspace-wide architecture, configuration, or changes.    |
| `repo`      | Repository-level maintenance and configuration.            |
| `docs`      | General project documentation.                             |
| `tooling`   | Development tools and Cargo aliases.                       |
| `ci`        | Continuous integration infrastructure.                     |
| `deps`      | Shared or cross-workspace dependency maintenance.          |
| `release`   | Versioning, changelog, and release preparation.            |

Identical terminology appearing in a commit type and scope shall remain permissible where both independently describe the associated responsibility.

For example:

```text
docs(docs): document development prerequisites
ci(ci): configure workspace verification
```

#### 4.4. Cross-Crate Changes

Cross-crate implementation changes shall ordinarily use the scope of their primary owning responsibility.

| Change                                                   | Appropriate Scope |
| -------------------------------------------------------- | ----------------- |
| Core contract with corresponding consumer adjustments.   | `core`            |
| Query compilation change with related integration tests. | `query`           |
| Orchestration exposing existing component capabilities.  | `sqtree`          |
| Shared workspace configuration.                          | `workspace`       |
| Cross-crate change without a single owning component.    | `workspace`       |

Additional affected crates and responsibilities may be identified within the commit body.

Composite scopes and ambiguous substitutes shall not constitute the default convention.

For example:

```text
feat(core,query,pgsql): ...
feat(core/query): ...
feat(all): ...
```

Scopes shall not be created solely for individual source files, functions, structs, or implementation units.

The controlled scope vocabulary shall evolve only through appropriately approved governance changes.

### 5. Commit Description Conventions

Commit descriptions shall communicate the associated changes through concise, clear, and action-oriented English.

Descriptions shall:

- Prefer the imperative mood.
- Ordinarily begin with lowercase wording.
- Preserve the correct casing of technical identifiers and proper names.
- Describe actual changes.
- Avoid unnecessary abbreviations.
- Avoid ambiguous or generic descriptions.
- Omit unnecessary trailing punctuation.

The complete commit header should ordinarily remain within 72 characters.

The preferred header length shall constitute a readability guideline rather than an absolute validation limit.

Meaningful technical terminology shall not be unnecessarily abbreviated solely to satisfy the preferred length.

#### 5.1. Representative Descriptions

| Preferred                                     | Discouraged                                     |
| --------------------------------------------- | ----------------------------------------------- |
| `feat(query): introduce select statement AST` | `feat(query): introduced select statement AST.` |
| `fix(core): preserve integer precision`       | `fix(core): Fixed bug`                          |
| `docs(adr): establish implementation flow`    | `docs(adr): update docs`                        |
| `refactor(mysql): simplify packet decoding`   | `refactor(mysql): improvements`                 |
| `test(pgsql): verify transaction rollback`    | `test(pgsql): add more tests`                   |

Technical identifiers embedded within commit descriptions shall preserve their established naming conventions.

### 6. Commit Atomicity and Implementation Unit Mapping

#### 6.1. Semantic Atomicity

Commits shall represent cohesive engineering changes.

An integrated commit shall ordinarily:

- Address one approved implementation responsibility.
- Preserve applicable architectural requirements.
- Include relevant implementation changes.
- Include required tests and documentation.
- Avoid unrelated modifications.
- Remain independently understandable and reviewable.
- Support meaningful historical investigation and correction.

Commit atomicity shall be determined by semantic responsibility rather than arbitrary file counts, line counts, or change sizes.

#### 6.2. Implementation Unit Relationship

The default relationship between implementation units, branches, and integrated commits shall be:

```text
Approved Implementation Unit
    ↓
Authorized Primary Topic Branch
    ↓
Source, Tests, and Documentation
    ↓
Verification and Acceptance
    ↓
Authorized Integration
    ↓
Focused Integrated Commit
```

This relationship shall remain consistent with ADRs 0013 and 0014.

An implementation unit may contain multiple working commits.

Multiple independently meaningful commits may be retained in protected integration history when an alternative integration method has been explicitly justified and approved.

#### 6.3. Supporting Tests and Documentation

Source code, associated tests, and required documentation shall ordinarily remain part of the same integrated implementation commit.

Supporting changes shall not be separated into unrelated commits merely because they belong to different file categories.

Standalone testing and documentation commits shall remain appropriate when those changes constitute independently authorized implementation responsibilities.

### 7. Commit Bodies

#### 7.1. Body Requirements

Commit bodies shall provide meaningful context where the header alone is insufficient.

A body shall be required for:

- Nontrivial new capabilities.
- Significant defect corrections.
- Significant architectural changes.
- Breaking changes.
- Complex cross-crate changes.
- Reverts.
- Backports.
- Forward-ports.

A body may remain optional for straightforward documentation corrections, minor maintenance changes, and other changes whose complete significance is adequately communicated by the header.

#### 7.2. Body Content

Commit bodies should communicate applicable information concerning:

- The rationale for the change.
- Important implementation decisions.
- Behavioral implications.
- Architectural responsibilities.
- Relevant constraints and invariants.
- Compatibility considerations.
- Reasons for correction or reversal.
- Relevant limitations.

Commit bodies shall not unnecessarily duplicate source diffs or reproduce complete ADR documents.

Body lines should ordinarily wrap around 72 characters where practical.

Technical identifiers, URLs, and other indivisible content may exceed the preferred line length.

#### 7.3. Illustrative Commit Body

```text
feat(query): introduce select statement AST

Represent select statements through structured SQL expressions
and explicitly ordered statement components.

Preserve the boundary between query construction and execution.

ADR: 0003, 0004
```

The illustrated capability and implementation details shall remain subject to their respective architectural decisions.

### 8. Commit Footers and Traceability

#### 8.1. Approved Footer Conventions

SQTree shall recognize the following footer conventions.

| Footer             | Responsibility                                                  |
| ------------------ | --------------------------------------------------------------- |
| `ADR:`             | References to governing or modified architectural decisions.    |
| `Refs:`            | References to actual issues, requirements, or tracking records. |
| `BREAKING CHANGE:` | Description of incompatible changes.                            |
| `Reverts:`         | Identification of an original reverted commit.                  |
| `Backport-of:`     | Identification of a source commit for a backport.               |
| `Forward-port-of:` | Identification of a source commit for a forward-port.           |
| `Co-authored-by:`  | Accurate additional authorship attribution.                     |
| `Signed-off-by:`   | Applicable contribution certification.                          |

Footer syntax shall remain compatible with Conventional Commits and applicable Git trailer conventions.

Footer values shall contain meaningful and accurate information.

Placeholder references shall not be included within actual integrated commit messages.

#### 8.2. Architectural References

The `ADR:` footer shall be required when a commit:

- Introduces an ADR.
- Supersedes or deprecates an ADR.
- Implements a significant architectural decision.
- Modifies an established public contract.
- Introduces an approved architectural modification.
- Implements a capability whose historical traceability materially depends on specific ADRs.

ADR identifiers shall use their established four-digit representations.

Multiple relevant ADR identifiers may be listed within one footer using comma-separated values.

For example:

```text
ADR: 0003, 0004, 0013
```

Generally applicable engineering conventions need not be mechanically referenced by every implementation commit.

Architectural references shall identify actual applicable ADRs and shall not independently establish architectural approval.

#### 8.3. Issue and Requirement References

The `Refs:` footer may identify existing issues, requirements, or other relevant tracking records.

For example:

```text
Refs: #42
```

References shall identify actual existing records.

A dedicated issue tracking system shall not be required solely to satisfy commit footer conventions.

#### 8.4. Correction References

Revert, backport, and forward-port commits shall identify their applicable source commits through the corresponding footer.

Source commit references shall use actual Git commit identifiers sufficient to identify the referenced changes unambiguously.

Full commit identifiers shall be preferred for historical traceability.

#### 8.5. Authorship and Certification

Authorship and co-authorship declarations shall remain accurate and intentional.

Contribution certification shall not be represented without the applicable developer authorization and certification requirements.

Commit signing, contributor identity verification, and mandatory sign-off requirements shall remain subject to separate governance decisions.

No fictitious authorship or unauthorized certification shall be introduced.

### 9. Breaking Change Governance

#### 9.1. Mandatory Dual Declaration

Breaking changes shall require both:

1. The `!` indicator immediately following the commit scope.
2. An explanatory `BREAKING CHANGE:` footer.

For example:

```text
feat(core)!: redesign SQL value representation

Replace the existing representation with a newly approved
public contract.

BREAKING CHANGE: Remove the previous public value constructors.
Consumers must migrate to the new constructors.
ADR: 0003
```

Although Conventional Commits permits alternative breaking change indicators, SQTree shall require both to improve immediate visibility and preserve explanatory compatibility information.

#### 9.2. Breaking Change Content

A breaking change declaration shall identify applicable information concerning:

- The incompatible contract being modified.
- The affected consumers or usage patterns.
- The relevant behavioral or compatibility implications.
- The replacement or migration approach, where available.
- Applicable architectural decisions.

The declaration shall accurately describe the actual incompatibility.

#### 9.3. Compatibility Classification

Breaking change classification shall consider established SQTree compatibility commitments, including:

| Category                  | Illustrative Incompatible Change                             |
| ------------------------- | ------------------------------------------------------------ |
| Rust APIs                 | Removal of an established public function.                   |
| Traits                    | Addition of a required method without a compatible default.  |
| Public types              | Incompatible modification of an established type contract.   |
| Cargo features            | Removal of a supported feature.                              |
| CLI                       | Incompatible modification of commands or accepted arguments. |
| Migration DSL             | Incompatible modification of established `.sqm` syntax.      |
| Runtime behavior          | Modification of an established behavioral guarantee.         |
| Environment compatibility | Removal of an established supported environment.             |

Not every public or internal implementation change shall constitute a breaking change.

Classification shall depend on established contracts and applicable compatibility commitments.

#### 9.4. Pre-1.0 Development

Actual breaking changes shall remain explicitly declared during pre-1.0 development when they violate established compatibility contracts.

The corresponding version increment requirements shall be governed by subsequent versioning and release decisions.

A breaking change declaration shall not independently authorize an incompatible modification.

Applicable architectural approval, public compatibility review, implementation authorization, verification, and integration requirements shall remain mandatory.

### 10. Reverts, Hotfixes, and Correction Propagation

#### 10.1. Revert Commits

Reverts shall preserve repository history by representing the reversal of previously integrated changes through new commits.

Revert commits shall ordinarily use the `revert` type, an appropriate scope, an explanatory body, and a `Reverts:` footer.

For example:

```text
revert(query): remove select expression change

Revert the previously integrated expression change because
it violates the approved compilation contract.

Reverts: <original-commit-sha>
```

The illustrative commit reference shall be replaced with the actual source commit identifier.

A revert shall not automatically be classified as non-breaking.

Its compatibility implications shall be evaluated according to established contracts.

Reverts shall remain subject to applicable implementation, verification, acceptance, and integration requirements.

#### 10.2. Hotfix Commits

Hotfix commits shall use the semantic commit classification appropriate to the actual correction.

For example:

```text
fix(pgsql): preserve transaction state after failure
```

The `hotfix/` branch category shall communicate urgency according to ADR 0014.

A separate `hotfix` commit type shall not be required.

#### 10.3. Backport and Forward-Port Commits

Correction propagation shall preserve the semantic classification appropriate to the actual change.

Backport commits shall include an explanatory body and a `Backport-of:` footer identifying the source commit.

Forward-port commits shall include an explanatory body and a `Forward-port-of:` footer identifying the source commit.

For example:

```text
fix(pgsql): preserve transaction state after failure

Adapt the correction to the maintained release line.

Backport-of: <original-commit-sha>
```

Correction propagation shall remain consistent with ADR 0014.

Each affected integration target shall receive applicable independent verification, acceptance, and integration authorization.

Successful verification of an original correction shall not independently establish correctness on another release line.

### 11. Working Commits and Integrated History

#### 11.1. Topic Branch Working Commits

Ordinary working commits within authorized topic branches shall follow the approved commit conventions.

Temporary local corrective commits may be created where they support authorized implementation activities.

Temporary `fixup!` commits may be used on unpublished personal topic branches.

Such temporary messages shall not remain within protected integration history.

Working commit creation shall not independently establish implementation acceptance or authorize integration.

#### 11.2. Default Squash Integration

Final squash commits shall fully comply with this ADR.

The final squash message shall represent the complete accepted implementation unit rather than merely reproduce the most recent working commit message.

The integrated commit message shall preserve applicable:

- Semantic change classification.
- Primary architectural scope.
- Material rationale.
- Architectural references.
- Compatibility declarations.
- Correction traceability.

Squash integration shall not silently discard a breaking change declaration that remains applicable to the final integrated changes.

#### 11.3. Alternative Integration Methods

Where fast-forward integration is explicitly approved, each commit entering protected integration history shall independently comply with the applicable commit conventions.

Exceptional merge commits shall use meaningful and approved messages consistent with the applicable SQTree commit structure.

Alternative integration methods shall remain governed by ADR 0014.

Commit formatting shall not independently authorize a merge or bypass implementation acceptance.

#### 11.4. Protected Integration History

Protected integration history shall not contain unresolved temporary working messages, incomplete implementation commits, or unauthorized changes.

Legitimate historical commits predating this ADR shall remain preserved under the prospective adoption policy established in Section 14.

### 12. Changelog Compatibility

#### 12.1. Conventional Commits Compatibility

The SQTree commit profile shall remain compatible with Conventional Commits parsing and the planned `git-cliff` changelog tooling.

Commit classifications, scopes, breaking change indicators, and descriptions shall provide structured information suitable for changelog generation.

#### 12.2. Illustrative Changelog Categories

The following classifications may inform subsequent changelog configuration.

| Commit Type         | Potential Changelog Category |
| ------------------- | ---------------------------- |
| `feat`              | Features                     |
| `fix`               | Bug Fixes                    |
| `perf`              | Performance                  |
| `docs`              | Documentation                |
| `refactor`          | Refactoring                  |
| `build`             | Build and Dependencies       |
| `revert`            | Reverted Changes             |
| `test`              | Testing                      |
| `style`             | Formatting                   |
| `ci`                | Continuous Integration       |
| `chore`             | Maintenance                  |
| Any breaking commit | Breaking Changes             |

These categories shall constitute an illustrative classification model rather than the final changelog inclusion or filtering policy.

#### 12.3. Changelog Integrity

Changelog generation shall preserve meaningful release information.

Breaking changes shall not be silently excluded through filtering rules.

Security-relevant and user-visible changes shall remain appropriately represented.

Reverts shall be evaluated according to their actual effect on released functionality.

Internal maintenance changes may be excluded from public release notes where justified by approved release governance.

Commit classification and generated changelogs shall not independently establish release readiness or authorize publication.

#### 12.4. Deferred Changelog Configuration

The following requirements shall remain subject to subsequent architectural decisions:

- Exact `cliff.toml` configuration.
- Final changelog categories and filtering rules.
- Release tag selection.
- Version increment determination.
- Prerelease handling.
- Changelog generation commands.
- Release note preparation.
- Release verification and publication.

This ADR shall not independently authorize installation or configuration of `git-cliff`.

### 13. Commit Verification and Enforcement

#### 13.1. Commit Review Requirements

Before protected repository integration, applicable commit review shall establish that:

- The commit type accurately describes its primary semantic outcome.
- The scope belongs to the approved scope vocabulary.
- The description is clear and meaningful.
- The commit remains semantically atomic.
- Required explanatory bodies are present.
- Applicable architectural references are present.
- Breaking changes are accurately and explicitly declared.
- Revert and correction propagation references are accurate.
- Authorship and certification declarations are legitimate.
- Applicable implementation verification has been satisfied.
- Integration has been explicitly authorized.

Commit convention compliance shall be evaluated independently of implementation correctness.

#### 13.2. Initial Manual Verification

Manual commit message and staged change review shall constitute an acceptable initial enforcement mechanism.

Automated validation tooling shall not be required before developers can follow the accepted commit conventions.

Manual review shall remain subject to the applicable implementation and repository integration requirements established by ADRs 0013 and 0014.

#### 13.3. Subsequent Automated Enforcement

Appropriate automated commit validation may be introduced through separately approved development tooling and continuous integration decisions.

Automated enforcement should evaluate the syntactic requirements that can be reliably verified without replacing semantic and architectural review.

No additional runtime environment, hook framework, external dependency, or commit validation tool shall be introduced solely by acceptance of this ADR.

Proposed tooling shall receive appropriate necessity, maintainability, compatibility, and security evaluation before introduction.

### 14. Prospective Adoption and Transition Policy

#### 14.1. Provisional Commit Conventions

Before formal acceptance of this ADR, existing provisional commit conventions shall remain applicable to the authorized documentation bootstrap workflow.

Architectural approval of the proposed commit profile shall not independently establish the new conventions as authoritative.

Previously integrated commits shall not be required to satisfy requirements that had not yet been formally adopted.

#### 14.2. Formal Convention Adoption

The SQTree commit conventions established by this ADR shall become authoritative immediately upon formal acceptance.

The repository integration commit for this ADR shall constitute the first commit governed by the newly accepted conventions.

Subsequent SQTree-authored commits shall comply with the applicable requirements of this ADR.

Adoption shall not be deferred until completion of subsequent development governance decisions or automated commit validation tooling.

#### 14.3. Preservation of Existing History

Existing legitimate repository history shall remain preserved.

Previously integrated ADR commits and other legitimate historical changes shall not require retrospective message modification, rebasing, amendment, or history rewriting solely to conform to the newly adopted conventions.

Historical formatting differences shall not independently justify repository history reconstruction.

#### 14.4. Relationship with Branching Policy Activation

Commit convention adoption shall remain distinct from operational branching policy activation under ADR 0014.

The authorized documentation bootstrap workflow may remain applicable until the branching policy has been operationally activated.

However, commits created through that workflow following formal acceptance of this ADR shall comply with the newly accepted commit conventions.

The provisional branching workflow shall not constitute an exemption from the accepted commit message requirements.

#### 14.5. Relationship with Automated Enforcement

Manual adoption of the commit conventions shall begin upon formal acceptance.

Automated validation and enforcement mechanisms shall be introduced only through separately approved implementation activities.

The absence of automated enforcement shall not suspend or weaken the accepted commit conventions.

### 15. Developer Authority and Governance Boundaries

Commit creation, modification, integration, and history management shall remain subject to the developer authority established by ADRs 0013 and 0014.

Proposing or composing a commit message shall not independently authorize repository changes.

The engineering assistant shall not claim that commits have been created, validated, integrated, or published without supporting evidence.

Acceptance of this ADR shall establish commit conventions but shall not independently authorize:

- Repository configuration changes.
- Branch creation or policy activation.
- Source implementation.
- Automated validation tooling.
- External dependency introduction.
- Commit history rewriting.
- Release publication.

Commit conventions shall operate within the existing implementation and repository governance lifecycle.

No additional implementation approval gate shall be introduced.

## Rationale

Conventional Commits provides an established foundation for structured and machine-readable repository history.

A stricter SQTree-specific profile improves component-level traceability through mandatory scopes and a controlled vocabulary aligned with the approved workspace architecture.

Semantic commit classification ensures that historical changes communicate their actual engineering outcomes rather than merely their implementation techniques or modified file categories.

Commit atomicity and the default relationship between implementation units and integrated commits reinforce the incremental development lifecycle and squash integration strategy established by ADRs 0013 and 0014.

Explanatory bodies and controlled footers preserve significant architectural rationale, compatibility implications, and historical correction relationships.

Mandatory dual breaking change declarations improve immediate visibility while retaining information required for compatibility assessment and migration.

Explicit revert, backport, and forward-port conventions improve traceability across integrated changes and maintained release lines.

Compatibility with `git-cliff` supports future automated changelog generation without prematurely establishing release policies or tooling configuration.

Immediate manual adoption upon formal acceptance preserves the ADR-first governance model while avoiding unnecessary dependence on automated validation infrastructure.

Prospective adoption preserves existing legitimate repository history and avoids unnecessary historical reconstruction.

Together, these conventions establish a consistent and maintainable Git history suitable for SQTree's architecture, development workflow, and future release lifecycle.

## Consequences

### Positive Consequences

- Consistent and meaningful commit history.
- Predictable semantic change classification.
- Explicit crate-level and project-level traceability.
- Improved implementation unit reviewability.
- Focused integrated commits.
- Clear architectural references.
- Explicit compatibility and breaking change declarations.
- Traceable reverts and correction propagation.
- Compatibility with automated changelog generation.
- Immediate adoption without additional tooling dependencies.
- Preservation of existing repository history.
- Improved foundation for versioning and release governance.

### Negative Consequences

- Additional commit composition and review responsibilities.
- Controlled type and scope vocabularies require classification judgment.
- Significant commits require additional explanatory content.
- Breaking change classification requires compatibility assessment.
- Squash integration requires careful preparation of final commit messages.
- Some semantic requirements cannot be verified exclusively through automated tooling.
- Future automated enforcement requires configuration and maintenance.

These consequences shall be managed through proportionate commit review, cohesive implementation units, established scope terminology, and appropriately approved validation mechanisms.

## Implementation Considerations

The commit conventions shall become authoritative upon formal acceptance of this ADR.

The first governed commit shall be the repository integration commit introducing the accepted ADR and its centralized index entry.

Existing legitimate commits shall remain unchanged.

Initially, compliance may be maintained through manual commit message and staged change review.

Subsequent implementation planning shall identify the proposed commit type, scope, description, required explanatory body, and applicable footers according to the implementation's responsibilities.

Final commit messages shall be reviewed against actual integrated changes rather than relying exclusively on the original implementation proposal.

The following specialized governance requirements shall remain subject to subsequent architectural decisions:

- Semantic version progression.
- Pre-1.0 version increment rules.
- Release version determination.
- Changelog inclusion and filtering policies.
- Exact `git-cliff` configuration.
- Development tooling configuration.
- Automated commit message validation.
- Git hook mechanisms.
- Continuous integration enforcement.
- Cryptographic commit signing.
- Contributor certification.
- Release and publication procedures.

Operational branching policy activation shall remain governed by ADR 0014.

Automated commit convention enforcement shall require separate implementation planning and authorization.

All illustrative commit messages, source identifiers, issue references, version identifiers, and capabilities presented within this ADR shall remain examples rather than independently approved implementation details.

## Verification

Compliance with this ADR shall be evaluated through commit message inspection, staged change review, repository history review, applicable architectural references, integration evidence, and subsequently authorized automated validation mechanisms.

Verification shall establish that:

- SQTree-authored integrated commits follow the approved Conventional Commits profile.
- Commit messages contain mandatory types, scopes, and descriptions.
- Commit types belong to the approved vocabulary.
- Commit classifications accurately reflect their semantic outcomes.
- Commit scopes belong to the approved scope vocabulary.
- Each integrated commit identifies one meaningful scope.
- Commit descriptions remain clear, concise, and action-oriented.
- Preferred message length guidelines are appropriately observed.
- Commits remain semantically atomic and aligned with approved implementation responsibilities.
- Required tests and documentation remain associated with their implementation changes.
- Significant changes include explanatory commit bodies.
- Applicable architectural references are present and accurate.
- Breaking changes include both required declaration mechanisms.
- Breaking change descriptions accurately communicate compatibility implications.
- Revert and correction propagation commits preserve source commit traceability.
- Authorship and certification declarations remain accurate.
- Temporary working messages do not enter protected integration history.
- Final squash messages accurately describe the accepted implementation unit.
- Approved alternative integration methods preserve applicable commit requirements.
- Commit classifications remain compatible with planned changelog tooling.
- Existing legitimate repository history remains preserved.
- The ADR integration commit follows the newly accepted conventions.
- Subsequent commits comply with the accepted conventions independently of automated enforcement availability.
- Repository operations remain explicitly authorized.
- No unsupported claims of commit execution, validation, integration, or release readiness are introduced.

Automated commit message validation shall not independently establish semantic correctness, architectural compliance, implementation correctness, or repository integration authorization.

Compatibility with actual `git-cliff` configuration and automated commit validation shall be verified when their respective implementations are authorized.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0014 — Branching Strategy](0014_branching_strategy.md)
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [git-cliff Documentation](https://git-cliff.org/docs/)
- [git-cliff Git Configuration](https://git-cliff.org/docs/configuration/git/)
