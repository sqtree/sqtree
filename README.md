# SQTree

**Structured by design. Rooted in reliability.**

SQTree is a modular, production-oriented SQL toolkit for Rust, designed to provide a unified, dependable, secure, and extensible ecosystem for relational database development.

## Project Status

SQTree contains an initial structural Rust workspace. Its capabilities are planned and are not yet available for production use. The coordinated package version is `0.1.0`; packages are unpublished and publication is disabled.

## Planned Components

| Crate            | Responsibility                     |
| ---------------- | ---------------------------------- |
| `sqtree`         | Public-facing orchestrator         |
| `sqtree-cli`     | Command-line interface             |
| `sqtree-core`    | Shared foundation                  |
| `sqtree-mysql`   | MySQL driver                       |
| `sqtree-pgsql`   | PostgreSQL driver                  |
| `sqtree-migrate` | Database migration engine          |
| `sqtree-orm`     | Object-relational mapping engine   |
| `sqtree-query`   | AST-based DML and DDL construction |

## Architecture

Architectural decisions are documented through Architecture Decision Records (ADRs) in the [docs/adr](docs/adr/) directory. Approved capability requirements are maintained in [docs/requirements](docs/requirements/).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for prerequisites, verification commands, and integration governance.

## License

SQTree is dual-licensed under either the [MIT License](LICENSE-MIT) or the [Apache License, Version 2.0](LICENSE-APACHE), at your option.
