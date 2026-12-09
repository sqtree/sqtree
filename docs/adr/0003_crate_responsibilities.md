# ADR 0003 — Crate Responsibilities

- **Status:** Accepted
- **Date:** 2026-12-09
- **Decision Date:** 2026-12-09
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree adopts a modular Cargo workspace architecture consisting of eight specialized crates, as established by [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md).

Each crate contributes a distinct capability to the ecosystem while maintaining appropriate interoperability with other components.

Without explicitly defined responsibility boundaries, individual crates may accumulate unrelated functionality, duplicate existing implementations, introduce unnecessary coupling, or expose implementation details beyond their intended architectural boundaries.

Ambiguous responsibility ownership may also complicate dependency management, public API design, security architecture, testing, maintenance, and future ecosystem evolution.

Explicit crate responsibilities are therefore required before establishing the complete inter-crate dependency architecture and implementing individual capabilities.

## Decision Drivers

- Architectural integrity.
- Separation of concerns.
- Explicit responsibility ownership.
- Independent component usability.
- Component composability.
- Dependency discipline.
- Encapsulation.
- Consistent SQL construction.
- Database-specific correctness.
- Security and reliability.
- Maintainability.
- Testability.
- Extensibility.
- Prevention of duplicated functionality.
- Prevention of premature abstraction.
- Preservation of database-native capabilities.
- Alignment with the accepted workspace architecture.

## Considered Alternatives

### Broad and Overlapping Responsibilities

Individual crates implement the functionality required by their respective use cases without strictly defined responsibility boundaries.

**Advantages:**

- Greater initial implementation flexibility.
- Reduced need for early responsibility coordination.
- Specialized components may independently optimize their implementations.

**Disadvantages:**

- Increased risk of duplicated functionality.
- Inconsistent SQL construction and database behavior.
- Ambiguous architectural ownership.
- Increased coupling between components.
- More difficult maintenance and verification.
- Greater potential for architectural drift.

### Centralized Foundational Architecture

Most shared functionality, including SQL construction, database abstractions, execution infrastructure, and common operational behavior, is implemented within a centralized foundational crate.

Specialized crates primarily expose higher-level interfaces over this foundation.

**Advantages:**

- Centralized implementation of common functionality.
- Potential reduction of duplicated infrastructure.
- Consistent foundational behavior.

**Disadvantages:**

- Excessive foundational crate responsibilities.
- Increased coupling to centralized abstractions.
- Reduced independence of specialized components.
- Greater architectural impact from foundational changes.
- Increased risk of premature generalization.
- Potential loss of database-specific capabilities.

### Explicit and Composable Crate Responsibilities

Each crate owns a clearly defined capability and maintains explicit responsibility boundaries.

Shared foundational contracts are introduced only when justified by actual interoperability requirements.

Specialized functionality is composed through approved public contracts rather than duplicated across crates.

**Advantages:**

- Explicit architectural ownership.
- Improved separation of concerns.
- Independent specialized crate consumption.
- Reduced implementation duplication.
- Predictable inter-crate relationships.
- Improved maintainability and testability.
- Preservation of database-specific functionality.
- Controlled architectural evolution.

**Disadvantages:**

- Requires deliberate responsibility and contract design.
- Introduces additional cross-crate coordination.
- Requires explicit decisions for cross-cutting capabilities.
- May require additional integration verification.

## Decision

SQTree shall adopt explicit and composable crate responsibilities across all eight workspace crates.

Each architectural concern shall have a clearly established primary owner.

Multiple crates may participate in the implementation of a capability when their individual responsibilities remain distinct, justified, and consistent with accepted architectural boundaries.

Specialized functionality shall not be unnecessarily duplicated across crates.

### SQTree Core

**Package:** `sqtree-core`

**Purpose:** Provide essential shared foundational types, abstractions, and behavioral contracts required for interoperability across the SQTree ecosystem.

#### Responsibilities

SQTree Core shall own genuinely shared foundational concerns, including, where justified:

