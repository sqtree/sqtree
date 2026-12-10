# ADR 0014 — Branching Strategy

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires a consistent Git branching strategy that supports controlled implementation, architectural integrity, incremental verification, repository integration, and future release maintenance.

ADR 0013 establishes an implementation lifecycle based on explicit approval gates, cohesive implementation units, objective verification, formal acceptance, and authorized repository integration.

The branching strategy shall complement this lifecycle by providing isolated implementation environments, predictable integration targets, focused repository history, and controlled branch management.

SQTree's unified workspace architecture also requires repository-level development coordination rather than independent permanent development branches for individual crates.

The branching strategy shall accommodate the project's current individual development workflow while remaining suitable for future collaborative development and multiple maintained release lines.

## Decision Drivers

- Alignment with ADR-driven incremental implementation.
- Explicit implementation and integration authorization.
- Isolation of incomplete or unverified changes.
- Preservation of architectural integrity.
- Minimal permanent branch complexity.
- Focused and independently reviewable changes.
- Predictable repository history.
- Controlled release stabilization and maintenance.
- Reliable hotfix and correction propagation.
- Protection of authoritative integration branches.
- Support for individual and collaborative development.
- Preservation of developer authority.
- Sustainable repository management.

## Considered Alternatives

### Git Flow

Maintain permanent `main` and `develop` branches together with feature, release, and hotfix branches.

This approach provides explicit separation between development and released code and establishes structured release preparation and hotfix procedures.

However, maintaining multiple permanent integration branches introduces additional synchronization, merge, and coordination requirements.

The resulting complexity is disproportionate to SQTree's current incremental development workflow.

### Direct Trunk-Based Development

Integrate small development changes directly into a primary branch, potentially using very short-lived branches.

This approach minimizes branch management and encourages frequent integration.

However, direct-commit variants provide weaker isolation between implementation and accepted repository state and depend heavily on mature automated verification mechanisms.

Direct integration without isolated review would not provide the preferred separation between implementation and integration established by ADR 0013.

### Protected Main with Short-Lived Topic Branches

Maintain one mandatory permanent integration branch supported by short-lived topic branches and conditional release maintenance branches.

This approach isolates implementation changes, preserves explicit integration approval, minimizes permanent branch complexity, and supports future collaborative development.

Release branches may be introduced when actual stabilization or maintenance requirements arise.

Its disadvantages include the need for disciplined branch synchronization, integration review, and explicit release maintenance procedures.

This approach provides the preferred balance between architectural governance, repository simplicity, implementation isolation, and long-term maintainability.

## Decision

SQTree shall adopt a protected-main branching strategy supported by short-lived topic branches, conditional release maintenance branches, controlled integration, and explicit branch lifecycle governance.

### 1. Branching Governance Principles

All branch management activities shall conform to the following principles:

- Maintain one mandatory permanent integration branch.
- Isolate implementation changes within authorized topic branches.
- Align branch responsibilities with approved implementation units.
- Preserve accepted architectural decisions.
- Maintain focused and reviewable repository changes.
- Require verification and acceptance before integration.
- Protect authoritative integration branches.
- Avoid unnecessary permanent branches.
- Introduce release branches only when justified.
- Preserve repository history and developer authority.
- Remove obsolete branches through authorized cleanup procedures.

Branch management shall operate within the implementation lifecycle established by ADR 0013.

The branching strategy shall not introduce an alternative implementation approval process.

### 2. Permanent Branch Architecture

#### 2.1. Primary Integration Branch

The `main` branch shall constitute SQTree's mandatory permanent integration branch.

Its responsibilities shall include:

- Representing the authoritative integrated project state.
- Preserving accepted architectural documentation.
- Containing verified and accepted implementation units.
- Providing the default starting point for subsequent development.
- Providing the default source for release preparation.
- Maintaining focused and traceable repository history.

The `main` branch shall remain architecturally consistent and shall satisfy applicable build, testing, documentation, and verification requirements.

