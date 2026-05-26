# SDK v2+ Compliance Checklist

The 29 compliance checks + how to fix each. Checks 1–24 and 26, 27, 29 are automated by `scripts/pre_submission_check.sh` (8 stages); checks 25 and 28 require manual code review. Every check has a one-line description, the grep/test that catches it, and a pointer to a canonical example.

## Structure (1–10)

| # | Check | Pass condition | Reference |
|---|-------|----------------|-----------|
| 1 | No `yield op.` | `grep -n "yield op\." connector.py` returns nothing | SDK v2+ removed yield |
| 2 | `validate_configuration()` exists before `schema()` | function defined and called as first body of `update()` | builder skill `sdk-v2-requirements.md` |
| 3 | First `update()` log: `log.warning("Example: <CATEGORY> : <NAME>")` | category matches dir path; name uses **hyphens** in `all_things_ai/`, **underscores** in `connectors/` | NOAA, FAERS, NVD |
| 4 | Comment block above every `op.upsert(...)` | exact 3-line "The 'upsert' operation..." text | builder skill |
| 5 | Comment block above every `op.checkpoint(...)` — including early returns | exact 6-line "Save the progress..." text | builder skill |
| 6 | `__main__` block uses `Connector(...)` + `connector.debug(configuration=configuration)` | not bare `connector.debug()` | submission skill |
| 7 | Module docstring footer links to Technical Reference + Best Practices | grep for both URLs | builder skill |
| 8 | `requests` NOT in `requirements.txt` | runtime provides it; reviewers always remove | confirmed PR #537 |
| 9 | No `Yields:` in any docstring | `grep -n "Yields:" connector.py` empty | replaced with `Raises:` in v2+ |
| 10 | `configuration.json` (not `.example`); ALL values are `<...>` placeholders | `python3` JSON scan in stage 6 of gate | PR #561 / #562 |

## Code quality (11–15)

| # | Check | Pass condition |
|---|-------|----------------|
| 11 | `__main__` passes `configuration=configuration` to `connector.debug()` | not `connector.debug()` bare |
| 12 | No `except Exception` (use specific request/JSON exception types) | catch `HTTPError`/`ConnectionError`/`Timeout`/`RequestException`/`JSONDecodeError` separately |
| 13 | `stream=True` responses closed in `finally` | `response.close()` reachable on every exit path |
| 14 | `__DEFAULT_CORTEX_MODEL = "claude-sonnet-4-6"` (not `llama3.3-70b`) | string-literal check |
| 15 | README's `cortex_model` description matches connector's default constant | grep README for stale model names |

## Helpers + validation (16–22)

| # | Check | Pass condition | Reference |
|---|-------|----------------|-----------|
| 16 | `_is_placeholder()` is type-safe | `isinstance(value, str)` guard before `startswith` | NVD #562 fix |
| 17 | No `configuration.get(...).lower() == "true"` patterns | use `_parse_bool(value, default=False)` helper | builder skill |
| 18 | Optional config reads use `_optional_int` / `_optional_str` helpers | placeholder values fall through to default; never sent to API | NVD #562 |
| 19 | Cortex credential validation goes through `_is_placeholder()` | not `not value` — placeholder strings are truthy | builder skill |
| 20 | `snowflake_account` validation rejects `http://` / `https://` prefix | else interpolation builds `https://https://...` | NVD #562 |
| 21 | Placeholder name is `<SNOWFLAKE_ACCOUNT_HOSTNAME>` (not `<...URL>`) | hostname-not-URL is the actual contract | NHTSA #561 |
| 22 | `update()` wraps body in `try/finally` with `session.close()` | only required if `update()` opens a `requests.Session` | builder skill |

## Cursor + state (23–24)

| # | Check | Pass condition |
|---|-------|----------------|
| 23 | Pagination tokens read from state are also written back to state | `state.get("page_token")` ⇒ `state["page_token"] = ...` somewhere |
| 24 | `max_*` user-configurable limits have a hard `__MAX_*_CEILING` enforced in `validate_configuration()` | sanity ceiling prevents memory blow-up |

## Databricks / Genie (25–29)

