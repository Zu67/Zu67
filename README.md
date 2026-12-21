# Zubair Tahir

I work on data platforms and applied AI, mostly agents, evals, and the tooling around them.

## Projects

- [rattle-research](https://github.com/Zu67/rattle-research): empirical formal-verification study of Anthropic's Rattle toolchain on Spark SQL compilation and AVX-512 columnar execution.
  - Soundness: 0 wrong answers against live PySpark 4.0.1 across a frozen 120-query unseen Spark SQL suite (1,026/1,026 parity batches, 20/20 boundary probes).
  - Completeness (honest negative): 66/120 (55.0%) proved against a 95% target.
  - Verified AVX-512 columnar filters: 1.13x (`i64`) and 1.19x (`i32`) of the fastest branchless C AVX-512 baseline (best single fixed kernel); 6.35x faster than PyArrow at 128K rows compute-only (1.00x end-to-end across the worker boundary).
  - Fused verified zlib pipeline: 1.26x–2.14x faster than `zlib-ng` and 2.52x–3.26x faster than stock `zlib` with 2.80x lower peak memory, while losing 15/25 cells to fused `libdeflate` + inline C AVX-512.
- [warehouse-guard](https://github.com/Zu67/warehouse-guard): hook-enforced guardrails that stop Claude Code and Cursor from dropping, truncating, or full-refreshing production data on Databricks and Snowflake.
- [snowflake-databricks-lint](https://github.com/Zu67/snowflake-databricks-lint): a linter that flags Snowflake SQL that breaks or quietly changes meaning on Databricks SQL, with suggested fixes.
- [steerdeck](https://github.com/Zu67/steerdeck): a live tree-of-intent view of coding-agent runs, with non-blocking steering and evidence-backed pushback.
- [suspicionbench](https://github.com/Zu67/suspicionbench): a pre-registered study of how language models judge ambiguous scenes, with the methods and results in the repo.

## Open source

Merged:

- [delta-io/delta-rs #5181](https://github.com/delta-io/delta-rs/pull/5181): release the GIL in Python Delta storage calls
- [apache/iceberg-python #4617](https://github.com/apache/iceberg-python/pull/4617): don't warn when an old metadata file is already deleted
- [catalyst-cooperative/pudl #5833](https://github.com/catalyst-cooperative/pudl/pull/5833): validate RUS 7 utility plant change totals
- [omrilotan/isbot #326](https://github.com/omrilotan/isbot/pull/326): recognize Google TV Streamer as a browser
- [yorickshan/html2canvas-pro #261](https://github.com/yorickshan/html2canvas-pro/pull/261): don't draw range or color input values as text

Open:

- [apache/arrow-rs #12835](https://github.com/apache/arrow-rs/pull/12835): read Parquet files with `dictionary_page_offset` 0
- [apache/arrow #56240](https://github.com/apache/arrow/pull/56240): don't split ODBC connection-string values on embedded `=`
- [databrickslabs/dqx #1774](https://github.com/databrickslabs/dqx/pull/1774): serialise BINARY columns as base64 in quarantine and sample views
- [databricks/databricks-sdk-py #1661](https://github.com/databricks/databricks-sdk-py/pull/1661): retry transient "Failed to retrieve tenant ID" 403 errors
- [databricks/databricks-ai-bridge #951](https://github.com/databricks/databricks-ai-bridge/pull/951): send `X-Databricks-Workspace-Id` from OpenAI clients on unified hosts
- [snowflakedb/snowflake-cli #3188](https://github.com/snowflakedb/snowflake-cli/pull/3188): upload `.dbtignore` with `snow dbt deploy`
- [snowflakedb/snowflake-sqlalchemy #766](https://github.com/snowflakedb/snowflake-sqlalchemy/pull/766): DROP INDEX uses table-qualified names for hybrid tables
- [dbt-labs/spark-utils #65](https://github.com/dbt-labs/spark-utils/pull/65): Spark `deduplicate` shim that keeps NULL columns
- [apache/beam #42317](https://github.com/apache/beam/pull/42317): reuse Bigtable client and add teardown in WriteToBigTable
- [pypa/pip #14528](https://github.com/pypa/pip/pull/14528): raise InstallationError for malformed script entry points
- [GreptimeTeam/greptimedb #11326](https://github.com/GreptimeTeam/greptimedb/pull/11326): preserve nested attributes in OTLP metrics labels
- [pola-rs/polars #31551](https://github.com/pola-rs/polars/pull/31551): read Delta tables that use the v2Checkpoint reader feature
- [databrickslabs/lakeflow-community-connectors #377](https://github.com/databrickslabs/lakeflow-community-connectors/pull/377): drain same-timestamp Shopify CDC records past max_records_per_batch

More: [all pull requests](https://github.com/search?q=is%3Apr+author%3AZu67)
