# ADR 0004 — Crate Dependency Boundaries

- **Status:** Accepted
- **Date:** 2026-12-09
- **Decision Date:** 2026-12-10
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree adopts a modular Cargo workspace architecture consisting of eight specialized crates, as established by ADR 0002.

The individual responsibilities, ownership boundaries, and public architectural roles of these crates are established by ADR 0003.

Although each crate owns a distinct architectural responsibility, several capabilities require interoperability between workspace components.

Structured SQL construction, database connectivity, statement execution, entity persistence, database migration, public orchestration, and command-line operations require clearly defined dependency relationships and communication boundaries.

Without explicit dependency governance, the workspace may accumulate unnecessary coupling, circular dependencies, duplicated functionality, inconsistent execution contracts, unintended feature activation, or dependencies that violate established responsibility boundaries.

Furthermore, SQL compilation and database execution require strict dialect identity preservation to prevent statements compiled for one database dialect from being submitted through an incompatible executor.

The workspace therefore requires an authoritative dependency architecture that establishes permitted dependency relationships, dependency restrictions, shared interoperability boundaries, dialect isolation requirements, dependency management conventions, and verification policies.

## Decision Drivers

- Architectural integrity.
- Alignment with accepted workspace architecture.
- Alignment with accepted crate responsibilities.
- Explicit dependency ownership.
- Acyclic dependency relationships.
- Separation of concerns.
- Dependency inversion.
- Independent specialized crate consumption.
- Component composability.
- Minimal unnecessary coupling.
- Strict SQL dialect isolation.
- Database-specific correctness.
- Security and reliability.
- Controlled feature activation.
- Maintainability.
- Testability.
- Extensibility.
- Consistent dependency management.
- Reproducible verification.
- Prevention of architectural drift.

## Considered Alternatives

### Unrestricted Inter-Crate Dependencies

Workspace crates establish dependency relationships according to individual implementation requirements without an authoritative dependency allowlist.

**Advantages:**

- Greater initial implementation flexibility.
- Reduced architectural coordination.
- Direct access to specialized functionality.

**Disadvantages:**

- Increased risk of circular dependencies.
- Unpredictable dependency relationships.
- Greater coupling between specialized components.
- Increased risk of responsibility violations.
- More difficult independent crate consumption.
- More difficult dependency verification.
- Increased potential for architectural drift.

### Centralized Integration Architecture

Specialized components communicate primarily through a central orchestrator or an extensive foundational implementation layer.

**Advantages:**

- Centralized component coordination.
- Consistent integration entry points.
- Potential reduction of duplicated integration mechanisms.

**Disadvantages:**

- Increased dependency on centralized components.
- Reduced independent specialized crate consumption.
- Excessive foundational or orchestration responsibilities.
- Greater impact from changes to centralized components.
- Increased risk of premature abstraction.
- Potential restriction of database-specific functionality.

### Explicit Acyclic Dependency Architecture

Workspace crates follow an authoritative dependency allowlist derived from accepted responsibility boundaries.

Shared foundational contracts provide interoperability between specialized components without requiring unnecessary dependencies on concrete implementations.

The public orchestrator composes specialized capabilities through controlled dependency and feature relationships.

**Advantages:**

- Explicit and predictable dependency relationships.
- Preservation of independent specialized crate consumption.
- Clear separation between SQL construction and database execution.
- Reduced concrete implementation coupling.
- Controlled feature-based orchestration.
- Improved architectural verification.
- Greater maintainability and extensibility.
- Reduced risk of circular dependencies.
- Clear interoperability boundaries.

**Disadvantages:**

- Requires deliberate shared contract design.
- Requires explicit evaluation of new dependency relationships.
- Introduces additional dependency and feature verification requirements.
- Requires coordination when shared public contracts evolve.

## Decision

SQTree shall adopt an explicit, acyclic, and responsibility-oriented inter-crate dependency architecture.

All internal dependency relationships shall be justified by accepted architectural responsibilities and governed by an authoritative dependency allowlist.

Dependencies shall remain explicit, minimal, reviewable, and consistent with established architectural boundaries.

### Dependency Direction

Dependency relationships shall be expressed from the dependent crate toward the crate on which it depends.

A dependency relationship shall represent a Cargo package dependency rather than a runtime operation flow, data flow, or conceptual component interaction.

Runtime interaction between components shall not independently establish a direct Cargo dependency requirement.

