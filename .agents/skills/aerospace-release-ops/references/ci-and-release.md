# CI, releases, and the brew cask

The fork builds and publishes from GitHub Actions. Nothing about this pipeline works
locally, and nothing about it is fixable from `.github`. Read this before debugging "CI
did not run".

## Do not build locally

`./build-release.sh` needs the Swift toolchain and Xcode that ship on the
`xcode-27` runner. Upstream adopted the macOS 27.3 accessibility API in `fe2dc612`;
a local Xcode cannot produce a binary whose TCC/AX entitlements behave on macOS 27.
A locally built AeroSpace installs fine and then silently fails to observe windows.

Codesigning is **not** a blocker either way: CI passes `--codesign-identity -`
("sign to run locally") because `aerospace-codesign-certificate` does not exist on
runners. The cask strips quarantine in `postflight_steps`.

## Which repo, and which account

| thing | value |
| --- | --- |
| Repo that builds and publishes | `alexnguyennn/AeroSpace` (public fork) |
| Tap that consumes it | `alexnguyennn/tap`, `Casks/aerospace.rb` |
| Release asset the cask downloads | `.../releases/download/v<ver>/AeroSpace-v<ver>.zip` |
| Cask version format | `<upstream>-<short-sha>-alex`, e.g. `0.21.3-Beta-f036a5cb-alex` |

Two traps:

- **`gh` in this repo resolves to `nikitabobko/AeroSpace`**, because `gh` prefers the
  `upstream` remote over `origin`. Every `gh` call about the fork needs an explicit
  `-R alexnguyennn/AeroSpace` (or `gh api repos/alexnguyennn/AeroSpace/...`). This is
  how you end up "confirming" Actions is enabled by looking at upstream's Actions page.
  `rr/AeroSpace` is not a repo; `rr/` is only a branch prefix.
- **`GH_TOKEN` belongs to `alexnguyenatwork`, not `alexnguyennn`.** That token can read
  the public fork but gets `403 Resource not accessible by personal access token` on
  `GET /repos/.../actions/permissions`, on `POST .../actions/workflows/*/dispatches`,
  and on release creation. So: no manual `gh workflow run`, no `gh release create`,
  no reading Actions settings. Pushes work because they go over SSH.

## Triggers already cover the working branch

`on.push.branches` in `.github/workflows/build.yml` is `[main, rr/**]`, plus
`on.push.tags: [v*]`. Pushing the rebase branch or a `v<upstream>-<sha>-alex` tag
triggers a run with **no token at all** — the SSH push is the trigger. Do not add more
trigger config to "make CI run"; a repo-level Actions setting is above `.github`.

## Probe: did GitHub even look at my push?

Fastest signal, one call, no polling loop:

```bash
SHA=$(git rev-parse HEAD)
gh api "repos/alexnguyennn/AeroSpace/commits/$SHA/check-runs" -q '.check_runs | length'
gh api "repos/alexnguyennn/AeroSpace/actions/runs?head_sha=$SHA" -q '.total_count'
```

`0` and `0` a minute after a successful push means the repo is not running workflows.
It is not a YAML error (validate with
`python3 -c "import yaml;yaml.safe_load(open('.github/workflows/build.yml'))"`), not a
branch-pattern typo, and not a concurrency cancellation.

Fix, as a browser session logged in as `alexnguyennn`:
<https://github.com/alexnguyennn/AeroSpace/settings/actions> -> Workflow permissions ->
**Allow all actions and reusable workflows**. The repo sat with no runs of any kind
(including its own old `schedule` trigger) for ~4 weeks, which is what a disabled-Actions
fork looks like from the API.

## Reading a run

```bash
gh run list -R alexnguyennn/AeroSpace --branch rr/customise-<tag>-prep -L 5
gh api "repos/alexnguyennn/AeroSpace/actions/runs/<id>/jobs" \
  -q '.jobs[] | "\(.name) \(.conclusion)"'
```

Per-job conclusions matter: a run shows `cancelled` when one matrix leg is cancelled at
second 0 (a yanked `macos-14` runner) while every other leg succeeded. Read the jobs,
not the run badge.

## Release and cask

`create-release` runs only for `refs/tags/v*` and picks the first of
`xcode-27`, `macos-26`, `macos-15` that produced a zip, so the macOS 27 build wins
whenever the runner is green.

Then, in the tap (`~/bench/cfg/tap`):

1. Take the generated `aerospace.rb` from the release assets — `build-release.sh`
   already rewrites its `url` from the runner-local `file:///` path to the release
   download URL.
2. Bump `version` and `sha256` in `Casks/aerospace.rb`, push, `brew fetch --cask aerospace`.
3. `brew trust alexnguyennn/tap` if Homebrew stopped trusting the tap.
