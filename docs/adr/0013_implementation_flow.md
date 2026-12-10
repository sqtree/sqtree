# ADR 0013 — Implementation Flow

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree adopts an architecture-first engineering philosophy in which significant technical, architectural, organizational, and behavioral decisions shall be discussed, documented, and explicitly approved before implementation.

The project's modular workspace architecture, specialized crate responsibilities, strict dependency boundaries, and engineering conventions require a disciplined implementation process that preserves architectural integrity throughout development.

Architectural approval alone does not establish implementation readiness, authorize source changes, demonstrate functional correctness, or authorize repository integration.

A standardized implementation lifecycle is therefore required to govern planning, authorization, incremental execution, verification, acceptance, and integration.

The implementation flow shall formalize the project's existing planning and execution governance while avoiding unnecessary administrative overhead for routine engineering activities.

## Decision Drivers

- Architectural integrity and decision traceability.
- Explicit developer authority and implementation authorization.
- Incremental and independently reviewable implementation.
- Controlled implementation scope.
- Consistent public API contracts.
- Preservation of crate responsibilities and dependency boundaries.
- Early identification of implementation risks.
- Objective and reproducible verification.
- Documentation integrity.
- Security and reliability.
- Focused repository changes.
- Sustainable engineering productivity.
- Transparent implementation and verification status.

## Considered Alternatives

### Implementation-First Development

Begin implementation before establishing complete architectural decisions and refine the architecture as implementation progresses.

This approach reduces initial planning overhead and may accelerate exploratory development.

However, it increases the risk of architectural drift, unauthorized public contracts, inconsistent implementations, unnecessary dependencies, and subsequent rework.

This approach is incompatible with SQTree's established ADR-first governance.

### Comprehensive Upfront Implementation

Establish comprehensive designs for entire crates or subsystems and subsequently implement them as large development units.

This approach provides broad architectural visibility and substantial upfront planning.

However, large implementation units increase review complexity, delay verification, complicate fault isolation, and may introduce speculative abstractions or premature architectural commitments.

This approach shall not constitute the default implementation strategy.

### ADR-Driven Incremental Implementation

Establish approved architectural decisions and decompose capabilities into cohesive implementation units.

Each implementation unit shall receive proportionate planning, explicit authorization, implementation, verification, documentation, acceptance, and integration.

This approach preserves architectural traceability, limits implementation scope, improves reviewability, and enables earlier verification.

Its disadvantages include additional planning and approval responsibilities, together with the need for disciplined dependency sequencing.

This approach provides the preferred balance between architectural integrity, engineering productivity, and implementation reliability.

## Decision

SQTree shall adopt ADR-driven incremental implementation governed by explicit approval gates, cohesive implementation units, proportionate planning, controlled execution, objective verification, formal acceptance, and authorized repository integration.

### 1. Implementation Governance Principles

All implementation activities shall conform to the following principles:

- Plan before implementing.
- Establish significant architectural decisions through approved ADRs.
- Preserve accepted architectural decisions and public contracts.
- Obtain explicit implementation authorization.
- Implement one clearly defined implementation unit at a time within the collaborative development workflow.
- Avoid unrelated changes and speculative functionality.
- Integrate testing and documentation into implementation.
- Verify implementation outcomes objectively.
- Communicate implementation limitations and verification status accurately.
- Obtain explicit acceptance and integration authorization.

Routine engineering decisions that conform to accepted architecture and authorized implementation scope shall not require additional ADRs or unnecessary approval requests.

Significant new decisions or modifications to existing architectural contracts shall remain subject to ADR governance.

### 2. Implementation Approval Gates

The existing eight approval gates shall govern SQTree's implementation lifecycle.

| Gate | Responsibility                       | Required Outcome                                             |
| ---- | ------------------------------------ | ------------------------------------------------------------ |
| G1   | Problem definition and requirements. | Approved objectives, requirements, scope, and constraints.   |
| G2   | Architecture and design decisions.   | Applicable architectural and technical decisions approved.   |
| G3   | Naming and public API decisions.     | Significant identifiers and public contracts approved.       |
| G4   | Implementation planning.             | Implementation and verification plan approved.               |
| G5   | Implementation authorization.        | Explicit permission to implement the approved unit.          |
| G6   | Testing and verification.            | Applicable verification requirements satisfied and approved. |
| G7   | Documentation and acceptance.        | Implementation deliverables reviewed and formally accepted.  |
| G8   | Integration and completion.          | Repository integration authorized, performed, and confirmed. |

