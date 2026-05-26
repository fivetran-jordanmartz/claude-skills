# Code Patterns

The canonical generators every connector ships with: helpers, retry logic, pagination, naming, security, anti-patterns. Each pattern includes the minimum viable code; canonical full examples live in real connectors (path pointers below).

## Module-level constants

```python
__BASE_URL = "https://api.example.com/v1"
__API_TIMEOUT_SECONDS = 30
__MAX_RETRIES = 3
__BASE_DELAY_SECONDS = 1
__RETRYABLE_STATUS_CODES = [429, 500, 502, 503, 504]
__DEFAULT_PAGE_SIZE = 100
__MAX_RECORDS_CEILING = 10000  # Sanity ceiling enforced in validate_configuration()
```

Naming: `__UPPER_SNAKE`. Every constant must be referenced at least once outside its definition (gate stage 3 catches dead constants).

## Helpers (always emit these together)

```python
def _is_placeholder(value):
    """Type-safe check for unset/placeholder values."""
    if value is None or value == "":
        return True
    if not isinstance(value, str):
        return False
    return value.startswith("<") and value.endswith(">")

def _parse_bool(value, default=False):
    """Parse a config string as bool. Raises on invalid strings."""
    if isinstance(value, bool):
        return value
    if _is_placeholder(value):
        return default
    normalized = str(value).strip().lower()
    if normalized in ("true", "false"):
        return normalized == "true"
    raise ValueError(f"Boolean config must be 'true' or 'false', got: {value!r}")

def _optional_int(configuration, key, default):
    """Read optional int; placeholder/invalid → default."""
    value = configuration.get(key)
    if value is None or _is_placeholder(value):
        return default
    try:
        return int(value)
    except (ValueError, TypeError):
        return default

def _optional_str(configuration, key, default):
    """Read optional string; placeholder/None → default."""
    value = configuration.get(key)
    if value is None or _is_placeholder(value):
        return default
    return str(value)
```

Use these for **every** optional config read. Direct `configuration.get(key, default)` returns the placeholder literal `"<...>"` when the key is present — bug class flagged on PR #562.

## Flatten nested dicts

```python
def flatten_dict(d, parent_key="", sep="_"):
    items = []
    for k, v in d.items():
        new_key = f"{parent_key}{sep}{k}" if parent_key else k
        if isinstance(v, dict):
            items.extend(flatten_dict(v, new_key, sep=sep).items())
        elif isinstance(v, (list, tuple)):
            items.append((new_key, json.dumps(v) if v else None))
        else:
            items.append((new_key, v))
    return dict(items)
```

REQUIRED if API returns nested JSON or arrays. Lists serialize as JSON strings (Fivetran columns are scalar).

## Retry with exponential backoff

```python
def fetch_data_with_retry(session, url, params=None, headers=None):
    for attempt in range(__MAX_RETRIES):
        try:
            response = session.get(url, params=params, headers=headers, timeout=__API_TIMEOUT_SECONDS)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.ConnectionError as e:
            if attempt < __MAX_RETRIES - 1:
                time.sleep(__BASE_DELAY_SECONDS * (2 ** attempt))
            else:
                raise RuntimeError(f"Connection failed after {__MAX_RETRIES} attempts: {e}") from e
        except requests.exceptions.Timeout as e:
            # same shape: backoff then RuntimeError
            ...
        except requests.exceptions.RequestException as e:
            status = e.response.status_code if hasattr(e, "response") and e.response else None
            if status in (401, 403):
                raise RuntimeError(f"HTTP {status}: check credentials. URL: {url}") from e
            if status in __RETRYABLE_STATUS_CODES and attempt < __MAX_RETRIES - 1:
                time.sleep(__BASE_DELAY_SECONDS * (2 ** attempt))
            else:
                raise RuntimeError(f"API request failed after {attempt + 1} attempts: {e}") from e
```

Canonical full version: `databricks-fm-noaa-weather-risk-intelligence/connector.py`.

## Pagination patterns

### Cursor-based (`next_cursor` / `continuation_token`)

```python
cursor = state.get(f"{table_name}_cursor")
while True:
    params = {"limit": __DEFAULT_PAGE_SIZE}
    if cursor:
        params["cursor"] = cursor
    data = fetch_data_with_retry(session, url, params)
    records = data.get("records", [])
    if not records:
        state[f"{table_name}_cursor"] = None
        op.checkpoint(state=state)  # standard comment block above
        break
    for record in records:
        if "id" not in record:
            log.warning("Skipping record without primary key")
            continue
        op.upsert(table=table_name, data=flatten_dict(record))
    cursor = data.get("next_cursor")
    state[f"{table_name}_cursor"] = cursor  # WRITE token, not just read
    op.checkpoint(state=state)
    if not cursor:
        break
```

### Offset/index-based with per-sync cap (DANGER ZONE)

```python
start_index = state.get("start_index", 0)
all_records = []
total_results = 0
while len(all_records) < max_results:
    params["startIndex"] = start_index
    data = fetch_data_with_retry(session, url, params)
    page = data.get("results", [])
    total_results = data.get("total", 0)
    if not page:
        break
    consumed = 0
    for r in page:
        consumed += 1
        all_records.append(r)
        if len(all_records) >= max_results:
            break
    start_index += consumed  # ADVANCE BY CONSUMED, NOT BY page_size
    if start_index >= total_results:
        break
```

