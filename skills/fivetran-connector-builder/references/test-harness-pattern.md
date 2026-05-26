# Test Harness Pattern (pytest scaffold)

Every connector ships a `tests/` directory. The submission skill's gate runs `pytest tests/` as stage 5/7. This file provides the canonical scaffold and the 7 test category templates. Generated at connector creation time, not retroactively.

## File layout

```
<connector>/
├── connector.py
├── README.md
├── configuration.json
├── requirements.txt                # pytest, pytest-mock, responses (test deps)
├── tests/
│   ├── __init__.py                 # empty
│   ├── conftest.py                 # base_config + captured_upserts + sdk Logging init + record factories
│   ├── unit/
│   │   ├── __init__.py             # empty
│   │   ├── test_helpers.py         # _is_placeholder, _parse_bool, _optional_*, flatten_dict
│   │   └── test_config_validation.py
│   └── integration/
│       ├── __init__.py             # empty
│       ├── test_budget_enforcement.py     # max_enrichments cap
│       ├── test_schema_consistency.py     # README ↔ build_*_record parity
│       ├── test_pagination_cursor_advancement.py  # cursor + drain-all-records
│       └── test_error_paths.py            # statement_id guard / streaming close / exception specificity
```

Add per-API:
- `test_lucene_query_escaping.py` — Lucene/ES/Solr query DSL connectors
- `test_connection_pooling.py` — Cortex multi-call connectors
- `test_phase_flags.py` — AI connectors with `enable_discovery` / `enable_enrichment` flags
- `test_genie_space.py` — Databricks connectors with `enable_genie_space` flag

## requirements.txt (test dependencies)