Interoperability through approved shared contracts shall be preferred when direct dependencies on concrete implementations are unnecessary.

### Production Dependency Architecture

The following matrix shall establish the authoritative normal production dependency relationships between SQTree workspace crates.

| Dependent Crate  | Core | Query | Pgsql | Mysql | ORM | Migrate | SQTree | CLI |
| ---------------- | ---- | ----- | ----- | ----- | --- | ------- | ------ | --- |
| `sqtree-core`    | —    | —     | —     | —     | —   | —       | —      | —   |
| `sqtree-query`   | R    | —     | —     | —     | —   | —       | —      | —   |
| `sqtree-pgsql`   | R    | —     | —     | —     | —   | —       | —      | —   |
| `sqtree-mysql`   | R    | —     | —     | —     | —   | —       | —      | —   |
| `sqtree-orm`     | R    | R     | —     | —     | —   | —       | —      | —   |
| `sqtree-migrate` | R    | R     | —     | —     | —   | —       | —      | —   |
| `sqtree`         | O    | O     | O     | O     | O   | O       | —      | —   |
| `sqtree-cli`     | —    | —     | —     | —     | —   | —       | R      | —   |

The matrix shall use the following classifications:

- **R :** Required direct dependency within the intended functional architecture.
- **O :** Permitted optional direct dependency.
- **— :** Direct production dependency not permitted.

Required dependency relationships shall be introduced when justified by the implementation of approved responsibilities.

The existence of a required relationship within this matrix shall not require the premature declaration of an unused dependency during repository scaffolding or incremental workspace initialization.

Optional dependencies shall remain subject to approved feature definitions and activation requirements.

Any direct production dependency not permitted by this matrix shall require architectural evaluation and explicit approval before introduction.

### SQTree Core Dependencies

SQTree Core shall not depend on any other SQTree workspace crate.

It shall remain the independent foundational component of the ecosystem.

Shared foundational contracts shall not reference specialized implementation types in a manner that introduces reverse dependency relationships.

External dependencies, where justified, shall remain subject to the project's external dependency governance.

### SQTree Query Dependencies

SQTree Query shall depend on SQTree Core for approved shared foundational representations and interoperability contracts.

SQTree Query shall not depend on:

- SQTree PostgreSQL.
- SQTree MySQL.
- SQTree ORM.
- SQTree Migrate.
- The public orchestrator.
- SQTree CLI.

SQL construction, AST representation, SQL validation, and dialect compilation shall remain independently usable without concrete database drivers.

Database identity and capability information required by Query shall be supplied through approved contracts rather than obtained through direct database communication.

### Database Driver Dependencies

SQTree PostgreSQL and SQTree MySQL shall depend on SQTree Core for approved connection, execution, transaction, parameter, result, and other foundational contracts.

Neither database driver shall require SQTree Query as a production dependency.

Database drivers shall remain independently usable for approved database execution operations without requiring structured SQL construction infrastructure.

Database drivers shall not depend on:

- Other concrete database drivers.
- SQTree ORM.
- SQTree Migrate.
- The public orchestrator.
- SQTree CLI.

Driver-internal operations required for database connectivity, transaction management, session management, or catalog retrieval shall not establish an alternative general-purpose SQL construction engine.

### SQTree ORM Dependencies

SQTree ORM shall depend on:

- SQTree Core.
- SQTree Query.

SQTree ORM shall delegate structured SQL construction to SQTree Query.

Database execution, transaction coordination, and runtime capability consumption shall occur through approved shared contracts.

SQTree ORM shall not directly depend on concrete database drivers as production dependencies.

SQTree ORM shall not depend on SQTree Migrate, the public orchestrator, or SQTree CLI.

Database-specific execution behavior shall be accessed through approved contracts without introducing unnecessary concrete driver coupling.

### SQTree Migrate Dependencies

SQTree Migrate shall depend on:

- SQTree Core.
- SQTree Query.

SQTree Migrate shall delegate structured SQL construction and dialect compilation to SQTree Query.

Migration execution, transaction coordination, and runtime capability consumption shall occur through approved shared contracts.

SQTree Migrate shall not directly depend on concrete database drivers as production dependencies.

SQTree Migrate shall not depend on SQTree ORM, the public orchestrator, or SQTree CLI.

Database-specific migration requirements shall be addressed through approved execution and capability contracts.

### Migration Language Integration