#### 2.1. Approval Integrity

Architectural approval, implementation planning approval, implementation authorization, verification approval, implementation acceptance, and integration authorization shall remain logically distinct.

Approval of one stage shall not independently authorize progression through another stage.

Acceptance of an ADR shall not independently authorize implementation of its decisions.

Approval of an implementation unit shall not authorize unrelated implementation units or capabilities.

#### 2.2. Proportionate Gate Handling

Approval gates shall be applied proportionately to the complexity, risk, and architectural significance of the implementation unit.

Previously established requirements, naming conventions, architectural decisions, and public contracts may satisfy applicable gate requirements through explicit reference.

Multiple gate outcomes may be approved through a single explicit confirmation when their respective outcomes and authorized scope remain individually identifiable.

Separate approval messages shall not be required solely for administrative purposes.

No applicable gate shall be silently bypassed.

Where a gate introduces no new decision, its satisfaction or non-applicability shall be established through the implementation plan.

#### 2.3. Architectural Decision Review

Significant architectural decisions shall follow the discussion, formal documentation, review, and acceptance requirements established by ADR 0001.

Unresolved architectural decisions shall prevent authorization of affected implementation activities.

Material changes to an accepted architectural decision shall follow the applicable superseding ADR process.

### 3. Development Hierarchy and Implementation Units

SQTree development shall be organized into the following conceptual hierarchy:

```text
SQTree Project
└── Development Phase
    └── Capability
        └── Implementation Unit
            ├── Source Changes
            ├── Tests
            ├── Documentation
            └── Verification
```

A development phase represents a related collection of architectural and engineering objectives.

A capability represents a coherent functional, infrastructure, or engineering responsibility.

An implementation unit represents a focused portion of a capability that can be independently understood, implemented, reviewed, and verified.

#### 3.1. Implementation Unit Granularity

Implementation units shall:

- Address a clearly defined objective.
- Maintain cohesive responsibilities.
- Have identifiable implementation boundaries.
- Establish objective acceptance criteria.
- Remain independently reviewable and verifiable.
- Avoid unrelated changes.
- Respect approved crate responsibilities and dependency boundaries.

An implementation unit may span multiple files, modules, or crates when required by its approved responsibility.

Implementation unit boundaries shall not be determined solely by arbitrary file counts, source code size, or estimated implementation effort.

#### 3.2. Incremental Execution

Within the collaborative development workflow, only one implementation unit shall be actively implemented at a time.

Subsequent implementation units may be identified or planned without independently authorizing their implementation.

Implementation units shall be sequenced according to their architectural and technical dependencies.

The next implementation unit shall ordinarily begin after the preceding unit has satisfied its applicable completion requirements.

Blocked or deferred units shall be explicitly identified before changing the active implementation unit.

The entire project or a substantial subsystem shall not be implemented as a single uncontrolled implementation sequence.

### 4. Implementation Planning

Every implementation unit shall have a proportionate implementation plan before implementation authorization.

The plan shall address the following applicable requirements:

| Planning Component       | Required Information                                    |
| ------------------------ | ------------------------------------------------------- |
| Objective                | Intended engineering outcome.                           |
| Scope                    | Included responsibilities and changes.                  |
| Exclusions               | Explicitly excluded responsibilities and changes.       |
| Requirements             | Functional and non-functional expectations.             |
| Constraints              | Architectural, technical, and operational restrictions. |
| Architectural References | Applicable accepted ADRs.                               |
| Dependencies             | Required capabilities and approved dependencies.        |
| Affected Crates          | Responsible and affected workspace crates.              |
| Affected Files           | Expected file creation, modification, or removal.       |
| Public Contracts         | Significant types, traits, functions, and interfaces.   |
| Implementation Approach  | Proposed technical execution sequence.                  |
| Security                 | Relevant risks, invariants, and restrictions.           |
| Testing                  | Required test scenarios and verification strategy.      |
| Documentation            | Required Rustdoc and supporting documentation.          |
| Acceptance Criteria      | Objective conditions for implementation acceptance.     |
| Integration              | Expected change boundaries and proposed commit.         |