**NEVER name this file `requirements-test.txt`.** The correct name is `requirements.txt`, always. Reviewers have flagged the `-test` suffix on every single PR where it appeared (#568, #572, #573). There is no exception to this rule.

```
pytest>=8.0
pytest-mock>=3.12
responses>=0.25
```

## conftest.py (canonical)

```python
"""Shared pytest fixtures."""
import json
import sys
from pathlib import Path

import pytest

sys.path.insert(0, str(Path(__file__).parent.parent))

from fivetran_connector_sdk import Logging as _sdk_logging  # noqa: E402
if _sdk_logging.LOG_LEVEL is None:
    _sdk_logging.LOG_LEVEL = _sdk_logging.Level.INFO


@pytest.fixture
def base_config():
    """Known-good configuration. Tests override fields as needed."""
    return {
        "api_key": "test_api_key_abc123",
        "base_url": "https://api.example.com/v1",
        "max_records_per_sync": "10",
        # ... add per-connector fields, all non-placeholder
    }


def make_record(record_id, updated_at, **fields):
    """Factory for canonical raw API record."""
    return {"id": record_id, "updated_at": updated_at, **fields}


@pytest.fixture
def record_batch():
    return [make_record(f"REC-{i:04d}", f"2026-04-{(i % 28) + 1:02d}T10:00:00Z") for i in range(10)]


@pytest.fixture
def captured_upserts(monkeypatch):
    """Patch op.upsert + op.checkpoint so update() can run outside fivetran debug.
    Yields the captured records for assertions."""
    import connector

    captured = {"upserts": [], "checkpoints": []}

    def fake_upsert(table, data):
        captured["upserts"].append({"table": table, "data": data})

    def fake_checkpoint(state):
        captured["checkpoints"].append(dict(state) if state else {})

    monkeypatch.setattr(connector.op, "upsert", fake_upsert)
    monkeypatch.setattr(connector.op, "checkpoint", fake_checkpoint)
    monkeypatch.setattr(connector.time, "sleep", lambda *_: None)
    return captured
```

## Test category templates

### unit/test_helpers.py

Cover every helper. Critical: `_is_placeholder` MUST handle `None` / `""` / non-string. `_parse_bool` MUST raise on invalid strings. `_optional_int` MUST fall back to default on placeholder.

```python
import connector

class TestIsPlaceholder:
    def test_none_is_placeholder(self):
        assert connector._is_placeholder(None) is True
    def test_non_string_is_not_placeholder(self):
        assert connector._is_placeholder(42) is False
        assert connector._is_placeholder(True) is False
    def test_angle_bracket_is_placeholder(self):
        assert connector._is_placeholder("<API_KEY>") is True
```

### unit/test_config_validation.py

One class per validation rule. Test rejection paths AND happy paths.

```python
class TestNumericValidation:
    def test_negative_rejected(self, base_config):
        base_config["max_records_per_sync"] = "-1"
        with pytest.raises(ValueError, match="positive integer"):
            connector.validate_configuration(base_config)
    def test_zero_rejected(self, base_config):
        base_config["max_records_per_sync"] = "0"
        with pytest.raises(ValueError, match="positive integer"):
            connector.validate_configuration(base_config)
    def test_placeholder_passes(self, base_config):
        base_config["max_records_per_sync"] = "<MAX_RECORDS_PER_SYNC>"
        connector.validate_configuration(base_config)  # should not raise
```

### integration/test_pagination_cursor_advancement.py

The hard regression. Repeated syncs against a window > cap must drain all records exactly once. Catches the off-by-N bug from PR #562.

```python
def test_drained_in_finite_runs_no_duplicates(base_config, record_batch_100, captured_upserts, monkeypatch):
    config = dict(base_config); config["max_records_per_sync"] = "30"
    monkeypatch.setattr(connector, "fetch_data_with_retry", _build_paginated_fetch(record_batch_100))
    state = {}
    for _ in range(10):
        connector.update(config, state)
        state = dict(captured_upserts["checkpoints"][-1])
    synced_ids = {u["data"]["id"] for u in captured_upserts["upserts"] if u["table"] == "items"}
    assert synced_ids == {f"REC-{i:04d}" for i in range(100)}, "Repeated syncs must cover all records exactly once"
```

### integration/test_error_paths.py

Mocked failure branches. For Databricks: `statement_id` guard. For Cortex: streaming close-in-finally + exception specificity.

```python
def test_close_called_when_iter_lines_raises(base_config, monkeypatch):
    resp = MagicMock(); resp.status_code = 200
    def boom():
        yield b"data: partial"
        raise ConnectionError("simulated reset")
    resp.iter_lines.return_value = boom()
    monkeypatch.setattr(connector.requests, "post", lambda *a, **kw: resp)
    with pytest.raises(ConnectionError):
        connector.call_cortex_agent(base_config, "test")
    assert resp.close.called, "Streaming response must be closed even on exception"

def test_unexpected_exception_not_swallowed(base_config, monkeypatch):
    monkeypatch.setattr(connector.requests, "post", lambda *a, **kw: (_ for _ in ()).throw(ValueError("bug")))
    with pytest.raises(ValueError, match="bug"):
        connector.call_cortex_agent(base_config, "test")
```

### integration/test_budget_enforcement.py

The critical assertion is a **global total** across ALL phases — discovery + enrichment/debate combined. A per-phase counter that resets to 0 is a bug: with `max_enrichments=5` and 2 phases each counting independently you get 10 total AI calls (PR #570 pattern).

```python
@pytest.mark.parametrize("max_enrichments", [1, 2, 3, 5])
def test_global_cap_across_all_phases(max_enrichments, base_config, record_batch, captured_upserts, monkeypatch):
    """Total AI calls across ALL phases must not exceed max_enrichments."""
    config = dict(base_config)
    config["max_enrichments"] = str(max_enrichments)
    config["enable_enrichment"] = "true"
    config["enable_discovery"] = "true"
    ai_calls = []
    monkeypatch.setattr(connector, "call_ai_query", lambda *a, **kw: ai_calls.append(1) or "result")
    monkeypatch.setattr(connector, "fetch_records", lambda *a, **kw: record_batch)
    connector.update(config, {})
    assert len(ai_calls) <= max_enrichments, (
        f"Total AI calls ({len(ai_calls)}) exceeded max_enrichments={max_enrichments}. "
        "Budget counter must be shared across ALL phases — not reset per-phase."
    )
```

### integration/test_schema_consistency.py

Parses README's `### TABLE_NAME` sections + every key in build_*_record() and ensures parity.

```python
README_PATH = Path(__file__).parent.parent.parent / "README.md"

def _extract_table_columns(table_name):
    text = README_PATH.read_text()
    section = re.search(rf"^### {re.escape(table_name)}\s*\n(.*?)(?=^###|\Z)", text, re.MULTILINE | re.DOTALL)
    if not section:
        return set()
    return set(re.findall(r"^\s*-\s+`([a-z_][a-z0-9_]*)`\s*\(", section.group(1), re.MULTILINE))


def test_record_columns_match_readme(minimal_record):
    code_columns = set(connector.build_record(minimal_record).keys())
    readme_columns = _extract_table_columns("ITEMS")
    assert not (code_columns - readme_columns), f"Code emits columns missing from README: {code_columns - readme_columns}"
    assert not (readme_columns - code_columns), f"README declares columns not in code: {readme_columns - code_columns}"
```

### integration/test_phase_flags.py (AI connectors with enable_discovery / enable_enrichment)

Each `enable_*` flag must hard-skip its phase — not merely reduce output. Patch the phase function itself and assert zero calls (PR #568/#570 pattern).

```python
import connector

class TestEnableDiscoveryFalse:
    def test_discovery_phase_not_called(self, base_config, monkeypatch):
        config = dict(base_config)
        config["enable_discovery"] = "false"
        calls = []
        monkeypatch.setattr(connector, "run_discovery_phase", lambda *a, **kw: calls.append(1))
        monkeypatch.setattr(connector, "fetch_records", lambda *a, **kw: [])
        connector.update(config, {})
        assert calls == [], "run_discovery_phase must not be called when enable_discovery=false"

class TestEnableEnrichmentFalse:
    def test_no_ai_calls_made(self, base_config, record_batch, monkeypatch):
        config = dict(base_config)
        config["enable_enrichment"] = "false"
        config["enable_discovery"] = "false"
        ai_calls = []
        monkeypatch.setattr(connector, "call_ai_query", lambda *a, **kw: ai_calls.append(1) or None)
        monkeypatch.setattr(connector, "fetch_records", lambda *a, **kw: record_batch)
        connector.update(config, {})
        assert ai_calls == [], "No AI calls must be made when enable_enrichment=false"
```

### integration/test_genie_space.py (Databricks connectors with enable_genie_space)

The Databricks Genie API expects `question` and `content` as **plain strings**, not single-element lists. Easy to introduce by writing `[value]` instead of `value` (PR #568/#572 pattern).

```python
from unittest.mock import MagicMock
import connector

class TestGenieSpaceCallFormat:
    def test_question_and_content_are_strings_not_lists(self, base_config, monkeypatch):
        config = dict(base_config)
        config["enable_genie_space"] = "true"
        genie_payloads = []

        def capture_post(url, headers=None, json=None, **kwargs):
            if json is not None:
                genie_payloads.append(json)
            resp = MagicMock()
            resp.status_code = 200
            resp.json.return_value = {"id": "space-123", "result": "ok"}
            return resp

        monkeypatch.setattr(connector.requests, "post", capture_post)
        connector.create_genie_space(config, "test question", "test content")

        assert genie_payloads, "create_genie_space made no HTTP POST calls"
        payload = genie_payloads[0]
        assert isinstance(payload.get("question"), str), (
            f"Genie 'question' must be str, got {type(payload.get('question')).__name__}. "
            "Pass the string directly — not wrapped in a list."
        )
        assert isinstance(payload.get("content"), str), (
            f"Genie 'content' must be str, got {type(payload.get('content')).__name__}. "
            "Pass the string directly — not wrapped in a list."
        )
```

## Running locally

```bash
cd <connector_dir>
python3 -m pytest tests/ -v --tb=short
```

The submission gate (`scripts/pre_submission_check.sh`) wraps this as stage 5/7.

## Test-first workflow for review feedback

When a reviewer flags a bug:
1. Write a failing test in the appropriate file that captures the bug
2. Run pytest — confirm it fails red
3. Fix the connector code
4. Run pytest — confirm green
5. Commit + reply to the reviewer thread citing the commit SHA

Test-first guarantees the bug class can't regress silently.