SQTree shall adopt a dedicated migration language as its primary migration definition mechanism.

Dedicated SQTree migration files shall use the `.sqm` file extension.

SQTree Migrate shall own the migration-specific language, file representation, parsing responsibilities, semantic validation, and migration planning.

SQTree Query shall retain authoritative ownership of general SQL AST representation, SQL structural validation, dialect validation, and SQL compilation.

The dedicated migration language shall translate supported migration operations into structured SQL construction capabilities provided by SQTree Query.

The migration language shall not establish an independent general-purpose SQL AST or dialect compilation engine that duplicates responsibilities owned by SQTree Query.

Compiled migration statements shall be submitted through approved shared execution contracts.

Migration language integration shall preserve the established dependency relationships between SQTree Migrate, SQTree Query, SQTree Core, and concrete database drivers.

The following concerns shall be established through subsequent architectural decisions:

- Migration language grammar and syntax.
- Migration file naming conventions beyond the approved file extension.
- Migration language semantics.
- Language versioning and compatibility.
- Parsing and diagnostic architecture.
- Translation into structured SQL AST representations.
- Dialect declaration and selection mechanisms.
- Migration validation and execution policies.
- Traditional SQL migration file support.
- Raw SQL integration mechanisms.

Acceptance of the dedicated migration language and file extension shall not independently authorize parser implementation, grammar implementation, additional workspace crates, or external parser dependencies.

### Public Orchestrator Dependencies

The `sqtree` crate shall be permitted to depend optionally on:

- SQTree Core.
- SQTree Query.
- SQTree PostgreSQL.
- SQTree MySQL.
- SQTree ORM.
- SQTree Migrate.

These dependencies shall support approved feature-based orchestration and public capability composition.

Dependencies shall remain optional unless a mandatory integration requirement is demonstrated and explicitly approved through architectural review.

The orchestrator shall not depend on SQTree CLI.

The orchestrator shall not activate unrelated specialized capabilities without justification.

The exact feature definitions, default features, dependency activation requirements, public re-exports, and supported feature combinations shall be established through subsequent architectural decisions.

### SQTree CLI Dependencies

SQTree CLI shall depend on the public `sqtree` orchestrator as its exclusive direct internal production dependency.

The CLI shall consume specialized ecosystem capabilities through approved public orchestration contracts.

The CLI shall not directly depend on SQTree Core, SQTree Query, concrete database drivers, SQTree ORM, or SQTree Migrate as production dependencies.

The public orchestrator shall not expose unrelated or unjustified functionality solely to satisfy CLI-specific implementation requirements.

Any future direct CLI dependency on a specialized workspace crate shall require documented architectural justification and explicit approval.

### Shared Interoperability Architecture

SQTree Core shall own approved shared foundational contracts required for communication between specialized components.

The ownership of shared contracts shall remain distinct from the ownership of their concrete implementations.

SQTree Query shall construct and compile structured SQL operations.

Concrete database drivers shall implement approved database execution contracts.

SQTree ORM and SQTree Migrate shall coordinate their respective operations through approved construction and execution interfaces.

The public orchestrator shall compose compatible components without replacing their established responsibilities.

Shared contracts shall not be expanded solely to accommodate speculative future functionality.

### Compiled Statement and Execution Input Ownership

SQTree Query shall own compilation-specific statement representations and metadata.

SQTree Core shall own approved shared execution input contracts required for interoperability between statement producers and database executors.

Compilation-specific representations shall remain distinct from shared execution requirements where their responsibilities differ.

The conversion or adaptation of compiled statements into shared execution inputs shall preserve all information required for correct and secure execution.

Such information shall include, where applicable:

- Compiled SQL text.
- Explicit dialect identity.
- Associated parameter information.
- Required parameter ordering.
- Applicable execution requirements.
- Relevant execution restrictions.

Concrete database drivers shall consume approved execution inputs without requiring direct knowledge of SQL AST representations or Query-specific compilation internals.

The exact representation, ownership model, borrowing behavior, conversion mechanism, and execution interface shall be established through subsequent architectural decisions.

### SQL Dialect and Runtime Capability Ownership

SQTree Query shall own SQL dialect construction, dialect validation, and dialect-specific compilation behavior.

Concrete database drivers shall own database-specific runtime behavior, runtime capability discovery, and execution restrictions.

SQTree Core shall own shared database identity and capability contracts where justified by approved interoperability requirements.

