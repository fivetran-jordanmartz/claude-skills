# PR Review Response Workflow

Load this when reviewers have left comments. The rule: **reply to each thread individually**, never with a single general "I fixed everything" comment. Reviewers track resolution per-thread.

## Workflow

```bash
# 1. Fetch all review comments (with thread parents)
gh api repos/fivetran/fivetran_connector_sdk/pulls/<PR>/comments \
  --jq '.[] | "ID: \(.id) | \(.user.login) | in_reply_to: \(.in_reply_to_id // "none") | \(.path):\(.original_line)\n  \(.body[0:150])\n"'

# 2. Reply to each thread with the commit SHA that fixed it
gh api repos/fivetran/fivetran_connector_sdk/pulls/<PR>/comments \
  -X POST -f body="Fixed in commit \`<SHA>\` — <one-sentence description>." \
  -F in_reply_to=<COMMENT_ID>

# 3. Final summary comment tagging ALL reviewers (incl. newly assigned)
gh pr comment <PR> --repo fivetran/fivetran_connector_sdk --body "$(cat <<'EOF'
@reviewer1 @reviewer2 — replied per-thread above. Summary:

**Commit `<SHA1>`:**
- Fix 1
- Fix 2

**`fivetran debug` results:** N records, SUCCEEDED.

Ready for re-review.
EOF
)"

# 4. Re-request review from each reviewer who had outstanding threads.
#    Without this step the PR does not appear in their review queue —
#    GitHub does not auto-re-add reviewers when new commits land.

# Single reviewer:
gh api -X POST repos/fivetran/fivetran_connector_sdk/pulls/<PR>/requested_reviewers \
  -f 'reviewers[]=<reviewer-github-username>'

# Multiple reviewers (one call):
gh api -X POST repos/fivetran/fivetran_connector_sdk/pulls/<PR>/requested_reviewers \
  -f 'reviewers[]=<reviewer1-github-username>' \
  -f 'reviewers[]=<reviewer2-github-username>'

# Equivalent UI path: PR page → right-side "Reviewers" panel → click the
# circular re-request arrow next to each reviewer name.

# Verify the request landed:
gh pr view <PR> --repo fivetran/fivetran_connector_sdk \
  --json reviewRequests --jq '.reviewRequests | map(.login) | join(", ")'
```

## Rules

- **Always reply in-thread.** Reviewers use thread-resolution UI to track progress; an out-of-band general comment leaves threads open.
- **Cite specific commit SHAs.** "Fixed in `8cfe3ff3`" is verifiable; "fixed it" is not.
- **Group related comments.** If one reviewer left 10 similar suggestions (e.g., table-heading capitalization), reply to the first thread and reference all 10 in one summary line.
- **Tag all reviewers in the summary.** Check `reviewRequests` — newly-assigned reviewers may not be in the comment list.
- **Address Copilot suggestions in-thread.** Copilot reviews fire automatically and human reviewers often endorse with "+1". Reply to the Copilot thread, not just the human's "+1".
- **Address explicit "Changes Requested" notes.** If a reviewer left a status note ("Please address copilot suggestion of refactoring comment"), the summary must explicitly mention that note's resolution.
- **Always re-request review after pushing fixes.** GitHub does not auto-re-add reviewers when new commits land; the PR sits silently in their absence. Verified empirically — 6 of 10 SDK example PRs stalled in 2026-04-30 → 2026-05-06 because this step was missed. The previous reviewer must explicitly be re-requested.

## Common scenarios

**Bug fix surfaced by harness, not the reviewer:** be explicit that the harness caught it and the fix extends what the reviewer originally asked for. Example PR #562 thread reply on a reviewer's `start_index` comment:
> "Update on this thread — followup work in commit `0420cf3a`. While retrofitting a pytest harness, the new `test_drained_in_finite_runs_no_duplicates` test surfaced an off-by-N bug in `fetch_cves` that the original `start_index` persistence fix didn't fully cover... [details + live debug evidence]."

**Multiple commits between reviews:** the summary comment lists each commit's scope so reviewers know what changed in each push, not just the current state.

**Live debug evidence:** include a markdown table summarizing the run + a `<details>` block with the full ANSI-stripped output. See submission skill Step 5 for format.
