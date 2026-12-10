# ADR 0010 — Test Function Naming Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree requires consistent test function naming conventions to ensure that verification scenarios remain descriptive, discoverable, and maintainable.

Test organization, test file naming, and general function naming conventions are established by ADRs 0005, 0006, and 0009.

Test function identifiers shall complement these conventions by communicating the behaviors and architectural guarantees being verified.

## Decision Drivers

- Idiomatic Rust naming conventions.
- Behavioral clarity.
- Test discoverability.
- Consistent verification terminology.
- Explicit expected outcomes and conditions.
- Context-aware naming.
- Explicit dialect distinctions.
- Maintainability.

## Considered Alternatives

### Classification-Oriented Naming

Use mandatory prefixes such as `test_` or `should_` to identify test functions.

This provides recognizable naming patterns but may introduce unnecessary redundancy and insufficient behavioral context.

### Behavior-Oriented Naming

Name test functions according to the operation, expected behavior, and relevant verification conditions.

This improves test discoverability and communicates verification intent without requiring redundant classification prefixes.

## Decision

SQTree shall adopt descriptive, contextual, and behavior-oriented test function naming conventions.

### General Naming

- Test function identifiers shall use `snake_case`.
- Names shall communicate the behavior being verified.
- Mandatory `test_` or `should_` prefixes shall not constitute the default convention.
- Unnecessary abbreviations and ambiguous identifiers shall be discouraged.
- Naming conventions shall apply consistently to unit, integration, and asynchronous tests.

### Behavioral Naming Pattern

The preferred naming pattern shall be:

```text
<operation>_<expected_behavior>_<condition>
```

This pattern shall remain flexible according to the verification scenario and surrounding module context.

The operation or condition may be omitted when its meaning is already sufficiently established.

Test names shall prioritize behavioral clarity rather than mechanically requiring every naming component.

### Verification Scenario Naming

Test identifiers shall distinguish expected outcomes and relevant verification conditions.

| Scenario             | Illustrative Identifier                 |
| -------------------- | --------------------------------------- |
| Successful operation | `compile_produces_valid_sql`            |
| Invalid input        | `compile_rejects_invalid_identifier`    |
| Empty input          | `execute_rejects_empty_statement`       |
| Boundary condition   | `encode_accepts_maximum_integer`        |
| Error propagation    | `execute_propagates_connection_error`   |
| Transaction behavior | `rollback_discards_uncommitted_changes` |
| Dialect isolation    | `execute_rejects_mismatched_dialect`    |
| Migration integrity  | `validate_rejects_modified_migration`   |
| Regression           | `compile_preserves_parameter_order`     |
| Security             | `bind_preserves_parameter_separation`   |

Test names shall describe observable behavior or the specific invariant being verified rather than unnecessarily exposing implementation details.

Generic identifiers such as `test1`, `test_success`, `test_failure`, and `test_edge_case` shall be discouraged.

### Context-Aware Naming

Test identifiers shall avoid unnecessarily repeating information established by their surrounding modules and verification suites.

For example, within an identifier validation test module:

```rust
#[test]
fn rejects_empty_identifier() {
    // Verification
}

#[test]
fn accepts_valid_identifier() {
    // Verification
}
```

Contextual information shall not be omitted when its absence introduces ambiguity.

### Dialect-Specific Naming

Database-specific test functions shall use the established `pgsql` and `mysql` identifiers where explicit dialect distinctions are required.

Illustrative identifiers include:

- `compile_pgsql_uses_numbered_placeholders`.
- `compile_mysql_uses_question_mark_placeholders`.
- `execute_rejects_pgsql_statement_on_mysql`.
- `execute_rejects_mysql_statement_on_pgsql`.

Dialect-specific naming shall support verification of the strict dialect isolation requirements established by ADR 0004.

Naming alone shall not constitute evidence of dialect isolation or execution correctness.

### Asynchronous Test Naming

Asynchronous test functions shall follow the same behavior-oriented naming conventions.

Redundant `_async` suffixes shall ordinarily be omitted unless they distinguish meaningful verification scenarios.

Concrete asynchronous testing mechanisms shall remain subject to subsequent architectural decisions.

## Rationale

Behavior-oriented naming communicates verification intent more effectively than generic test classification prefixes.

Explicit expected outcomes and conditions improve test discoverability and facilitate failure diagnosis.

Context-aware naming reduces unnecessary redundancy while consistent dialect terminology reinforces established architectural distinctions.

Applying uniform naming principles across test categories improves maintainability without imposing an unnecessarily rigid naming pattern.

## Consequences

### Positive Consequences

- Consistent and descriptive test identifiers.
- Improved verification discoverability.
- Clearer expected behaviors and conditions.
- Reduced naming redundancy.
- Improved interpretation of test failures.
- Consistent dialect-specific verification terminology.

### Negative Consequences

- Descriptive test names may be longer.
- Behavioral naming requires engineering judgment.
- Some naming requirements cannot be verified exclusively through automated checks.

## Implementation Considerations

These conventions shall govern subsequent test function declarations throughout SQTree.

Test names shall accurately reflect their implemented assertions and verification objectives.

Test coverage requirements, assertion conventions, testing frameworks, mocking strategies, database integration environments, and concrete test implementations shall remain subject to their respective architectural decisions.

All illustrative identifiers shall remain examples rather than mandatory test inventories.

Acceptance of this ADR shall not independently authorize implementation.

## Verification

Compliance shall be evaluated through source review, test inspection, and applicable compiler and Clippy diagnostics.

Verification shall establish that:

- Test function identifiers follow `snake_case`.
- Names accurately describe verified behaviors.
- Expected outcomes and relevant conditions remain identifiable.
- Unnecessary prefixes, suffixes, and contextual repetition are avoided.
- Failure, boundary, regression, and security scenarios remain distinguishable.
- Database dialect qualifiers are explicit where required.
- Naming remains consistent across unit, integration, and asynchronous tests.
- Test names correspond to their actual verification behavior.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0009 — Function Naming Conventions](0009_function_naming_conventions.md)
