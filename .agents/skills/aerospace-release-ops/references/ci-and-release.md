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

Two different silent failures, and they look identical from `actions/runs`.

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

### Case B: the run exists but every leg is `cancelled`

If `steps_ran` is false for all legs, there is no log blob (`BlobNotFound` on the job
logs endpoint), and completion times are staggered minutes apart, then **no runner was
ever assigned** — the build never started, so nothing is proven about the code. The reason
lives only in check-run annotations (`job.id` *is* the `check_run_id`):

```
[failure] The job was not acquired by Runner of type hosted even after multiple attempts
[notice]  Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times
```

This is a **known open platform bug**, actions/runner-images#15291 (filed 2026-11-10, still open):
macOS arm64 machines are assigned but never come online, so the job is re-queued and cancelled at a
hard ~15-minute acquisition cutoff. GitHub staff confirmed in-thread that `timeout-minutes` neither
causes it nor extends it, that it is not image-related, and that **Intel macOS jobs in the same runs
are unaffected**. Public forks and Free-plan accounts are hit disproportionately, which is why the
same matrix can be green upstream and red on the fork on the same night.

Do not conclude "billing" from a streak of cancellations. A canary showing ubuntu `success` while
macOS legs go unplaced proves the repo's Actions is healthy, but it does *not* prove an account-level
block - intermittency plus fork amplification explains the same shape, and reporters who verified
their allowance was unexhausted still could not place jobs. The same streak can also mean the matrix
is over-subscribed: **macOS concurrency is capped at 5 jobs at once on Free, Pro and Team**
(<https://docs.github.com/en/actions/reference/limits>), so a 6-leg macOS matrix structurally
guarantees the 6th leg waits past the acquisition window while failed legs hold slots.

Workarounds that have actually worked, in order of value:

1. **Re-run only jobs that never started.** No native job retry exists, so let an ubuntu
   `workflow_run` job do it, guarded so real test failures stay fatal:
   `if: conclusion != 'success' && run_attempt < 5` then
   `gh api .../jobs --jq '[.jobs[] | select(.conclusion=="cancelled" and (.steps|length)==0)] | length'`
   and `gh run rerun "$RUN_ID" --failed` when non-zero. Reports range from "attempt 4 placed" to
   "took 7 attempts"; the guard caps the churn.
2. **Ask for fewer macOS machines on branches.** Keep the wide matrix for tags; run a 1-2 leg probe
   with a `concurrency` group on branch pushes. `build.yml` defines no `concurrency` (upstream needs
   it free for the `queue.yml` merge train), so successive pushes stack six more legs each.
3. **`*-intel` labels** (`macos-15-intel`, `macos-26-intel`) place more reliably. They cannot produce
   the arm64 binary you ship, but they give a fast compile/test signal for a rebase while arm64 is
   flaky - staff note the Intel pool is "hit less often", not immune.

What does *not* help: swapping `macos-15` for `macos-26` (a Dec-28 report alternated labels and both
failed before attempt 14 passed), raising `timeout-minutes`, or trusting the `capacity constraints`
notice as a diagnosis. Keep the ubuntu canary - it is still the cheapest way to separate "our build
is broken" from "we never got a machine", and it costs one 5-second job.

Also: a run's *badge* can read `failure` while every leg reads `cancelled` and
`Create GitHub Release` reads `skipped`. Always read legs, never the badge.

### Getting a trustworthy answer fast

Do not paste nested `curl`/`python3` inside `direnv exec . bash -c "..."` — `$GH_TOKEN`
expands in the *outer* shell, so the call silently uses the wrong account and a 403 sends
you diagnosing a problem that does not exist. Either keep the expansion inside single
quotes, or put the logic in a script file and run `direnv exec . python3 script.py` so the
token comes from the loaded environment. Bound every request (`--max-time` / `timeout=`);
plain HTTPS here answers in under a second, so a slow command is the command, not GitHub.
Prefer `curl`/`urllib` over `gh`, which retries quietly instead of failing fast.

### Case A: the workflow file itself is rejected — the actions lockfile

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


## Publishing a fork release while #15291 is open

The recipe that actually landed `v0.22.2-Beta-51250106-alex`, after three starved attempts:

1. **Serialise the matrix** (`max-parallel: 1`). Concurrent legs mostly hold slots that a starved
   machine will never release.
2. **Publish from the leg that built the zip**, not a downstream job. **Re-running a run deletes the
   previous attempt's artifacts** — confirmed on this fork: `build-release (xcode-27)` went
   green with 16/16 steps, yet the repo had 0 artifacts. (An earlier draft of this note also
   blamed a 404 log blob; that 404 was a client bug — see "Reading job logs" below. The
   artifacts conclusion stands because it came from the artifacts API, not the logs.)
   Under starvation the release leg and the publisher job routinely land in *different* attempts, so the
   publisher ends up with a green build and nothing to upload. Guard the publish with "does the
   release already carry this asset" so a later fallback leg cannot clobber the shipping toolchain's
   artifact.
3. **Auto-retry pure starvation**, judged **only on macOS-labelled legs**. A ubuntu publisher that runs
   and reports "nothing to publish" is a *consequence* of starvation; counting it makes every starved
   run look like a mixed real failure and disables the retry permanently.
4. **Never cancel an in-flight run.** The first success this fork saw was attempt 5 of a run somebody
   left alone.

Two structural gotchas found the hard way:

- `workflow_run` only fires for a workflow file present on the **default branch**. A retry workflow
  committed only to a feature branch silently never runs — no error, no run, nothing.
- A tag's `build.yml` is **frozen at the tag**. Fixing CI on a branch does not change a tag already
  building; only `main`'s retry workflow applies to it. Re-tag to pick up publisher changes.

Expect the fallback toolchain to win. This release was built by `macos-26` because `xcode-27` never
placed a machine; that is acceptable because upstream's macOS 27.3 AX adoption (`fe2dc612`) still
compiles and passes `validate-release-binaries.sh` on the older SDK. Verify the artifact rather than
the label: `shasum -a 256` against the cask, `lipo -info` for universal, and `strings | grep <sha>`
because `check-contains-hash` embeds the build commit in the binary.

## Reading job logs: use `gh`, not the REST logs endpoint

`GET /actions/runs/{run_id}/jobs/{job_id}/logs` answers **404** to a plain `urllib` client that
replays the `Authorization` header onto the redirected blob host — object storage rejects the stray
auth and reports the blob as missing. Confirmed by testing a *green upstream* job, which also 404s:

```
upstream job build-debug (macos-26) log fetch: HTTP Error 404: Not Found
```

So a 404 there means **nothing about the job**. Use the CLI, which handles the redirect correctly:

```bash
gh run view --repo <owner>/<repo> --job <job_id> --log-failed
```

Believe this over the check-run annotation, which for a step failure is only
`Process completed with exit code 1` — no detail at all.

## A checksum mismatch in `install-dep.sh` is a flaky download, not a broken build

`test.sh` pulls pinned tools through `script/install-dep.sh`, which verifies the archive with
`shasum -a 256` and `diff`s against the pin. A failure there looks exactly like a real failure in the
job metadata (steps ran, exit 1) but is usually a truncated transfer: observed as a **107-byte**
response to a 48.9 MB asset, `swiftformat.artifactbundle.zip`, hashing `839488eb…` against the pinned
`f1facdc9…`. Reproduce locally before believing it — `curl -sL` the same URL and hash it; if the pin
matches from your machine and equals upstream's pin (diff `script/install-dep.sh` against
`fe2dc612`), the runner simply got bad bytes and **retrying is the correct answer**.

