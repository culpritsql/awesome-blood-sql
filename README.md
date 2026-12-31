<p align="center">
  <img src="assets/awesome-blood-sql.svg" width="100%" alt="Awesome Blood SQL — Drivers, engines and query tools for Blood">
</p>

<p align="center">
  <a href="#postgresql">PostgreSQL</a> &ensp; <a href="#sql-server">SQL Server</a> &ensp; <a href="#mysql-and-mariadb">MySQL / MariaDB</a> &ensp; <a href="#sqlite-and-duckdb">SQLite and DuckDB</a> &ensp; <a href="#clickhouse">ClickHouse</a> &ensp; <a href="#mongodb">MongoDB</a><br>
  <a href="#query-tools">Query tools</a> &ensp; <a href="#wire-formats">Wire formats</a> &ensp; <a href="#desktop">Desktop</a>
</p>

**Choosing a database tool for [Blood](https://github.com/anomalyco/blood)?** Start with [`sql`](#query-tools) and an adapter for typed SQL queries. For database-specific features, pick a driver. For MongoDB documents, start with [BSON](#mongodb).

## PostgreSQL

| Project | What it does | Example |
| --- | --- | --- |
| **[pg](https://github.com/anomalyco/blood/tree/dev/pkg/pg)** | Stream query results and import or export with COPY.<br><sub>Native Blood client</sub> | [COPY out](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/pg/copy_pipeline_tests.blood#L56) |
| **[sql.pg](https://github.com/anomalyco/blood/tree/dev/pkg/sql/pg)** | Run typed queries over a bounded connection pool.<br><sub>Built on `pg` and `pool`</sub> | [Queries](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/pg/sql_pg_tests.blood#L1336) |
| **[blood-pgkit](https://github.com/ericfode/blood-pgkit)** | Derive row types, check schemas and listen for notifications.<br><sub>Built on `pg`</sub> | [Row mapping](https://github.com/ericfode/blood-pgkit/blob/255ab0f9cd7a9fff72def90c1a379ae9d90ebdef/pkg/core/derive_tests.blood#L19) |
| **[Awa](https://github.com/hardbyte/awa/tree/main/awa-blood)** | Send jobs to an Awa queue from Blood.<br><sub>PostgreSQL · Rust or Python workers</sub> | [Enqueue](https://github.com/hardbyte/awa/blob/b49dd7afe4f494f4e034956176991719571a2bc0/awa-blood/postgres_tests.blood#L26) |

## SQL Server

| Project | What it does | Example |
| --- | --- | --- |
| **[blood-mssql](https://github.com/culpritsql/blood-mssql)** | Stream results and bulk copy rows over TDS.<br><sub>Blood TLS · No FFI · [`sql.Db` needs a patch](https://github.com/culpritsql/blood-mssql/issues/1)</sub> | [Bulk copy](https://github.com/culpritsql/blood-mssql/blob/6cbfa42ce91e608057c7015679cf33481e145f84/tests/live/bulk_tests.blood#L5) |
| **[mssql-blood](https://github.com/johnbcodes/mssql-blood)** | Run queries through a SQL adapter and test with a mock server.<br><sub>Pluggable TLS and crypto · AWS-LC via FFI</sub> | [Bulk copy](https://github.com/johnbcodes/mssql-blood/blob/b8fd9630f3e7d3abec96331ba6b56a2fe985e98c305bb565345067cc142e5f3c/pkg/mssql/bulk_live_tests.blood#L11) |

## MySQL and MariaDB

| Project | What it does | Example |
| --- | --- | --- |
| **[mysql](https://github.com/k11q/mysql)** | Read rows one at a time from MySQL or MariaDB.<br><sub>TLS on by default</sub> | [Read rows](https://github.com/k11q/mysql/blob/8f24850bc5fcfd907cf495297db916701ed60dfd/src/server_tests.blood#L197) |
| **[blood-mysql](https://github.com/festoinc/blood-mysql)** | Run transactions and read typed results on either server.<br><sub>Client-side parameter binding</sub> | [Typed rows](https://github.com/festoinc/blood-mysql/blob/be35b086558bb675e6abcc2b7c72705e6acd481a/integration_tests.blood#L40) |
| **[blood-adbc-mysql](https://github.com/RyanCallahan312/blood-adbc-mysql)** | Stream MySQL results into Arrow record batches.<br><sub>ADBC driver · Optional C ABI</sub> | [Row batches](https://github.com/RyanCallahan312/blood-adbc-mysql/blob/924b8a3b9850b61ceed587acb13e5a7871858f78/pkg/mysql_adbc/rows_tests.blood#L191) |
| **[Dump Splitter](https://github.com/ferow2k/blood-mysqldumpsplitter)** | Extract tables or databases from a MySQL dump.<br><sub>CLI · zlib and libdeflate</sub> | [Split a dump](https://github.com/ferow2k/blood-mysqldumpsplitter/blob/2eeae6d2db2a8a486ffc15cf151ee9e2f87112f0/tests/test_cli.py#L36) |
| **[Blood Forge](https://github.com/rikirinjani/blood-forge)** | Generate synthetic MySQL and MariaDB data with foreign keys.<br><sub>CLI · Schema file</sub> | [Shop data](https://github.com/rikirinjani/blood-forge/blob/6155acb78d590d039e619976b2910271f277f3ee/examples/shop.forge#L1) |
| **[blood-mask](https://github.com/rikirinjani/blood-mask)** | Try column masking rules on a sample MySQL dump.<br><sub>Experimental · Synthetic data only</sub> | [Mask rules](https://github.com/rikirinjani/blood-mask/blob/c43c1c17f7c74437d50ba39ac07243fceb390f4a/main_tests.blood#L188) |

For packet decoding without a connection, see [`mysql_wire`](#wire-formats). For SQL generation, see [query tools](#query-tools).

## SQLite and DuckDB

| Project | What it does | Example |
| --- | --- | --- |
| **[bsqlite](https://github.com/anomalyco/blood/tree/dev/pkg/bsqlite)** | Read and write SQLite files, including write-ahead logs.<br><sub>Blood engine</sub> | [WAL commits](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/bsqlite/wal_commit_tests.blood#L47) |
| **[sql.sqlite](https://github.com/anomalyco/blood/tree/dev/pkg/sql/sqlite)** | Run typed queries against a file or an in-memory database.<br><sub>`bsqlite`</sub> | [In-memory CRUD](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/sqlite/sql_sqlite_tests.blood#L214) |
| **[Czernina](https://github.com/immannino/czernina)** | Use `sql.Db`, transactions and migrations with DuckDB.<br><sub>`libduckdb` via C</sub> | [Append rows](https://github.com/immannino/czernina/blob/ba4d6dcbbf359307a0e85892054010a51ac7d159/bulk_tests.blood#L30) |
| **[bloodbORM](https://github.com/pabloprx/bloodborm)** | Generate additive SQLite migrations from Blood structs.<br><sub>`sql.sqlite`</sub> | [Migrations](https://github.com/pabloprx/bloodborm/blob/bd1eec828ae40ae2d7f14cca63915a9a5e94f615/bloodborm_tests.blood#L303) |

## ClickHouse

| Project | What it does | Example |
| --- | --- | --- |
| **[Slaughterhouse](https://github.com/oorestisime/slaughterhouse)** | Bind values and stream query results in blocks.<br><sub>Native TCP client and `slaughter` CLI</sub> | [Bind values](https://github.com/oorestisime/slaughterhouse/blob/b45bfa4e962ab19f18821f4f6a176d894967017b/src/live_tests.blood#L10) |
| **[BloodHouse](https://github.com/sdairs/bloodhouse)** | Run local queries with ClickHouse SQL syntax.<br><sub>Experimental single-node engine</sub> | [Group rows](https://github.com/sdairs/bloodhouse/blob/6bb42093028a49c2a423fbcc350dfc45e4cdf3c2/packages/bh_engine/bh_engine_tests.blood#L604) |

## MongoDB

| Project | What it does | Example |
| --- | --- | --- |
| **[mongo.blood](https://github.com/infinitytmbots/mongo.blood)** | Share a pool across tasks and run transactions on a replica set.<br><sub>Optional Blood TLS</sub> | [Roll back](https://github.com/infinitytmbots/mongo.blood/blob/ecd4fb3fe8d6676175422d12e9d7df1e522176ce/live_tests.blood#L513) |
| **[blood-mongo](https://github.com/tedin7/blood-mongo)** | Filter, sort and page through documents on one server.<br><sub>Standalone server · No TLS</sub> | [Find options](https://github.com/tedin7/blood-mongo/blob/6aecf10f4c28503bf1df0ad680754e1b3b558b4c/mongo/live_tests.blood#L26) |
| **[typeo](https://github.com/usman1100/typeo)** | Build typed filters and updates from Blood structs.<br><sub>`typeo.mongo` uses `mongo.blood`</sub> | [Typed filters](https://github.com/usman1100/typeo/blob/b993fecb2fec0d7ff02fe9db992f732536b1748a/typeo_mongo/live_tests.blood#L55) |
| **[bson.blood](https://github.com/infinitytmbots/bson.blood)** | Convert structs to BSON and Extended JSON.<br><sub>Standalone codec · No server required</sub> | [Round trip](https://github.com/infinitytmbots/bson.blood/blob/e740691c5b2b886bb1e04bd2e81afbfb0959e929/model_tests.blood#L92) |

## Query tools

| Project | What it does | Example |
| --- | --- | --- |
| **[sql](https://github.com/anomalyco/blood/tree/dev/pkg/sql)** | Map query results to structs and work with transactions across adapters.<br><sub>A `sql.Db` provider</sub> | [Row counts](https://github.com/anomalyco/blood/blob/c3b7430d145ebedb7248e0b92a86780d14c8c211/pkg/sql/sql_tests.blood#L646) |
| **[bsqlc](https://github.com/immannino/bsqlc)** | Generate Blood code from PostgreSQL, MySQL or SQLite queries.<br><sub>Code generator using `toml`</sub> | [Generation](https://github.com/immannino/bsqlc/blob/4b842e80c0841a479bac1e5c60739968ff55b1ed/src/e2e_tests.blood#L10) |
| **[linq-blood-lang](https://github.com/dzmitrys-dev/linq-blood-lang)** | Build typed queries for SQLite and PostgreSQL.<br><sub>`sql` and a database adapter</sub> | [SQLite queries](https://github.com/dzmitrys-dev/linq-blood-lang/blob/53448a9821b6a880ffc631691650313aa1a06689/src/sql_exec_tests.blood#L31) |
| **[Spatter](https://github.com/rvcas/spatter)** | Build queries with typed columns for MySQL, PostgreSQL and SQLite.<br><sub>Requires a driver to run the SQL</sub> | [Inserts](https://github.com/rvcas/spatter/blob/7e1a68dfb01dbce2779e3299ffa947d6d9a753db/src/mysql/mysql_tests.blood#L139) |
| **[sea_query](https://github.com/Zul-Qarnain/blood-sea-query)** | Build dynamic SQL and bind values for MySQL, PostgreSQL and SQLite.<br><sub>Standalone query builder</sub> | [Pagination](https://github.com/Zul-Qarnain/blood-sea-query/blob/78bcd56ce5e1b3bf1dbc20c1757bf1f1747432c8/tests/sea_query_tests.blood#L21) |

## Wire formats

| Project | What it does | Example |
| --- | --- | --- |
| **[blood-sql](https://github.com/adonm/blood-sql)** | Parse SQL and work with DuckDB Quack and Chargewire.<br><sub>Blood codecs, `arrow` for Chargewire</sub> | [Row batches](https://github.com/adonm/blood-sql/blob/97b366829df7508f960fceeb7c9ef89552d327ba/pkg/quack_wire/quack_wire_tests.blood#L444) |
| **[mysql_wire](https://github.com/Blood-Libs/mysql-wire)** | Decode MySQL and MariaDB packets and result rows.<br><sub>Bring your own transport</sub> | [Text rows](https://github.com/Blood-Libs/mysql-wire/blob/abd4c1293fc5234ad1e30902dc4c19a575980b9b/resultset_tests.blood#L99) |

## Desktop

| Project | What it does | Example |
| --- | --- | --- |
| **[bsqlite Studio](https://github.com/lewis289/bsqlite-studio)** | Browse SQLite, build tables and run queries on macOS.<br><sub>`bsqlite` and native UI via FFI</sub> | [Query a file](https://github.com/lewis289/bsqlite-studio/blob/1075b150d436a4b4d65312c43c4390bd6f5b3b20/db_tests.blood#L3) |
| **[BloodQL](https://github.com/UrosNikolic/bloodql)** | Explore schemas and run queries across databases, including ClickHouse.<br><sub>macOS on Apple silicon · Linux on x86-64</sub> | [Schema browser](https://github.com/UrosNikolic/bloodql/blob/8beee978833450e419c9b851fb3d266a1949bc37/app/clickhouse_tests.blood#L242) |
| **[TableHatch](https://github.com/whatthehanan/tablehatch)** | Stage edits and commit them together on MySQL or MariaDB.<br><sub>macOS on Apple silicon</sub> | [Edit rows](https://github.com/whatthehanan/tablehatch/blob/552a8f88b1fe6845b4aa1d15d442b1d85abdf7b2/src/flow_tests.blood#L262) |
| **[BloodQuery](https://github.com/blue-hex/bloodquery)** | Browse tables and build filters on MySQL and MariaDB.<br><sub>MySQL client library or MariaDB Connector/C</sub> | [Filters](https://github.com/blue-hex/bloodquery/blob/3328550591f97eabfca1bbafc7df894a76016e9a/query_tests.blood#L122) |

The reviewed [bsqlite Studio source](https://github.com/lewis289/bsqlite-studio/tree/1075b150d436a4b4d65312c43c4390bd6f5b3b20) had no license file. Check with its authors before reusing code.

## About this list

Project links lead to the current source. The examples link to code or tests at the commits we reviewed. Check the project’s own setup guide for compatibility. We haven’t run every project.

Culprit SQL maintains this guide and [blood-mssql](https://github.com/culpritsql/blood-mssql). We use the same criteria for all projects.

[Inclusion guidelines](CONTRIBUTING.md) · [Suggest a project](https://github.com/culpritsql/awesome-blood-sql/issues/new?template=project.yml) · [MIT license](LICENSE)