- Shared database value representations.
- Shared parameter representations.
- Shared database result representations.
- Shared connection contracts.
- Shared execution contracts.
- Shared transaction contracts.
- Shared error contracts and foundational error representations.
- Shared database identity and capability contracts.
- Other foundational abstractions required for approved inter-crate interoperability.

Shared abstractions shall be introduced based on demonstrated requirements rather than speculative future use.

The ownership of a shared contract shall not independently require SQTree Core to own its concrete implementation.

#### Responsibility Boundaries

SQTree Core shall not own:

- Structured SQL construction or SQL AST representation.
- SQL dialect compilation.
- Concrete database protocol implementations.
- Database-specific connection implementations.
- Entity mapping and persistence coordination.
- Migration lifecycle management.
- Public ecosystem orchestration.
- Command-line behavior.
- Unrelated general-purpose utilities.

SQTree Core shall not depend on other SQTree workspace crates.

Database-specific implementation details shall not be introduced into shared foundational contracts without architectural justification.

#### Public Boundary

SQTree Core shall expose approved foundational types, abstractions, and contracts required by consumers and interoperating components.

Internal implementation details shall remain encapsulated.

The exact shared types, traits, ownership models, error representations, and execution interfaces shall be established through subsequent architectural decisions.

### SQTree Query

**Package:** `sqtree-query`

**Purpose:** Provide structured, dialect-aware, AST-based SQL construction and compilation.

SQTree Query shall serve as the authoritative owner of general structured SQL construction within the SQTree ecosystem.

#### Responsibilities

SQTree Query shall own:

- Structured SQL construction interfaces.
- SQL abstract syntax tree representation.
- SQL statement representation.
- SQL expressions, conditions, operators, functions, and subqueries.
- Structural SQL validation.
- Dialect-specific SQL validation.
- SQL dialect construction and compilation behavior.
- SQL text generation.
- SQL parameter collection and ordering.
- Dialect-specific parameter placeholder generation.
- Structured identifier representation, validation, and quoting.
- Dialect-aware literal representation and handling.
- Explicit raw SQL construction boundaries, where supported.

#### Initial SQL Language Scope

The initial SQL construction scope shall include:

| Category                           | Responsibility                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------- |
| Data Manipulation Language (DML)   | Data manipulation operations, including associated data retrieval capabilities. |
| Data Definition Language (DDL)     | Database object definition and modification operations.                         |
| Data Control Language (DCL)        | Database privilege and access control operations.                               |
| Transaction Control Language (TCL) | Transaction control statement construction.                                     |

Data retrieval operations shall be included within the initial scope regardless of whether they are classified separately as Data Query Language.

The exact statement support matrix shall be established through subsequent SQL architecture decisions.

The inclusion of a SQL language category shall not imply support for every statement or database-specific variation belonging to that category.

Unsupported SQL functionality shall fail explicitly rather than silently generating invalid or semantically incorrect SQL.

Additional SQL statement categories and database-specific construction capabilities may be introduced following architectural evaluation and explicit approval.

#### Responsibility Boundaries

SQTree Query shall not own:

- Database connection establishment.
- Database network communication.
- Database authentication.
- Server-side statement preparation.
- Database-specific parameter encoding and transmission.
- Actual statement execution.
- Concrete connection lifecycle management.
- Actual transaction lifecycle management.
- Connection pooling.
- Entity mapping.
- Migration planning, tracking, or execution coordination.
- Database authorization enforcement.

Structured SQL construction, parameterized statement representation, server-side preparation, and database execution shall remain distinct concerns.

SQL construction shall account for database-specific restrictions on parameter binding and prepared statement execution.

#### Public Boundary

SQTree Query shall expose approved SQL construction, representation, validation, and compilation capabilities.

It shall remain independently usable without requiring a concrete database driver, active database connection, or public orchestrator.

The exact AST architecture, dialect representation, parameter representation, compiled statement contracts, and public construction interfaces shall be established through subsequent ADRs.