SQTree ORM and SQTree Migrate shall consume applicable identity and capability information through approved contracts.

SQL dialect identity shall remain distinct from database server version information, runtime configuration, permissions, and supported operational capabilities.

Matching dialect identities shall not independently establish support for every SQL statement or database-specific operation.

### Strict Dialect Isolation

Each SQL dialect shall be treated as a distinct and non-interchangeable compilation and execution target.

A compiled statement targeting one dialect shall not be considered compatible with an executor targeting another dialect.

This restriction shall remain applicable even when the generated SQL text is syntactically identical or could otherwise be accepted by the underlying database.

The following dialect invariants shall be mandatory:

1. Every compiled statement shall possess an explicit dialect identity.
2. Every concrete database executor shall possess an explicit dialect identity.
3. The compiled statement dialect and executor dialect shall match exactly.
4. Cross-dialect compiled statement execution shall be prohibited.
5. Identical SQL text shall not establish dialect compatibility.
6. Compiled statements with unknown or unspecified dialect identities shall be rejected.
7. Dialect identity shall be preserved throughout compilation, conversion, adaptation, and execution.
8. Dialect mismatches shall be rejected before statement submission to the database.
9. Implicit dialect conversion, fallback, and dialect relabeling shall be prohibited.
10. Execution of a structured operation against another dialect shall require explicit dialect-specific validation and recompilation from an appropriate source representation.
11. Higher-level components shall not bypass established dialect validation requirements.
12. Matching dialect identities shall not eliminate additional execution and runtime capability validation requirements.

A structured source representation may be reused across dialects only where its representation and semantics explicitly permit such reuse.

Reusing a structured source representation shall not permit reuse of a previously compiled statement across dialect boundaries.

Dialect identity shall remain a mandatory execution invariant rather than descriptive or optional metadata.

### Dialect Validation Enforcement

Dialect validation shall occur through approved compilation and execution contracts.

Database execution interfaces shall reject incompatible compiled statement identities before submitting statements to the database.

Compile-time enforcement shall be preferred where appropriate and technically justified.

Runtime validation shall be required wherever dialect identity cannot be conclusively established through compile-time guarantees.

Dynamic execution interfaces, runtime-selected database drivers, and shared execution input conversions shall preserve the established dialect isolation requirements.

The exact enforcement mechanism shall be established through subsequent Query, shared contract, and database execution architecture decisions.

No public interface shall permit implicit cross-dialect execution of compiled statements.

Any subsequently approved raw SQL execution mechanism shall have an explicit dialect association and shall conform to its applicable security and execution policies.

### Dependency Inversion

Higher-level persistence and migration components shall depend on approved shared execution contracts rather than concrete database implementations.

Concrete database drivers shall implement applicable shared contracts.

The application or public integration layer shall supply an appropriate concrete execution implementation according to approved configuration and orchestration contracts.

Dependency inversion shall not require the removal or concealment of justified database-specific capabilities.

The exact use of generic interfaces, dynamic dispatch, asynchronous contracts, and other Rust abstraction mechanisms shall be established through subsequent architectural decisions.

### Dependency Allowlist Governance

The production dependency matrix shall serve as the authoritative allowlist for internal normal dependencies.

The following governance requirements shall apply:

- Every direct dependency shall support an approved crate responsibility.
- Every direct dependency shall have a demonstrable architectural or implementation requirement.
- Internal dependency relationships shall remain acyclic.
- Unnecessary direct dependencies shall not be introduced.
- Dependencies shall not circumvent accepted responsibility boundaries.
- Specialized library crates shall not depend on the public orchestrator or CLI.
- Concrete database drivers shall not depend on one another.
- ORM and Migrate shall not directly depend on one another.
- Optional dependencies shall not bypass dependency restrictions.
- Target-specific dependency declarations shall not bypass dependency restrictions.
- Dependency aliases and package renaming shall not conceal prohibited relationships.
- Cross-crate interaction shall occur through approved public contracts.

A dependency relationship shall not become acceptable solely because Cargo permits its declaration.

Changes to accepted dependency permissions shall require architectural evaluation, documented justification, and explicit approval.

### Development Dependency Architecture

Development dependencies shall support legitimate testing, example, benchmark, and verification requirements.

Development dependencies shall not establish alternative production integration mechanisms or bypass accepted responsibility boundaries.

Additional internal development-only dependency relationships may be permitted when:

- The relationship addresses a demonstrated verification requirement.
- The relationship remains consistent with established crate responsibilities.
- The relationship does not introduce an internal dependency cycle.
- The relationship is explicitly evaluated and approved.
- The dependency remains restricted to its approved development purpose.

SQTree ORM and SQTree Migrate may use concrete database drivers as development dependencies where justified by approved integration testing requirements.

Such development-only relationships shall not authorize corresponding production dependencies.

SQTree Core shall remain independent of other SQTree crates, including for development purposes.

SQL construction verification within SQTree Query shall remain independently achievable without concrete database drivers.

Cross-component verification may be performed within the public orchestrator where appropriate to its integration responsibilities.

Integration tests involving actual database behavior shall not be replaced solely by mocked execution implementations.

### Build Dependency Architecture

Build dependencies shall not bypass established production dependency restrictions.

Build scripts shall not introduce unauthorized higher-level component dependencies or alternative mechanisms for accessing prohibited functionality.

No internal build dependency relationship is established by this ADR.

Any future internal build dependency shall require architectural justification and explicit approval.

Code generation, procedural macros, and related build-time capabilities shall receive appropriate architectural evaluation before introducing additional package relationships.

### Dependency Cycle Prevention

SQTree shall prohibit internal dependency cycles.

This restriction shall apply to:

- Normal dependencies.
- Optional dependencies.
- Development dependencies.
- Build dependencies.
- Target-specific dependencies.
- Combined relationships between dependency categories.

The declared internal dependency graph shall remain acyclic when all permitted dependency categories and conditional relationships are considered collectively.

Cargo's support for particular development dependency cycles shall not constitute architectural permission to introduce such cycles.

Dependency cycles shall not be resolved through undocumented architectural shortcuts or unauthorized responsibility transfers.

### Centralized Workspace Dependency Management

Internal SQTree package dependency specifications shall be declared centrally through the root Cargo manifest using `[workspace.dependencies]`.

Individual workspace packages shall explicitly inherit the dependency specifications required by their approved responsibilities.

Centralized dependency declarations shall not automatically authorize or activate dependencies within individual workspace packages.

Internal dependencies shall use appropriate local workspace paths and corresponding version requirements according to the approved unified versioning and publication policies.

The concrete dependency version requirement strategy shall be established through subsequent release and compatibility decisions.

Workspace package version inheritance and internal dependency version requirements shall remain consistent.

Release procedures shall account for the distinction between shared workspace version metadata and dependency version requirements.

### Feature-Based Dependency Governance

Cargo features shall support controlled activation of approved optional dependencies.

Feature activation shall not establish dependency relationships prohibited by the production dependency matrix.

Dependency feature configuration shall remain explicit and justified.

Feature relationships shall account for Cargo's additive feature behavior.

Workspace-wide feature activation shall not be treated as sufficient evidence that individual crate configurations operate independently.

The supported feature matrix, default features, feature forwarding rules, and feature-specific verification requirements shall be established through subsequent architectural decisions.

### Connection Pooling Dependency Boundary

The ownership of reusable connection pooling infrastructure shall remain deferred, as established by ADR 0003.

Connection pooling shall not require the public orchestrator.

Any future pooling architecture shall preserve established dependency boundaries or explicitly propose an approved architectural amendment.

The concrete ownership of pooling infrastructure shall not be inferred solely from the existing dependency graph.

No additional crate or dependency relationship for connection pooling is authorized by this ADR.

### Cargo Configuration and Alias Governance

Standardized Cargo commands used for dependency inspection, dependency verification, development, build, testing, documentation, and other applicable workspace verification activities shall be exposed through approved command aliases.

Aliases shall be maintained within `.cargo/config.toml` according to ADR 0002.

The underlying commands and execution semantics shall remain explicitly documented.

Alias definitions shall preserve the intended command arguments, execution behavior, verification requirements, and failure propagation.

Alias implementation shall follow the established development lifecycle:

| Stage                          | Requirement                                                                         |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| Architectural planning         | Identify required development and verification operations.                          |
| Development tooling governance | Establish baseline alias naming conventions and command specifications.             |
| Workspace initialization       | Implement and verify approved baseline aliases.                                     |
| Incremental implementation     | Define additional required aliases before their associated verification activities. |
| Implementation acceptance      | Verify applicable aliases and their underlying operations.                          |

Baseline workspace aliases shall not remain deferred beyond workspace initialization.