#### 4.1. Planning Proportionality

Planning depth shall reflect the implementation unit's complexity, risk, dependencies, and architectural significance.

| Change Classification            | Planning Expectations                                                         |
| -------------------------------- | ----------------------------------------------------------------------------- |
| Routine documentation correction | Concise scope and review requirements.                                        |
| Internal refactoring             | Focused plan and applicable regression verification.                          |
| Bug fix                          | Reproduction, intended correction, and regression verification.               |
| New capability                   | Comprehensive implementation planning and applicable architectural decisions. |
| Architectural modification       | Architectural discussion and accepted ADR before implementation.              |

Routine changes shall not require new ADRs unless they introduce a significant decision or modify an existing architectural contract.

Previously approved requirements and decisions shall be reused where applicable rather than unnecessarily reconsidered.

Implementation shall not begin while material requirements, architectural decisions, or acceptance criteria remain unresolved.

### 5. Definition of Ready

An implementation unit shall satisfy its applicable Definition of Ready before receiving implementation authorization.

The Definition of Ready shall establish that:

- Objectives and requirements are established.
- Implementation scope and exclusions are defined.
- Applicable architectural decisions are accepted.
- Significant naming and public contracts are approved.
- Required dependencies are available or appropriately addressed within the implementation plan.
- The implementation plan is approved.
- Relevant security considerations are identified.
- Testing requirements are established.
- Documentation requirements are established.
- Acceptance criteria are objectively verifiable.
- Material uncertainties are resolved.

Satisfying the Definition of Ready establishes eligibility for implementation authorization.

It shall not replace explicit Gate 5 authorization.

### 6. Implementation Authorization

Implementation shall begin only after explicit authorization of the identified implementation unit.

Authorization shall apply to the approved objective, scope, implementation plan, public contracts, and applicable architectural decisions.

Authorization shall not independently permit:

- Expansion into unrelated capabilities.
- Changes to accepted architectural contracts.
- Unauthorized public API modifications.
- Introduction of unapproved external dependencies.
- Violations of established crate dependency boundaries.
- Unauthorized unsafe Rust.
- Bypassing required security or verification requirements.
- Repository integration or release publication.

Routine implementation details governed by accepted decisions and the authorized scope may proceed without additional approval.

### 7. Implementation Scope Control

Implementation scope shall remain controlled throughout execution.

New requirements, architectural conflicts, and material implementation changes shall be identified and resolved through the appropriate approval gates.

| Discovered Situation                              | Required Action                                            |
| ------------------------------------------------- | ---------------------------------------------------------- |
| Routine internal implementation detail            | Proceed within authorized scope.                           |
| Additional test for approved behavior             | Proceed within authorized scope.                           |
| Missing documentation for approved functionality  | Provide the required documentation.                        |
| Necessary correction within approved scope        | Proceed and disclose significant corrections.              |
| Unrelated improvement opportunity                 | Record separately without expanding scope.                 |
| New or materially modified public API requirement | Return to G3 and applicable subsequent gates.              |
| Material implementation plan change               | Return to G4 and obtain renewed authorization.             |
| New external dependency                           | Obtain applicable dependency approval before introduction. |
| Architectural inconsistency                       | Return to G2 and applicable subsequent gates.              |
| New capability or expanded requirements           | Return to G1 and applicable subsequent gates.              |

Affected implementation activities shall stop when a material issue requires an unresolved architectural decision or renewed authorization.

Unaffected activities may continue only where they remain independently within the existing authorized scope.

Changes requiring renewed authorization shall be reflected in the applicable implementation plan, public contracts, acceptance criteria, and verification requirements.

A failed implementation approach shall not independently authorize an alternative that materially changes approved architecture or implementation scope.

### 8. Implementation Execution

Authorized implementation shall comply with accepted SQTree architectural decisions, engineering conventions, security requirements, and applicable Rust implementation standards.

Implementation shall prioritize:

- Clear and explicit responsibilities.
- Readable and idiomatic Rust.
- Appropriate encapsulation and visibility.
- Strong typing and compile-time guarantees where appropriate.
- Explicit ownership and error propagation.
- Preservation of established invariants.
- Predictable resource management.
- Maintainable and testable abstractions.

Implementation shall avoid undocumented placeholders, incomplete required functionality, speculative abstractions, unauthorized dependencies, and unrelated modifications.

Existing behavior outside the approved implementation scope shall be preserved.

Implementation decisions that materially affect public contracts, security, crate boundaries, or established architecture shall remain subject to their respective governance requirements.

### 9. Implementation Deliverables

Implementation deliverables shall provide sufficient information for independent review, local application, verification, and repository integration.

The standard deliverable organization shall include:

1. Implementation objective and approved scope.
2. Summary of affected files.
3. Exact file paths and complete source file contents.
4. Significant implementation decisions.
5. Relevant tests and documentation.
6. Verification commands and observed results.
7. Known limitations and outstanding requirements.
8. Proposed commit message.
9. Acceptance and integration checklist.

Deliverable detail shall remain proportionate to the implementation unit.

#### 9.1. Source File Delivery

Complete file contents shall be the default when creating or modifying source files.

Each file shall be identified by its exact repository-relative path.

Isolated fragments or patches may be provided when explicitly requested.

Existing unrelated behavior shall be preserved when modifying source files.

Where existing file contents are unavailable, their preservation shall not be claimed as independently verified.

Material uncertainty concerning existing source contents shall be resolved before affected changes are represented as integration-ready.

#### 9.2. Implementation Transparency

Implementation deliverables shall distinguish:

- Proposed changes.
- Generated or modified source files.
- Locally applied changes.
- Observed verification results.
- Pending verification.
- Known limitations.
- Accepted implementation.
- Confirmed repository integration.

Providing source file contents shall not independently establish that those contents have been applied to the repository.

Implementation deliverables shall not contain misleading claims regarding correctness, security, verification, integration, or production readiness.

### 10. Testing and Verification Flow

Testing shall be an integral implementation responsibility rather than an optional activity performed after implementation.

SQTree shall adopt test-oriented implementation.

Test-driven development may be used and should be preferred where expected behavior can be independently established before implementation.

Strict test-first development shall not constitute a universal requirement for every implementation unit.

The testing approach shall reflect the implementation's responsibilities, complexity, and risk.

#### 10.1. Verification Sequence

The implementation verification process shall:

1. Establish acceptance criteria before implementation authorization.
2. Identify applicable test scenarios.
3. Implement functionality and relevant tests within the authorized scope.
4. Execute applicable quality gates.
5. Collect objective verification evidence.
6. Resolve identified failures.
7. Review verification results before Gate 6 approval.

Tests shall verify meaningful behavior, public contracts, architectural invariants, and failure conditions.

Applicable scenarios shall include expected behavior, invalid input, boundary conditions, error propagation, state transitions, regression scenarios, and security-sensitive behavior.

#### 10.2. Mandatory Baseline Quality Gates

The following established quality gates shall remain mandatory where applicable:

```bash
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo test --workspace --doc
cargo doc --workspace --no-deps
```

Corresponding Cargo aliases shall be established and verified according to the requirements and implementation deadlines established by ADRs 0002 and 0004.

Aliases shall preserve the behavior and failure reporting of their underlying commands.

Applicable architectural and dependency verification requirements established by existing ADRs shall remain mandatory.

Successful execution of baseline quality gates shall not independently establish compliance with all architectural, security, or behavioral requirements.

#### 10.3. Additional Verification

Additional verification shall be established according to implementation responsibilities and risks.

| Verification Category    | Intended Responsibility                             |
| ------------------------ | --------------------------------------------------- |
| Unit testing             | Behavioral contracts and internal invariants.       |
| Integration testing      | Actual component interactions.                      |
| Database testing         | Database-specific behavior and execution contracts. |
| Regression testing       | Prevention of previously identified defects.        |
| Compile-fail testing     | Verification of applicable compile-time guarantees. |
| Security testing         | Security-sensitive behavior and restrictions.       |
| Dependency verification  | Architectural dependency compliance.                |
| Feature verification     | Feature-dependent behavior and compatibility.       |
| Performance benchmarking | Performance-sensitive behavior.                     |
| Documentation testing    | Rustdoc examples and documented usage.              |

