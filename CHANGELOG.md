# Changelog

eider-sql's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.0

For Eider 0.10: the version and the `eider` series move to 0.10 with the toolchain; no source changes.

## 0.9.0

- **The typed query module at compile time (eider-lang#227).** `import users = comptime sqlc.typed_module(List[embed("migrations/001_users.sql")], List[embed("queries/users.sql")])` gives the records, constants and functions that `eider-sql gen` writes, without a generated file: the checker and the generator run in the compiler (Eider 0.9 generated modules). The importing file imports what the generated code names (`std.serialization`, `std.time`, `postgres`, `postgres.client`, `postgres.typed`). A query that does not fit the schema fails the build at the import. `eider-sql gen` is unchanged.

## 0.8.1

For Eider 0.8.1: `std/serial` is now `std/serialization` and the attribute `@[serial(...)]` is `@[serialization(...)]` (#207; the old names are removed, no alias). Sources that name the module or the attribute are migrated; nothing else changes.

## 0.8.0

For Eider 0.8: the version and the `eider` series move to 0.8 with the toolchain; no source changes.

## 0.7.2

- Consumable through git (eider-lang#222): `[deps.postgres]` is a git dependency, not a path dependency on a link into
  `target/deps`; eider-postgres brings eider-tls and the toolchain's crypto package (Eider 0.7.6 and later).
  `scripts/env.sh` takes eider-postgres and eider-tls from `../eider-<name>` or `$EIDER_<NAME>` through
  `EIDER_PKG_OVERRIDE`, like eider-command. With an installed toolchain alone, `scripts/build.sh` and `scripts/test.sh`
  work. The `[deps.postgres]` minimum must be raised to the eider-postgres release with the git and toolchain
  dependencies (its 0.7.1 does not have them), and this release requires Eider 0.7.6.

## 0.7.1

- Use `let mut` instead of the removed `var` (eider-lang#2).

## 0.7.0

First version, for Eider 0.7 (eider-lang issue 104): checked SQL on eider-postgres.

- A lexer, a DDL reader (CREATE/ALTER/DROP TABLE, CREATE/DROP INDEX, enums), a query parser and a checker for
  SELECT, INSERT, UPDATE and DELETE that infer parameter types and result columns (names, types, nullability) with no
  database; `unsupported:` for what they cannot analyze. Agrees with PostgreSQL's Describe on a corpus of 165 queries.
- `sql.compiletime`: the checker as a `comptime` constant over `embed`ded migrations and query files; a problem fails the
  build.
- `eider-sql check | gen | schema | migrate | status`: typed Eider modules from annotated `.sql` files, stale-module
  detection, positions as file:line:col.
- Migrations: forward-only, ordered, checksummed, under an advisory lock, one transaction each, dry run and status.
- Transaction helpers (isolation, retry), `load_many`, and a typed builder for dynamic SQL.
- Not done: CTEs, subqueries, set operations, window functions, lateral and set-returning functions in the checker;
  a way to make the typed functions from `embed` alone (needs comptime item generation); MySQL and SQLite.