### SQTree PostgreSQL

**Package:** `sqtree-pgsql`

**Purpose:** Provide secure, reliable, and PostgreSQL-specific database connectivity and execution capabilities.

#### Responsibilities

SQTree PostgreSQL shall own:

- PostgreSQL connection establishment.
- PostgreSQL-specific protocol behavior or protocol integration.
- Supported PostgreSQL authentication mechanisms.
- Transport security integration.
- Server-side statement preparation.
- PostgreSQL-specific parameter encoding and transmission.
- Database statement execution.
- Server response processing.
- PostgreSQL-specific result decoding.
- Concrete connection lifecycle management.
- PostgreSQL-specific transaction execution and state management.
- PostgreSQL-specific session management.
- PostgreSQL-specific error and diagnostic representations.
- Connection termination and resource cleanup.
- Supported PostgreSQL-native database capabilities.
- Supported database catalog and metadata retrieval operations.

SQTree PostgreSQL shall implement approved shared foundational contracts where applicable.

PostgreSQL-native capabilities shall remain accessible where their exposure is justified by approved requirements.

#### Responsibility Boundaries

SQTree PostgreSQL shall not own:

- General structured SQL construction.
- General SQL AST representation.
- General SQL dialect compilation.
- Entity mapping and persistence coordination.
- Migration lifecycle management.
- Application-specific authorization policy.
- Public ecosystem orchestration.
- Command-line interaction.

Database communication and driver-internal operations shall not establish an alternative general-purpose SQL construction engine.

The driver shall manage applicable authentication, session, transaction, and execution behavior without claiming independent enforcement of database-native authorization policies.

#### Public Boundary

SQTree PostgreSQL shall expose approved PostgreSQL connectivity, execution, transaction, result processing, and database-native capabilities.

The driver shall remain independently consumable without requiring the public orchestrator.

The concrete protocol implementation strategy, external dependency requirements, asynchronous execution model, connection configuration, and public driver interfaces shall be established through subsequent ADRs.

### SQTree MySQL

**Package:** `sqtree-mysql`

**Purpose:** Provide secure, reliable, and MySQL-specific database connectivity and execution capabilities.

#### Responsibilities

SQTree MySQL shall own:

- MySQL connection establishment.
- MySQL-specific protocol behavior or protocol integration.
- Supported MySQL authentication mechanisms.
- Transport security integration.
- Server-side statement preparation.
- MySQL-specific parameter encoding and transmission.
- Database statement execution.
- Server response processing.
- MySQL-specific result decoding.
- Concrete connection lifecycle management.
- MySQL-specific transaction execution and state management.
- MySQL-specific session management.
- MySQL-specific error and diagnostic representations.
- Connection termination and resource cleanup.
- Supported MySQL-native database capabilities.
- Supported database catalog and metadata retrieval operations.

SQTree MySQL shall implement approved shared foundational contracts where applicable.

MySQL-native capabilities shall remain accessible where their exposure is justified by approved requirements.

#### Responsibility Boundaries

SQTree MySQL shall observe the equivalent responsibility exclusions established for SQTree PostgreSQL.

Its implementation shall preserve MySQL-specific behavior and shall not assume equivalence with PostgreSQL in areas involving SQL execution, data types, authentication, transactions, session behavior, or database-native security capabilities.

#### Public Boundary

SQTree MySQL shall expose approved MySQL connectivity, execution, transaction, result processing, and database-native capabilities.

The driver shall remain independently consumable without requiring the public orchestrator.

The concrete protocol implementation strategy, external dependency requirements, asynchronous execution model, connection configuration, and public driver interfaces shall be established through subsequent ADRs.

### SQTree ORM

**Package:** `sqtree-orm`

**Purpose:** Provide structured object-relational mapping and persistence coordination between Rust entities and relational databases.

#### Responsibilities

SQTree ORM shall own:

- Persistent entity representation contracts.
- Entity mapping metadata.
- Entity-to-table mapping.
- Field-to-column mapping.
- Entity relationship representation.
- Entity creation, retrieval, modification, and deletion coordination.
- Entity persistence coordination.
- Transformation of persistence intent into structured SQL construction operations.
- Database record-to-entity mapping.
- Entity relationship retrieval coordination.
- Validation of mapping and persistence requirements.
- Integration with approved database execution and transaction contracts.
- Preservation of applicable authorization and execution context during persistence operations.

SQTree ORM shall depend on SQTree Query for structured SQL construction.

Database execution shall be delegated through approved execution contracts.

#### Responsibility Boundaries

SQTree ORM shall not own:

- General SQL AST representation.
- General SQL dialect compilation.
- Database protocol implementation.
- Concrete connection lifecycle management.
- Database-specific parameter encoding.
- Migration discovery and tracking.
- Migration history and schema versioning.
- Automatic application of database schema changes outside an approved migration mechanism.
- Independent enforcement of database-native authorization policies.

Entity mapping metadata shall remain distinct from migration lifecycle state.

ORM-level filtering shall not be represented as equivalent to database-native authorization enforcement.

#### Public Boundary

SQTree ORM shall expose approved entity mapping, persistence, relationship, and result transformation capabilities.

It shall remain independently consumable without requiring the public orchestrator.

The concrete ORM programming model, entity declaration mechanisms, relationship loading strategies, change tracking, derive macros, and persistence interfaces shall be established through subsequent ADRs.

### SQTree Migrate

**Package:** `sqtree-migrate`

**Purpose:** Provide controlled, traceable, and predictable relational database schema evolution.

#### Responsibilities

SQTree Migrate shall own:

- Migration representation.
- Migration identification and ordering.
- Migration discovery.
- Migration planning.
- Migration validation.
- Migration state inspection.
- Migration execution coordination.
- Migration history and applied-state tracking.
- Migration integrity verification.
- Migration status reporting.
- Rollback coordination where supported and explicitly defined.
- Migration concurrency coordination through approved mechanisms.
- Handling and reporting failed, interrupted, or partially applied migrations.
- Coordination of database schema and privilege modifications.
- Integration with approved database execution and transaction contracts.

SQTree Migrate shall depend on SQTree Query for structured SQL construction.

Migration operations may involve DML, DDL, DCL, and TCL capabilities where appropriate.

The application of migration operations shall account for database-specific execution guarantees, transactional behavior, and supported capabilities.

#### Migration Philosophy

SQTree Migrate shall prioritize explicitly defined, deterministic, and reviewable migrations.

Database schema modifications shall remain intentional, traceable, and controlled.

Deterministic migration planning shall not imply that every database operation is deterministic, atomic, or reversible under all database conditions.

Automatic schema synchronization shall not constitute an implicit migration behavior.

Automated schema differencing and migration generation may be evaluated separately.

#### Responsibility Boundaries

SQTree Migrate shall not own:

- General SQL AST representation.
- General SQL dialect compilation.
- Database protocol implementation.
- Concrete connection lifecycle management.
- Object-relational mapping.
- Application entity persistence.
- General-purpose database connection infrastructure.

SQTree Migrate shall not claim rollback guarantees for operations that are irreversible or unsupported by the underlying database.

#### Public Boundary

SQTree Migrate shall expose approved migration definition, planning, execution coordination, state inspection, rollback, and history management capabilities.

It shall remain independently consumable without requiring the public orchestrator.

The concrete migration representation, discovery mechanisms, history storage, integrity verification, concurrency control, and execution policies shall be established through subsequent ADRs.

### SQTree

**Package:** `sqtree`

**Purpose:** Provide a cohesive public integration interface for the SQTree ecosystem.

#### Responsibilities

The public orchestrator shall own:

- Public API composition.
- Approved feature-based capability selection.
- Optional dependency coordination.
- Selective public API re-exports.
- Cross-component integration.
- Integration configuration where justified.
- Component initialization coordination where justified.
- Consistent orchestrated developer experience.

