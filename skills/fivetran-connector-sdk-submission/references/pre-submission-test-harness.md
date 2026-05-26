# Pre-Submission Test Harness

Every connector ships with a `tests/` directory. The submission gate runs `pytest` as stage 5/8 and fails the submission if any test fails. The 5 mandatory test scenarios below are what reviewers and CI cannot exercise — they catch regressions `fivetran debug` is structurally unable to find.

For the pytest scaffold (conftest.py, fixtures, file layout), see the builder skill's `references/test-harness-pattern.md`. This file documents what the gate expects to see when it runs `pytest tests/`.

## The 8-stage gate (`scripts/pre_submission_check.sh`)

| Stage | Purpose | Failure means |
|-------|---------|---------------|
| 0/8 | upgrade black to latest (matches CI's unpinned `pip install black`) | local black version diverged from CI |
| 1/8 | flake8 from REPO ROOT with full paths | per-file-ignores `tests/*:F401` resolves the same way CI sees it (PR #562 lesson) |
| 2/8 | black `--check` on connector.py + tests/ | formatting drift; auto-fix with `black --line-length 99 .` |
| 3/8 | dead module-level constants (`__[A-Z_]+ =` referenced exactly once) | leftover constant from a deferred feature |
| 4/8 | PII scan: non-role-based emails, embedded tokens (`dapi…`, `Bearer …`, `sk-…`, JWT) | personal email in User-Agent or token committed |
| 5/8 | `pytest tests/` | any test failure |
| 6/8 | README/config drift: every key in configuration.json is documented in README AND is an angle-bracket placeholder; `requirements-test.txt` blocks | doc drift, non-placeholder value, or wrong requirements filename |
| 7/8 | root README link integrity (every `tree/main/all_things_ai/tutorials/X` link's dir exists on this branch) | adding a link to a sibling connector that hasn't merged yet |
| 8/8 | Databricks/Genie/log-level checks (compliance 26, 27, 29): log.warning count, Genie list wrapping, Bearer None header | check 26/27/29 violation — checks 25 and 28 remain manual |

## The 5 mandatory pytest scenarios

Test categories that must exist (one file each) for any non-trivial connector. The builder skill's `references/test-harness-pattern.md` provides the per-file template; this file enforces *what each must verify*.

### 1. `tests/integration/test_pagination_cursor_advancement.py`
Hard regression for cursor + state. Asserts:
- After capping at `max_*` mid-page, state persists the **consumed** position (not the next-page-start) — PR #562 off-by-N
- Repeated syncs against a window > `max_*` cap drain all records exactly once with no duplicates
- Compound `(time, id)` cursor for inclusive-range APIs prevents re-reads — PR #567

### 2. `tests/integration/test_error_paths.py`
Mocked failure branches that real APIs don't hit on a happy debug run. Asserts:
- Statement-id polling guard returns None when initial `state=PENDING` lacks `statement_id` (Databricks `ai_query()`) — PR #570
- Streaming `response.close()` is called in `finally` on every exit path: success, exception mid-stream, empty response (Snowflake Cortex) — PR #562
- Specific exception types only: `Timeout`, `ConnectionError`, `HTTPError`, `JSONDecodeError`, `RequestException`. A bare `ValueError` from buggy code MUST propagate, not be swallowed by `except Exception`

### 3. `tests/integration/test_budget_enforcement.py`
Locks the README contract for `max_enrichments`/`max_events`/`max_results_per_sync`. Asserts:
- AI calls ≤ N × max_enrichments (where N is the per-record agent count)
- `enable_cortex=false` ⇒ zero AI calls regardless of `max_enrichments`
- Data-only mode still upserts the raw table

### 4. `tests/integration/test_schema_consistency.py`
README ↔ code parity. Parses each `### TABLE_NAME` section in README, compares to keys returned by `build_*_record()`. Asserts:
- No column emitted by code is absent from README
- No column declared in README is missing from code
- Every key in `configuration.json` appears somewhere in README
- AI prompt JSON keys match the assessment table column lists

### 5. `tests/unit/test_helpers.py` + `test_config_validation.py`
Helper coverage + config edge cases. Asserts:
- `_is_placeholder()` is type-safe: handles None / empty / non-string / `<...>` correctly
- `_parse_bool()` rejects invalid strings, accepts placeholders as default
- `_optional_int` / `_optional_str` fall back to default on placeholders
- `validate_configuration()` rejects: negative numerics, zero numerics, non-numeric strings, http:// / https:// prefix on `snowflake_account`, ceiling violations on `max_*`
- Cortex creds required only when `enable_cortex=true`; data-only mode skips the requirement

## Connector-specific test categories

Add when the API has the shape:
- **`test_lucene_query_escaping.py`** — Lucene/Elasticsearch APIs (OpenFDA, Solr) where user input gets URL-interpolated into a query string (PR #571)
- **`test_connection_pooling.py`** — Snowflake Cortex (or any API with multiple sequential calls per record) where connection pooling reduces latency (PR #562)

## Running the gate

```bash
cd <connector_dir>
bash scripts/pre_submission_check.sh
```

All 8 stages must be green before `git add`. Stage 5 failure = test failure; stage 1/2 failure = formatting; stage 8 failure = Databricks/Genie/log pattern violation. Reproduces CI's exact invocation, so a pass locally = a pass remotely. Checks 25 (upsert PK order) and 28 (Databricks session guard) are manual — verify by reading `upsert_assessment()` and checking `requests.Session()` is inside `if is_enrichment:`.

## Troubleshooting

| Symptom | Cause |
|---------|-------|
| Stage 1 passes locally but CI flake8 fails | gate not running from repo root — `tests/*` per-file-ignores diverging |
| Stage 2 passes locally but CI black fails | local black version pinned older than CI's unpinned-latest — stage 0 should fix |
| Stage 5 passes locally but CI fails on a missing import | tests `import connector` works locally because `conftest.py` does `sys.path.insert(0, str(Path(__file__).parent.parent))` — this should be in your conftest.py |
