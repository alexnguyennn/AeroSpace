# CI, releases, and the brew cask

The fork builds and publishes from GitHub Actions. Nothing in this pipeline works locally,
and a class of failure in it is invisible from `.github`. Read this before debugging
"CI did not run".

## Never verify with a local build

Upstream tracks the newest macOS accessibility API, which needs the newest Xcode, which
only exists on the matching runner image (a `-beta`/preview image at the time of writing).
A locally built AeroSpace installs cleanly and then silently fails to observe windows, so
a green local build proves nothing about the artifact we ship.

Codesigning is not a reason to build locally either: CI passes `--codesign-identity -`
("sign to run locally") because `aerospace-codesign-certificate` does not exist on runners,
and the cask strips quarantine in `postflight_steps`.

Check the current matrix in `.github/workflows/build.yml` rather than trusting any list in
this file. `create-release` publishes the first artifact it finds in newest-runner-first
order, so the newest runner is the one that must be green.

## Which repo, and which identity

| thing | value |
| --- | --- |
| Repo that builds and publishes | `alexnguyennn/AeroSpace` (public fork) |
| Tap that consumes it | `alexnguyennn/tap`, `Casks/aerospace.rb` |
| Release asset the cask downloads | `.../releases/download/v<ver>/AeroSpace-v<version>.zip` |
| Cask version format | `<upstream>-<short-sha>-alex` |

Two standing traps:

- **`gh` here resolves to `nikitabobko/AeroSpace`**, because `gh` prefers the `upstream`
  remote over `origin`. Every `gh` call about the fork needs an explicit
  `-R alexnguyennn/AeroSpace`. This is how you "confirm" Actions is healthy by reading
  upstream's Actions page. `rr/AeroSpace` is not a repo — `rr/` is only a branch prefix.
- **The ambient `GH_TOKEN` may be a different GitHub account than the fork owner.** A
  work-account token can read the public fork but 403s on Actions settings, workflow
  dispatch, and release creation — which reads as "CI is broken" when it is only "wrong
  identity". `~/bench/dev/.envrc` loads a token for the fork owner; run
  `direnv exec . gh ...` from there. Confirm with `gh auth status` before concluding
  anything from a 403. Pushes are unaffected: they go over SSH.

## Triggers already cover the working branch

`on.push.branches` in `.github/workflows/build.yml` includes `main` and `rr/**`, and
`on.push.tags` includes `v*`. Pushing the rebase branch or a `v<upstream>-<sha>-alex` tag
triggers a run with **no token at all** — the SSH push is the trigger. Do not add trigger
config to "make CI run"; if a correct trigger produces nothing, the workflow is not being
parsed. See below.

## "I pushed and nothing happened"

Zero runs for a pushed sha is not a YAML typo, not a branch-pattern miss, and not a
concurrency cancellation. It means **GitHub refused to parse the workflow**, and GitHub
reports that refusal nowhere except in response to a dispatch attempt.

Work the ladder, cheapest first. Prefer plain `curl` with `--max-time` over `gh` if the
network is flaky; every step below is one request.

```bash
SHA=$(git rev-parse HEAD)
# 1. Did GitHub even evaluate the commit?
curl -s -H "Authorization: Bearer $GH_TOKEN" \
  "https://api.github.com/repos/alexnguyennn/AeroSpace/commits/$SHA/check-runs" \
  | python3 -c 'import sys,json;print(len(json.load(sys.stdin)["check_runs"]))'
# 2. Any run for the sha?
curl -s -H "Authorization: Bearer $GH_TOKEN" \
  "https://api.github.com/repos/alexnguyennn/AeroSpace/actions/runs?head_sha=$SHA" \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["total_count"])'
# 3. Ask GitHub why. This is the only call that surfaces parse errors.
curl -s -X POST -H "Authorization: Bearer $GH_TOKEN" -H "Accept: application/vnd.github+json" \
  -d '{"ref":"<branch>"}' \
  "https://api.github.com/repos/alexnguyennn/AeroSpace/actions/workflows/<workflow_id>/dispatches"
```

`<workflow_id>` comes from `GET /repos/alexnguyennn/AeroSpace/actions/workflows`.
A `204` means the file parses and a run starts immediately; a `422` carries the real reason.
A `403` means wrong identity, not broken CI — re-run under `direnv exec .`.

### The failure that bit hardest: the actions lockfile

If the repo contains `.github/workflows/actions.lock`, GitHub enforces it: **every `uses:`
in every workflow must appear in the lockfile**, or the workflow fails to parse and GitHub
silently drops every push, tag, schedule and dispatch event for it. No run, no check suite,
no banner, no e-mail — `actions/runs` just stays empty, which looks exactly like "Actions is
disabled".

The message only appears on the dispatch call:

```
HTTP 422: failed to parse workflow: Invalid dependency lockfile ".github/workflows/actions.lock":
workflow ".github/workflows/build.yml" references actions not present in the lockfile: ...
Run 'gh actions-lock' to regenerate the lockfile.
```

**Rule: any commit that adds or changes a `uses:` line must regenerate `actions.lock` in the
same commit.** Fork steps (`upload-artifact`, `download-artifact`, a release action) are the
usual offenders, because upstream's lockfile only knows upstream's actions.

`gh actions-lock` is a `gh` extension, not built in. If it is unavailable, the entries are
mechanical — for each `<owner>/<repo>@<tag>`:

```yaml
dependencies:
    '<owner>/<repo>@<tag>':
        ref: '<tag>'
        commit: 'sha1-<commit the tag resolves to>'
        owner_id: <owner user id>
        repo_id: <repo id>
```

Resolve them with two API calls per action: `GET /repos/{owner}/{repo}` for `id` and
`owner.id`, then `GET /repos/{owner}/{repo}/git/ref/tags/{tag}` for the commit (dereference
via `GET /git/tags/{sha}` if the object type is `tag`). List both the `workflows:` mapping
and the `dependencies:` block in sorted order.

## Reading a run

```bash
gh run list -R alexnguyennn/AeroSpace --branch rr/customise-<tag>-prep -L 5
gh run view <run_id> -R alexnguyennn/AeroSpace --json jobs -q '.jobs[] | "\(.name) \(.conclusion)"'
```

Read per-job conclusions, not the run badge: a run reports `cancelled` when one matrix leg
dies at second 0 (a yanked runner image) while every other leg succeeded.

## Release and cask

`create-release` runs only for `refs/tags/v*`.

Then, in the tap (`~/bench/cfg/tap`):

1. Take the generated `aerospace.rb` from the release assets — `build-release.sh` already
   rewrites its `url` from the runner-local `file:///` path to the release download URL.
2. Bump `version` and `sha256` in `Casks/aerospace.rb`, push, `brew fetch --cask aerospace`.
3. `brew trust alexnguyennn/tap` if Homebrew stopped trusting the tap.
