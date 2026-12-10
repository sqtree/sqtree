# ADR 0007 — Struct Naming Conventions

- **Status:** Accepted
- **Date:** 2026-12-11
- **Decision Date:** 2026-12-11
- **Supersedes:** None
- **Superseded By:** None

## Context

SQTree adopts a modular Rust workspace architecture with explicit crate responsibilities, dependency boundaries, organizational conventions, and file naming requirements, as established by ADRs 0002 through 0006.

As individual capabilities are implemented, structs will represent foundational data, SQL construction representations, database-specific implementations, configuration, execution contracts, persistence mechanisms, migration resources, and other architectural concepts.

Without consistent naming conventions, these representations may accumulate ambiguous identifiers, inconsistent technical terminology, redundant architectural qualifiers, and misleading semantic distinctions.

A consistent struct naming convention is therefore required to establish descriptive, idiomatic, contextual, and responsibility-oriented Rust type identifiers throughout SQTree.

## Decision Drivers

- Idiomatic Rust naming conventions.
- Architectural consistency.
- Semantic clarity.
- Responsibility-oriented naming.
- Type discoverability.
- Public API readability.
- Consistent technical terminology.
- Context awareness.
- Explicit database-specific distinctions.
- Maintainability.
- Extensibility.
- Public compatibility.
- Prevention of unnecessary naming redundancy.

## Considered Alternatives

### Unrestricted Struct Naming

Individual crates and contributors establish struct identifiers according to their respective implementation preferences.

**Advantages:**

- Maximum naming flexibility.
- Minimal initial governance requirements.

**Disadvantages:**

- Inconsistent terminology.
- Ambiguous type responsibilities.
- Reduced public API discoverability.
- Increased potential for architectural drift.

### Strictly Prescriptive Struct Naming

All structs follow rigid naming patterns, mandatory prefixes, and predefined suffixes according to their implementation categories.

**Advantages:**

- Mechanically predictable identifiers.
- Simplified naming verification.

**Disadvantages:**

- Unnecessary naming redundancy.
- Excessively verbose identifiers.
- Reduced semantic flexibility.
- Potential conflicts with idiomatic Rust conventions.

### Semantic and Contextual Struct Naming

Struct identifiers follow idiomatic Rust naming conventions while communicating their represented concepts, responsibilities, and meaningful semantic distinctions.

**Advantages:**

- Consistent and descriptive identifiers.
- Improved public API readability.
- Alignment with responsibility-oriented architecture.
- Reduced unnecessary naming redundancy.
- Flexibility for specialized representations.

**Disadvantages:**

- Requires deliberate naming judgment.
- Semantic correctness cannot be verified exclusively through automated checks.

## Decision

SQTree shall adopt semantic, contextual, and responsibility-oriented struct naming conventions based on idiomatic Rust naming practices.

### General Naming Convention

All struct identifiers shall use `UpperCamelCase`.

This convention shall apply consistently to public, crate-visible, module-private, generic, marker, and test-only structs.

Struct identifiers shall communicate their represented concepts or implementation responsibilities.

| Preferred           | Discouraged            |
| ------------------- | ---------------------- |
| `Connection`        | `connection`           |
| `ConnectionPool`    | `Connection_Pool`      |
| `DatabaseValue`     | `databaseValue`        |
| `CompiledStatement` | `COMPILED_STATEMENT`   |
| `MigrationPlan`     | `MigrationPlanStruct`  |
| `EntityMetadata`    | `EntityMetadataObject` |

Unnecessary declaration-category suffixes, including `Struct`, `Object`, `Class`, and `Type`, shall be discouraged unless they communicate an actual semantic distinction.

### Singular and Collective Naming

Singular nouns shall ordinarily be preferred for structs representing individual concepts, resources, abstractions, or responsibilities.

Plural names may be used when a struct genuinely represents a collection.

Meaningful collective nouns should be preferred when they communicate more specific architectural semantics.

| Individual Concept | Collection or Aggregate |
| ------------------ | ----------------------- |
| `DatabaseValue`    | `DatabaseValues`        |
| `Column`           | `Columns`               |
| `Parameter`        | `Parameters`            |
| `Record`           | `RecordSet`             |
| `Migration`        | `MigrationSet`          |
| `Statement`        | `StatementBatch`        |

Naming shall reflect the actual represented responsibility rather than enforce an inflexible grammatical requirement.

### Technical Acronyms and Abbreviations

Established technical acronyms shall ordinarily be treated as individual words within `UpperCamelCase` identifiers.

