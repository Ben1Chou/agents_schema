# Fork notes (Ben1Chou/agents_schema)

Purpose: validate OSI files that use `datatype` and the `BIGQUERY` dialect, which the
vendored schema in upstream (OSI core-spec, 0.2.0.dev0) rejects. Only the vendored schema differs.

| Item | Value |
|---|---|
| Upstream | https://github.com/dbt-labs/agents_schema |
| Upstream base commit | `233823cbb9fbef13d66c87a44f2235b6fec47cd9` (main, 2026-11-30; `git describe`: v0.0.11-72-g233823c) |
| Schema source | apache/ossie `core-spec/osi-schema.json` @ `6c3173054f2b0556bd7bedbb3f204ee5712f1600` (still `0.2.0.dev0`) |
| Changed file | `src/agents_schema/osi-schema.json` (copied verbatim) |

Verified at the base commit: `AGENTS_SCHEMA = "AGENTS"` (uppercase); PyPI 0.0.11 uses lowercase `agents`
(`LEGACY_AGENTS_SCHEMA` in `agents_schema_writer/bigquery.py` migrates it).

Known gap: `osi.py` `_collect` never reads `datatype`, and `OSI_FIELD` has no type column, so the
type passes validation but is NOT stored. `is_time_dimension` is `bool(dimension.is_time)`; the new
schema defaults it to true for Date/Time/DateTime/DateTimeTz fields, which the writer does not apply.

## Upgrade procedure
1. Add the upstream remote (dbt-labs/agents_schema), rebase or merge `main`, update the base commit above.
2. Keep the schema pinned unless needed. To bump, fetch `core-spec/osi-schema.json` at the new
   apache/ossie commit, overwrite `osi-schema.json`, update the commit above, and check `version` still
   equals the YAML `version` (a `0.3.0.dev0` schema renames `dialects` and drops the `semantic_model[]`
   wrapper, which needs parser changes in `osi.py`).
3. Run `uv run pytest`, then validate a real YAML file with `agents_schema.osi._load_osi_files`.
