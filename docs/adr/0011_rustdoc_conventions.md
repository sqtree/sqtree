# ADR 0011 — Rustdoc Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree adopts a documentation-first engineering culture in which documentation evolves alongside architecture and implementation.

Consistent Rustdoc conventions are required to communicate public contracts, implementation responsibilities, behavioral guarantees, invariants, limitations, and usage requirements throughout the workspace.

## Decision Drivers

- Idiomatic Rust documentation practices.
- Documentation consistency and discoverability.
- Explicit behavioral contracts.
- Accurate safety and error documentation.
- Public API usability.
- Testable documentation examples.
- Documentation integrity and maintainability.

## Considered Alternatives

### Unrestricted Documentation

Allow individual contributors to determine documentation structure, coverage, and content independently.

This provides flexibility but may introduce inconsistent documentation and incomplete public contracts.

### Standardized and Responsibility-Oriented Documentation

Establish consistent Rustdoc syntax, documentation coverage, semantic content, section headings, and verification requirements.

This improves documentation quality while allowing documentation depth to remain proportionate to implementation complexity.

## Decision

SQTree shall adopt standardized, responsibility-oriented Rustdoc conventions.

### General Documentation

- Documentation shall use clear, concise, and professional English.
- Public Rust APIs shall include meaningful Rustdoc documentation.
- Crate-level and module-level documentation shall ordinarily use `//!`.
- Item-level documentation shall ordinarily use `///`.
- Documentation shall begin with a concise summary of purpose.
- Private implementations shall be documented where their purpose, behavior, constraints, or invariants are not evident.
- Comments that merely repeat implementation details shall be discouraged.

### Documentation Coverage

Documentation shall communicate information appropriate to the documented responsibility.

| Item                  | Expected Content                                     |
| --------------------- | ---------------------------------------------------- |
| Crate                 | Purpose, responsibilities, boundaries, and usage.    |
| Module or source file | Scope, design intent, and responsibilities.          |
| Struct                | Represented concept, invariants, and intended usage. |
| Enum                  | Represented concept and variant semantics.           |
| Trait                 | Behavioral contracts and implementation obligations. |
| Function or method    | Purpose, inputs, outputs, behavior, and guarantees.  |
| Error                 | Failure conditions and interpretation.               |
| Feature flag          | Capability, requirements, and compatibility.         |

Documentation depth shall remain proportionate to the documented item's complexity and architectural significance.

### Standard Documentation Sections

The following Rustdoc headings shall be used where applicable.

| Heading           | Purpose                                                            |
| ----------------- | ------------------------------------------------------------------ |
| `# Examples`      | Demonstrate correct usage.                                         |
| `# Errors`        | Describe relevant failure conditions.                              |
| `# Panics`        | Describe conditions that cause panics.                             |
| `# Safety`        | Explain safety requirements and caller or implementor obligations. |
| `# Invariants`    | Describe conditions that must remain true.                         |
| `# Limitations`   | Describe unsupported or restricted behavior.                       |
| `# Compatibility` | Describe dialect, version, or feature restrictions.                |

Applicable safety requirements shall be explicitly documented for unsafe public contracts.

Empty, irrelevant, and unnecessarily repetitive sections shall be avoided.

### Documentation Examples

Rustdoc examples shall demonstrate meaningful and supported usage.

Examples shall be executable and testable wherever practical.

| Annotation     | Intended Usage                                                   |
| -------------- | ---------------------------------------------------------------- |
| `rust`         | Normal testable Rust examples.                                   |
| `no_run`       | Examples that shall compile without execution.                   |
| `compile_fail` | Examples demonstrating intentionally rejected compilation.       |
| `ignore`       | Exceptional examples requiring documented justification.         |
| `text`         | Non-executable representations, including SQL and `.sqm` syntax. |

Documentation examples shall not require uncontrolled external resources, expose sensitive information, or misrepresent unsupported functionality.

### Documentation References

Rustdoc intra-doc links shall be preferred when referencing Rust items.

Documentation references shall remain accurate and consistent with established public contracts and module organization.

### Documentation Integrity

Documentation shall accurately reflect implemented behavior and distinguish proposed, approved, implemented, experimental, verified, deprecated, and unsupported capabilities.

Documentation shall not:

- Promise guarantees that implementations cannot enforce.
- Conceal relevant failure conditions or limitations.
- Misrepresent SQL dialect compatibility.
- Expose credentials or sensitive information.
- Remain inconsistent with implementation changes.

Strict dialect isolation shall remain consistent with ADR 0004.

Documentation changes shall accompany implementation changes affecting documented contracts, behavior, guarantees, or limitations.

## Rationale

Standardized Rustdoc conventions improve public API usability, implementation comprehension, and architectural consistency.

Explicit error, panic, safety, invariant, and compatibility documentation supports reliable API consumption.

Testable examples provide additional verification evidence, while documentation integrity requirements prevent unsupported behavioral claims.

Responsibility-oriented documentation avoids unnecessary verbosity without compromising meaningful technical information.

## Consequences

### Positive Consequences

- Consistent and discoverable API documentation.
- Clearer behavioral contracts and implementation obligations.
- Explicit safety requirements and limitations.
- Improved usage examples and documentation verification.
- Reduced documentation drift.

### Negative Consequences

- Additional documentation and maintenance responsibilities.
- Documentation accuracy requires manual review.
- Some examples require specialized verification arrangements.

## Implementation Considerations

These conventions shall govern Rustdoc documentation throughout the SQTree workspace.

Documentation shall be introduced and maintained alongside authorized implementations.

Exact Rustdoc lint configurations, automated coverage enforcement, documentation hosting, and publishing workflows shall remain subject to subsequent development tooling and CI decisions.

Acceptance of this ADR shall not independently authorize implementation.

## Verification

Documentation compliance shall be evaluated through source review, applicable Rustdoc diagnostics, documentation generation, and documentation tests.

The following mandatory documentation quality gates shall remain applicable:

```bash
cargo test --workspace --doc
cargo doc --workspace --no-deps
```

Corresponding Cargo aliases shall be established according to the implementation deadlines defined by ADR 0004.

Verification shall establish that:

- Public APIs contain meaningful documentation.
- Applicable documentation sections are present.
- Behavioral guarantees and limitations are accurate.
- Documentation examples are appropriately annotated and verified.
- Documentation references remain valid.
- Documentation remains synchronized with implementation.
- Sensitive information is not disclosed.

Successful documentation generation and documentation tests shall not independently establish documentation accuracy, functional correctness, or production readiness.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
