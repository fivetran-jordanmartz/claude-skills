---
name: fivetran-connector-sdk-submission
description: Submit a Fivetran Connector SDK example to the official repository — credential scrubbing, SDK v2+ compliance, README template, gate script, live debug evidence, and per-thread review responses.
metadata:
  team: sales-engineering
---

# Fivetran Connector SDK Submission Workflow

Guide a user through submitting a connector example to `fivetran/fivetran_connector_sdk`. The skill encodes 29 compliance checks — checks 1–24 and 26–27, 29 are automated by `scripts/pre_submission_check.sh` (8 stages); checks 25 and 28 require manual code review. Also covers the README template contract and per-thread review-response workflow. Run step-by-step, asking the user to show output between stages.

## When to Use

Trigger on: "submit this connector", "open a PR for this connector", "fix CI on PR #N", "respond to reviewer feedback", "move connector to a different directory".

## Reference Files (load on demand)

| File | When to Load |
|------|-------------|
| `references/sdk-v2-compliance-checklist.md` | Step 1 — the 29 compliance checks + canonical fixes |
| `references/pre-submission-test-harness.md` | Step 5 — the 8-stage gate explained + the 5 mandatory pytest scenarios |
| `references/pr-review-response.md` | Step 9 — only when reviewers have left comments |

The full pytest scaffold (conftest.py, fixtures, file layout) lives in the **builder** skill at `<path-to-skills-repo>/skills/fivetran-connector-builder/references/test-harness-pattern.md`. Submission references it; builder owns it.

## Workflow

```
Step 0: Review previous PR feedback (REQUIRED)
        ↓
Step 1: SDK v2+ + README compliance (load sdk-v2-compliance-checklist.md)
        ↓
Step 2: Repo + branch setup
        ↓
Step 3: Credential scrub (BLOCKING gate)
        ↓
Step 4: Code quality (black + flake8)
        ↓
Step 5: Pre-submission gate (BLOCKING) — bash scripts/pre_submission_check.sh
        ↓
Step 6: Live fivetran debug (BLOCKING) — capture raw output for PR body
        ↓
Step 7: Directory placement + main README update
        ↓
Step 8: Push + create PR (no emojis in title/body/commits)
        ↓
Step 9: Reply per-thread → summary comment → re-request review (load pr-review-response.md)
```

---

## Step 0: Review Previous PR Feedback (REQUIRED)

Before starting any submission, fetch reviewer comments from the user's most recent merged PRs to avoid repeating flagged patterns:

```bash
gh pr list --repo fivetran/fivetran_connector_sdk --state merged --author <your-github-username> --limit 5 --json number,title
gh api repos/fivetran/fivetran_connector_sdk/pulls/<NUMBER>/comments --jq '.[] | .path + ": " + .body[0:200]'
```

Common patterns flagged repeatedly: empty `requirements.txt` files (delete — reviewers always ask), checkpoint without comment block on early-return paths, config values not using angle-bracket placeholders, table headings not UPPERCASE, attribution in wrong section.

## Step 1: SDK v2+ and README Compliance Check

Load `references/sdk-v2-compliance-checklist.md`. The gate script (Step 5) automates checks 1–24 and 26–27, 29 (8 stages). **Checks 25 and 28 require manual code review** — verify them by reading `upsert_assessment()` key order (check 25) and confirming `requests.Session()` is inside the `if is_enrichment:` block (check 28). For ad-hoc verification of any check, the reference's row gives the grep + canonical fix.

**README must include in order:** Connector overview → Requirements → Getting started → Features → Configuration file → Authentication → Pagination → Data handling → Error handling → Tables created → Additional considerations.

**README must NOT include:** separate `## Accreditation` section (attribution goes as first line of Additional considerations); separate `## Requirements file` section (the requirements.txt note goes inline under Configuration file).

The canonical README template lives in the builder skill at `references/readme-template.md`. The submission gate verifies:
- Required sections present (grep)
- Table headings UPPERCASE (regex)
- Every `configuration.json` key documented in README
- All values are angle-bracket placeholders

## Step 2: Repository Setup

