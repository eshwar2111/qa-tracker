---
name: qa-tracker
description: Work the bug-fix and feature-idea loop of the qa-tracker CLI. Use when the user says "pick up the bugs" or "pick up my new ideas", or asks you to fix failing manual-QA test cases, record a fix for retesting, or build ideas they logged in the qa-tracker UI.
---

# qa-tracker: bug-fix and idea loop

qa-tracker is a local tool where a human runs manual test cases in a web UI and an AI agent (you) fixes the failures through the `qa` CLI. Both share one SQLite database. Source and install instructions: https://github.com/eshwar2111/qa-tracker

## Setup

You need the `qa` binary (`qa.exe` on Windows). Build it with `go build -ldflags="-s -w" -o qa ./cmd/qa` from the repo. Use it from the directory that holds its database (`qa.db` sits next to the binary), or run it by absolute path. Run `qa --help` if a command below differs in your version. Never edit the database directly.

## "Pick up the bugs"

1. Run `qa bugs`. Each bug includes steps, expected result, the user's `remarks`, `severity`, `build`, `comments`, attachment absolute paths (Read the images and logs), `reopen_count` and `last_fix`. If `reopen_count > 0` the previous fix failed: read `last_fix` first.
2. Run `qa claim <id>` before starting, so the UI shows the bug as in fix.
3. Fix it in the project's repo (`repo_path` in the output). Test and commit there.
4. Run `qa fixed <id> --note "<what changed + exactly what to retest>" --commit <sha> --files a.go,b.go`. The user reads the note while retesting, so be concrete.
5. If you cannot fix it, or the test case itself is wrong, run `qa comment <id> "..."` instead of `fixed`. To correct a wrong test case, edit the suite JSON (`suites/<project>.json`) and run `qa import <file>`.

## "Pick up my new ideas"

1. Run `qa ideas`. It lists new and in-progress ideas with `text`, `remarks` (why the user sent a built idea back; address these first), `comments`, attachment paths (Read them) and `last_note`.
2. Run `qa idea pick <id> --note "<short plan>"`. If an idea is ambiguous, ask with `qa idea comment <id> "question"` and also ask in chat. Do not guess.
3. Build it in the repo (`repo_path`), with tests, and commit.
4. Add manual test cases for the new behaviour to the suite JSON and run `qa import <file>`, so the feature enters the test-fix loop.
5. Run `qa idea done <id> --note "<what was built + exactly how to try it>" --commit <sha> --files ... --cases <new case keys>`. The user then accepts it or sends it back with remarks.
6. If you won't build it (conflicts with the design, not feasible), run `qa idea decline <id> --note "<why + alternative>"`.

Idea statuses: `new -> in_progress -> done -> accepted`, plus `declined`. Done, declined or accepted ideas can be reopened, which returns them to `new` and raises `reopen_count`.

## Editing test cases

Suites are JSON files. Case keys are stable identities: do not rename a key unless you mean a new case. Changing steps, expected result or preconditions resets the case to untested and keeps the old version. Apply changes with `qa import <file>`.
