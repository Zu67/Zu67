# Zubair Tahir

I work on data platforms and applied AI, mostly agents, evals, and the tooling around them.

## Projects

- [suspicionbench](https://github.com/Zu67/suspicionbench): a pre-registered study of how language models judge ambiguous scenes, with the methods and results in the repo.
- [snowflake-databricks-lint](https://github.com/Zu67/snowflake-databricks-lint): a linter that flags Snowflake SQL that breaks or quietly changes meaning on Databricks SQL, with suggested fixes.

## Open source

Merged:

- [delta-io/delta-rs #5181](https://github.com/delta-io/delta-rs/pull/5181): release the GIL in Python Delta storage calls
- [apache/iceberg-python #4617](https://github.com/apache/iceberg-python/pull/4617): don't warn when an old metadata file is already deleted

Open:

- [databrickslabs/dqx #1774](https://github.com/databrickslabs/dqx/pull/1774): serialize binary columns in Studio quarantine views
- [databricks/databricks-sdk-py #1661](https://github.com/databricks/databricks-sdk-py/pull/1661): retry transient tenant ID lookup errors
- [databricks/databricks-ai-bridge #951](https://github.com/databricks/databricks-ai-bridge/pull/951): send the workspace ID header from OpenAI clients on unified hosts
- [pola-rs/polars #31551](https://github.com/pola-rs/polars/pull/31551): read Delta tables that use the v2Checkpoint reader feature
- [apache/arrow #56240](https://github.com/apache/arrow/pull/56240): fix ODBC connection string parsing for values with embedded equals signs
- [snowflakedb/snowflake-cli #3188](https://github.com/snowflakedb/snowflake-cli/pull/3188): upload .dbtignore with snow dbt deploy
- [snowflakedb/snowflake-sqlalchemy #766](https://github.com/snowflakedb/snowflake-sqlalchemy/pull/766): table-qualified DROP INDEX for hybrid tables
- [dbt-labs/spark-utils #65](https://github.com/dbt-labs/spark-utils/pull/65): spark__deduplicate shim that keeps NULL columns

More: [all pull requests](https://github.com/pulls?q=is%3Apr+author%3AZu67)