| # | Check | Pass condition | Reference |
|---|-------|----------------|-----------|
| 25 | `upsert_assessment()` (or any function that merges LLM output into a record) stamps stable identifiers **after** flattening | `record = flatten_dict(assessment)` then `record["primary_key"] = pk_value` — NOT `record = {"pk": value}; record.update(flatten_dict(...))` which lets LLM keys overwrite PK | FAERS #571 / FHIR #573 |
| 26 | Genie Space API fields are strings, not lists | `"question": q` not `"question": [q]`; `"content": __INSTRUCTIONS` not `"content": [__INSTRUCTIONS]` — the Genie REST API rejects single-element lists silently | FAERS #571 / FHIR #573 |
| 27 | `log.warning` used only for the required `Example:` identifier + actual errors — all other informational status messages use `log.info` | `grep -n "log\.warning" connector.py` should return exactly one hit (the `Example:` line); any additional `log.warning` is a misuse | TVMaze #578 |
| 28 | Databricks `requests.Session` (or header dict construction reading `databricks_token`) is inside the `if is_enrichment:` guard, not in `update()` before it | data-only mode (`enable_enrichment=false`) must run without Databricks credentials; unconditional session creation causes `KeyError` or `Bearer None` | TVMaze #578 |
| 29 | Databricks API headers use `configuration.get(key, '')` or `_optional_str` — not bare `configuration.get(key)` which returns `None` and builds `Authorization: Bearer None` | grep `Bearer.*configuration.get` for bare gets; must have fallback empty string | TVMaze #578 |

## README rules (in addition to template)

- H1 is `# <Source Name> Connector Example` (Title Case OK only here)
- Required sections in order: Connector overview → Requirements → Getting started → Features → Configuration file → Authentication → Pagination → Data handling → Error handling → Tables created → Additional considerations
- NO separate `## Accreditation` section (attribution is the first line of `## Additional considerations`)
- NO separate `## Requirements file` section (note goes inline under Configuration file when needed)
- Table headings UPPERCASE: `### DAILY_ACTIVITY` not `### daily_activity`
- File names in backticks: `configuration.json`, `connector.py`
- No bold (except UI elements), no emojis, no nested bullets, hyphens for bullets (not asterisks)
- Pagination section API parameter values must match what the code actually sends (e.g. if `_build_search_query` uses `since=month`, README must say `since=month` not `since=week`) — this is a manual diff; schema consistency tests don't catch it

## Quick-fix cheat sheet

| Failure mode | Fix |
|---|---|
| flake8 W503 after black | add `# noqa: W503` (W503 is correct for post-black operator-at-line-start) |
| black wants reformat | `python3 -m black --line-length 99 .` from repo root |
| Empty `requirements.txt` | delete it; reviewers ask to remove (runtime deps only — test deps go in a non-empty `requirements.txt` that IS committed) |
| `requirements-test.txt` exists | rename to `requirements.txt` — reviewers consistently reject the `-test` suffix (confirmed #568, #572); gate Stage 6 now blocks on this |
| Personal email in User-Agent | replace with `developers@fivetran.com` |
| README claims a column the code doesn't emit | `tests/integration/test_schema_consistency.py` catches this — keep README and `build_*_record()` in lockstep |
| `__MAX_*_CEILING` defined but not enforced | wire into `validate_configuration()` numeric loop |
| Inclusive-range API + per-sync cap | use compound cursor `(time, id)` + skip-already-synced; see drug-label PR #567 |
| `start_index` advances past consumed records | track `consumed_this_page` and advance by that count, not by `results_per_page`; see NVD PR #562 |
| `upsert_assessment()` PK clobbered by LLM response | flatten dict first (`record = flatten_dict(assessment) if assessment else {}`), then stamp `record["safety_report_id"] = report_id`; see FAERS #571 |
| Genie `question`/`content` wrapped in lists | use `"question": q` and `"content": __INSTRUCTIONS` — strings, not `[q]` / `[__INSTRUCTIONS]`; see FAERS #571 |
| `log.warning` for status messages | change to `log.info`; only `log.warning("Example: ...")` + actual errors should use `log.warning`; see TVMaze #578 |
| Databricks session created before `if is_enrichment:` check | move session creation inside the `if is_enrichment:` block; data-only users have no token; see TVMaze #578 |
| README Pagination section describes wrong API parameter value | grep the Pagination section for every API parameter name mentioned, then verify value matches code; see TVMaze #578 (`since=week` vs `since=month`) |

## Pointer-to-reference convention

Each connector ships with `scripts/pre_submission_check.sh`. The gate's stage outputs map 1:1 to the rows above. If a stage fails, look up its row in this checklist for the canonical fix. The rows above name a connector PR (`#562`, `#570`, `#567`) when the bug class first surfaced — the PR's review thread + this repo's `tests/` directory are the canonical examples.

For the full pre-submission test harness (the 5 mandatory test scenarios that the harness must cover), see `pre-submission-test-harness.md`.

For the per-thread review-response workflow (Step 9 of the submission skill), see `pr-review-response.md`.
