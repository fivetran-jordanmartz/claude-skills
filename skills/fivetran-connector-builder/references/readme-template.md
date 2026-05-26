# README Template

The canonical README scaffold for connector contributions. The submission skill's gate verifies (a) all required sections present in order, (b) table headings UPPERCASE, (c) every `configuration.json` key documented here.

## Section order (REQUIRED)

```
# <Source Name> Connector Example
## Connector overview
## Requirements
## Getting started
## Features
## Configuration file
## Authentication
## Pagination
## Data handling
## Error handling
## Tables created
## Additional considerations
```

NO separate `## Accreditation` section (attribution goes as the first line of `## Additional considerations`).
NO separate `## Requirements file` section (the requirements.txt note goes inline under Configuration file when needed).

## Verbatim boilerplate sections (copy as-is)

### Requirements

```markdown
## Requirements

- [Supported Python versions](https://github.com/fivetran/fivetran_connector_sdk/blob/main/README.md#requirements)
- Operating system:
  - Windows: 10 or later (64-bit only)
  - macOS: 13 (Ventura) or later (Apple Silicon [arm64] or Intel [x86_64])
  - Linux: Distributions such as Ubuntu 20.04 or later, Debian 10 or later, or Amazon Linux 2 or later (arm64 or x86_64)
```

### Getting started

```markdown
## Getting started

Refer to the [Connector SDK Setup Guide](https://fivetran.com/docs/connectors/connector-sdk/setup-guide) to get started.
```

### Configuration file note (place at end of Configuration file section)

```markdown
Note: Ensure that the `configuration.json` file is not checked into version control to protect sensitive information.
```

### Requirements file note (only if connector has extra deps)

```markdown
Note: The `fivetran_connector_sdk` and `requests` packages are pre-installed in the Fivetran environment. To avoid dependency conflicts, do not declare them in your `requirements.txt`.
```

### Additional considerations

```markdown
## Additional considerations

This example was contributed by [<YOUR_NAME>](https://github.com/<YOUR_GITHUB_USERNAME>).

The examples provided are intended to help you effectively use Fivetran's Connector SDK. While we've tested the code, Fivetran cannot be held responsible for any unexpected or negative consequences that may arise from using these examples. For inquiries, please reach out to our Support team.
```

## Tables created — UPPERCASE H3 with column list

```markdown
## Tables created

### TABLE_NAME

The `TABLE_NAME` table consists of the following columns:
- `id` (STRING, primary key): Description of the primary key field
- `column_name` (TYPE): Description of the column

### ANOTHER_TABLE
...
```

Column types: `STRING`, `INTEGER`, `FLOAT`, `BOOLEAN`, `TIMESTAMP`. Lists/dicts serialize as JSON strings, so their type is `STRING`.

## Formatting rules (gate enforces)

- H1 is `# <Source Name> Connector Example` (Title Case OK only here)
- All other headings sentence case
- No bold (`**...**`) except for UI elements (tabs, menus, buttons, fields)
- No emojis anywhere
- Use hyphen (`-`) for bullets, never asterisk (`*`)
- No nested bullet lists; write descriptions inline
- File names in backticks: `configuration.json`, `connector.py`, `requirements.txt`
- Function references in backticks: `def function_name(args)`
- Notes format: `Note: note text`
- No duplicate content across sections

## Configuration file section template

```markdown
## Configuration file

Create a `configuration.json` file with the following parameters:

\```json
{
    "api_key": "<YOUR_API_KEY>",
    "base_url": "<API_BASE_URL>",
    "max_records_per_sync": "<MAX_RECORDS_PER_SYNC>",
    "enable_enrichment": "<TRUE_OR_FALSE>"
}
\```

- `api_key` is your authentication token from the API provider
- `base_url` is the API base URL (e.g., `https://api.example.com/v1`)
- `max_records_per_sync` caps records fetched per sync run; defaults to 100
- `enable_enrichment` toggles the AI enrichment phase; defaults to `false`

Note: Ensure that the `configuration.json` file is not checked into version control to protect sensitive information.
```

ALL values in configuration.json must be `<...>` placeholders — gate stage 6 fails on concrete values. Document the actual default in the parameter description, not in the JSON.

## Cross-section drift rules

- Every key in `configuration.json` must appear somewhere in README (gate stage 6).
- Every column listed in `### TABLE_NAME` sections must be a key returned by the corresponding `build_*_record()` function (test_schema_consistency.py).
- README claims about state/cursor behavior must match `update()` implementation (e.g., README says "advances to oldest fetched on cap"; code must do that).
- Default values mentioned in parameter descriptions must match `__DEFAULT_*` constants in connector.py.