Off-by-N rule (PR #562): when the inner loop breaks mid-page, advance `start_index` by `consumed_this_page`, NOT by `results_per_page`. Otherwise the next sync skips records.

### Inclusive-range cursor (compound `(time, id)`)

```python
last_time = state.get("last_update_time")
last_id = state.get("last_id")
params = {"updated_since": last_time, "limit": __DEFAULT_PAGE_SIZE}
data = fetch_data_with_retry(session, url, params)
for r in data.get("records", []):
    rid, rtime = r["id"], r["updated_at"]
    # Skip records already synced when API range filter is INCLUSIVE
    if last_time and rtime == last_time and rid <= last_id:
        continue
    op.upsert(table=table_name, data=flatten_dict(r))
    last_time, last_id = rtime, rid
state["last_update_time"] = last_time
state["last_id"] = last_id
op.checkpoint(state=state)
```

Required when the API's range filter lower bound is `>=` (inclusive), not `>` (exclusive). Single-key cursor would re-sync the boundary record on each run. Surfaced on PR #567 (FDA drug-label).

### Page-based (`page=1, 2, 3...`)

```python
page = state.get("page", 1)
data = fetch_data_with_retry(session, url, {"page": page, "per_page": __DEFAULT_PAGE_SIZE})
for r in data.get("records", []):
    op.upsert(table=table_name, data=flatten_dict(r))
op.checkpoint(state={"page": page + 1})
```

## Session lifecycle (try/finally)

```python
def update(configuration: dict, state: dict):
    log.warning("Example: all_things_ai/tutorials : my-connector")
    validate_configuration(configuration)
    session = create_session(configuration)
    try:
        # Phase 1, Phase 2, ...
    finally:
        session.close()
```

For Cortex multi-call patterns, see `references/ai-enrichment-patterns.md` (separate Cortex session, pooled across all 3 agent calls per record).

## Logging

Use Fivetran SDK methods only: `log.fine` (debug), `log.info` (status), `log.warning` (warnings), `log.severe` (critical). NEVER `log.debug` / `log.error` — those don't exist on the SDK Logging class.

**Log level rule**: `log.warning` appears exactly once in `update()` — the required `log.warning("Example: ...")` identifier. Every other informational status message (`Phase 1 starting`, `Fetched N records`, `Skipping X`) uses `log.info`. Reviewers flag `log.warning` for non-warning messages (TVMaze #578).

NEVER log inside record loops. Log batch summary before + after:

```python
log.info(f"Processing batch of {len(records)} records")
for record in records:
    op.upsert(table=table_name, data=flatten_dict(record))
log.info(f"Successfully processed {len(records)} records")
```

## Naming conventions

- Boolean variables: `is_enabled`, `has_token`, `should_retry` (not `enabled`, `retry`)
- Time/measurement: `timeout_seconds`, `max_wait_ms` (not bare `timeout`, `wait`)
- Loop variables: spell it out — `for record in records:` (not `for r in records:`)
- Methods: descriptive verbs — `def fetch_records()`, `def should_retry_request()` (not `def data()`, `def retry()`)
- Module constants: `__UPPER_SNAKE` for private; `UPPER_SNAKE` for public

## Security

- User-Agent: `developers@fivetran.com` (role-based; gate stage 4 fails on personal emails)
- Never embed tokens in source: gate stage 4 fails on `dapi…`, `Bearer …`, `sk-…`, JWT patterns
- URL-interpolated hostname configs (`f"https://{host}{path}"`): validate that `host` does NOT start with `http://` or `https://` (PR #562 — interpolation builds `https://https://...`)
- Lucene/Elasticsearch APIs: escape user input with `_escape_lucene_value(value)` (18 reserved chars) AND `urllib.parse.quote(safe='')` for URL safety (PR #571)

## Anti-patterns to avoid

- `except Exception:` — use specific request/JSON exception types
- `configuration.get(key).lower() == "true"` — use `_parse_bool()`
- `int(configuration.get(key, str(default)))` — use `_optional_int(configuration, key, default)`
- `if not value:` for required-config check — use `_is_placeholder(value)` so committed `<PLACEHOLDER>` strings fail validation
- Single-key cursor with inclusive-range API — use compound `(time, id)` cursor
- `start_index += page_size` after inner loop break — use `start_index += consumed_this_page`
- `requests.post(..., stream=True)` without `try / finally: response.close()` — leaks sockets
- `__MAX_*_CEILING` defined but not enforced in `validate_configuration()` — dead constant
- Personal email in User-Agent — replace with `developers@fivetran.com`
- Adding sibling-connector links to root README — only add THIS connector's link; siblings add their own when they merge
- Empty `requirements.txt` — delete it; reviewers always ask
- `requirements-test.txt` — this name is NEVER correct; reviewers flag it on every PR (#568, #572, #573); use `requirements.txt` always