Once the workspace has been initialized, the integrated project state shall remain successfully buildable and testable according to applicable approved verification requirements.

Known unresolved mandatory verification failures shall not be accepted as the ordinary state of `main`.

Integration into `main` shall not independently establish release readiness, production readiness, or publication authorization.

#### 2.2. Additional Permanent Branches

SQTree shall not establish a permanent `develop` branch.

Additional permanent branches such as `development`, `staging`, `production`, or independently maintained crate-specific branches shall not constitute part of the default branching model.

The repository shall not maintain `master` as an additional primary integration branch alongside `main`.

Introducing another permanent branch shall require architectural justification and approval.

Conditional release maintenance branches shall not constitute additional mandatory permanent branches.

### 3. Branch Categories

SQTree shall adopt the following branch categories.

| Category    | Responsibility                                        | Illustrative Name                      |
| ----------- | ----------------------------------------------------- | -------------------------------------- |
| `feature/`  | New functionality or capability.                      | `feature/query-select-ast`             |
| `fix/`      | Ordinary defect correction.                           | `fix/core-value-conversion`            |
| `refactor/` | Internal restructuring.                               | `refactor/query-expression-validation` |
| `docs/`     | Documentation and architectural records.              | `docs/adr-0015-commit-conventions`     |
| `test/`     | Test-focused changes.                                 | `test/mysql-transaction-rollback`      |
| `perf/`     | Performance improvements.                             | `perf/query-parameter-allocation`      |
| `build/`    | Workspace, build, and development tooling changes.    | `build/workspace-initialization`       |
| `ci/`       | Continuous integration changes.                       | `ci/workspace-quality-gates`           |
| `chore/`    | Repository maintenance.                               | `chore/update-gitignore`               |
| `hotfix/`   | Urgent corrections requiring prioritized integration. | `hotfix/pgsql-transaction-state`       |
| `release/`  | Release stabilization or version-line maintenance.    | `release/1.2`                          |

Branch categories shall reflect the primary responsibility of their associated changes.

Supporting tests, documentation, configuration, and related implementation changes may remain within the same branch when they constitute part of a cohesive implementation unit.

Separate branches shall not be required solely because an implementation unit modifies different categories of files.

Branch categories shall remain independent of commit message types and scopes.

Commit conventions shall be established through their respective architectural decisions.

### 4. Branch Naming Conventions

#### 4.1. Topic Branch Naming

Ordinary topic branch names shall follow the pattern:

```text
<category>/<descriptive-subject>
```

Topic branch names shall:

- Use an approved lowercase category.
- Use a single forward slash between the category and subject.
- Use `kebab-case` for descriptive subjects.
- Use lowercase ASCII letters, digits, and hyphens within subjects.
- Use clear and descriptive English terminology.
- Reflect the associated implementation responsibility.
- Preserve established SQTree technical terminology.
- Avoid unnecessary abbreviations and contextual repetition.

Component qualifiers may be included where they improve clarity.

Tracking identifiers may be included when useful but shall not be mandatory unless established through subsequent tracking governance.

#### 4.2. Representative Naming

| Preferred                        | Discouraged       |
| -------------------------------- | ----------------- |
| `feature/query-insert-ast`       | `newFeature`      |
| `fix/mysql-connection-state`     | `fix/bug1`        |
| `docs/adr-0016-versioning`       | `docs/update`     |
| `build/workspace-initialization` | `setup`           |
| `refactor/core-error-types`      | `refactor/misc`   |
| `test/pgsql-parameter-binding`   | `test/test_stuff` |

Branch identifiers shall remain distinct from repository file and directory naming conventions established by ADR 0006.

The use of `kebab-case` for branch subjects shall not modify existing file, directory, or Rust identifier naming conventions.

Release branch identifiers shall follow the version-oriented naming requirements established in Section 9.

### 5. Implementation Unit and Branch Relationships

#### 5.1. Default Branch Granularity

The default development relationship shall be:

```text
Approved Implementation Unit
    ↓
Primary Topic Branch
    ↓
Verified and Accepted Changes
    ↓
Authorized Integration
    ↓
Authorized Branch Cleanup
```

Each implementation unit shall ordinarily correspond to one primary topic branch and one focused integration event.

A topic branch may contain multiple meaningful development commits.

Multiple branches for a single implementation unit may be introduced when justified by its technical or integration requirements.

Such exceptions shall remain subject to explicit planning and authorization.

Arbitrary file counts, commit counts, or source code size shall not determine branch boundaries.

Unrelated implementation units shall not be combined within a branch merely for development or integration convenience.

#### 5.2. Branch Lifetime

Topic branches shall remain focused and short-lived relative to their implementation responsibilities.

No universal maximum branch duration shall be imposed.

Branch lifetime shall instead reflect the approved implementation scope, verification requirements, dependencies, and integration readiness.

Blocked or deferred branches shall be explicitly identified and managed according to their implementation status.

### 6. Branch Creation and Lifecycle

#### 6.1. Branch Creation Requirements

Before creating an implementation branch, establish:

- The approved implementation objective and scope.
- The applicable implementation plan.
- The intended branch category and name.
- The intended base reference.
- The intended integration target.
- The applicable implementation and branch creation authorization.
- The suitability of the starting repository state.

Ordinary implementation branch creation may be included within Gate 5 authorization established by ADR 0013.

A separate approval gate shall not be required solely for branch creation.

Branch creation shall not independently authorize implementation.

Documentation branches supporting architectural discussion and ADR preparation may be separately authorized without authorizing the functionality described by the documentation.

#### 6.2. Branch Origins and Integration Targets

| Branch Category | Default Origin                                    | Integration Target                              |
| --------------- | ------------------------------------------------- | ----------------------------------------------- |
| `feature/`      | `main`                                            | `main`                                          |
| `fix/`          | `main`                                            | `main`                                          |
| `refactor/`     | `main`                                            | `main`                                          |
| `docs/`         | `main`                                            | `main`                                          |
| `test/`         | `main`                                            | `main`                                          |
| `perf/`         | `main`                                            | `main`                                          |
| `build/`        | `main`                                            | `main`                                          |
| `ci/`           | `main`                                            | `main`                                          |
| `chore/`        | `main`                                            | `main`                                          |
| `hotfix/`       | Affected integration or release line.             | Affected integration or release line.           |
| `release/`      | Verified commit or appropriate release reference. | Release stabilization or maintenance lifecycle. |

Ordinary topic branches shall originate from an appropriate integrated state of `main`.

Authorized release-specific maintenance branches may originate from and target their corresponding release branches.

Ordinary topic branches shall not originate from other unintegrated topic branches by default.

Stacked or dependent topic branches may be introduced only when their dependencies, integration ordering, and associated risks have been explicitly evaluated and approved.

Release branches shall not be merged wholesale into `main` by default. Relevant release corrections shall be propagated according to the requirements established in Section 10.

#### 6.3. Alignment with Implementation Approval Gates

Branch management shall align with ADR 0013 as follows:

| Implementation Stage      | Branch Responsibility                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| G1–G4                     | Establish implementation requirements, scope, branch name, origin, and integration target.   |
| G5                        | Authorize implementation and applicable branch creation.                                     |
| Authorized implementation | Create or modify source, tests, documentation, and supporting files within the topic branch. |
| G6                        | Verify the intended integration candidate.                                                   |
| G7                        | Review and formally accept implementation deliverables.                                      |
| G8                        | Authorize, perform, and confirm repository integration.                                      |
| Following integration     | Perform authorized branch cleanup where applicable.                                          |

Working commits may be created within an authorized topic branch before implementation acceptance when they remain part of the authorized implementation activities.

Such commits shall not constitute integration into a protected branch or establish implementation acceptance.

The existence of a branch or commit shall not independently establish implementation correctness, verification, acceptance, or completion.

