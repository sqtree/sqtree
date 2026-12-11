# ADR 0020 — External Dependency Governance

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires controlled external dependency adoption to preserve security, maintainability, portability, compatibility, and architectural integrity.

External dependencies shall provide justified engineering value without introducing unnecessary complexity or encouraging unsafe reinvention.

Existing architectural decisions establish internal dependency boundaries, implementation approval requirements, coordinated versioning, and development tooling. Complementary external dependency governance is required.

## Decision Drivers

- Dependency necessity and discipline.
- Security and supply-chain integrity.
- Licensing compatibility.
- Maintainability and sustainability.
- Compilation and runtime efficiency.
- Platform and Rust version compatibility.
- Controlled dependency configuration.
- Explicit developer approval.

## Considered Alternatives

| Alternative                      | Assessment                                                      |
| -------------------------------- | --------------------------------------------------------------- |
| Dependency-free development      | Risks unnecessary reinvention and security deficiencies.        |
| Unrestricted dependency adoption | Introduces excessive complexity and supply-chain risks.         |
| Governed internal-first approach | Balances necessity, security, reliability, and maintainability. |

The governed internal-first approach is preferred.

## Decision

### 1. Internal-First Policy

Prefer Rust's standard library and existing SQTree implementations when they provide reasonable, safe, and maintainable solutions.

External dependencies shall address established engineering requirements.

Unnecessary dependency adoption and unnecessary reinvention shall both be avoided.

### 2. Dependency Evaluation

Every proposed external dependency shall be evaluated against the following criteria.

| Criterion                | Evaluation Responsibility                           |
| ------------------------ | --------------------------------------------------- |
| Necessity                | Established engineering requirement.                |
| Internal alternatives    | Suitable standard library or internal solutions.    |
| Security history         | Relevant vulnerabilities and remediation practices. |
| Maintenance status       | Ongoing maintenance and reliability.                |
| Licensing                | Compatibility with SQTree's licensing.              |
| API stability            | Compatibility and upgrade risks.                    |
| Transitive dependencies  | Additional dependency footprint.                    |
| Compile-time impact      | Compilation overhead.                               |
| Runtime performance      | Relevant operational cost.                          |
| Binary size              | Distribution and resource impact.                   |
| Platform compatibility   | Supported development and runtime environments.     |
| MSRV compatibility       | Supported Rust version requirements.                |
| Long-term sustainability | Continued availability and maintainability.         |

Evaluation depth shall reflect dependency complexity, purpose, and risk.

Unverified assumptions shall not be represented as established findings.

### 3. Security-Sensitive Exceptions

Prefer established, well-maintained, independently reviewed implementations where they provide safer or more reliable solutions for cryptography, TLS, authentication primitives, and security-sensitive protocol components.

The internal-first policy shall not justify unsafe reinvention.

Security-sensitive dependencies shall remain subject to evaluation and explicit approval.

### 4. Dependency Classification

| Category            | Responsibility                                 |
| ------------------- | ---------------------------------------------- |
| Normal              | Application or library functionality.          |
| Development         | Tests, examples, and benchmarks.               |
| Build               | Build-time requirements.                       |
| Optional            | Explicitly enabled capabilities.               |
| Target-specific     | Platform-specific requirements.                |
| External executable | Development, verification, or release tooling. |

Optional and target-specific classifications may overlap other dependency categories.

Development and build dependencies shall not be exempt from security, licensing, and maintenance evaluation.

### 5. Centralized Dependency Declarations

External Cargo dependencies should be centralized through `[workspace.dependencies]` and inherited by consuming packages.

Illustrative workspace declaration:

```toml
[workspace.dependencies]
example-crate = { version = "1.2.3", default-features = false }
```

Illustrative member declaration:

```toml
[dependencies]
example-crate.workspace = true
```

Centralized declaration shall not independently authorize dependency usage by individual workspace packages.

The illustrated dependency shall not constitute an approved dependency selection.

### 6. External Version Requirements

| Dependency Kind                    | Version Policy                                          |
| ---------------------------------- | ------------------------------------------------------- |
| Internal SQTree packages           | Exact coordinated versions under ADR 0016.              |
| Third-party registry crates        | Compatible caret requirements by default.               |
| Exact third-party versions         | Justified and approved exceptions.                      |
| Prerelease dependencies            | Explicit justification and approval.                    |
| Unrestricted wildcard requirements | Prohibited.                                             |
| External development executables   | Applicable version-pinning requirements under ADR 0017. |

The tracked workspace `Cargo.lock` shall preserve the resolved dependency state.

Lockfile resolution shall not be represented as independently controlling downstream consumer dependency resolution.

### 7. Dependency Feature Selection

Enable only dependency features required by approved functionality.

