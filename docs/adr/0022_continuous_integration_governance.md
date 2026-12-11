# ADR 0022 — Continuous Integration Governance

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent, reproducible, and objective verification before integrating implementation changes.

Existing ADRs establish implementation approval gates, branch protection, development tooling, dependency governance, testing requirements, and release verification.

Continuous integration governance is required to automate applicable verification responsibilities without introducing premature infrastructure complexity or bypassing developer approval.

## Decision Drivers

- Consistent and reproducible verification.
- Protected repository integration.
- Architectural and dependency integrity.
- Security and supply-chain protection.
- Traceable verification evidence.
- Proportionate automation complexity.
- Preservation of explicit developer authorization.

## Considered Alternatives

| Alternative                          | Assessment                                                            |
| ------------------------------------ | --------------------------------------------------------------------- |
| Manual verification only             | Insufficient long-term enforcement.                                   |
| Comprehensive automation immediately | Introduces premature infrastructure complexity.                       |
| Incremental continuous integration   | Provides controlled automation aligned with established requirements. |

Incremental continuous integration is preferred.

## Decision

### 1. CI Provider

GitHub Actions shall be the preferred CI provider, subject to confirmation of the repository hosting environment.

Workflow configuration shall reside under `.github/workflows/` when GitHub Actions is adopted.

Verification shall remain based on portable project commands.

Where hosted CI is unavailable, an explicitly approved local verification equivalent shall apply under ADR 0014 until hosted enforcement becomes operational.

### 2. Incremental Automation

CI capabilities shall evolve incrementally.

| Stage                  | Responsibilities                                                                       |
| ---------------------- | -------------------------------------------------------------------------------------- |
| Foundation             | Baseline quality gates, architecture verification, and applicable dependency auditing. |
| Capability development | Integration testing, database services, and compatibility matrices.                    |
| Advanced verification  | Security, performance, and specialized testing.                                        |
| Release                | Package verification and approved release automation.                                  |

Deferred automation shall not substitute for current verification obligations.

### 3. Workflow Organization

Workflows shall remain cohesive and organized by responsibility.

| Workflow       | Responsibility                                  |
| -------------- | ----------------------------------------------- |
| `ci.yml`       | Baseline quality and architecture verification. |
| `security.yml` | Dependency auditing and security verification.  |
| `release.yml`  | Future authorized release automation.           |

Additional workflows shall require justification.

Release automation shall not be introduced during structural workspace initialization.

### 4. Workflow Triggers

| Event                                           | Responsibility                             |
| ----------------------------------------------- | ------------------------------------------ |
| Pull request targeting `main`                   | Mandatory applicable verification.         |
| Pull request targeting an active release branch | Mandatory applicable verification.         |
| Push to a protected branch                      | Post-integration verification.             |
| Manual execution                                | Authorized verification and maintenance.   |
| Scheduled execution                             | Periodic dependency and security auditing. |
| Release tag creation                            | Future approved release verification.      |

Redundant topic branch pipelines may be avoided where equivalent pull request verification exists.

Trigger conditions and filters shall not bypass mandatory verification or leave required checks unresolved.

### 5. Mandatory Checks

CI shall preserve the baseline quality gates established by ADRs 0013 and 0017.

| Check Identifier   | Command or Responsibility                                             |
| ------------------ | --------------------------------------------------------------------- |
| `format`           | `cargo ws-fmt-check`                                                  |
| `check`            | `cargo ws-check`                                                      |
| `clippy`           | `cargo ws-clippy`                                                     |
| `test`             | `cargo ws-test`                                                       |
| `doc-test`         | `cargo ws-doc-test`                                                   |
| `doc`              | `cargo ws-doc`                                                        |
| `architecture`     | Applicable architecture aliases and dependency boundary verification. |
| `dependency-audit` | Approved dependency auditing and security verification.               |

Architecture verification shall establish actual dependency compliance rather than merely successful command execution.

Requirements not yet automatically verifiable shall retain explicit manual review.

### 6. Reproducible Execution

CI shall use the authoritative project configuration, including:

- Pinned Rust toolchain and required components.
- Standardized Cargo aliases.
- Shared formatting and lint configuration.
- Tracked workspace lockfile.
- Approved external executable versions.

Locked dependency verification shall apply where supported without modifying mandatory alias semantics.

An approved Linux hosted runner configuration shall be preferred initially. Additional environments shall follow ADR 0021 verification matrices.

### 7. Protected Integration

Applicable mandatory CI checks shall become required integration checks for `main` and active release branches where supported.

Verification evidence shall correspond to the intended integration candidate.

Material changes invalidating existing evidence shall require appropriate reverification.

Successful CI shall not independently authorize repository integration or replace developer acceptance under ADR 0013.

### 8. Dependency Auditing and Security

CI shall establish applicable verification for:

- Known dependency vulnerabilities.
- Licensing compatibility.
- Approved dependency sources.
- Internal dependency boundaries.
- Accidental credential exposure.
- Unsafe Rust restrictions.

`cargo-audit` and `cargo-deny` shall be evaluated as candidate auditing tools. Their selection, versions, configuration, and installation shall remain subject to ADR 0020.

Applicable dependency auditing shall become operational before completing the first implementation introducing external Cargo dependencies.

Dependency-free workspace initialization shall document applicable security verification and justified inapplicability.

Periodic dependency auditing should subsequently identify newly disclosed vulnerabilities independently of source changes.

### 9. CI Security

CI workflows shall:

- Use minimum necessary execution permissions.
- Prefer read-only repository permissions for ordinary verification.
- Pin approved reusable actions to full commit identifiers.
- Exclude publication credentials from ordinary verification.
- Prevent privileged execution of untrusted pull request code.
- Protect credentials and sensitive environment information.

Hosted runners shall be preferred initially.

### 10. Commit Validation

Commit conventions established by ADR 0015 and initial manual validation established by ADR 0017 shall remain authoritative.

Automated commit validation may be introduced incrementally.

Validation shall distinguish temporary working commits from commits intended for protected integration history.

No additional validation framework shall be independently approved by this ADR.

### 11. Verification Evidence and Failure Handling

CI results shall preserve verification status semantics established by ADR 0013.

Mandatory failures shall not be concealed through permitted-error settings, unjustified exclusions, or repeated execution merely to obtain passing results.

Required but unexecuted checks shall not be represented as passed.

Execution logs and relevant artifacts shall remain traceable to the verified source revision and environment.

### 12. Resource Governance

CI complexity and resource consumption shall remain proportionate to verification requirements.

Caching, parallel execution, cancellation of superseded runs, and selective specialized testing may be introduced where justified without compromising verification integrity.

No arbitrary execution time, coverage threshold, or resource budget shall be imposed by this ADR.

### 13. Release Automation

Release verification shall preserve ADR 0016 requirements.

Successful CI, repository integration, or release tag creation shall not independently authorize publication.

Future publication automation shall require explicit approval, protected credentials, verified source identity, dependency-ordered publication, and appropriate recovery handling.

Automatic publication shall remain outside workspace initialization scope.

### 14. Activation and Implementation Deadlines

| Milestone                          | Required Responsibility                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------------------------- |
| Repository governance activation   | Confirm hosting environment, protection capabilities, and applicable verification workflow. |
| Workspace initialization           | Implement and verify baseline CI where hosted infrastructure is available.                  |
| First external dependency          | Establish applicable dependency auditing and security verification.                         |
| Database capability implementation | Establish required real database integration checks.                                        |
| Public compatibility commitments   | Establish applicable verification matrices.                                                 |
| Public release                     | Establish applicable release verification.                                                  |

Initial CI workflows shall be verified successfully before their check identifiers become mandatory branch protection requirements.

Approved local verification shall preserve integration discipline during bootstrap without bypassing existing mandatory hosted checks.

Exact workflow configuration, runner environments, action revisions, auditing tools, and protection settings shall require implementation planning and authorization.

This ADR shall become authoritative upon formal acceptance without independently authorizing repository changes, tool installation, dependency introduction, or publication.

## Rationale

Incremental continuous integration provides consistent verification while limiting premature infrastructure complexity.

Portable commands and pinned environments improve reproducibility. Protected integration, controlled workflow permissions, and dependency auditing strengthen architectural and supply-chain integrity.

Explicit approval boundaries preserve developer control over implementation, integration, and publication.

## Consequences

### Positive Consequences

- Consistent automated verification.
- Reproducible execution environments.
- Stronger protected branch enforcement.
- Improved dependency and supply-chain security.
- Traceable verification evidence.
- Controlled automation expansion.

### Negative Consequences

- Workflow and auditing maintenance responsibilities.
- Hosted runner resource consumption.
- Increasing verification costs as supported capabilities expand.

## Verification

Verification shall establish that:

- Applicable mandatory checks execute successfully.
- CI uses approved project configuration and environments.
- Architecture and dependency requirements are verified.
- Required checks enforce applicable integration restrictions.
- Workflow permissions and action references satisfy approved security requirements.
- Verification evidence corresponds to the intended source revision.
- Failed, blocked, and unexecuted checks are accurately reported.
- Applicable activation deadlines are satisfied.
- Integration and publication remain explicitly authorized.

## References

- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0014 — Branching Strategy](0014_branching_strategy.md)
- [ADR 0015 — Commit Conventions](0015_commit_conventions.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0017 — Development Tooling Governance](0017_development_tooling_governance.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [ADR 0020 — External Dependency Governance](0020_external_dependency_governance.md)
- [ADR 0021 — Testing and Verification Strategy](0021_testing_and_verification_strategy.md)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
