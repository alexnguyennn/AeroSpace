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

**Auth gate** — Run `gh auth status` before any `gh` command. The active `GH_TOKEN` may belong to a
**different** account than the fork owner (`alexnguyennn`), in which case reads of the public fork work
but dispatch, release creation, and Actions settings all return 403. Pushes still work (SSH). Do not
conclude from a 403 that CI is broken — see `references/ci-and-release.md`. Also always pass
`-R alexnguyennn/AeroSpace`: `gh` prefers the `upstream` remote here and silently targets nikitabobko.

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

- Release builds pass all matrix jobs (macos-15, macos-26, xcode-27), with `xcode-27` green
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

- **DO** build on the `xcode-27` runner. Never verify with a local build: the macOS 27 accessibility
  API needs that Xcode, and a locally built binary installs cleanly then fails to observe windows.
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

[2026-12-24] branch build probe — fork `alexnguyennn/AeroSpace` ran zero workflows for ~4 weeks
(including its own old `schedule`), and a push to `rr/**` with a valid `on.push` filter produced
`check-runs: 0` — that is repo-level Actions being off, which no `.github` edit can fix. Upstream's
Actions page looks healthy and is the wrong repo. See `references/ci-and-release.md`.