The orchestrator shall compose approved capabilities without unnecessarily duplicating functionality owned by specialized crates.

#### Responsibility Boundaries

The orchestrator shall not own:

- General structured SQL construction.
- SQL dialect compilation.
- Database protocol implementation.
- Concrete database execution infrastructure.
- Entity mapping implementation.
- Migration lifecycle implementation.
- Unrelated foundational abstractions.
- Command-line-specific behavior.

The orchestrator shall not become a mandatory dependency for specialized library crates.

Cross-component integration shall not introduce undocumented global state, hidden initialization behavior, or unnecessary coupling.

#### Public Boundary

The orchestrator shall expose a curated public interface to selected SQTree capabilities.

The exact feature definitions, default features, re-export policies, initialization mechanisms, configuration contracts, and integration interfaces shall be established through subsequent ADRs.

### SQTree CLI

**Package:** `sqtree-cli`

**Purpose:** Provide a command-line interface for interacting with supported SQTree capabilities and developer workflows.

#### Responsibilities

SQTree CLI shall own:

- Command-line argument parsing.
- Command, option, and flag handling.
- Command dispatch.
- CLI-specific configuration.
- CLI configuration source resolution.
- User interaction and confirmation mechanisms.
- Presentation of command results.
- Diagnostic output.
- Process exit behavior.
- Interruption handling.
- Exposure of approved migration operations.
- Exposure of approved database and query-related utilities.

SQTree CLI shall delegate specialized functionality to the appropriate approved SQTree capabilities.

#### Responsibility Boundaries

SQTree CLI shall not own:

- General SQL construction or compilation.
- Database protocol implementation.
- Independent database connectivity infrastructure.
- Entity mapping or persistence implementation.
- Migration lifecycle implementation.
- Shared foundational contracts.
- Public library orchestration.

CLI-specific concerns shall not be introduced into foundational or specialized library crates without architectural justification.

#### Public Boundary

SQTree CLI shall expose an approved executable command-line interface.

The command hierarchy, executable naming, configuration precedence, output formats, error presentation, and dependency consumption strategy shall be established through subsequent ADRs.

### Cross-Crate Responsibility Ownership

The following primary responsibility allocations shall govern cross-crate architectural design:

| Concern                                               | Primary Owner                  |
| ----------------------------------------------------- | ------------------------------ |
| Shared foundational contracts                         | `sqtree-core`                  |
| Shared database value and parameter representations   | `sqtree-core`, where justified |
| Structured SQL construction                           | `sqtree-query`                 |
| SQL AST representation                                | `sqtree-query`                 |
| SQL dialect validation and compilation                | `sqtree-query`                 |
| Identifier and literal handling                       | `sqtree-query`                 |
| Parameter ordering and placeholder generation         | `sqtree-query`                 |
| Server-side statement preparation                     | Database drivers               |
| Database-specific parameter encoding                  | Database drivers               |
| Database connectivity                                 | Database drivers               |
| Database statement execution                          | Database drivers               |
| Database-specific result decoding                     | Database drivers               |
| Shared transaction contracts                          | `sqtree-core`                  |
| Structured transaction control statement construction | `sqtree-query`                 |
| Concrete transaction lifecycle and state              | Database drivers               |
| Structured privilege control statement construction   | `sqtree-query`                 |
| Supported database catalog retrieval                  | Database drivers               |
| Entity metadata and mapping                           | `sqtree-orm`                   |
| Entity persistence coordination                       | `sqtree-orm`                   |
| Migration planning and lifecycle                      | `sqtree-migrate`               |
| Migration history and state                           | `sqtree-migrate`               |
| Migration execution coordination                      | `sqtree-migrate`               |
| Public capability composition                         | `sqtree`                       |
| Feature-based orchestration                           | `sqtree`                       |
| Command-line interaction                              | `sqtree-cli`                   |
| Reusable connection pooling infrastructure            | Deferred                       |

