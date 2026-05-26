# API Hazard Profiling (Phase 4.5 Interview)

Load this during Phase 4 of the interview. The questions below identify API hazards that gate architectural decisions — cursor shape, statement_id guards, URL construction, escaping. Answer each before generating any code; a wrong default here is a 4-week debugging tail.

## Hazards (ask the user, then look at API docs)

### 1. Range-filter inclusivity

**Q:** Are date/time range filters inclusive on both bounds (`updated_after >= X` AND `updated_before <= Y`)?

| Answer | Connector implication |
|--------|----------------------|
| YES, inclusive | Single-key cursor is UNSAFE — every sync re-fetches the boundary record. Use **compound `(time, id)` cursor** + skip records whose tuple is `<=` cursor. |
| NO, exclusive lower (`>`) | Single-key cursor is fine. |
| Mixed / unclear | Treat as inclusive. Test with a 1-record window and check if the second sync re-fetches it. |

Reference: PR #567 (FDA drug-label `effective_time`), PR #571 (FAERS `receivedate`).

### 2. Per-sync caps + offset/index pagination

**Q:** Does the connector cap fetched records per sync (`max_results_per_sync`) AND use offset/index pagination (`startIndex`, `skip`, `offset`)?

If both yes, the off-by-N bug is structural. The inner record loop will break when `len(all) >= max_results`, which can happen mid-page. Advance `start_index` by `consumed_this_page`, NOT by `results_per_page`. Required regression test: `tests/integration/test_pagination_cursor_advancement.py::test_drained_in_finite_runs_no_duplicates`.

Reference: PR #562 (NVD CVE).

### 3. Async polling endpoints

**Q:** Does any data fetch return `state=PENDING/RUNNING` with a poll URL?

If yes, the initial response is structurally allowed to omit `statement_id` (or equivalent). Generate a **pre-poll guard**:

```python
if state in ("PENDING", "RUNNING") and not initial_response.get("statement_id"):
    log.severe("Initial response missing statement_id; cannot poll")
    return None
```

Otherwise the polling URL becomes `f".../{None}"` and the connector silently fails. Required test: `tests/integration/test_error_paths.py::TestCallAiQueryStatementIdGuard`.

Reference: PR #570 (NOAA Databricks `ai_query()`).

### 4. URL-interpolated hostname configs

**Q:** Does the connector build URLs as `f"https://{host}{path}"` where `host` is a config value?

If yes, validate that `host` does NOT start with `http://` or `https://`:

```python
if hostname.startswith(("http://", "https://")):
    raise ValueError(f"{key} must be a hostname (no scheme), got: {hostname}")
```

Otherwise a user-supplied `https://abc.example.com` builds `https://https://abc.example.com/...` and fails at runtime with confusing errors. Placeholder name should be `<HOSTNAME>` (e.g., `<SNOWFLAKE_ACCOUNT_HOSTNAME>`), NOT `<URL>` — the placeholder name signals the contract.

Reference: PR #561 (NHTSA), PR #562 (NVD CVE).

### 5. Lucene / Elasticsearch / Solr query strings

**Q:** Does the API use a Lucene-style query language for filtering (`q=field:value+AND+other:value`)?

If yes, user-supplied values need DOUBLE escaping:

```python
__LUCENE_RESERVED = set('+ - && || ! ( ) { } [ ] ^ " ~ * ? : \\ /'.split())

def _escape_lucene_value(value):
    return "".join("\\" + c if c in __LUCENE_RESERVED else c for c in value)

# Then URL-encode the result for safe transport
import urllib.parse
escaped = urllib.parse.quote(_escape_lucene_value(user_input), safe='')
query = f"field:{escaped}"
```

Without escaping: spaces break the URL outright; `:` and `"` allow query injection (e.g., `aspirin" OR drug:badmetal` rewrites the search). Required test: `tests/integration/test_lucene_query_escaping.py`.

Reference: PR #571 (FAERS OpenFDA).

### 6. Streaming responses

**Q:** Does the connector use `requests.post(..., stream=True)` (Snowflake Cortex SSE, server-sent events, large file downloads)?

If yes, every code path that reads from the streaming response must close it in `finally`:

```python
response = requests.post(url, ..., stream=True)
try:
    for line in response.iter_lines():
        ...
finally:
    response.close()
```

Use `except` for specific exception types (`HTTPError`, `ConnectionError`, `Timeout`, `JSONDecodeError`); never `except Exception:` (swallows programmer bugs). Required test: `tests/integration/test_error_paths.py::TestStreamingResponseClosedInFinally`.

Reference: PR #562 (Snowflake Cortex).

### 7. Multiple sequential calls per record (latency)

**Q:** Does the connector make multiple HTTP calls to the same host per record (multi-agent debate, enrichment chain)?

If yes, create ONE `requests.Session` for that host and pass it to each call so connections pool. NVD CVE without pooling = 3 fresh TCP+TLS handshakes per CVE; with pooling = 1.

```python
def _create_cortex_session(configuration):
    session = requests.Session()
    session.headers.update({"Authorization": f"Bearer {pat}", ...})
    return session

def run_multi_agent_debate(configuration, ...):
    session = _create_cortex_session(configuration)
    try:
        for record in records:
            call_agent(session, prompt_a)
            call_agent(session, prompt_b)
            call_agent(session, prompt_c)
    finally:
        session.close()
```

Reference: PR #562 (Snowflake Cortex multi-agent).

## Decision tree summary

```
API has range filters?
  → Inclusive on both bounds? → compound cursor + skip-already-synced
  → Per-sync cap + offset pagination? → consumed-not-fetched advance
Async endpoint?
  → Initial response can omit statement_id? → pre-poll guard
URL config?
  → Hostname interpolated as `https://{host}/...`? → reject scheme prefix
Query DSL?
  → Lucene/Solr/ES style? → escape reserved chars + URL-encode
Streaming response?
  → stream=True iter_lines? → close in finally + specific exceptions
Multi-call per record?
  → Same host, sequential? → reuse Session
```

Run the connector through this checklist BEFORE Phase 5 of the interview. Each "yes" answer pre-commits the architecture.