Mock-based verification shall not be represented as a substitute for actual database verification when real database behavior constitutes an acceptance requirement.

Exact testing frameworks, database version matrices, feature combinations, supported platforms, security auditing mechanisms, and CI requirements shall remain subject to their respective architectural decisions.

#### 10.4. Verification Status Integrity

Verification results shall use the following status terminology:

| Status         | Meaning                                                                     |
| -------------- | --------------------------------------------------------------------------- |
| Passed         | Successful execution results have been observed.                            |
| Failed         | Execution or verification has identified a failure.                         |
| Pending        | Required verification has not been performed or confirmed.                  |
| Blocked        | Verification cannot proceed because a required prerequisite is unavailable. |
| Not Applicable | The requirement genuinely does not apply, with documented justification.    |

Required verification shall not be reported as passed without supporting evidence.

Unavailable verification shall not be classified as not applicable merely to permit acceptance.

When execution is unavailable, the required verification commands shall be provided and their results accurately identified as pending or blocked.

For infrastructure initialization, applicable checks shall be performed when their necessary infrastructure becomes available and before the implementation unit requiring them is declared complete.

Documentation-only changes performed before workspace initialization shall not require unavailable Cargo verification where such verification is genuinely inapplicable.

#### 10.5. Verification Failures and Reverification

Failed verification shall prevent Gate 6 approval.

Corrections may proceed within the existing authorized scope.

Material corrections requiring architectural changes, public contract changes, or implementation plan changes shall return to the appropriate approval gates.

Subsequent changes shall invalidate previous verification evidence where those changes affect the applicability of that evidence.

Affected verification requirements shall be repeated before implementation acceptance.

### 11. Implementation Status Lifecycle

Implementation units shall maintain a status lifecycle independent of the ADR lifecycle.

| Status      | Meaning                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------ |
| Proposed    | Requirements or an implementation unit have been introduced.                               |
| Planned     | Applicable architecture, public contracts, and implementation planning have been approved. |
| Authorized  | Explicit implementation authorization has been granted.                                    |
| In Progress | Authorized implementation is underway.                                                     |
| Implemented | Implementation deliverables have been produced; verification may remain pending.           |
| Verified    | Applicable verification has been completed and approved.                                   |
| Accepted    | Implementation deliverables and documentation have been formally accepted.                 |
| Integrated  | Repository integration has been authorized, performed, and confirmed.                      |
| Blocked     | Progress cannot continue because a material prerequisite or unresolved issue remains.      |

The ordinary implementation progression shall be:

```text
Proposed
    ↓
Planned
    ↓
Authorized
    ↓
In Progress
    ↓
Implemented
    ↓
Verified
    ↓
Accepted
    ↓
Integrated
```

Blocked status may apply when an implementation unit cannot continue at its current stage.

Resumption shall require resolution of the blocker and satisfaction of any applicable approval requirements.

Failed verification or material implementation changes shall return the implementation unit to the appropriate earlier stage.

An implementation unit's status shall reflect actual completed activities and approved outcomes.

An accepted ADR shall not independently establish any implementation status beyond the architectural decision it records.

A dedicated implementation tracking file, issue management system, or automation mechanism shall not be mandatory under this ADR.

### 12. Documentation and Implementation Acceptance

Documentation shall evolve alongside implementation.

Implementation documentation shall conform to ADR 0011 and applicable project documentation requirements.

Documentation shall accurately communicate:

- Implemented behavior.
- Public contracts.
- Architectural responsibilities.
- Important invariants.
- Error and failure conditions.
- Safety requirements.
- Supported capabilities.
- Compatibility restrictions.
- Known limitations.
- Relevant usage examples.

Documentation shall not represent proposed or approved functionality as implemented functionality.

Gate 7 acceptance shall require review of the completed implementation deliverables, applicable verification evidence, documentation, acceptance criteria, and known limitations.

Required verification shall be satisfied before implementation acceptance.

Implementation acceptance shall not independently authorize repository integration or publication.

### 13. Repository Integration

Repository integration shall occur only after implementation acceptance and explicit integration authorization.

The general integration process shall be:

1. Complete the authorized implementation unit.
2. Satisfy applicable verification requirements.
3. Review documentation and acceptance criteria.
4. Obtain formal implementation acceptance.
5. Review repository changes and the proposed commit.
6. Obtain explicit integration authorization.
7. Perform and confirm repository integration.

Repository changes shall remain focused, reviewable, and traceable to their approved implementation scope.

Unrelated changes shall not be combined merely for integration convenience.

A repository commit shall not independently establish implementation correctness, verification, or acceptance.

Branch organization, commit conventions, merge strategies, pull request requirements, and the precise relationship between implementation units and commits shall remain subject to subsequent development governance decisions.

Implementation acceptance and repository integration shall not independently authorize a release, package publication, or production deployment.

### 14. Definition of Done

An implementation unit shall be declared complete only after satisfying its applicable Definition of Done.

The Definition of Done shall establish that:

- The authorized implementation scope is fulfilled.
- Accepted architectural decisions are preserved.
- Approved public contracts are preserved.
- Applicable implementation conventions are followed.
- Required tests are implemented.
- Applicable quality gates have passed.
- Security requirements are satisfied.
- Dependency requirements are satisfied.
- Required documentation is complete and accurate.
- Acceptance criteria are satisfied.
- Known limitations are accurately documented.
- Implementation has been formally accepted.
- Repository integration has been authorized and confirmed.

Required functionality shall not remain incomplete.

Required verification shall not remain failed, pending, or blocked.

Known limitations may remain only where they are outside the approved scope or otherwise consistent with approved acceptance criteria.

An implementation unit shall not be declared complete solely because its source files have been generated, compiled, or committed.

### 15. Collaborative Development Responsibilities

The collaborative development workflow shall preserve explicit developer authority over architectural decisions, implementation authorization, acceptance, and repository operations.

| Responsibility               | Engineering Assistant                             | Project Developer                               |
| ---------------------------- | ------------------------------------------------- | ----------------------------------------------- |
| Architecture analysis        | Propose and evaluate alternatives.                | Review and approve decisions.                   |
| ADR preparation              | Draft proposed documentation.                     | Formally accept and integrate ADRs.             |
| Implementation planning      | Prepare and justify implementation plans.         | Review and approve plans.                       |
| Implementation authorization | Request explicit authorization.                   | Authorize implementation.                       |
| Source delivery              | Produce authorized implementation deliverables.   | Apply and review repository changes.            |
| Verification                 | Provide commands and analyze available results.   | Execute local verification and provide results. |
| Implementation acceptance    | Evaluate deliverables against requirements.       | Approve implementation acceptance.              |
| Repository integration       | Propose integration commands and commit messages. | Perform and confirm repository operations.      |
| Release preparation          | Evaluate readiness against approved requirements. | Authorize release and publication.              |

Where repository access or command execution is unavailable, verification shall depend on the evidence provided by the project developer.

The engineering assistant shall not claim independent repository inspection, source modification, successful command execution, or completed integration without supporting evidence.

Implementation proposals and recommendations shall remain subject to the project developer's explicit authority.

## Rationale

ADR-driven incremental implementation preserves SQTree's architecture-first engineering philosophy while establishing a practical development lifecycle.

Explicit approval gates distinguish architectural decisions from implementation authorization and prevent unauthorized progression into implementation or repository integration.

Cohesive implementation units reduce review complexity, improve fault isolation, support incremental verification, and preserve clear implementation responsibilities.

Proportionate planning and reuse of accepted decisions reduce unnecessary administrative overhead without weakening architectural governance.

Scope control prevents architectural drift and ensures that newly discovered requirements receive appropriate review.

The Definition of Ready establishes objective implementation prerequisites, while the Definition of Done prevents incomplete or unverified work from being represented as complete.

Test-oriented implementation integrates verification into development without imposing a universally rigid test-first methodology.

Independent implementation statuses provide accurate visibility into planning, authorization, execution, verification, acceptance, and integration.

Complete source delivery, accurate documentation, objective verification evidence, and transparent collaborative responsibilities support maintainability, reproducibility, and developer trust.

Together, these requirements establish a sustainable implementation process appropriate for SQTree's modular architecture and long-term reliability objectives.

## Consequences

### Positive Consequences