The ownership of a contract, its concrete implementation, and its consumption shall remain explicitly distinguishable.

Detailed inter-crate communication contracts shall be established through subsequent ADRs.

### SQL Dialect Ownership

SQTree Query shall own SQL dialect construction, validation, and compilation behavior.

Database drivers shall own database-specific execution behavior, protocol integration, runtime capabilities, and execution restrictions.

Shared database identity or capability representations may be introduced into SQTree Core where justified by actual interoperability requirements.

Such shared representations shall not transfer SQL compilation ownership from SQTree Query to SQTree Core.

### Database Driver Consistency

Database drivers shall implement consistent foundational contracts where appropriate while preserving database-specific behavior.

Shared abstractions shall not require unsupported behavioral equivalence between PostgreSQL and MySQL.

Database-native capabilities shall not be unnecessarily restricted solely to maintain uniformity between drivers.

The supported capability matrix and compatibility guarantees shall be established through subsequent database architecture decisions.

### Connection Pooling

The ownership and implementation architecture of reusable connection pooling infrastructure shall remain deferred.

Connection pooling shall not require the public orchestrator.

Concrete database connection lifecycle, state inspection, and reset behavior shall remain within the applicable database driver boundaries.

The placement of reusable pooling infrastructure, acquisition contracts, resource limits, concurrency behavior, connection recycling, failure recovery, and session isolation policies shall be established through a dedicated connection pooling architecture decision.

No additional workspace crate shall be introduced for connection pooling without architectural justification and explicit approval.

### Error Responsibility

Each crate shall own the error conditions arising from its respective architectural responsibilities.

Genuinely shared error contracts and representations may be owned by SQTree Core where justified.

Specialized errors shall preserve relevant contextual information and underlying causes without unnecessarily exposing sensitive information or unrelated implementation details.

The orchestrator and CLI may coordinate or present errors arising from composed capabilities without unnecessarily duplicating their underlying error definitions.

The concrete error architecture shall be established through a subsequent ADR.

### Database Schema Responsibility

Database schema-related concerns shall maintain distinct ownership boundaries.

- SQTree Query shall own structured database object definition and modification statements.
- Database drivers shall own approved database-specific catalog and metadata retrieval capabilities.
- SQTree ORM shall own entity-to-database mapping metadata.
- SQTree Migrate shall own migration planning, schema evolution coordination, and migration history.
- SQTree Core may own shared metadata representations where justified by approved interoperability requirements.

A common schema abstraction shall not be introduced solely because multiple crates interact with database schema information.

### Security Responsibility

Security shall remain a distributed architectural responsibility.

Each crate shall address security concerns arising from its respective responsibilities.

| Crate            | Security Responsibility                                                                                     |
| ---------------- | ----------------------------------------------------------------------------------------------------------- |
| `sqtree-core`    | Safe foundational contracts and protection of sensitive shared representations.                             |
| `sqtree-query`   | Safe structured SQL construction, parameter handling, identifier handling, and explicit raw SQL boundaries. |
| `sqtree-pgsql`   | Secure PostgreSQL authentication, transport, execution, and connection state management.                    |
| `sqtree-mysql`   | Secure MySQL authentication, transport, execution, and connection state management.                         |
| `sqtree-orm`     | Safe persistence construction and preservation of applicable authorization context.                         |
| `sqtree-migrate` | Controlled migration execution, migration integrity, and security-sensitive database modifications.         |
| `sqtree`         | Explicit security configuration and safe cross-component integration.                                       |
| `sqtree-cli`     | Credential protection, appropriate output redaction, and controlled command interaction.                    |

Database-native authorization policies shall remain enforced by the underlying database according to its supported capabilities, configuration, permissions, and execution context.

Structured DCL construction, database-native security policy construction, and actual authorization enforcement shall remain distinct responsibilities.

Structured TCL construction and actual transaction lifecycle management shall remain distinct responsibilities.