### 7. Merge and Integration Strategy

#### 7.1. Default Integration Method

Squash integration shall constitute the default integration method for ordinary topic branches.

Squash integration shall consolidate the final accepted changes of a cohesive implementation unit into a focused integrated commit.

Temporary development commits and corrective working commits need not be preserved individually within the primary integration history.

Squash integration shall not be used to conceal unrelated changes or combine independent implementation responsibilities.

The resulting commit shall accurately represent the integrated changes.

Exact commit message, scope, classification, and traceability requirements shall be governed by subsequent commit conventions.

#### 7.2. Alternative Integration Methods

| Integration Method                               | Policy                                                                                           |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Squash integration                               | Default method for ordinary topic branches.                                                      |
| Fast-forward integration                         | Permitted through explicit approval where preserving meaningful individual commits is justified. |
| Merge commit                                     | Permitted as an explicitly justified and approved exception.                                     |
| Direct development commits to protected branches | Prohibited following branching policy activation.                                                |

Fast-forward integration may be used where individual commits carry meaningful and independently reviewable historical value.

Merge commits may be used where preserving branch topology is necessary for traceability or a justified integration requirement.

Alternative integration methods shall not bypass implementation verification, acceptance, or integration authorization.

#### 7.3. Integration Requirements

Before integrating changes into a protected branch:

- The implementation scope shall be fulfilled.
- Applicable architectural decisions shall be preserved.
- Required verification shall be completed successfully.
- The intended integration candidate shall be reviewed.
- Implementation acceptance shall be obtained.
- The integration method and target shall be established.
- Explicit integration authorization shall be obtained.

The resulting repository state shall be confirmed after integration.

Integration operations may create the required integration commit on the protected target. Such operations shall remain distinct from ordinary direct development commits.

If the integrated result differs materially from the verified candidate, affected verification requirements shall be repeated before the implementation unit is declared complete.

### 8. Branch Synchronization and History Integrity

#### 8.1. Topic Branch Synchronization

Topic branches shall remain sufficiently synchronized with their intended integration targets.

Synchronization shall preserve approved implementation scope and architectural contracts.

Updating a topic branch from its intended integration target may proceed within authorized implementation scope.

Unpublished personal topic branches may be rebased when doing so does not compromise required traceability or verification evidence.

Rebasing published or shared branches shall require appropriate coordination and explicit approval where existing history is rewritten.

#### 8.2. History Management

| Operation                                                     | Policy                                                      |
| ------------------------------------------------------------- | ----------------------------------------------------------- |
| Updating a topic branch from its integration target           | Permitted within authorized scope.                          |
| Rebasing an unpublished personal topic branch                 | Permitted.                                                  |
| Rebasing a published or shared branch                         | Subject to coordination and applicable explicit approval.   |
| Rewriting `main` history                                      | Prohibited during ordinary development.                     |
| Force-pushing `main`                                          | Prohibited during ordinary development.                     |
| Force-pushing maintained release branches                     | Prohibited during ordinary development.                     |
| Force-pushing topic branches                                  | Exceptional and explicitly authorized.                      |
| Resolving conflicts within approved scope                     | Permitted with applicable reverification.                   |
| Introducing architectural changes through conflict resolution | Requires renewed architectural and implementation approval. |

Exceptional repository recovery involving protected history shall require separately evaluated and explicitly authorized recovery procedures.

Such recovery operations shall not constitute ordinary branch management.

#### 8.3. Verification Validity

Changes introduced through synchronization, rebasing, conflict resolution, or integration shall require affected verification evidence to be reconsidered.

Where relevant behavior, dependencies, configuration, or architectural contracts change, the applicable verification requirements shall be repeated.

The intended integration candidate shall remain consistent with the reviewed and verified implementation.

A previous successful verification result shall not independently establish correctness after material repository changes.

### 9. Release Branch Architecture

#### 9.1. Conditional Release Branch Creation

Release branches shall be introduced only when justified by an actual release stabilization or maintenance requirement.

