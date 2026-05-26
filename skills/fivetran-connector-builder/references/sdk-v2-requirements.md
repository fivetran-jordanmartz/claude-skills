# SDK v2+ Requirements

The 10 mandatory rules for any Fivetran Connector SDK v2.0.0+ connector. Each rule includes the canonical pattern. The submission skill's compliance checklist verifies these via grep; this file shows what to generate.

## 1. NO `yield` keyword

```python
# WRONG (SDK v1, deprecated):
yield op.upsert(table="foo", data=row)
yield op.checkpoint(state={...})

# CORRECT (SDK v2+):
op.upsert(table="foo", data=row)
op.checkpoint(state={...})
```

## 2. `validate_configuration()` exists before `schema()`

```python
def validate_configuration(configuration: dict):
    """Validate config; raise ValueError on missing/invalid required values."""
    required = ["api_key", "base_url"]
    for key in required:
        value = configuration.get(key)
        if not value or _is_placeholder(value):
            raise ValueError(f"Missing required configuration value: {key}")
    # Add numeric validation, ceiling enforcement, hostname format checks here.
```

Called as the FIRST line of `update()` after the `Example:` log statement.

## 3. First `update()` log: `log.warning("Example: <CATEGORY> : <NAME>")`

- CATEGORY matches the directory path (e.g., `all_things_ai/tutorials`, `connectors`, `examples/quickstart_examples`)
- NAME matches the target directory exactly. **Hyphens** in `all_things_ai/`; **underscores** in `connectors/`. Hyphenated example: `snowflake-cortex-hacker-news`. Underscored: `oura_ring`.

## 4. Comment block above EVERY `op.upsert(...)`

```python
# The 'upsert' operation is used to insert or update data in the destination table.
# The first argument is the name of the destination table.
# The second argument is a dictionary containing the record to be upserted.
op.upsert(table="table_name", data=flattened)
```

## 5. Comment block above EVERY `op.checkpoint(...)` — no exceptions

```python
# Save the progress by checkpointing the state. This is important for ensuring that the sync process can resume
# from the correct position in case of next sync or interruptions.
# You should checkpoint even if you are not using incremental sync, as it tells Fivetran it is safe to write to destination.
# For large datasets, checkpoint regularly (e.g., every N records) not only at the end.
# Learn more about how and where to checkpoint by reading our best practices documentation
# (https://fivetran.com/docs/connector-sdk/best-practices#optimizingperformancewhenhandlinglargedatasets).
op.checkpoint(state={...})
```

Applies to **all** code paths — early-return-when-no-data, mid-loop checkpoints, end-of-sync. PR #570 reviewers flagged a missing block on an empty-records branch.

## 6. `__main__` block

```python
connector = Connector(update=update, schema=schema)

if __name__ == "__main__":
    with open("configuration.json", "r") as f:
        configuration = json.load(f)
    connector.debug(configuration=configuration)  # NOT bare connector.debug()
```

## 7. Module docstring footer

End the module docstring with these two links verbatim:

```
See the Technical Reference documentation (https://fivetran.com/docs/connectors/connector-sdk/technical-reference)
and the Best Practices documentation (https://fivetran.com/docs/connectors/connector-sdk/best-practices) for details
```

## 8. Import comments

```python
# For reading configuration from a JSON file
import json
# For time-based operations and rate limiting
import time
# For making HTTP requests to external APIs
import requests
# Import required classes from fivetran_connector_sdk
from fivetran_connector_sdk import Connector
# For enabling Logs in your connector code
from fivetran_connector_sdk import Logging as log
# For supporting Data operations like upsert(), update(), delete() and checkpoint()
from fivetran_connector_sdk import Operations as op
```

## 9. NO `requests` in requirements.txt

The `requests` package is provided by the Fivetran runtime. Never declare it. If the connector has zero extra dependencies, do NOT create a `requirements.txt` at all (reviewers always remove empty ones, confirmed PR #537).

## 10. NO `Yields:` in any docstring

SDK v2+ removed `yield`. Replace with `Returns:` (when there's a return value) or `Raises:` (when documenting exceptions).

## SDK template docstrings (verbatim)

`schema()` and `update()` MUST use this exact docstring text — reviewers enforce it:

```python
def schema(configuration: dict):
    """
    Define the schema function which lets you configure the schema your connector delivers.
    See the technical reference documentation for more details on the schema function:
    https://fivetran.com/docs/connector-sdk/technical-reference/connector-sdk-code/connector-sdk-methods#schema
    Args:
        configuration: a dictionary that holds the configuration settings for the connector.
    """

def update(configuration: dict, state: dict):
    """
    Define the update function, which is a required function, and is called by Fivetran during each sync.
    See the technical reference documentation for more details on the update function
    https://fivetran.com/docs/connectors/connector-sdk/technical-reference#update
    Args:
        configuration: A dictionary containing connection details
        state: A dictionary containing state information from previous runs
        The state dictionary is empty for the first sync or for any full re-sync
    """
```

Other functions (helpers, sync_table, build_*_record) can have custom Args/Returns/Raises docstrings.