Execution of independently constructed transaction control statements shall not silently compromise driver-managed transaction state.

Detailed security architecture, transaction state consistency, Row-Level Security integration, raw SQL policies, and connection state isolation shall be established through subsequent ADRs.

### Responsibility Evolution

A crate shall not acquire unrelated responsibilities without architectural evaluation and explicit approval.

New responsibilities shall be assigned to their most appropriate architectural owner based on actual requirements.

Shared functionality shall not automatically be transferred to SQTree Core solely because it is used by multiple components.

Changes to accepted crate responsibility boundaries shall follow the decision integrity and supersession requirements established by ADR 0001.

## Rationale

Explicit crate responsibilities establish the architectural foundation required for disciplined inter-crate dependency design.

Keeping SQTree Core focused on genuinely shared foundational contracts reduces coupling and prevents foundational abstractions from accumulating unrelated implementation responsibilities.

Centralizing structured SQL construction within SQTree Query promotes consistent SQL representation, validation, parameter handling, and dialect compilation across the ecosystem.

Including DML, DDL, DCL, and TCL within the initial Query scope provides a comprehensive foundation for data manipulation, schema definition, privilege control, and transaction control statement construction.

Separating SQL construction from database execution preserves the independent usability of SQTree Query while allowing database drivers to retain ownership of database-specific execution behavior.

Consistent foundational driver contracts promote interoperability without requiring PostgreSQL and MySQL to expose identical capabilities.

Separating entity mapping from migration lifecycle management prevents persistence concerns from implicitly controlling database schema evolution.

Explicit and reviewable migrations support controlled database changes and meaningful historical traceability.

A thin public orchestrator and delegating command-line interface preserve specialized crate ownership while providing cohesive consumer-facing experiences.

Deferring connection pooling ownership and concrete implementation strategies prevents premature architectural commitments before their requirements and constraints have been established.

The selected responsibility model balances consistency, independence, composability, security, and long-term maintainability.

## Consequences

### Positive Consequences

- Each crate has an explicit architectural identity.
- Responsibility overlap and duplicated functionality are reduced.
- Inter-crate dependency design can follow established ownership boundaries.
- Specialized library crates remain independently consumable.
- SQL construction remains centralized and consistent.
- Data manipulation, schema definition, privilege control, and transaction control statements share an architectural construction foundation.
- Database-specific execution capabilities remain accessible.
- Entity mapping and schema evolution remain separate responsibilities.
- Migration operations remain controlled and reviewable.
- Security responsibilities are explicitly distributed.
- Future architectural decisions have established ownership boundaries.

### Negative Consequences

- Cross-crate communication contracts require deliberate design.
- Shared foundational abstractions require careful evaluation.
- Centralized SQL construction introduces substantial AST and dialect design requirements.
- Supporting four SQL language categories increases initial design, implementation, and verification scope.
- Database-specific differences require explicit capability handling.
- Specialized responsibilities require coordinated integration testing.
- Some cross-cutting capabilities require additional architectural decisions before implementation.

### Risks and Limitations

SQTree Core may accumulate unnecessary abstractions if shared ownership criteria are not consistently enforced.

SQTree Query may become excessively complex if SQL statement representation and dialect compilation are not designed incrementally.

Differences between structured SQL construction and database execution may introduce inconsistencies if their communication contracts are insufficiently defined.

Direct execution of transaction control statements may conflict with managed transaction state unless explicit lifecycle contracts are established.

Database-native authorization and transaction guarantees depend on the underlying database and its configuration.

Connection pooling ownership remains unresolved.

Concrete database protocol implementation strategies remain unresolved.

The exact statement support matrix, public interfaces, error representations, and asynchronous execution model remain subject to subsequent architectural decisions.

### Trade-offs

SQTree accepts additional architectural coordination and contract design effort in exchange for explicit responsibility ownership, reduced coupling, independent usability, and maintainability.

The initial Query scope accepts increased implementation and verification requirements in exchange for broader structured SQL construction capabilities.