Development before the first release may proceed through `main` and authorized topic branches without establishing a release branch.

Release branch creation shall require an approved objective, an appropriate verified starting reference, and explicit authorization.

#### 9.2. Release Branch Naming

Release branches shall follow the pattern:

```text
release/<major>.<minor>
```

Illustrative release branch names include:

```text
release/0.1
release/0.2
release/1.0
release/1.1
release/2.0
```

Each release branch shall represent a workspace release line rather than an independently versioned crate.

Patch releases shall ordinarily be maintained within their corresponding major-minor release line.

Separate branches shall not ordinarily be created for each patch release.

Illustrative version identifiers shall not constitute approval of an initial version, supported version line, or release schedule.

#### 9.3. Release Branch Responsibilities

Release branches may support:

- Release stabilization.
- Approved defect corrections.
- Security updates.
- Compatibility corrections.
- Release-specific documentation.
- Release-specific verification.
- Maintenance of previously released version lines.

New unrelated capabilities shall ordinarily target `main`.

Release branches shall not become independent general development branches.

Maintenance changes shall be isolated, verified, accepted, and integrated according to the applicable implementation governance requirements.

#### 9.4. Release Branch Lifetime

Release branches may remain long-lived while their corresponding release lines remain supported.

Their lifetime shall depend on approved release maintenance and support requirements.

The branching strategy shall not mandate maintenance of any particular number of release lines.

Release branch retirement shall follow the applicable release governance and branch cleanup requirements.

#### 9.5. Release Governance Boundaries

The following requirements shall remain subject to subsequent versioning and release governance:

- Initial workspace version.
- Semantic version progression.
- Git tag naming and signing requirements.
- Release candidate and prerelease conventions.
- Supported release lines.
- Maintenance and end-of-life policies.
- Release verification requirements.
- Crate publication order.
- Changelog generation.
- Release and publication authorization.

Creating or integrating a release branch shall not independently authorize release publication.

### 10. Hotfix and Correction Propagation Strategy

#### 10.1. Hotfix Classification

A hotfix represents an urgent correction requiring prioritized implementation and integration.

Hotfixes may address released defects, security vulnerabilities, data integrity concerns, severe regressions, or other justified urgent problems.

Hotfix classification shall not independently authorize implementation or permit bypassing architectural, security, testing, acceptance, or integration requirements.

#### 10.2. Hotfix Branch Creation

Hotfix branches shall ordinarily use the pattern:

```text
hotfix/<descriptive-subject>
```

A hotfix branch shall originate from the affected integration branch or maintained release line.

Where an affected released version has no corresponding maintenance branch, an appropriate release branch may be established from its exact verified release reference with explicit authorization.

The affected version or integration target shall be identified before implementation begins.

#### 10.3. Hotfix Lifecycle

The hotfix process shall:

1. Identify the defect and affected versions or integration lines.
2. Determine the appropriate starting reference and integration target.
3. Establish and approve a focused correction plan.
4. Authorize the hotfix branch and implementation.
5. Implement the correction and applicable regression tests.
6. Perform applicable verification.
7. Obtain implementation acceptance.
8. Obtain explicit integration authorization.
9. Integrate and confirm the correction within the affected target.
10. Evaluate propagation to other affected integration and supported release lines.
11. Obtain separate release authorization where publication is required.
12. Perform authorized branch cleanup when applicable.

Urgency may justify prioritized or accelerated review.

Urgency shall not justify silently bypassing applicable approval gates or verification requirements.

#### 10.4. Forward-Port and Backport Requirements

Corrections shall be evaluated for applicability to other affected integration and supported release lines.

A forward-port shall represent propagation of a correction from an older release line to a newer development or release line.

A backport shall represent propagation of a correction from a newer development or release line to an older supported release line.

Propagation should occur through focused changes, including an appropriate cherry-pick or an adapted implementation.

Entire older release branches shall not ordinarily be merged into `main` solely to propagate individual corrections.