| Preferred         | Discouraged       |
| ----------------- | ----------------- |
| `SqlStatement`    | `SQLStatement`    |
| `AstNode`         | `ASTNode`         |
| `DmlStatement`    | `DMLStatement`    |
| `DdlStatement`    | `DDLStatement`    |
| `DclStatement`    | `DCLStatement`    |
| `TclStatement`    | `TCLStatement`    |
| `TlsConfig`       | `TLSConfig`       |
| `UuidValue`       | `UUIDValue`       |
| `JsonValue`       | `JSONValue`       |
| `RlsPolicy`       | `RLSPolicy`       |
| `PgsqlConnection` | `PGSQLConnection` |
| `MysqlConnection` | `MySQLConnection` |

Established abbreviations such as `Config`, `Id`, `Sql`, and `Ast` may be used when they remain clear and recognizable.

Unnecessary shorthand shall be discouraged.

For example, `Connection`, `Statement`, and `Transaction` should ordinarily be preferred over `Conn`, `Stmt`, and `Txn`.

Technical terminology shall remain consistent with ADR 0006 where physical resource naming and Rust identifier naming intersect.

### Semantic Suffix Conventions

Recurring struct suffixes shall communicate consistent semantic meanings throughout SQTree.

| Suffix     | Intended Responsibility                                       | Illustrative Name   |
| ---------- | ------------------------------------------------------------- | ------------------- |
| `Config`   | Configuration governing component initialization or behavior. | `ConnectionConfig`  |
| `Options`  | Optional settings governing a particular operation.           | `ExecutionOptions`  |
| `Builder`  | Incremental construction of another representation.           | `StatementBuilder`  |
| `State`    | Current state or lifecycle condition.                         | `ConnectionState`   |
| `Context`  | Contextual information relevant to an operation.              | `ExecutionContext`  |
| `Metadata` | Descriptive information associated with another resource.     | `EntityMetadata`    |
| `Info`     | Informational representation of an observed resource.         | `ServerInfo`        |
| `Result`   | Structured outcome of an operation.                           | `ExecutionResult`   |
| `Error`    | Structured error representation.                              | `CompilationError`  |
| `Input`    | Input representation for an operation or contract.            | `ExecutionInput`    |
| `Output`   | Output representation produced by an operation.               | `CompilationOutput` |
| `Plan`     | Representation of intended operations.                        | `MigrationPlan`     |
| `Entry`    | Individual element within a recorded collection.              | `MigrationEntry`    |
| `Record`   | Structured representation of recorded information.            | `MigrationRecord`   |
| `Pool`     | Managed collection of reusable resources.                     | `ConnectionPool`    |
| `Registry` | Managed registration and lookup of resources.                 | `DialectRegistry`   |

Semantic suffixes shall be used according to their actual responsibilities rather than introduced solely for naming uniformity.

This table shall not constitute an exhaustive list of permitted suffixes.

#### Configuration and Operation Options

`Config` shall ordinarily identify configuration associated with a component's initialization or established behavior.

`Options` shall ordinarily identify settings associated with a particular operation.

The distinction shall communicate configuration scope without independently establishing mutability, ownership, default-value, or validation requirements.

#### State, Context, and Metadata

`State` shall identify the represented condition of a component or resource.

`Context` shall identify information relevant to an operation or execution environment.

`Metadata` shall identify descriptive information associated with another representation.

These terms shall not be used interchangeably when their represented responsibilities differ.

#### Results and Outputs

`Result` shall identify a meaningful operation outcome rather than every representation returned by a function.

`Output` shall identify a representation produced by an operation.

Using the `Result` suffix shall not imply that the represented struct replaces Rust's standard `Result<T, E>` error-handling mechanism.

### Context-Aware Naming

Struct identifiers shall account for information already established by their surrounding crate and module contexts.

Unnecessary product, crate, module, and architectural prefixes shall be discouraged.

| Preferred        | Discouraged                  |
| ---------------- | ---------------------------- |
| `Statement`      | `SqtreeQueryStatement`       |
| `Connection`     | `SqtreePgsqlConnection`      |
| `MigrationPlan`  | `SqtreeMigrateMigrationPlan` |
| `EntityMetadata` | `SqtreeOrmEntityMetadata`    |

Meaningful qualifiers shall remain permissible when they distinguish types that would otherwise become ambiguous.

Public API discoverability and semantic clarity shall take precedence over the mechanical elimination of qualifiers.

### Database and Dialect-Specific Naming

Database-specific struct identifiers shall consistently use the established SQTree terminology where explicit database identification is required.

Illustrative names include:

| PostgreSQL        | MySQL             |
| ----------------- | ----------------- |
| `PgsqlDialect`    | `MysqlDialect`    |
| `PgsqlConnection` | `MysqlConnection` |
| `PgsqlStatement`  | `MysqlStatement`  |
| `PgsqlParameter`  | `MysqlParameter`  |

