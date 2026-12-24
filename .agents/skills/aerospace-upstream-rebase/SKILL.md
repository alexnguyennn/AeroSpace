---
name: aerospace-upstream-rebase
description: >-
  Rebase the rr/customise fork branch onto a new upstream AeroSpace release tag,
  resolve conflicts using known-patch awareness, tag a release, and push. Use for
  upstream sync, rebase on upstream, bump aerospace, update fork, sync upstream,
  merge upstream, pull upstream changes, new aerospace release.
---

<objective>
Rebase `rr/customise` onto a new upstream tag, preserve fork patches, tag, push, update brew.
</objective>

## When to Use

- New upstream AeroSpace release available
- User asks to sync, bump, or update the fork

## Not For

- Implementing new fork patches (do that first, then rebase)
- Upstream PRs or contributions

## Default Path

Treat as a `workflow` skill. Assume `upstream` remote is `nikitabobko/AeroSpace`, `origin`
is the fork. Ask user for target tag only if ambiguous.

## Execution

**Pre-flight** — verify clean worktree, fetch upstream with tags, identify target tag
(latest stable `v*`, skip `-Beta` unless user opts in), compare against current base via
`git merge-base main rr/customise`

**Reset main** — `git checkout main && git reset --hard upstream/<tag> && git push origin main --force-with-lease`

**Rebase** — `git checkout rr/customise && git rebase main`

**Resolve conflicts** — follow `references/known-patches.md` for patch-aware resolution;
cap at 3 attempts per file then escalate to user

**Verify** — `git diff main..rr/customise` shows expected patches, `git log --oneline main..rr/customise`
shows all fork commits. Do **not** verify by building locally; upstream tracks the newest macOS
accessibility API, which needs a newer Xcode than any local install. CI is the build
(`../aerospace-release-ops/references/ci-and-release.md`).

**Tag and push** — `git tag v<upstream-ver>-$(git rev-parse --short HEAD)-alex`,
push branch + tags with `--force-with-lease`. The push is the trigger; `on.push` already covers
`rr/**` and `v*` tags, so no token is needed to start a run.

**Check CI actually started** — one API call against the pushed sha, per
`../aerospace-release-ops/references/ci-and-release.md`.
Always pass `-R alexnguyennn/AeroSpace`; `gh` otherwise resolves the `upstream` remote (nikitabobko) and
you end up reading the wrong repo's Actions page.

**Update brew** — download the generated `aerospace.rb` from the release, update `Casks/aerospace.rb` in tap repo (`alexnguyennn/tap`) with
release URL + sha256, push tap, `brew fetch --cask aerospace`

## Companion Files

- `references/known-patches.md` — fork patch inventory and conflict resolution strategies
- `../aerospace-release-ops/references/ci-and-release.md` — runner/Xcode constraints, which repo and
  account actually build, why `gh` needs `-R`, how to prove a run started, release + cask publish steps
- `sync-with-upstream.org` (repo root) — human-readable sync steps, bundle ID config, build process notes

## Constraints

- **DO** use `--force-with-lease` for all force pushes
- **DO** build on the newest runner in the matrix, never locally
- **DO** regenerate `.github/workflows/actions.lock` in the same commit as any `uses:` change — a
  rebase is exactly when fork-only actions get reintroduced, and an unlisted `uses:` silently kills
  every trigger for the workflow
- **DO** pass `-R alexnguyennn/AeroSpace` to every `gh` call about the fork, and check
  `gh auth status` — the ambient token may not be the fork owner's
- **DO** stop and ask on non-trivial conflicts
- **DO** keep fork-specific code in **additive new files** where possible (new test files, new source files) to avoid merge conflicts with upstream modifications to existing files
- **DO NOT** skip conflict resolution or bypass hooks

## Success Criteria

- `rr/customise` rebased on target tag with all fork patches intact
- Tagged release pushed, and a run exists for the pushed sha (not merely "Actions is enabled")
- `build-release` green on the newest runner, release asset published
- Brew cask updated (or user informed to do so)

## Self-Improvement

When a rebase introduces a new conflict pattern, add it to `references/known-patches.md`
so the next run resolves it automatically.