Classify failures by grepping the `gh --log-failed` output for transfer markers
(`dist/zip.zip`, `curl: (`, `Transfer closed`, `Failed to connect`, `Could not resolve host`,
`Connection reset`, `429`, `early EOF`) before concluding that a retry cannot help.

## Placement odds, measured, so you can budget attempts

Ten attempts on `xcode-27` in one sitting produced **one** placement (attempt 7). `macos-26` placed on
attempt 3 of the same run. Budget 8-12 attempts per arm64 leg, serialise so each attempt is cheap, and
prefer whatever pool answers: verify the artifact (sha256, `lipo -info`, embedded commit) instead of
insisting on a label.

## Correction: this is not platform-wide starvation, and `xcode-27` is not scarce

Measured on the same clock, same label, both repos public:

```
UPSTREAM xcode-27 queue times:  2s, 3s, 3s, 4s, 3s, 240s   (all success)
OURS     xcode-27 queue times:  never acquired (x20+), one acquisition in ~30 requests
```

So the `xcode-27` pool is healthy and the label is valid for a fork; what is broken is
*runner allocation for this repo's macOS jobs*, which intermittently never hands out a machine.
Do not spend hours on the platform-wide-starvation story (actions/runner-images#15291) that earlier
drafts of this note repeated: it explains nothing about a fork that never places while the origin
places in 3 seconds. Treat it as an account/repo-local queue pathology.

What the data does *not* support either: "reruns are the problem" and "workflow_dispatch is the
fix". Both were asserted and both were falsified within the hour — a dispatch run placed in 3s once
and then dispatch-on-tag runs queued 20 minutes with no runner. Placement is intermittent; there is
no trigger that guarantees it.

The strategy that follows from intermittency is **many independent fresh shots with backoff**, not
retrying one run: `~/bin/aerodispatch.py <tag> --max-tries 20`, which dispatches a fresh run on the
tag ref, never reruns, and re-dispatches when an attempt starves out.

## `workflow_dispatch` on a tag ref keeps the tag's publish gate

```bash
gh workflow run build.yml --repo <fork> --ref v0.22.2-Beta-<sha>-alex3
```

The publish gate is `startsWith(github.ref, 'refs/tags/v')`, and a dispatch carrying a tag ref
satisfies it, so a dispatch run can publish a release exactly like a tag push. Useful because the
dispatch path occasionally gets machines that the push path does not.

## Cancel the fallback leg when you want a specific toolchain to publish

The publish step no-ops if the release already carries the zip. So on an attempt whose purpose is
"ship the Xcode 27 artifact", cancel the `macos-26` job (`POST /actions/jobs/{id}/cancel`) the moment
it appears, or the fallback will publish first and lock the good leg out.

## Never infer acquisition from `started_at`

`started_at` is populated while a job is still `queued` — it equals `created_at`, so queue time
computes to 0 s and looks like an instant placement. This exact mistake produced a confident, wrong
"fresh runs acquire in 3 seconds" claim. Gate on status:

```python
acquired = job["status"] != "queued" and job.get("started_at") != job["created_at"]
```

Print the status alongside any timing so a `queued/None` can never be read as a win.
