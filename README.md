# Zubair Tahir

Applied AI, evals, and empirical systems research—mostly coding agents, deterministic evaluation harnesses, and formal verification.

## Projects

- [rattle-research](https://github.com/Zu67/rattle-research) ([rattle-spark](https://github.com/Zu67/rattle-spark), [rattle-columnar](https://github.com/Zu67/rattle-columnar)): empirical formal-verification study using Anthropic's Rattle toolchain—compiles expressions into machine-checked x86-64 SIMD binaries and tests where formal proofs hold and where they break.
  - Soundness: 0 wrong answers against live PySpark 4.0.1 across a frozen 120-query unseen suite (1,026/1,026 parity batches, 20/20 boundary probes).
  - Completeness: 66/120 (55.0%) proved against a 95% target.
  - Verified AVX-512 filters: 1.13x (`i64`) / 1.19x (`i32`) of the fastest branchless C AVX-512 single fixed kernel; 6.35x vs PyArrow compute-only at 128K rows (1.00x end-to-end).
  - Fused verified zlib pipeline: 1.26x–2.14x vs `zlib-ng` and 2.52x–3.26x vs stock `zlib` with 2.80x lower peak memory, while losing 15/25 cells to fused `libdeflate` + inline C AVX-512.
- [suspicionbench](https://github.com/Zu67/suspicionbench): pre-registered empirical evaluation of 17 LLMs across 6 model families (~13,000 judgments) on how language models judge ambiguous physical scenes, with methods, data, and results in the repo.
- [steerdeck](https://github.com/Zu67/steerdeck): live tree-of-intent observability and non-blocking, evidence-backed pushback steering for coding agents.
- [tastelog](https://github.com/Zu67/tastelog): captures engineer corrections to coding agents and compiles them into repo rules, hooks, and regression evals.

## Writing

- [Substack](https://zubair6262.substack.com)
- [Building a Universal Optimizing Compiler with Anthropic's Rattle](https://zubair6262.substack.com/p/building-a-universal-optimizing-compiler)

## Open source

Merged:

- [delta-io/delta-rs #5181](https://github.com/delta-io/delta-rs/pull/5181): release the GIL in Python Delta storage calls
- [apache/iceberg-python #4617](https://github.com/apache/iceberg-python/pull/4617): don't warn when an old metadata file is already deleted
- [catalyst-cooperative/pudl #5833](https://github.com/catalyst-cooperative/pudl/pull/5833): validate RUS 7 utility plant change totals
- [omrilotan/isbot #326](https://github.com/omrilotan/isbot/pull/326): recognize Google TV Streamer as a browser
- [yorickshan/html2canvas-pro #261](https://github.com/yorickshan/html2canvas-pro/pull/261): don't draw range or color input values as text
- [GreptimeTeam/greptimedb #11326](https://github.com/GreptimeTeam/greptimedb/pull/11326): preserve nested attributes in OTLP metrics labels

Open:

- [apache/arrow #56240](https://github.com/apache/arrow/pull/56240): don't split ODBC connection-string values on embedded `=`
- [pypa/pip #14528](https://github.com/pypa/pip/pull/14528): raise InstallationError for malformed script entry points

More: [all pull requests](https://github.com/search?q=is%3Apr+author%3AZu67)