Database-specific qualifiers may be omitted when the surrounding crate or module establishes an unambiguous database-specific context.

Types exposed through shared namespaces shall remain distinguishable through appropriate naming or namespace organization.

Database-specific naming shall not independently establish dialect identity, execution eligibility, or compatibility.

Strict dialect isolation and execution validation shall remain governed by ADR 0004 and subsequent capability-specific architectural decisions.

### SQL Construction Representation Naming

Structs representing SQL construction concepts shall use names that communicate their represented statements, operations, expressions, or responsibilities.

Illustrative identifiers include:

- `SelectStatement`.
- `InsertStatement`.
- `UpdateStatement`.
- `CreateTableStatement`.
- `GrantStatement`.
- `CommitStatement`.
- `Identifier`.
- `Expression`.
- `CompiledStatement`.

Qualifiers such as `Ast` and `Node` shall be used when they communicate meaningful representation distinctions.

They shall not be introduced solely to repeat information already established by the surrounding module context.

These examples shall not independently determine the concrete representation or Rust declaration category of SQL AST components.

### Newtype and Semantic Wrapper Naming

Newtype structs and semantic wrappers shall be named according to their represented meaning rather than their underlying storage representation.

| Preferred       | Discouraged         |
| --------------- | ------------------- |
| `MigrationId`   | `MigrationString`   |
| `TableName`     | `TableNameWrapper`  |
| `ColumnName`    | `ColumnNameString`  |
| `Port`          | `PortU16`           |
| `TransactionId` | `TransactionIdType` |

Names shall communicate the semantic distinction introduced by the representation.

Underlying storage types, validation requirements, conversion behavior, and representation guarantees shall be established through their respective capability architectures.

This convention shall not independently require the introduction of newtype structs.

### Generic Struct Naming

Generic struct identifiers shall communicate their represented responsibilities independently of their generic parameters.

Qualifiers such as `Generic` shall ordinarily be omitted when generic behavior is already established by the Rust type declaration.

For example, `ConnectionPool` shall ordinarily be preferred over `GenericConnectionPool`.

Generic parameter and lifetime naming shall remain subject to applicable subsequent identifier naming conventions.

This convention shall not independently authorize generic implementations or establish concrete abstraction mechanisms.

### Marker and Zero-Sized Struct Naming

Marker structs and zero-sized structs shall be named according to the identities, conditions, or capabilities they represent.

Illustrative names include:

- `Pgsql`.
- `Mysql`.
- `Connected`.
- `Disconnected`.

Qualifiers such as `Marker` may be used when they communicate an actual semantic distinction.

Names shall not unnecessarily expose implementation categories through suffixes such as `MarkerStruct`, `MarkerType`, or `Zst`.

This convention shall not independently establish marker-based dialect enforcement, type-state architecture, or zero-sized representation requirements.

### Error Struct Naming

Structs representing structured errors shall ordinarily use descriptive identifiers ending in `Error`.

Illustrative names include:

- `ConnectionError`.
- `AuthenticationError`.
- `CompilationError`.
- `ParameterEncodingError`.
- `DialectMismatchError`.
- `MigrationValidationError`.

A simpler `Error` identifier may be appropriate within a sufficiently specific namespace.

Error identifiers shall communicate the represented error responsibility without unnecessarily repeating surrounding architectural context.

Concrete error representations, error propagation mechanisms, and shared error contracts shall remain subject to subsequent architectural decisions.

### Visibility and Test-Specific Naming

Struct naming conventions shall apply consistently across Rust visibility boundaries.

Visibility shall be communicated through applicable Rust visibility mechanisms rather than unnecessary naming qualifiers.

Prefixes such as `Public`, `Private`, and `Internal` shall not be introduced solely to repeat language-level visibility information.

Test-specific structs may use meaningful qualifiers such as `Mock`, `Fake`, and `Stub` when they accurately describe the represented verification roles.

Test-specific naming shall not independently establish testing frameworks, mocking dependencies, or verification implementation strategies.

### Struct Renaming and Compatibility

Struct renaming shall preserve applicable architectural responsibilities, references, and compatibility requirements.

Routine renaming of internal structs may occur through the normal reviewed implementation process when it remains consistent with accepted architectural boundaries.

Renaming publicly exposed structs shall require appropriate public API compatibility review.

Naming changes affecting accepted architectural contracts shall require applicable architectural evaluation.

### Naming Scope

This ADR shall govern struct identifiers throughout SQTree.

It shall establish naming conventions rather than concrete type inventories, implementation representations, field definitions, generic parameters, public re-export arrangements, or capability contracts.