Each affected target shall receive applicable independent verification, acceptance, and integration authorization.

Successful verification on one release line shall not independently establish correctness on another release line.

Differences in architecture, dependencies, public contracts, or implementation behavior shall be considered when adapting corrections.

### 11. Branch Protection

#### 11.1. Protected Integration Targets

The following branches shall constitute protected integration targets:

- `main`.
- Active release stabilization and maintenance branches.

Protected integration targets shall preserve authorized and verified repository state.

| Operation                           | `main`      | Release Branch | Topic Branch                            |
| ----------------------------------- | ----------- | -------------- | --------------------------------------- |
| Ordinary direct development commits | Prohibited. | Prohibited.    | Permitted within authorization.         |
| Unauthorized integration            | Prohibited. | Prohibited.    | Prohibited.                             |
| Ordinary force push                 | Prohibited. | Prohibited.    | Exceptional and authorized.             |
| Routine history rewriting           | Prohibited. | Prohibited.    | Conditional.                            |
| Applicable verification             | Mandatory.  | Mandatory.     | Mandatory before protected integration. |
| Integration authorization           | Required.   | Required.      | As applicable.                          |
| Automatic deletion                  | Prohibited. | Prohibited.    | Conditional and authorized.             |

#### 11.2. Protection Enforcement

Repository-hosting protection mechanisms shall enforce the approved branch protection requirements where applicable infrastructure is available.

Exact hosting configuration, mandatory automated checks, reviewer requirements, approval counts, and branch protection mechanisms shall remain subject to subsequent tooling and continuous integration decisions.

The absence of automated enforcement shall not remove the obligation to comply with this ADR.

Local repository operations shall preserve the same architectural and integration requirements where hosted protection mechanisms are unavailable.

### 12. Pull Request and Local Integration Governance

#### 12.1. Pull Request Integration

Pull requests shall constitute the preferred integration mechanism for significant changes once appropriate remote repository and hosting infrastructure are available.

A significant pull request shall identify:

- Objective and implementation scope.
- Related requirements.
- Applicable accepted ADRs.
- Associated implementation unit.
- Architectural changes.
- Implementation changes.
- Security implications.
- Observed verification results.
- Documentation changes.
- Acceptance criteria and their satisfaction.
- Known limitations.

Pull requests shall not be merged merely because their source changes have been generated or compiled.

Incomplete, unverified, unauthorized, or architecturally inconsistent changes shall not be recommended for integration.

#### 12.2. Governed Local Integration

A hosted pull request shall not constitute an unconditional prerequisite when the required remote repository or hosting infrastructure is unavailable.

Local integration may be performed through an explicitly authorized process providing equivalent applicable governance.

Local integration shall include:

- Review of the intended changes.
- Applicable verification evidence.
- Formal implementation acceptance.
- Confirmation of the intended integration target and method.
- Explicit integration authorization.
- Confirmation of the resulting repository state.

Once mandatory hosted protections or pull request requirements have been established, local integration shall not be used to circumvent them.

#### 12.3. Developer Authority

Repository operations shall remain subject to the developer authority established by ADR 0013.

Branch creation, renaming, integration, history rewriting, and deletion shall not be performed outside their authorized scope.

Proposing Git commands shall not independently establish that those commands have been executed.

### 13. Branch Cleanup and Abandonment

#### 13.1. Cleanup Eligibility

Temporary branches shall be reviewed for cleanup once their responsibilities have concluded.

| Branch Condition          | Required Treatment                            |
| ------------------------- | --------------------------------------------- |
| Successfully integrated   | Eligible for authorized cleanup.              |
| Active implementation     | Retain.                                       |
| Verification pending      | Retain.                                       |
| Blocked implementation    | Retain or explicitly archive.                 |
| Superseded implementation | Review before cleanup.                        |
| Abandoned implementation  | Explicitly authorize abandonment and cleanup. |
| Supported release line    | Retain.                                       |
| End-of-life release line  | Review according to release governance.       |