Disable default features where they introduce unnecessary capabilities and doing so remains compatible with established requirements.

Review effective feature resolution rather than relying exclusively on individual dependency declarations.

SQTree's public feature flag conventions shall remain subject to their respective architectural decisions.

### 8. Dependency Sources

`crates.io` shall constitute the default source of external Rust crates.

Git dependencies, external path dependencies, alternative registries, vendored dependencies, and dependency overrides shall require specific justification and approval.

Approved Git dependencies should identify immutable commit revisions rather than floating branches.

Temporary overrides shall have documented scope, rationale, risks, and a resolution strategy.

### 9. Dependency Approval and Documentation

Each proposed direct dependency introduction shall document:

- Package identity, source, and version requirement.
- Consuming workspace package and dependency category.
- Purpose and enabled features.
- Applicable evaluation findings and risks.
- Explicit approval.

Dependency decisions may be documented within their associated implementation plans or architectural decisions.

A separate ADR shall be required where dependency selection introduces a significant architectural decision.

Transitive dependencies shall be evaluated through the resolved dependency graph. Individual approval shall be required where material risks justify explicit review.

Dependency approval shall not independently authorize implementation.

### 10. Dependency Maintenance

Dependency upgrades, replacements, and removals shall follow ADR 0013.

- Prefer focused updates over uncontrolled workspace-wide upgrades.
- Review relevant compatibility, security, and licensing changes.
- Reassess affected features and transitive dependencies.
- Remove dependencies that are no longer necessary.
- Review and verify manifest and lockfile changes.

Security urgency shall not bypass applicable approval and verification requirements.

### 11. Dependency Verification

Dependency verification shall use applicable Cargo aliases established by ADR 0017 and additional approved verification mechanisms.

Verification shall address dependency relationships, sources, resolved features, duplicate versions, lockfile consistency, security, licensing, platform compatibility, and Rust version requirements.

Duplicate dependency versions shall receive appropriate review and justification where necessary.

Successful dependency resolution shall not independently establish dependency safety or architectural compliance.

Automated security and license auditing mechanisms shall remain subject to subsequent security and CI governance.

### 12. Governance Boundaries

Workspace initialization shall not introduce unnecessary external Rust dependencies.

Previously approved development executable selections under ADR 0017 shall remain valid. Actual installation shall require applicable implementation authorization.

This ADR shall not independently select database drivers, asynchronous runtimes, serialization frameworks, cryptographic libraries, testing frameworks, or other external dependencies.

Concrete dependency selections shall follow their respective capability requirements.

This ADR shall become authoritative upon formal acceptance without independently authorizing dependency introduction or implementation.

## Rationale

Governed internal-first dependency adoption balances engineering independence with the practical benefits of established external implementations.

Explicit evaluation reduces unnecessary dependencies and improves security, licensing, compatibility, and maintenance awareness.

Centralized declarations, controlled version requirements, and intentional feature selection improve workspace consistency.

Dependency lifecycle governance preserves architectural integrity while allowing justified external capabilities to be introduced incrementally.

## Consequences

### Positive Consequences

- Reduced unnecessary dependency complexity.
- Improved supply-chain and licensing awareness.
- Consistent dependency configuration.
- Controlled version and feature selection.
- Traceable dependency decisions.
- Sustainable dependency maintenance.

### Negative Consequences

- Additional dependency evaluation and approval effort.
- Ongoing maintenance and compatibility review responsibilities.
- Potential implementation overhead where internal solutions are preferred.

No additional crate, auditing tool, or infrastructure is required solely to adopt this policy.

## Verification

Verification shall establish that:

- External dependencies address approved requirements.
- Dependency evaluations satisfy applicable criteria.
- Direct dependency introductions receive explicit approval.
- Dependency declarations, sources, versions, and features follow approved policies.
- Internal crate dependency boundaries remain preserved.
- Transitive dependencies and duplicate versions receive appropriate review.
- Manifest and lockfile changes are consistent and justified.
- Applicable security, licensing, and compatibility requirements are satisfied.
- Applicable quality gates pass.
- Dependency verification relies on observed evidence.

## References

- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0013 — Implementation Flow](0013_implementation_flow.md)
- [ADR 0016 — Versioning and Release Strategy](0016_versioning_and_release_strategy.md)
- [ADR 0017 — Development Tooling Governance](0017_development_tooling_governance.md)
- [ADR 0019 — Rust Implementation Standards](0019_rust_implementation_standards.md)
- [The Cargo Book — Specifying Dependencies](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)
- [The Cargo Book — Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- [The Cargo Book — Features](https://doc.rust-lang.org/cargo/reference/features.html)
- [The Cargo Book — Dependency Resolver](https://doc.rust-lang.org/cargo/reference/resolver.html)