The naming of enum identifiers, enum variants, traits, functions, methods, test functions, constants, static items, and other Rust identifiers shall remain subject to applicable subsequent naming conventions.

All identifiers presented as examples within this ADR shall remain illustrative unless independently approved through their corresponding capability architecture.

## Rationale

Using `UpperCamelCase` aligns struct identifiers with idiomatic Rust type naming practices.

Responsibility-oriented naming improves type discoverability and reinforces the architectural ownership boundaries established by preceding ADRs.

Consistent acronym capitalization reduces unnecessary terminology variation.

Explicit semantic suffix meanings allow equivalent naming patterns to communicate equivalent responsibilities across specialized components.

Context-aware naming reduces redundant qualifiers while preserving meaningful public API distinctions.

Database-specific naming reinforces explicit dialect separation without replacing the required type and execution validation mechanisms.

Semantic newtype, generic, marker, and error naming communicates architectural intent without unnecessarily exposing implementation details.

Applying consistent conventions across visibility boundaries simplifies source comprehension and maintenance.

Controlled public struct renaming preserves compatibility and architectural continuity.

## Consequences

### Positive Consequences

- Struct identifiers become consistent and predictable.
- Type responsibilities become easier to identify.
- Public API readability improves.
- Recurring semantic suffixes communicate consistent meanings.
- Technical terminology remains consistent.
- Unnecessary prefixes and implementation-category suffixes are reduced.
- Database-specific representations remain distinguishable.
- Newtype and marker identifiers communicate semantic intent.
- Naming remains consistent across visibility boundaries.

### Negative Consequences

- Semantic naming requires deliberate engineering judgment.
- Context-aware naming may require familiarity with surrounding modules.
- Some naming requirements cannot be enforced exclusively through automated checks.
- Public struct renaming may require compatibility evaluation and coordinated updates.

### Risks and Limitations

Semantic suffixes may become misleading if type responsibilities evolve without corresponding naming review.

Context-aware naming may become ambiguous when types are exposed through different namespaces.

Database-specific names may be incorrectly interpreted as sufficient evidence of dialect compatibility.

This ADR establishes naming conventions and does not independently establish type-system guarantees or concrete implementation architecture.

### Trade-offs

SQTree accepts the need for semantic naming judgment in exchange for descriptive and idiomatic type identifiers.

Architectural meaning and public API clarity shall take precedence over unnecessary naming uniformity.

## Implementation Considerations

These conventions shall govern subsequent struct declarations throughout the SQTree workspace.

Concrete struct identifiers and representations shall be established through their respective capability-specific architectural decisions.

Naming conventions shall remain consistent with accepted crate responsibilities, dependency boundaries, source organization, and file naming requirements.

Applicable Rust compiler and Clippy naming diagnostics should be used as part of approved development verification.

Semantic naming requirements shall additionally receive manual code review where mechanical verification is insufficient.

Acceptance of this ADR shall not independently authorize source implementation, concrete type creation, public API changes, additional dependencies, or workspace initialization.

## Verification

Compliance shall be evaluated through source inspection, code review, applicable Rust compiler diagnostics, Clippy verification, and public API review.

Verification shall establish that:

- Struct identifiers follow `UpperCamelCase`.
- Names communicate their represented responsibilities.
- Singular and collective naming reflects actual semantics.
- Technical acronyms and abbreviations remain consistent.
- Semantic suffixes accurately communicate type responsibilities.
- Unnecessary architectural prefixes and declaration-category suffixes are avoided.
- Database-specific types remain unambiguously distinguishable where required.
- Physical type naming does not substitute for dialect identity enforcement.
- Newtype names communicate semantic meaning rather than storage representation.
- Generic and marker types avoid unnecessary implementation-category qualifiers.
- Error types communicate their represented error responsibilities.
- Naming conventions remain consistent across visibility boundaries.
- Public struct renaming receives appropriate compatibility review.

Verification shall occur during the applicable authorized implementation stages.

Successful naming verification shall not independently establish functional correctness, security, dialect compatibility, or production readiness.

## References

- [ADR 0001 — ADR Conventions](0001_adr_conventions.md)
- [ADR 0002 — Workspace Architecture](0002_workspace_architecture.md)
- [ADR 0003 — Crate Responsibilities](0003_crate_responsibilities.md)
- [ADR 0004 — Crate Dependency Boundaries](0004_crate_dependency_boundaries.md)
- [ADR 0005 — Project Directory and File Organization](0005_project_directory_and_file_organization.md)
- [ADR 0006 — File Naming Conventions](0006_file_naming_conventions.md)
