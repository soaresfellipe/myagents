---
name: multi-model-code-review
description: Dispatch a three-seat code-review council on a PR diff. Seats review the whole diff independently and return JSON only. One clerk merges and posts inline comments, or exactly LGFM when all three seats are clean. Never approves or requests changes.
---

# Multi-Model Code Review — Three-Seat Council

Three seats review the same diff. They do not see each other. There is no round where one seat critiques another. One clerk merges what they returned and posts once. The clerk does not vote and does not add a finding no seat returned.

Security review stays a separate skill, in parallel. Do not put it on a code-review seat.

## Harness dispatch

Read the seat and clerk models from the owner's `AGENTS.md`. The three seats must be different model families. Do not write a model name into a seat prompt.

- **OpenCode**: the session calls `dev-code-review` once (`subagent` / `Task`). That agent spawns `dev-code-review-alpha`, `dev-code-review-beta`, and `dev-code-review-gamma` in a single response. Seats do not spawn further subagents and do not post. The clerk posts.
- **Paseo / Orca / T3 Code / CLI**: dispatch the three read-only seat profiles in parallel on the same input, then run the clerk pass. Same names if the harness has them. Otherwise use the three seat profiles recorded in `AGENTS.md`.

Input to every seat: the repository, the PR number, and the base..head range. Do not paste the author or Worker conclusion as fact. If a summary is unavoidable, label it exactly `claims to verify` and tell the seat not to open it until its own findings are written.

Each seat returns only a JSON array of findings, or `[]` when clean. Text that is not a JSON array, an aborted session, or silence after the retry is a failed seat. A failed seat is not `[]`.

`running` is not a result. Wait until the seat is idle. If output has not grown for 20 minutes and the shell is still open, abort that seat and dispatch it once more, with the same agent. Do not wait for hours.

## What each seat does

1. **Blind pass, then claims.** Compute the diff (`git diff $(git merge-base <base> <head>)..<head>` or `gh pr diff`). Inspect every changed file and record findings before opening the PR body, a linked ticket, or any caller summary. Only then read that text as claims. A claim that a finding was fixed is not evidence. Do not drop a blind finding because a claim says it is resolved.
2. **Cache on rollback.** If the diff has a transaction (`BEGIN` / `COMMIT` / `ROLLBACK`, a `wpdb` transaction, or the equivalent) and a rollback path that does not invalidate the object cache (`wp_cache_delete`, `clean_post_cache`, or the project's equivalent), flag it. A database rollback does not roll back Redis, Memcached, or the WordPress object cache. The next request can serve `metadata_exists` / `get_post_meta` / `get_option` from before the rollback. Report only when that path is in the diff.
3. **High-confidence defects only.** Null and unchecked lookups, resource leaks, wrong variable or shadowing, AND/OR inversions, off-by-one, contract mismatches, concurrency and async pitfalls, missing error handling on critical I/O, auth, persistence, or migrations, and dead code left by an incomplete refactor. Skip speculative nits and style that no repo convention or sibling file supports.
4. **Severity, applied by the seat before it returns JSON.**
   - `[P0]`: definite crash, data corruption, or exploit with a verified trigger.
   - `[P1]`: verified logic bug or broken contract.
   - `[P2]`: reject unless the trigger is real and checked. No defensive edge-case nits.
   - `[P3]`: minor confirmed issue, only when actionable.
5. **One issue once.** Same root cause, one finding, sharpest anchor.

A finding object:

```json
{
  "path": "src/index.ts",
  "body": "[P1] Title\n\nOne paragraph.",
  "line": 42,
  "startLine": null,
  "side": "RIGHT"
}
```

Write the prose in the owner's language. Priority tags, paths, and code stay as written in the diff.

## What the clerk does

Do not read the PR body to invent a finding. Do not drop a finding because only one seat reported it.

1. Union the arrays.
2. Same root cause in the same file: keep one. Prefer `P0` over `P1` over `P2` over `P3`. At the same priority, keep the clearer anchor.
3. Check the anchor on `gh pr diff <pr> --patch`. It must land on a changed line. `RIGHT` for an addition or head context. `LEFT` only for a deletion that cannot sit on `RIGHT`, and then with no suggestion block.
4. Bad anchor: move it to the nearest changed line that shows the bug, or drop it. Do not promote an unanchored finding into a top-level comment. Mark a dropped one in the summary as `not inline-anchorable`.
5. Drop a finding that repeats a comment already on the PR.

## Posting to the PR

One post per `headRefOid`. If a review from this clerk already covers that commit, update it or skip.

1. Post inline comments through the PR Reviews API (`comments[]` with `path`, `line`, `side`, `start_line`, `start_side`, `body`) and `event: "COMMENT"`. The review body is the short summary. Do not use a single top-level comment to hide an actionable finding.
2. If the API rejects a line, fix the anchor and retry once.
3. **`LGFM`** only when all three seats returned an array and all three arrays are empty. One comment, the text `LGFM`, no summary and no padding.
4. One seat failed and the others returned findings: post those findings and name the failed seat in the summary.
5. One seat failed and the others are empty: do not post `LGFM`. Do not post a review. Say which seat failed.
6. All three seats failed: do not post. Say the council did not run.
7. Never `APPROVE` or `REQUEST_CHANGES`.
8. If the PR cannot be posted (unknown PR, permissions, branch protection, closed PR, network), return the findings and say the post did not happen and why.