```bash
# Fork + feature branch
gh repo fork fivetran/fivetran_connector_sdk --clone --remote
cd fivetran_connector_sdk
git checkout -b feature/<section>/<connector-name>
```

Branch convention: `feature/ai-tutorials/<databricks-fm-* | snowflake-cortex-code-*>-<source>-<vertical>-intelligence` for the AI tutorials section. Verify remotes: `origin → <your-username>/fivetran_connector_sdk`, `upstream → fivetran/fivetran_connector_sdk`.

## Step 3: Credential Scrub (BLOCKING gate)

```bash
# Scrub real credentials from configuration.json (replace with placeholders)
# Then scan for embedded tokens — ALL must return empty:
grep -rn "eyJ\|sk-\|AIza\|sales-eng\|Bearer [a-zA-Z0-9]\|dapi[a-f0-9]\{20,\}" . | grep -v "Bearer <\|Bearer {"
```

Do NOT create an empty `requirements.txt` — reviewers always remove it (confirmed PR #537). Only create one if the connector has dependencies beyond `requests`.

Remove `files/` directory (warehouse.db, state.json from debug runs), `.env`, `accounts.json`, `configuration_local.json`.

**This step blocks Step 4.** A grep hit aborts submission until resolved.

## Step 4: Code Quality

The pre-submission gate (Step 5) runs both. For ad-hoc fixes:

```bash
python3 -m pip install --upgrade --break-system-packages black  # match CI's unpinned latest
python3 -m black --line-length 99 connector.py tests/  # auto-fix
python3 -m flake8 connector.py tests/  # default settings; do NOT pass --max-line-length
```

Black moves `and`/`or` operators to line starts in multi-line expressions. This triggers W503 (line break before binary operator). Use `# noqa: W503` (NOT W504 — W504 is for pre-black format). Black requires exactly 2 blank lines between top-level blocks.

## Step 5: Pre-Submission Gate (BLOCKING)

```bash
cp <path-to-skills-repo>/skills/fivetran-connector-sdk-submission/scripts/pre_submission_check.sh \
   <connector_dir>/scripts/
chmod +x <connector_dir>/scripts/pre_submission_check.sh
cd <connector_dir>
bash scripts/pre_submission_check.sh
```

All 8 stages must be green: black version pin, flake8 from repo root, black --check, dead constants, PII scan, pytest, README/config drift, root README link integrity, Databricks/Genie/log-level checks (26, 27, 29). Load `references/pre-submission-test-harness.md` for what each stage checks + the 5 mandatory pytest scenarios.

The gate reproduces CI's exact invocation. A pass locally = a pass remotely. Three "gate diverges from CI" lessons baked in: (1) flake8 on `connector.py + tests/` not just `connector.py`; (2) flake8 from repo root with full paths so `tests/*:F401` per-file-ignores match the way CI sees them; (3) black upgraded to latest before checking to match CI's unpinned `pip install black`.

## Step 6: Live `fivetran debug` (BLOCKING — read canonical paths first)

You MUST include both raw `fivetran debug` runs in the PR body. The builder skill (v4.2+) saves these to canonical paths during the build phase, so the submission skill reads from those files **without re-running debug**. Only run debug if the canonical files are missing.

**Canonical paths** (reused across the build → submit lifecycle):

```
<your-staging-dir>/contributions/<connector_name>/
├── debug_output_initial_sync.txt    # required — run 1, fresh state
├── debug_output_resume_sync.txt     # required — run 2, validates cursor resume
└── deploy_output.txt                # optional — present if `fivetran deploy` was run
```

**Step-by-step:**

```bash
STAGING=<your-staging-dir>/contributions/<connector_name>

# 1. Check if the build phase already captured debug outputs
if [ -f "$STAGING/debug_output_initial_sync.txt" ] && [ -f "$STAGING/debug_output_resume_sync.txt" ]; then
    echo "Reusing debug outputs from build phase — no re-run needed."
else
    # 2. Missing — run them now (with tee + ANSI strip)
    cd "$STAGING"
    source <venv>/bin/activate
    fivetran debug --configuration configuration_local.json 2>&1 \
      | tee debug_output_initial_sync.txt
    fivetran debug --configuration configuration_local.json 2>&1 \
      | tee debug_output_resume_sync.txt
    sed -i '' $'s/\x1b\\[[0-9;]*m//g' debug_output_*.txt
fi

# 3. Verify both runs succeeded (final lines should contain SYNC SUCCEEDED)
grep "SYNC SUCCEEDED" "$STAGING/debug_output_initial_sync.txt" "$STAGING/debug_output_resume_sync.txt"
```

**`fivetran deploy` output** (optional but include if it exists): if `$STAGING/deploy_output.txt` is present, paste it as a third collapsible block in the PR body. This proves the connector deploys cleanly to the production fivetran environment, not just the local debug harness.

**Never copy `configuration_local.json` to the fork dir.** It contains real credentials. The fork dir's `configuration.json` is the placeholder version — leave it untouched.

**Required PR body section** (Claude must include this verbatim — its absence means the PR is incomplete):

```markdown
### `fivetran debug` results

**SDK Version:** X.Y.Z | **Sync:** SUCCEEDED | **Records:** N upserts (N tables)

| Table | Run 1 (initial) | Run 2 (resume) |
|-------|-----------------|----------------|
| ... | ... | ... |
| **Total** | **N** | **N** |

Run 2 validates cursor resume: no duplicates, state advances correctly.

<details>
<summary>Run 1 — raw <code>fivetran debug</code> output (initial sync)</summary>

```
[paste contents of debug_output_initial_sync.txt verbatim]
```

</details>

<details>
<summary>Run 2 — raw <code>fivetran debug</code> output (resume sync)</summary>

```
[paste contents of debug_output_resume_sync.txt verbatim]
```

</details>
```

**If `deploy_output.txt` exists**, append a third details block:

```markdown
<details>
<summary>Production deploy — raw <code>fivetran deploy</code> output</summary>

```
[paste contents of deploy_output.txt verbatim]
```

</details>
```

## Step 7: Directory Placement + Main README

| Directory | Use for |
|-----------|---------|
| `all_things_ai/tutorials/` | AI-powered connectors |
| `examples/quickstart_examples/` | Basic tutorials |
| `examples/common_patterns_for_connectors/` | Reusable patterns |
| `connectors/` | Production-ready connectors |

Update the **root** `README.md` to add the entry for THIS connector only. Never add links for sibling connectors that haven't merged yet (stage 7/8 of the gate catches this).

## Step 8: Push and Create PR

```bash
git push -u origin feature/<section>/<connector-name>
gh pr create --title "<short title>" --body "$(cat <<'EOF'
## Summary
- ...

## Test results
[paste from Step 6]

## Test plan
- [x] black + flake8 (CI)
- [x] pytest tests/ green
- [x] fivetran debug succeeded; cursor resume verified
EOF
)"
```

**No emojis in PR title, body, or commit messages.** No "Generated with [Claude Code]" decorators. Keep professional and factual.

## Step 9: Respond to Review Feedback

When reviewers leave comments, **load `references/pr-review-response.md`** and follow the workflow: reply per-thread with the commit SHA, post a summary tagging all reviewers, then **re-request review** from each reviewer whose threads were addressed. The re-request is required — GitHub does not auto-re-add reviewers when new commits land, so the PR silently disappears from their queue without it.

---

## Success Criteria

- All 29 compliance checks pass: gate script clean (covers checks 1–24, 26–27, 29) + manual checks 25 and 28 reviewed
- All 4 CI checks green (Check Code Quality, Check Updates for New Examples, license/cla, label)
- Live `fivetran debug` output included in PR body
- README + configuration.json + connector.py mutually consistent (schema-drift test green)
- All reviewer threads have individual replies with commit SHAs
- Re-request sent to every reviewer whose threads were addressed (verified via `gh pr view <PR> --json reviewRequests`)

## Common CI Failures

| Symptom | Fix |
|---------|-----|
| Black format failure | `python3 -m pip install --upgrade --break-system-packages black; python3 -m black --line-length 99 .` from repo root |
| flake8 W503 after black | add `# noqa: W503` (W503 is correct post-black) |
| flake8 F401 in test file | gate must run from repo root (per-file-ignores resolution); see `pre-submission-test-harness.md` Stage 1 |
| Missing `validate_configuration` | add function before `schema()` |
| Missing `Example:` log statement | first line of `update()`: `log.warning("Example: <CATEGORY> : <NAME>")` |
| `requests` in requirements.txt | delete the file entirely if no other deps |
| README check fails | verify all required sections + table headings UPPERCASE + no `## Accreditation` separately |
| PR sits with no reviewer activity after fixes pushed | Re-request review: `gh api -X POST repos/fivetran/fivetran_connector_sdk/pulls/<PR>/requested_reviewers -f 'reviewers[]=<username>'`. New commits do NOT auto-re-add reviewers. |

## Skill Chain

After CI is green:

```
Connector submitted to the official SDK repo!

1. Build another connector → fivetran-connector-builder skill
2. Submit another existing connector → re-run this workflow
3. Done for now → PR is open and ready for review
```

If the user picks 1, invoke the builder skill in the same conversation.

---
**Version:** 3.5.0 | **Last Updated:** May 2026 | **SDK Version:** 2.0.0+
**Changelog v3.5.0:** Added checks 27–29 to compliance checklist: (27) `log.warning` only for the required `Example:` identifier + errors — all other status messages use `log.info`; (28) Databricks session/header construction must be inside `if is_enrichment:` guard — unconditional creation causes `KeyError` in data-only mode; (29) Databricks headers use `configuration.get(key, '')` not bare `configuration.get(key)` which produces `Authorization: Bearer None`. All three flagged by code reviewers in TVMaze #578. Also added README rules item: Pagination section API parameter values must match what the code actually sends.
**Changelog v3.4.0:** Added checks 25–26 to compliance checklist (sdk-v2-compliance-checklist.md): (25) `upsert_assessment()` PK clobbering — flatten LLM dict first, then stamp stable identifiers last; (26) Genie Space API `question`/`content` must be strings not lists. Both patterns flagged by code reviewers in FAERS #571 and FHIR #573 reviews; absent from the skill is why they kept appearing in new connectors.
**Changelog v3.3.0:** Gate script updated: Stage 6 now blocks on `requirements-test.txt` existing (rename to `requirements.txt`); header documents re-run-after-any-edit requirement. Compliance checklist quick-fix table: added `requirements-test.txt` rename row + clarified empty-requirements rule (runtime deps only).
**Changelog v3.2.0:** Added Step 4 to the post-fix workflow: re-request review from each reviewer whose threads were addressed. GitHub does not auto-re-add reviewers when new commits land — the PR silently disappears from their queue. Surfaced 2026-05-06 when code reviewers identified 6 stalled PRs in fivetran/fivetran_connector_sdk that had been quietly waiting since the Phase C retrofit batch (2026-05-01) only because re-request was missed.
**Changelog v3.1.0:** Step 6 now reads from canonical debug-output paths (`<personal_staging_dir>/debug_output_initial_sync.txt`, `debug_output_resume_sync.txt`) saved by the builder skill v4.2+. Re-running debug is only required if those files are absent. Added `deploy_output.txt` as an optional third collapsible block in the PR body. PR body required section is now mandatory: its absence means the PR is incomplete (matches builder v4.1's gate-output contract). Closes the "I have to remind Claude to include raw debug output" friction surfaced 2026-04-30.
**Changelog v3.0.0:** Major rebuild. Compressed from 735 → ~250 lines + 3 conditional-load reference files (compliance-checklist, pre-submission-test-harness, pr-review-response). Promoted `scripts/pre_submission_check.sh` to a canonical executable (was inline bash). Baked in 3 "gate must reproduce CI exactly" lessons from PR #570 + PR #562: full-dir flake8 scope, repo-root flake8 invocation, black version pinning. Added 5 mandatory pytest scenarios as the BLOCKING test contract. Step 9 (PR review response) extracted to load-on-demand reference.
