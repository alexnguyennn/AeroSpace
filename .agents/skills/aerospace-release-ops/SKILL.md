---
name: aerospace-release-ops
description: >-
  AeroSpace fork release lifecycle: tag releases, monitor CI via gh, fan out
  failure fixes to subtasks, update brew cask at alexnguyennn/tap, download
  and locally install release or branch build artifacts with backup.
  Triggers: release, cut release, tag build, watch build, monitor CI,
  brew tap update, install aerospace, deploy build, ship it, download build,
  local install, branch build, verify build, artifact URL.
---

# Skill: aerospace-release-ops

## Purpose

End-to-end release ops for `alexnguyennn/AeroSpace` fork.

## When to Use

- Cutting a release from `rr/customise` or `rr/customise-update`
- Watching a CI build (branch or tag) to green
- Fixing a broken CI build
- Updating `alexnguyennn/tap` brew cask after release
- Downloading and installing artifacts locally
- Verifying a branch build before tagging

**Not for**: upstream syncs (use `aerospace-upstream-rebase`), unrelated code changes.

## Default Path

- Confirm intent via question tool
- For releases: verify green branch build → tag → push → monitor → brew tap
- For local install: download artifact → confirm backup plan → execute swap
- For failures: fan out subtask to diagnose/fix → re-monitor

## Execution

**Auth gate** — Run `gh auth status` before any `gh` command. The ambient `GH_TOKEN` may belong to a
different account than the fork owner, in which case reads of the public fork succeed but dispatch,
release creation, and Actions settings all return 403. That is a wrong-identity signal, not a CI
failure; `~/bench/dev/.envrc` supplies the fork owner's token, so re-run as `direnv exec . gh ...`.
Pushes are unaffected (SSH). Also always pass `-R alexnguyennn/AeroSpace` — `gh` prefers the
`upstream` remote here and silently targets nikitabobko.

**Confirm** — Question tool: full release pipeline | branch build + watch |
brew tap update only | local install only.

**Tag and release** — `references/release-workflow.md`

**Fix failures** — Fetch logs with `gh run view <id> --repo alexnguyennn/AeroSpace --log-failed`,
diagnose, apply minimal fix, push, re-monitor. Fan out to subtask for code fixes.

**Update brew** — `references/brew-tap-update.md` (tap: `alexnguyennn/tap`)

**Local install** — `references/local-install.md` (accepts tag, run ID, or direct URL).
Always confirm before executing.

**Branch build** — Push branch, watch, retrieve artifact URL from `gh run view`. `on.push.branches`
already includes `rr/**`, so a push is the trigger; no token needed to start a run.

## Success Criteria

- Release builds pass all matrix jobs, with the newest runner in the matrix green
- GitHub release has `.zip` and `aerospace.rb` assets
- Brew tap `Casks/aerospace.rb` updated and pushed to `alexnguyennn/tap`
- Local install: apps replaced, `.bk` backup exists
- User informed with URLs and paths

## Companion Files

- `references/release-workflow.md` — tagging, CI monitoring, verification
- `references/ci-and-release.md` — runner/Xcode constraints, repo + account traps, proving a run started
- `references/brew-tap-update.md` — cask update for `alexnguyennn/tap`
- `references/local-install.md` — download, backup, install

## Constraints

- **DO** build on the newest runner in the matrix, never locally: the current macOS accessibility
  API needs a newer Xcode than any local install, and a locally built binary installs cleanly then
  fails to observe windows.
- **DO** regenerate `.github/workflows/actions.lock` in the same commit as any `uses:` change. A
  `uses:` line missing from the lockfile makes GitHub refuse to parse the workflow, which silently
  drops every event with no run, no check suite, and no error.
- **DO** prove a run exists for the pushed sha (`actions/runs?head_sha=`); "Actions is enabled" and
  "CI ran" are different claims.
- **DO** confirm destructive ops (app replace, tag overwrite) with user
- **DO** verify builds green before next phase
- **DO** use `--force-with-lease` for branch pushes after rebase
- **DO NOT** force-push `main` or upstream branches
- **DO NOT** skip CI verification before tagging
- **DO NOT** replace local binaries without `.bk` backups

## Output Format

```
Release: v{version}
CI: {run_url} — {status}
Brew: alexnguyennn/tap@{commit_sha}
Install: /Applications/AeroSpace.app (backup: .bk)
```

## Self-Improvement

After each release, note failure modes, CI matrix changes, or artifact structure shifts:

```
[YYYY-MM-DD] operation — discovery — context
```

[2026-12-24] branch build — a fork workflow with a `uses:` action missing from
`.github/workflows/actions.lock` produces zero runs and zero diagnostics; the reason is only
returned by a workflow-dispatch attempt. Earlier notes about the `rr/**` push filter were aimed at a
different failure and left this one undocumented. See `references/ci-and-release.md`.

[2026-12-25] probe build — GitHub's `Due to capacity constraints` notice is not a diagnosis. An
`ubuntu-latest` canary with no `uses:` ran green in seconds while every macOS leg went unacquired.
First read as an account-level block; the real cause was the open platform bug actions/runner-images
#15291 (arm64 machines assigned but never online), amplified because the matrix asked for 6 macOS
legs against a 5-concurrent macOS ceiling. Correct fix is re-running zero-step jobs, not billing.

[2026-12-30] release v0.22.2-Beta-51250106-alex — re-running a run deletes the prior attempt's
artifacts and logs, so a downstream publisher job cannot survive a starved matrix; publish from the
building leg. `workflow_run` needs the file on the default branch, and a tag's own workflow file is
frozen. Proven recipe in `references/ci-and-release.md`.

[2026-12-30] xcode-27 babysit — a REST logs 404 is a client artifact (auth leaks onto the blob
redirect); `gh run view --job <id> --log-failed` is the only reliable way to read a failure, and the
annotation is just "exit code 1". Two wrong turns came from trusting that 404. Also: an
`install-dep.sh` checksum mismatch is a truncated download, not a broken build — re-hash the URL
locally before concluding anything. 10 attempts on xcode-27 bought 1 placement.

[2027-01-01] Two committed lessons retracted: `xcode-27` is NOT scarce (upstream queues 2-4 s for it
while our repo never acquires — repo-local pathology, not actions/runner-images#15291), and neither
"reruns are the cause" nor "dispatch is the fix" survives contact with the data. Chase placement with
fresh dispatches + backoff (`~/bin/aerodispatch.py`), publish-gate survives `--ref <tag>`, cancel the
fallback leg to reserve publishing for the toolchain you want, and never read `started_at` as
acquisition — it is set while still `queued`.