Additional aliases identified during incremental implementation shall be defined and implemented before their associated verification activities.

An implementation shall not be declared complete while its required standardized command aliases remain undefined, unimplemented, or unverified.

Alias naming and command specifications shall be established within their designated development stages rather than deferred indefinitely.

Additional Cargo configuration settings shall remain subject to approved development environment and configuration requirements.

## Rationale

An explicit dependency architecture establishes predictable relationships between SQTree components and prevents specialized implementation concerns from propagating unnecessarily across crate boundaries.

Keeping SQTree Core independent preserves its foundational role and prevents reverse dependencies from specialized implementations.

Separating SQL construction from concrete database execution allows Query and the database drivers to remain independently usable.

Shared execution contracts enable ORM and Migrate to operate with appropriate concrete executors without introducing direct production dependencies on individual database drivers.

Maintaining distinct compilation-specific representations and shared execution inputs preserves the separation between SQL construction and execution responsibilities.

A dedicated migration language using the `.sqm` file extension provides a structured foundation for migration definitions while preserving the authoritative SQL construction responsibilities of SQTree Query.

Strict dialect isolation prevents compiled statements from being mistakenly submitted to executors targeting different SQL dialects.

Preserving dialect identity throughout compilation and execution establishes a predictable interoperability invariant without assuming that different database dialects are interchangeable.

Optional orchestrator dependencies preserve flexible capability composition and independent specialized crate consumption.

Orchestrator-only CLI consumption promotes consistency between the ecosystem's public integration interface and its command-line tooling.

A dependency allowlist provides stronger architectural control than relying exclusively on Cargo's technical dependency restrictions.

Centralized dependency specifications promote consistent package management and support the approved unified versioning strategy.

Explicit development dependency policies accommodate meaningful integration verification without permitting unnecessary architectural coupling.

Standardized Cargo aliases establish consistent execution interfaces and ensure that required verification operations are implemented within the appropriate development stages.

The selected architecture balances dependency discipline, interoperability, independent usability, extensibility, and long-term maintainability.

## Consequences

### Positive Consequences

- Internal production dependency relationships become explicit and predictable.
- Circular internal dependency relationships are prohibited.
- Specialized library crates remain independently consumable.
- Query remains independent of concrete database drivers.
- Database drivers remain independent of SQL construction infrastructure.
- ORM and Migrate remain independent of concrete driver implementations.
- Shared execution contracts provide a consistent interoperability boundary.
- Migration language integration preserves existing crate responsibilities.
- Strict dialect isolation prevents cross-dialect compiled statement execution.
- Database-native execution capabilities remain distinguishable.
- Feature-based orchestration remains controlled.
- CLI consumption remains consistent with the public integration interface.
- Centralized dependency management reduces duplicated package specifications.
- Development dependency relationships remain reviewable.
- Standardized verification aliases have explicit implementation deadlines.

### Negative Consequences

- Shared foundational contracts require deliberate architectural design.
- Compilation and execution representations require explicit interoperability mechanisms.
- Strict dialect identity preservation introduces additional representation and validation requirements.
- Dedicated migration language support introduces language design, parsing, diagnostic, and maintenance requirements.
- Dependency restrictions may require additional architectural review when new capabilities are introduced.
- Feature-based dependency relationships require additional verification.
- Internal dependency cycle prevention is stricter than Cargo's permitted development dependency behavior.
- Orchestrator-only CLI consumption may constrain access to specialized functionality.
- Centralized dependency version requirements require coordinated release maintenance.
- Command alias implementation and verification introduce additional development tooling responsibilities.

### Risks and Limitations

Shared foundational contracts may become excessively broad if their ownership criteria are not consistently enforced.

Compilation-specific representations and shared execution inputs may become incompatible if their conversion and interoperability contracts are insufficiently defined.

Dialect identity may be lost or incorrectly represented if conversion mechanisms do not preserve the established invariants.

Matching dialect identities do not guarantee that the underlying database supports every compiled statement or operational capability.

The dedicated migration language may introduce unnecessary complexity if its grammar or execution model expands beyond justified migration requirements.

Cargo feature activation may introduce unintended capability inclusion if individual feature relationships are not explicitly verified.

Development dependencies may introduce unauthorized coupling if their usage is not adequately restricted.

Workspace-wide verification may conceal missing dependencies or invalid feature assumptions in independently consumed crates.