- Explicit and predictable implementation lifecycle.
- Improved architectural traceability.
- Clear implementation authorization boundaries.
- Independently reviewable implementation units.
- Reduced unauthorized scope expansion.
- Earlier identification of architectural and implementation problems.
- Improved testing and verification discipline.
- Consistent source delivery and documentation.
- Objective implementation readiness and completion criteria.
- Accurate implementation and verification status.
- Focused and traceable repository integration.
- Preservation of developer authority.

### Negative Consequences

- Additional planning and approval responsibilities.
- Increased coordination requirements between implementation units.
- Explicit documentation and verification maintenance.
- Potential delays when required architectural decisions remain unresolved.
- Sequential implementation within the collaborative workflow may reduce parallel development opportunities.
- Some architectural and behavioral requirements require manual review.
- Verification may depend on locally available infrastructure and developer-provided evidence.

These consequences shall be managed through proportionate planning, reuse of established decisions, cohesive implementation units, and explicit communication of blockers.

## Implementation Considerations

This ADR shall govern subsequent SQTree implementation activities, including infrastructure initialization, workspace configuration, crate development, capability implementation, refactoring, bug correction, testing, and supporting documentation.

The implementation flow shall be established before significant development begins.

Implementation units shall reference applicable accepted ADRs and preserve their established requirements.

The baseline Cargo aliases and verification tooling shall be introduced according to the implementation requirements established by ADRs 0002 and 0004.

The following specialized governance requirements shall remain subject to subsequent architectural decisions:

- Branching and merge strategy.
- Commit message and commit scope conventions.
- Versioning and release governance.
- Development tooling configuration.
- Exact Cargo alias identifiers and specifications.
- External dependency evaluation procedures.
- Detailed Rust implementation standards.
- Public API design conventions.
- Testing frameworks and verification matrices.
- Security auditing and vulnerability management.
- Continuous integration and delivery.
- Capability-specific architectural design.
- Workspace initialization planning.

The implementation unit hierarchy, approval gate terminology, implementation status lifecycle, Definition of Ready, and Definition of Done shall not independently require a dedicated project management system.

Acceptance of this ADR shall establish implementation governance but shall not independently authorize repository initialization, workspace scaffolding, capability implementation, or release publication.

## Verification

Compliance with this ADR shall be evaluated through implementation plan review, approval records, source review, architectural review, applicable verification evidence, documentation review, and repository integration confirmation.

Verification shall establish that:

- Significant architectural decisions receive discussion, documentation, and formal approval.
- Applicable approval gate outcomes remain identifiable.
- Implementation authorization is explicit.
- Implementation units remain cohesive and independently reviewable.
- Implementation planning satisfies the applicable Definition of Ready.
- Implementation scope remains consistent with its authorization.
- Material changes receive appropriate renewed approval.
- Crate responsibilities and dependency boundaries remain preserved.
- Source deliverables identify exact file paths and provide complete contents by default.
- Tests verify approved behavioral contracts and architectural invariants.
- Applicable quality gates are performed and their results accurately reported.
- Verification failures and unavailable prerequisites prevent premature acceptance.
- Documentation remains accurate and synchronized with implementation.
- Implementation status accurately reflects completed activities.
- Implementation acceptance precedes repository integration.
- Repository integration receives explicit authorization and confirmation.
- Completed implementation units satisfy the applicable Definition of Done.
- No unsupported claims of verification, integration, security, or production readiness are introduced.

Successful compilation, test execution, or repository commits shall not independently establish compliance with the complete implementation lifecycle.

Implementation completeness shall require satisfaction of all applicable architectural, functional, verification, documentation, acceptance, and integration requirements.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
- [ADR 0007 — Struct Naming Conventions](0007_struct_naming_conventions.md)
- [ADR 0008 — Enum Naming Conventions](0008_enum_naming_conventions.md)
- [ADR 0009 — Function Naming Conventions](0009_function_naming_conventions.md)
- [ADR 0010 — Test Function Naming Conventions](0010_test_function_naming_conventions.md)
- [ADR 0011 — Rustdoc Conventions](0011_rustdoc_conventions.md)
- [ADR 0012 — Trait Naming Conventions](0012_trait_naming_conventions.md)
