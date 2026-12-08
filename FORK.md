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

Fork changes beyond the schema swap (both in `src/agents_schema/osi.py`):
- `datatype` is stored: a nullable `datatype` varchar column is appended (last, so positional
  consumers keep their indexes) to `OSI_FIELD` and `OSI_METRIC`. Values are the schema's logical
  types (String, Integer, Decimal, Float, Boolean, Date, Time, DateTime, DateTimeTz, Opaque), NULL if unset.
- `OSI_FIELD.is_time_dimension` follows the schema default: an explicit `dimension.is_time` wins;
  otherwise it is true for Date/Time/DateTime/DateTimeTz fields and false for the rest.
- Not changed: the built-in analyst skills (`builtin_skills/*.md`) do not list the new column yet.
- Upgrading an existing `AGENTS` dataset: tables are replaced on every sync, so the new column appears on the next run.

## Upgrade procedure
1. Add the upstream remote (dbt-labs/agents_schema), rebase or merge `main`, update the base commit above.
2. Keep the schema pinned unless needed. To bump, fetch `core-spec/osi-schema.json` at the new
   apache/ossie commit, overwrite `osi-schema.json`, update the commit above, and check `version` still
   equals the YAML `version` (a `0.3.0.dev0` schema renames `dialects` and drops the `semantic_model[]`
   wrapper, which needs parser changes in `osi.py`).
3. Run `uv run pytest`, then validate a real YAML file with `agents_schema.osi._load_osi_files`.