Connection pooling ownership, exact shared execution contracts, concrete dialect enforcement mechanisms, and migration language grammar remain subject to subsequent architectural decisions.

### Trade-offs

SQTree accepts additional architectural coordination, shared contract design, and dependency verification requirements in exchange for stronger responsibility boundaries and reduced concrete implementation coupling.

Strict dialect isolation intentionally rejects cross-dialect compiled statement reuse even where SQL syntax appears equivalent.

SQTree accepts the requirement for explicit dialect-specific recompilation in exchange for predictable compilation and execution boundaries.

The dedicated migration language introduces additional language engineering responsibilities in exchange for structured migration definitions and controlled integration with the SQL construction engine.

Independent specialized crate consumption and architectural integrity shall take precedence over convenience-oriented dependency relationships that violate accepted boundaries.

## Implementation Considerations

The dependency architecture established by this ADR shall govern subsequent workspace initialization, package configuration, feature design, public interface design, and incremental capability implementation.

Internal dependency relationships shall be introduced incrementally when justified by approved implementation requirements.

The following concerns shall receive dedicated architectural evaluation before their respective implementation activities:

- Shared database value and parameter representations.
- Shared database identity and capability contracts.
- Compiled statement representation.
- Shared execution input contracts.
- Compilation-to-execution conversion mechanisms.
- Strict dialect validation mechanisms.
- Asynchronous execution contracts.
- Connection and transaction interfaces.
- Connection pooling ownership.
- Migration language grammar and semantics.
- Migration parsing and SQL AST integration.
- Migration lifecycle and execution architecture.
- Orchestrator feature definitions.
- Supported Cargo feature combinations.
- CLI public integration requirements.
- Dependency version requirement policies.
- Development dependency approvals.
- Cargo alias naming conventions and command specifications.
- Automated dependency architecture verification.

The root Cargo manifest shall contain approved centralized dependency specifications when workspace initialization is authorized.

Individual package manifests shall declare only dependencies justified by their accepted responsibilities and current implementation requirements.

Baseline Cargo aliases shall be implemented and verified during authorized workspace initialization.

Additional command aliases shall be implemented within their applicable incremental development stages.

Acceptance of this ADR shall not independently authorize Cargo workspace initialization, concrete interface implementation, migration language implementation, additional workspace crates, or external dependencies.

## Verification

Compliance with the established dependency architecture shall be evaluated through manifest inspection, dependency graph inspection, feature verification, public contract inspection, architectural review, and behavioral verification.

### Production Dependency Verification

- All normal internal dependencies conform to the authoritative production dependency matrix.
- Required dependency relationships support approved implemented responsibilities.
- Optional dependency relationships remain explicitly controlled.
- SQTree Core has no internal workspace dependencies.
- SQTree Query has no concrete database driver dependencies.
- Concrete database drivers remain independent of SQTree Query.
- SQTree ORM and SQTree Migrate do not directly depend on concrete drivers as production dependencies.
- SQTree ORM and SQTree Migrate do not depend on one another.
- Specialized library crates do not depend on the public orchestrator or CLI.
- SQTree CLI uses the public orchestrator as its exclusive direct internal production dependency.
- No unauthorized dependency relationship is introduced.

### Dependency Cycle Verification

- Normal internal dependency relationships remain acyclic.
- Optional dependency relationships do not introduce cycles.
- Development dependency relationships do not introduce cycles.
- Build dependency relationships do not introduce cycles.
- Target-specific dependency relationships do not introduce cycles.
- Combined declared dependency relationships remain acyclic.

Dependency cycle verification shall account for applicable conditional and feature-dependent relationships rather than only the currently active build configuration.

### Shared Contract Verification

- Shared foundational contracts remain within approved ownership boundaries.
- Compilation-specific representations remain owned by SQTree Query.
- Shared execution input contracts remain owned by SQTree Core.
- Concrete execution implementations remain owned by the appropriate database drivers.
- ORM and Migrate consume approved execution contracts.
- Shared representations do not introduce unauthorized reverse dependencies.
- Compilation-to-execution conversions preserve required execution information.

### Migration Language Integration Verification

- Dedicated SQTree migration files use the `.sqm` extension.
- Migration-specific language and parsing responsibilities remain within SQTree Migrate.
- General SQL AST representation and dialect compilation remain within SQTree Query.
- Migration language integration preserves approved production dependency boundaries.
- Migration execution follows approved shared execution contracts.
- Dedicated migration language support does not introduce an unauthorized SQL compilation implementation.
- Migration language behavior conforms to subsequently approved language and lifecycle architecture decisions.