Database-specific correctness and native functionality shall take precedence over unnecessary uniformity between database implementations.

Shared abstractions shall be introduced proportionately to actual interoperability requirements rather than speculative future capabilities.

## Implementation Considerations

The responsibilities established by this ADR shall govern subsequent dependency architecture, module organization, public API design, and capability implementation.

The complete inter-crate dependency graph shall be established before implementing cross-crate functionality.

The following concerns shall receive dedicated architectural evaluation before their respective implementation activities:

- Shared foundational types and contracts.
- SQL AST architecture.
- SQL dialect representation and compilation.
- SQL statement support matrices.
- Parameter binding and compiled statement representation.
- Database driver implementation strategies.
- Database connection lifecycle management.
- Connection pooling architecture.
- Transaction management.
- Asynchronous execution.
- Error handling.
- ORM programming model and entity mapping architecture.
- Migration representation and lifecycle architecture.
- Public orchestration and feature-based integration.
- Command-line interface architecture.
- Security and authorization architecture.

Implementation shall proceed incrementally according to approved capability scopes.

The inclusion of a responsibility within this ADR shall not independently authorize its immediate implementation.

No additional crates, external dependencies, concrete public identifiers, or implementation strategies are authorized solely through acceptance of this ADR.

## Verification

Compliance with the established crate responsibilities shall be evaluated through applicable architectural reviews, dependency inspection, public API inspection, source code review, and behavioral verification.

### Foundational Verification

- SQTree Core does not depend on other SQTree workspace crates.
- Shared foundational abstractions have documented architectural justification.
- Specialized functionality is not unnecessarily centralized within SQTree Core.
- Shared contracts remain distinct from their concrete implementations.

### SQL Construction Verification

- Structured SQL construction is owned by SQTree Query.
- The approved SQL construction scope accounts for DML, DDL, DCL, TCL, and data retrieval.
- Implemented statements conform to the approved dialect support matrix.
- SQL construction does not require a concrete database driver or active database connection.
- Unsupported SQL capabilities are reported explicitly.
- Parameter handling and identifier handling conform to approved security and correctness contracts.
- SQL construction remains distinct from actual database execution.

### Database Driver Verification

- Concrete database connectivity and execution remain within the appropriate database driver.
- Database-specific behavior is preserved.
- Shared execution contracts are implemented according to approved requirements.
- Server-side statement preparation and parameter encoding remain driver responsibilities.
- Connection and transaction lifecycle management conform to approved behavioral contracts.
- Database-specific security capabilities are not misrepresented as universally equivalent.

### ORM Verification

- Entity mapping and persistence coordination remain within SQTree ORM.
- Structured SQL construction is delegated to SQTree Query.
- Database execution follows approved execution contracts.
- Migration history and schema evolution management are not owned by SQTree ORM.

### Migration Verification

- Migration planning, tracking, and execution coordination remain within SQTree Migrate.
- Structured SQL construction is delegated to SQTree Query.
- Migration operations remain explicit and reviewable.
- Migration integrity and failure handling conform to approved contracts.
- Migration guarantees account for database-specific execution and transactional behavior.

### Orchestration and CLI Verification

- The public orchestrator composes rather than unnecessarily duplicates specialized capabilities.
- Specialized library crates remain independently consumable.
- The CLI delegates specialized functionality through approved public contracts.
- CLI-specific behavior remains outside unrelated library crates.
- Feature-based orchestration conforms to subsequently approved feature contracts.

### Cross-Crate Verification

- Responsibility ownership conforms to the established architecture.
- Inter-crate communication follows approved contracts.
- No unauthorized responsibility duplication is introduced.
- Cross-cutting infrastructure is assigned to explicitly approved owners before implementation.
- Security responsibilities remain identifiable and verifiable.
- Changes to responsibility boundaries follow established ADR governance.

Verification shall be based on actual architectural and implementation evidence.

Successful responsibility verification shall not independently establish complete functional correctness, security, or production readiness.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