#### 13.2. Cleanup Requirements

Before deleting a branch, establish that:

- Its required changes have been integrated or intentionally preserved.
- Unique required work will not be unintentionally lost.
- No active implementation depends on the branch.
- Required historical or release references remain available.
- Branch deletion has been authorized.

Squash integration may preserve the accepted changes without retaining the original branch commits as ancestors of the integration target.

Consequently, ancestry-based merge indicators shall not independently establish whether a squash-integrated branch is safe to delete.

Cleanup verification shall consider the actual integrated changes and any remaining unique work.

Local and remote branch deletion shall remain subject to explicit authorization.

Cleanup authorization may be included within the original integration authorization when the affected branch references and cleanup conditions are explicitly identified.

#### 13.3. Branch Abandonment

Abandonment shall not constitute successful implementation completion.

Abandoned or superseded work shall be reviewed to determine whether relevant implementation knowledge, documentation, or unique changes require preservation.

Required work shall not be discarded without explicit authorization.

Branch deletion shall not be used to conceal failed verification or unresolved architectural problems.

### 14. Policy Adoption and Repository Transition

#### 14.1. Prospective Adoption

This branching strategy shall apply prospectively.

Existing accepted ADR commits and legitimate repository history shall remain preserved.

Previously integrated changes shall not require retrospective branch reconstruction, rebasing, or history rewriting solely to conform to this ADR.

The existing documentation bootstrap workflow may be used for integration of this ADR before branching policy activation, subject to explicit developer authorization.

#### 14.2. Activation Requirements

Before activating the branching strategy:

- Inspect the current repository state.
- Identify the current branch and existing branch references.
- Review outstanding repository changes.
- Identify applicable local and remote repository configuration.
- Determine any required primary branch configuration.
- Establish the applicable branch protection arrangements.
- Obtain authorization for required transition operations.

Repository transition shall preserve existing legitimate work and accepted architectural records.

No branch shall be arbitrarily created, renamed, merged, or deleted as a consequence of ADR acceptance alone.

Following authorized activation, subsequent repository changes shall comply with the approved branching strategy.

#### 14.3. Architectural Governance Boundaries

This ADR shall establish branching and integration governance without independently authorizing:

- Repository initialization or remote repository creation.
- Branch creation or renaming.
- Branch protection configuration changes.
- Workspace initialization.
- Capability implementation.
- Commit convention adoption.
- Release publication.
- Continuous integration configuration.

Such operations shall remain subject to their applicable planning and authorization requirements.

## Rationale

A protected-main branching strategy provides a focused repository model aligned with SQTree's ADR-driven incremental implementation lifecycle.

Maintaining one mandatory permanent integration branch reduces synchronization complexity and avoids unnecessary separation between development and accepted repository state.

Short-lived topic branches provide isolation for incomplete changes while supporting independently reviewable implementation units.

The default relationship between implementation units and topic branches preserves responsibility boundaries and promotes focused integration.

Standardized branch categories and naming conventions improve repository discoverability and communicate implementation intent.

Squash integration provides a concise integrated history while allowing temporary working commits to remain isolated within topic branches.

Justified alternative integration methods retain flexibility when individual commits or branch topology have meaningful historical value.

Conditional release branches accommodate future release stabilization and maintenance requirements without introducing unnecessary permanent branch overhead.

Explicit hotfix and correction propagation requirements preserve reliability across affected version lines while preventing urgent changes from bypassing implementation governance.

Branch protection, synchronization requirements, verification integrity, and controlled cleanup preserve repository history and reduce the risk of unauthorized integration or accidental work loss.

Governed local integration allows SQTree to maintain consistent engineering discipline before mature repository-hosting and continuous integration infrastructure becomes available.

Prospective policy adoption preserves existing architectural history and prevents unnecessary repository reconstruction.

Together, these decisions provide a maintainable branching strategy suitable for SQTree's current development workflow and future collaborative development.

## Consequences

### Positive Consequences

