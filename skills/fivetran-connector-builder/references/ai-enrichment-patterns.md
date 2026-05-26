# AI Enrichment Patterns

Two AI families are supported: **Snowflake Cortex** (REST API + SSE streaming, PAT auth) and **Databricks** (`ai_query()` SQL function via Statement Execution API + async polling, Bearer auth). Same overall shape (multi-agent debate, max_enrichments cap, per-record checkpointing); different transport.

## Default model

Use `claude-sonnet-4-6` for both. NEVER `llama3.3-70b` or any other model in committed code.

```python
__DEFAULT_CORTEX_MODEL = "claude-sonnet-4-6"          # Snowflake Cortex
__DEFAULT_DATABRICKS_MODEL = "databricks-claude-sonnet-4-6"  # Databricks Foundation Model
```

## Provider 1: Snowflake Cortex (REST + SSE)

### Validation

```python
is_cortex_enabled = _parse_bool(configuration.get("enable_cortex"), default=False)
if is_cortex_enabled:
    for key in ["snowflake_account", "snowflake_pat_token"]:
        if _is_placeholder(configuration.get(key)):
            raise ValueError(f"Missing required Cortex configuration value: {key}")

    snowflake_account = configuration["snowflake_account"]
    if snowflake_account.startswith(("http://", "https://")):
        raise ValueError(
            f"snowflake_account must be a hostname (e.g., abc.snowflakecomputing.com), "
            f"not a URL with scheme. Got: {snowflake_account}"
        )
    if not snowflake_account.endswith("snowflakecomputing.com"):
        raise ValueError("snowflake_account must end with 'snowflakecomputing.com'")
```

### Session pooling (multi-call per record)

```python
def _create_cortex_session(configuration):
    session = requests.Session()
    session.headers.update({
        "Authorization": f"Bearer {configuration['snowflake_pat_token']}",
        "Content-Type": "application/json",
        "Accept": "application/json",
    })
    return session
```

Pass this session to every `call_cortex_agent()` call within a single record's debate. Don't share with the data-source session (different host, different auth).

### Streaming response with close-in-finally

```python
def call_cortex_agent(configuration, prompt, cortex_session):
    url = f"https://{configuration['snowflake_account']}/api/v2/cortex/inference:complete"
    payload = {"model": __DEFAULT_CORTEX_MODEL, "messages": [{"role": "user", "content": prompt}]}
    try:
        response = cortex_session.post(url, json=payload, timeout=timeout, stream=True)
        response.raise_for_status()
        try:
            agent_response = ""
            for line in response.iter_lines():
                if line and line.startswith(b"data: "):
                    chunk = json.loads(line[6:])
                    for choice in chunk.get("choices", []):
                        agent_response += choice.get("delta", {}).get("content", "")
                elif line == b"event: done":
                    break
            return json.loads(agent_response)
        finally:
            response.close()
    except requests.exceptions.Timeout:
        log.warning(f"Cortex timeout after {timeout}s")
        return None
    except requests.exceptions.HTTPError as e:
        log.warning(f"Cortex HTTP {e.response.status_code if e.response else '?'}: {e}")
        return None
    except (requests.exceptions.ConnectionError, json.JSONDecodeError) as e:
        log.warning(f"Cortex error: {e}")
        return None
```

NEVER `except Exception` — swallows programmer bugs.

## Provider 2: Databricks Foundation Models (`ai_query()` via SQL Statement API)

### Validation

```python
is_enrichment_enabled = _parse_bool(configuration.get("enable_enrichment"), default=False)
if is_enrichment_enabled:
    for key in ["databricks_workspace_url", "databricks_token", "databricks_warehouse_id"]:
        if _is_placeholder(configuration.get(key)):
            raise ValueError(f"Missing required Databricks configuration value: {key}")

    workspace_url = configuration["databricks_workspace_url"]
    if not workspace_url.startswith("https://"):
        raise ValueError(f"databricks_workspace_url must use https://, got: {workspace_url}")
```

