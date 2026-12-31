<p align="center">
  <img src="assets/awesome-blood-sql.svg" width="100%" alt="Awesome Blood SQL — Drivers, engines and query tools for Blood">
</p>

<p align="center">
  <a href="#postgresql">PostgreSQL</a> &ensp; <a href="#sql-server">SQL Server</a> &ensp; <a href="#sqlite-and-duckdb">SQLite and DuckDB</a> &ensp; <a href="#query-tools">Query tools</a> &ensp; <a href="#wire-formats">Wire formats</a> &ensp; <a href="#desktop">Desktop</a>
</p>

**New to [Blood](https://github.com/anomalyco/blood)?** Start with [`sql`](#query-tools) and an adapter for typed queries. Pick a driver for database-specific features or a codec if you already have a transport.

## PostgreSQL

| Project | What it does | Example |
| --- | --- | --- |
| **[pg](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/pg)**<br><sub>Blood [0.0.28](https://github.com/anomalyco/blood/tree/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/pg)</sub> | Stream query results and import or export with COPY.<br><sub>Native Blood client</sub> | [COPY out](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/pg/copy_pipeline_tests.blood#L56) |
| **[sql.pg](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/sql/pg)**<br><sub>Blood [0.0.28](https://github.com/anomalyco/blood/tree/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/pg)</sub> | Run typed queries over a bounded connection pool.<br><sub>Built on `pg` and `pool`</sub> | [Queries](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/pg/sql_pg_tests.blood#L1336) |
| **[blood-pgkit](https://github.com/ericfode/blood-pgkit)**<br><sub>Blood [0.0.19](https://github.com/ericfode/blood-pgkit/tree/255ab0f9cd7a9fff72def90c1a379ae9d90ebdef)</sub> | Derive row types, check schemas and listen for notifications.<br><sub>Built on `pg`</sub> | [Row mapping](https://github.com/ericfode/blood-pgkit/blob/255ab0f9cd7a9fff72def90c1a379ae9d90ebdef/pkg/core/derive_tests.blood#L19) |
| **[Awa](https://github.com/hardbyte/awa/tree/main/awa-blood)**<br><sub>Blood [0.0.23](https://github.com/hardbyte/awa/tree/b49dd7afe4f494f4e034956176991719571a2bc0/awa-blood)</sub> | Send jobs to an Awa queue from Blood.<br><sub>PostgreSQL · Rust or Python workers</sub> | [Enqueue](https://github.com/hardbyte/awa/blob/b49dd7afe4f494f4e034956176991719571a2bc0/awa-blood/postgres_tests.blood#L26) |

## SQL Server

| Project | What it does | Example |
| --- | --- | --- |
| **[blood-mssql](https://github.com/culpritsql/blood-mssql)**<br><sub>Blood [0.0.28](https://github.com/culpritsql/blood-mssql/tree/6cbfa42ce91e608057c7015679cf33481e145f84)</sub> | Stream results and bulk copy rows over TDS 8.0.<br><sub>Blood TLS · No FFI · [`sql.Db` needs a patch](https://github.com/culpritsql/blood-mssql/blob/6cbfa42ce91e608057c7015679cf33481e145f84/upstream/README.md)</sub> | [Bulk copy](https://github.com/culpritsql/blood-mssql/blob/6cbfa42ce91e608057c7015679cf33481e145f84/tests/live/bulk_tests.blood#L5) |
| **[mssql-blood](https://github.com/johnbcodes/mssql-blood)**<br><sub>Blood [0.0.28](https://github.com/johnbcodes/mssql-blood/tree/b8fd9630f3e7d3abec96331ba6b56a2fe985e98c305bb565345067cc142e5f3c)</sub> | Use TDS 7.4 or 8.0, a SQL adapter and a mock server.<br><sub>Pluggable TLS and crypto · AWS-LC via FFI</sub> | [Bulk copy](https://github.com/johnbcodes/mssql-blood/blob/b8fd9630f3e7d3abec96331ba6b56a2fe985e98c305bb565345067cc142e5f3c/pkg/mssql/bulk_live_tests.blood#L11) |

## SQLite and DuckDB

| Project | What it does | Example |
| --- | --- | --- |
| **[bsqlite](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/bsqlite)**<br><sub>Blood [0.0.28](https://github.com/anomalyco/blood/tree/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/bsqlite)</sub> | Read and write SQLite files, including write-ahead logs.<br><sub>Blood engine</sub> | [WAL commits](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/bsqlite/wal_commit_tests.blood#L47) |
| **[sql.sqlite](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/sql/sqlite)**<br><sub>Blood [0.0.28](https://github.com/anomalyco/blood/tree/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/sqlite)</sub> | Run typed queries against a file or an in-memory database.<br><sub>`bsqlite`</sub> | [In-memory CRUD](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/sqlite/sql_sqlite_tests.blood#L214) |
| **[Czernina](https://github.com/immannino/czernina)**<br><sub>Blood [0.0.28](https://github.com/immannino/czernina/tree/ba4d6dcbbf359307a0e85892054010a51ac7d159)</sub> | Use `sql.Db`, transactions and migrations with DuckDB.<br><sub>`libduckdb` 2.0.1 via C</sub> | [Append rows](https://github.com/immannino/czernina/blob/ba4d6dcbbf359307a0e85892054010a51ac7d159/bulk_tests.blood#L30) |
| **[bloodbORM](https://github.com/pabloprx/bloodborm)**<br><sub>Blood [0.0.22](https://github.com/pabloprx/bloodborm/tree/bd1eec828ae40ae2d7f14cca63915a9a5e94f615)</sub> | Generate additive SQLite migrations from Blood structs.<br><sub>`sql.sqlite`</sub> | [Migrations](https://github.com/pabloprx/bloodborm/blob/bd1eec828ae40ae2d7f14cca63915a9a5e94f615/bloodborm_tests.blood#L303) |

## Query tools

| Project | What it does | Example |
| --- | --- | --- |
| **[sql](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/sql)**<br><sub>Blood [0.0.28](https://github.com/anomalyco/blood/tree/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql)</sub> | Map query results to structs and work with transactions across adapters.<br><sub>A `sql.Db` provider</sub> | [Row counts](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/sql_tests.blood#L646) |
| **[bsqlc](https://github.com/immannino/bsqlc)**<br><sub>Blood [0.0.28](https://github.com/immannino/bsqlc/tree/4b842e80c0841a479bac1e5c60739968ff55b1ed)</sub> | Generate Blood code from PostgreSQL, MySQL or SQLite queries.<br><sub>Code generator using `toml`</sub> | [Generation](https://github.com/immannino/bsqlc/blob/4b842e80c0841a479bac1e5c60739968ff55b1ed/src/e2e_tests.blood#L10) |
| **[linq-blood-lang](https://github.com/dzmitrys-dev/linq-blood-lang)**<br><sub>Blood [0.0.28](https://github.com/dzmitrys-dev/linq-blood-lang/tree/53448a9821b6a880ffc631691650313aa1a06689)</sub> | Build typed queries for SQLite and PostgreSQL.<br><sub>`sql` and a database adapter</sub> | [SQLite queries](https://github.com/dzmitrys-dev/linq-blood-lang/blob/53448a9821b6a880ffc631691650313aa1a06689/src/sql_exec_tests.blood#L31) |

## Wire formats

| Project | What it does | Example |
| --- | --- | --- |
| **[blood-sql](https://github.com/adonm/blood-sql)**<br><sub>Blood [0.0.28](https://github.com/adonm/blood-sql/tree/97b366829df7508f960fceeb7c9ef89552d327ba)</sub> | Parse SQL and work with DuckDB Quack and Chargewire.<br><sub>Blood codecs, `arrow` for Chargewire</sub> | [Row batches](https://github.com/adonm/blood-sql/blob/97b366829df7508f960fceeb7c9ef89552d327ba/pkg/quack_wire/quack_wire_tests.blood#L444) |
| **[mysql_wire](https://github.com/Blood-Libs/mysql-wire)**<br><sub>Blood [0.0.26](https://github.com/Blood-Libs/mysql-wire/tree/abd4c1293fc5234ad1e30902dc4c19a575980b9b)</sub> | Decode MySQL and MariaDB packets and result rows.<br><sub>Bring your own transport</sub> | [Text rows](https://github.com/Blood-Libs/mysql-wire/blob/abd4c1293fc5234ad1e30902dc4c19a575980b9b/resultset_tests.blood#L99) |

## Desktop

| Project | What it does | Example |
| --- | --- | --- |
| **[bsqlite Studio](https://github.com/lewis289/bsqlite-studio)**<br><sub>Blood [0.0.25](https://github.com/lewis289/bsqlite-studio/tree/1075b150d436a4b4d65312c43c4390bd6f5b3b20)</sub> | Browse SQLite, build tables and run queries on macOS.<br><sub>`bsqlite` and native UI via FFI</sub> | [Query a file](https://github.com/lewis289/bsqlite-studio/blob/1075b150d436a4b4d65312c43c4390bd6f5b3b20/db_tests.blood#L3) |

The reviewed [bsqlite Studio source](https://github.com/lewis289/bsqlite-studio/tree/1075b150d436a4b4d65312c43c4390bd6f5b3b20) had no license file. Check with its authors before reusing code.

## About this list

The version links show which Blood release each project targets. Each example opens a test at the same revision. We checked the source and haven’t run every project.

Culprit SQL maintains this guide and [blood-mssql](https://github.com/culpritsql/blood-mssql). We use the same criteria for all projects.

[Inclusion guidelines](CONTRIBUTING.md) · [Suggest a project](https://github.com/culpritsql/awesome-blood-sql/issues/new?template=project.yml) · [MIT license](LICENSE)