### Dialect Isolation Verification

Dialect verification shall establish that:

- PostgreSQL compiled statements are eligible for PostgreSQL execution when other applicable requirements are satisfied.
- MySQL compiled statements are eligible for MySQL execution when other applicable requirements are satisfied.
- PostgreSQL compiled statements cannot be submitted through MySQL executors.
- MySQL compiled statements cannot be submitted through PostgreSQL executors.
- Identical SQL text does not bypass dialect identity validation.
- Unknown or unspecified compiled dialect identities are rejected.
- Dialect identity remains preserved throughout approved conversions.
- Implicit dialect relabeling and fallback are prohibited.
- Dialect mismatches are rejected before database statement submission.
- Higher-level component integrations preserve dialect isolation.
- Matching dialect identities remain subject to additional applicable runtime capability and execution validation.

Verification shall include appropriate compile-time and runtime checks according to subsequently approved enforcement mechanisms.

Negative verification scenarios shall establish rejection of incompatible dialect combinations rather than relying exclusively on successful same-dialect execution.

### Development and Build Dependency Verification

- Development-only dependency relationships have documented verification requirements.
- Additional internal development dependencies have received explicit approval.
- Development dependencies do not establish unauthorized production coupling.
- Development dependencies do not introduce internal dependency cycles.
- Build dependencies do not bypass accepted architectural restrictions.
- No unauthorized internal build dependency is introduced.
- Specialized crate verification remains independently achievable where appropriate.

### Workspace Dependency Management Verification

- Internal package dependency specifications are centrally declared where applicable.
- Individual packages explicitly inherit their required dependency specifications.
- Centralized declarations do not introduce unintended package dependencies.
- Internal dependency version requirements conform to approved release policies.
- Workspace package versions remain consistent with unified versioning requirements.

### Feature Verification

- Optional dependencies follow approved feature activation requirements.
- Feature activation does not introduce prohibited dependency relationships.
- Supported individual crate configurations remain independently usable.
- Supported orchestrator feature combinations operate according to approved contracts.
- Workspace-wide verification is supplemented by applicable individual package and feature verification.
- Feature verification accounts for additive feature activation behavior.

### Dependency Inspection Commands

The following operations shall form part of the dependency architecture verification baseline:

| Operation                                             | Underlying Command                                 |
| ----------------------------------------------------- | -------------------------------------------------- |
| Inspect declared workspace dependency information     | `cargo metadata --format-version 1 --no-deps`      |
| Inspect workspace dependency relationships            | `cargo tree --workspace`                           |
| Inspect normal and build dependency edges             | `cargo tree --workspace -e normal,build`           |
| Inspect development dependency edges                  | `cargo tree --workspace -e dev`                    |
| Inspect feature activation                            | `cargo tree --workspace -e features`               |
| Inspect duplicate dependency versions                 | `cargo tree --workspace --duplicates`              |
| Inspect resolved metadata with all features activated | `cargo metadata --format-version 1 --all-features` |

These commands shall be exposed through approved Cargo aliases according to the established alias implementation lifecycle.

Additional package-specific, target-specific, dependency-category-specific, and feature-specific inspection operations shall be established where required.

The output of dependency inspection commands shall be evaluated against the authoritative dependency matrix and applicable architectural restrictions.

Successful command execution shall not independently establish dependency architecture compliance.

Declared relationships and resolved dependency relationships shall both be evaluated where necessary.

Duplicate dependency versions shall be evaluated according to approved dependency governance rather than automatically treated as architectural violations.

### Cargo Alias Verification

- Baseline alias naming conventions and command specifications are established during development tooling governance.
- Baseline aliases are implemented in `.cargo/config.toml` during workspace initialization.
- Additional aliases are implemented before their associated incremental verification activities.
- Aliases preserve their documented execution semantics.
- Alias execution failures remain observable.
- Aliases do not suppress required verification behavior.
- Required aliases are verified before their associated implementation is declared complete.
- No required command alias remains indefinitely deferred.

### Architectural Compliance

Dependency architecture compliance shall be established through observed architectural and implementation evidence.

Automated dependency validation may be introduced through separately approved verification and continuous integration decisions.

Successful dependency architecture verification shall not independently establish complete functional correctness, security, database compatibility, or production readiness.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