**REQUIRED: Databricks session creation must be inside `if is_enrichment_enabled:`** — do NOT create the session in `update()` before the enrichment guard. A data-only user running with `enable_enrichment=false` has no `databricks_token`; unconditional session creation causes `KeyError` before any data is synced (TVMaze #578). The same applies to any header dict that reads `configuration["databricks_token"]` directly.

```python
# WRONG — KeyError in data-only mode
session = create_databricks_session(configuration)
if is_enrichment_enabled:
    run_debate(session, ...)

# CORRECT — session only when actually needed
if is_enrichment_enabled:
    session = create_databricks_session(configuration)
    try:
        run_debate(session, ...)
    finally:
        session.close()
```

Also: headers that read the token must use a safe default — `configuration.get("databricks_token", "")` not `configuration["databricks_token"]` — so a misconfigured data-only run fails with a clear auth error rather than a `KeyError`.

### Session + statement_id polling guard

```python
def call_ai_query(session, configuration, prompt):
    url = f"{configuration['databricks_workspace_url']}/api/2.0/sql/statements"
    payload = {
        "warehouse_id": configuration["databricks_warehouse_id"],
        "statement": f"SELECT ai_query('{__DEFAULT_DATABRICKS_MODEL}', '{escape(prompt)}')",
    }
    response = session.post(url, json=payload, timeout=__API_TIMEOUT_SECONDS)
    response.raise_for_status()
    initial = response.json()

    state = initial.get("status", {}).get("state")
    if state == "SUCCEEDED":
        return initial.get("result", {}).get("data_array", [[None]])[0][0]

    statement_id = initial.get("statement_id")
    if state in ("PENDING", "RUNNING") and not statement_id:
        # PRE-POLL GUARD: refusing to poll .../None
        log.severe("Databricks response state=PENDING/RUNNING without statement_id")
        return None

    # Poll until SUCCEEDED / FAILED
    poll_url = f"{url}/{statement_id}"
    for _ in range(__SQL_MAX_POLL_ATTEMPTS):
        time.sleep(__SQL_POLL_INTERVAL_SECONDS)
        poll_response = session.get(poll_url, timeout=__API_TIMEOUT_SECONDS)
        poll_response.raise_for_status()
        result = poll_response.json()
        if result.get("status", {}).get("state") == "SUCCEEDED":
            return result.get("result", {}).get("data_array", [[None]])[0][0]
        if result.get("status", {}).get("state") == "FAILED":
            return None
    return None
```

PR #570 + #571 lesson: the `statement_id` guard is mandatory. Without it, the polling URL becomes `f".../{None}"` and silently fails.

## Multi-agent debate skeleton (provider-agnostic)

```python
def run_multi_agent_debate(configuration, records, state):
    max_enrichments = _optional_int(configuration, "max_enrichments", __DEFAULT_MAX_ENRICHMENTS)
    enrichment_count = 0
    session = _create_cortex_session(configuration)  # or session = create_databricks_session()
    try:
        for record in records:
            if enrichment_count >= max_enrichments:
                log.info(f"Reached max_enrichments limit ({max_enrichments}), stopping")
                break
            threat = call_agent(session, build_threat_prompt(record))
            triage = call_agent(session, build_triage_prompt(record))
            if threat and triage:
                consensus = call_agent(session, build_consensus_prompt(record, threat, triage))
                op.upsert(table="consensus", data=flatten_record(consensus, record))
            enrichment_count += 1
            # Per-record checkpoint — interruption loses at most 1 record's work
            op.checkpoint(state=state)
    finally:
        session.close()
```

`max_enrichments` caps the number of records debated, NOT the total agent calls. With 3 agents per record × `max_enrichments=5`, expect up to 15 agent calls.

## Required tests for AI enrichment

- `tests/integration/test_budget_enforcement.py` — `len(agent_calls) <= 3 * max_enrichments`
- `tests/integration/test_error_paths.py` — `statement_id` guard + streaming close-in-finally + exception specificity
- `tests/integration/test_connection_pooling.py` — Cortex multi-call session reuse (Snowflake Cortex only)

For the full pytest scaffold, see `references/test-harness-pattern.md`.