- Minimal mandatory permanent branch complexity.
- Clear authoritative integration branch.
- Isolated implementation changes.
- Predictable implementation unit and branch relationships.
- Consistent branch naming conventions.
- Improved reviewability and integration traceability.
- Focused primary repository history.
- Reduced unauthorized integration risk.
- Explicit release stabilization and maintenance procedures.
- Controlled hotfix and correction propagation.
- Preservation of accepted architectural history.
- Support for individual and collaborative development.
- Compatibility with future automated repository protections.

### Negative Consequences

- Topic branch management introduces additional repository operations.
- Squash integration does not preserve every original working commit within the primary integration history.
- Synchronization and conflict resolution may require repeated verification.
- Multiple maintained release lines introduce additional coordination responsibilities.
- Correction propagation may require release-specific implementation adaptations.
- Some branch protection requirements depend on repository-hosting infrastructure.
- Explicit integration and cleanup authorization require procedural discipline.

These consequences shall be managed through cohesive implementation units, proportionate planning, focused branches, objective verification, and controlled repository integration.

## Implementation Considerations

The branching strategy shall be established before significant SQTree development begins.

Actual adoption shall require inspection of the existing repository state and authorization of any necessary transition operations.

The `main` branch shall become the authoritative integration branch through an appropriately planned and authorized repository configuration process.

Topic branch creation shall be incorporated into applicable implementation plans established under ADR 0013.

Applicable integration requirements shall remain consistent with existing workspace architecture, crate responsibilities, dependency boundaries, naming conventions, documentation requirements, and verification governance.

The following specialized requirements shall remain subject to subsequent architectural decisions:

- Commit types, scopes, message structure, and traceability.
- Workspace versioning and release governance.
- Git tag conventions.
- Release maintenance and support policies.
- Changelog generation through approved tooling.
- Repository-hosting configuration.
- Automated branch protection requirements.
- Continuous integration and delivery.
- Pull request templates and enforcement mechanisms.
- Repository recovery procedures.
- Workspace initialization planning.

No external dependency, Git extension, repository-hosting service, or additional development tool shall be required solely by acceptance of this ADR.

Acceptance of this ADR shall establish branching governance but shall not independently authorize repository modifications, branch operations, workspace initialization, capability implementation, or release publication.

## Verification

Compliance with this ADR shall be evaluated through repository state inspection, branch reference review, implementation plan review, approval records, integration evidence, applicable verification results, and branch lifecycle confirmation.

Verification shall establish that:

- The repository maintains `main` as its mandatory permanent integration branch following policy activation.
- No additional permanent branch is introduced without architectural approval.
- Topic branches follow approved categories and naming conventions.
- Release branches follow the approved version-oriented naming convention.
- Branch scope corresponds to the associated approved implementation responsibility.
- Branch origins and integration targets remain consistent with their authorized purposes.
- Branch creation receives applicable authorization.
- Branch lifecycle operations remain consistent with ADR 0013.
- Ordinary development changes remain isolated from protected integration branches.
- Squash integration constitutes the default integration strategy.
- Alternative integration methods receive appropriate justification and approval.
- Protected branch history remains preserved.
- Synchronization and conflict resolution do not introduce unauthorized changes.
- Material changes receive applicable reverification.
- Release branches are introduced only when justified.
- Hotfixes remain subject to implementation approval and verification requirements.
- Corrections are evaluated and propagated to affected integration and supported release lines where applicable.
- Each affected target receives appropriate independent verification.
- Significant pull requests or authorized local integration reviews contain the required information.
- Integration receives explicit authorization and confirmation.
- Branch cleanup does not unintentionally discard required work.
- Policy adoption preserves existing legitimate repository history.
- Repository operation and verification claims remain supported by actual evidence.

Successful branch creation, commit creation, merge execution, or push execution shall not independently establish compliance with implementation, verification, acceptance, or release governance.

Repository integration shall remain subject to the applicable Definition of Done established by ADR 0013.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
