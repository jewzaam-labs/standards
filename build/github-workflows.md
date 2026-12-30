# GitHub Workflows

Standard CI workflows for Python projects.

## Naming convention

**Workflow filename and `name:` field describe the workflow's purpose.**
For single-target workflows, the name matches the make target (e.g.,
`test-coverage` → `make test-coverage`). Consolidated workflows use a
short descriptive name and invoke multiple targets as sequential steps
(e.g., `quality` runs `make test-format`, `make test-lint`,
`make test-typecheck`).

## Required Workflows

| Workflow | Template | Description |
|----------|----------|-------------|
| `test` | [test.yml](templates/workflows/test.yml) | Run pytest with coverage |
| `quality` | [quality.yml](templates/workflows/quality.yml) | Format check + lint + type check |

## Optional Workflows

| Workflow | Template | Description |
|----------|----------|-------------|
| `version-check` | [version-check.yml](templates/workflows/version-check.yml) | Validate semver format, source consistency, and version bump |
| `test-reachability` | [test-reachability.yml](templates/workflows/test-reachability.yml) | Verify all content files are reachable from entry points |
| `fabcheck` | [fabcheck.yml](templates/workflows/fabcheck.yml) | Foreign-API binding completeness check (migrate into `quality` when adopted) |

### Mutation Testing

Do not run mutation testing in GitHub Actions. mutmut runs are slow (1-2 hours for
a mid-size project), expensive in CI minutes, and the results are rarely reviewed.
Use `make test-mutation` locally when investigating test suite quality. See
[Makefile Standards — Mutation testing](makefile.md#mutation-testing) for the local
target and mutmut version requirements.

### Version Check

Copy when the project opts in to semver enforcement. Can be configured as a required
status check on GitHub PRs. Requires `fetch-depth: 0` for full git history (needed
by `git merge-base`). See [Makefile Standards — version-check](makefile.md#version-check)
for setup.

Repos can call a shared body instead of copying a template: see [Reusable workflows](#reusable-workflows).

## Setup

Copy the required workflow files from [templates/workflows/](templates/workflows/) to your project's `.github/workflows/` directory:

```bash
cp build/templates/workflows/test.yml build/templates/workflows/quality.yml .github/workflows/
```

No modifications needed — workflows use Makefile targets which handle project-specific paths.

Projects with system-level dependencies (e.g., `python3-tk` for Tkinter) should add
an install step before `make install-dev` in their local copy of `test.yml`.

## Conventions

### Python version

Use Python 3.14 for all workflows. No version matrix — single-version testing reduces
CI minutes without sacrificing signal for projects that only target one runtime.

### pip caching

`actions/setup-python` steps include `cache: 'pip'` **when the workflow actually
invokes pip** (typically via `make install-dev`):

```yaml
- name: Set up Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.14"
    cache: 'pip'
```

This caches pip's download cache (`~/.cache/pip`), keyed by OS + Python version +
hash of `pyproject.toml`. On cache hit, pip uses locally cached wheels instead of
downloading from PyPI. The `pip install` step still runs (it resolves and installs)
but skips network downloads.

**Omit `cache: 'pip'` when the workflow never calls pip** (e.g., a workflow that
runs only stdlib Python scripts like `test-reachability`). The post-job cache-save
step fails when `~/.cache/pip` was never created, breaking the workflow even if
the actual checks passed.

**Limitation:** git-based dependencies (e.g., `pkg @ git+https://...`) are re-cloned
on every run regardless of cache state.

### Concurrency groups

Every workflow uses a concurrency group per workflow and ref, and cancels
in-progress runs when a new commit lands on the same PR branch:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

This prevents running stale checks during rapid-fire pushes to a PR branch.
Never cancel a run that publishes, tags or releases: a cancelled run leaves a
half-published result. A workflow that has such a job on `push` sets
`cancel-in-progress: ${{ github.event_name != 'push' }}` (see
[version-check.yml](templates/workflows/version-check.yml)).

### Actions versions

Use current major versions:

- `actions/checkout@v4`
- `actions/setup-python@v5`

### Triggers

Check workflows run on PRs to main and the merge queue:

```yaml
on:
  pull_request:
    branches: [main]
  merge_group:
```

Add `push: branches: [main]` only to a workflow with a job that publishes,
tags or deploys, and gate that job with `if: github.event_name == 'push'`.

#### Merge queue: `merge_group` trigger

The org's branch ruleset (`main-branch-protection`) merges public repos
through a merge queue (rebase method) instead of requiring each PR branch to
be up to date. The queue builds a temporary branch of current `main` plus the
queued PR, and merges only when the required status checks pass on that
branch. Those checks run on the `merge_group` event, not `pull_request`.

**Every workflow that triggers on `pull_request` also triggers on
`merge_group`.** A required check that never runs on `merge_group` never
reports, so the queued PR cannot merge (GitHub's merge queue docs: the merge
fails because the required status check is never reported).

- Use bare `merge_group:`. A `branches:` filter, if added, matches the branch
  the queue merges into (`main`), not the queue's generated ref names.
- A job with `if: github.event_name == 'pull_request'` (for example
  `version-check`) is skipped on `merge_group`; a skipped job reports success,
  so it does not block the queue.
- Workflows that are not required status checks, or that run on other events
  only (`push` to main, `pull_request_review`, `release`), do not need it.
- A job that calls a reusable workflow (`uses:`) needs the callee to run on
  the event it is called from. Check the callee's `on:` as well; the ruleset
  tool does not look inside it.

`main-branch-protection` enforces this at apply time: it enables the queue only
when the repo has a `pull_request` workflow, at least one required check, and
every `pull_request` workflow also triggers on `merge_group`. Otherwise it
warns and keeps the earlier behavior (branches must be up to date before
merging), so a missing trigger never leaves a repo unmergeable. It does not
re-check later: if the trigger is removed from a repo that already has the
queue, the queue stalls until the tool runs again.

Private repos on plans without merge queue (merge queue needs a public repo or
Enterprise Cloud) keep the up-to-date requirement. Add the trigger anyway: it
is harmless there and keeps the repo ready if it becomes public.

#### Path filters and required checks

A workflow skipped by `on.pull_request.paths` leaves its checks "Pending", and a
pull request that requires them cannot merge
([GitHub docs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs)).
`merge_group` documents no `paths` filter either.

- Check is **not** required: a workflow-level `paths` filter is fine.
- Check is **required** (it is a ruleset check, or the merge queue needs it): do not
  filter at workflow level. Always trigger and gate inside the job: diff the changed
  files with git, run the steps only on a match, otherwise succeed with a
  "skipped" message. The `paths` input of
  [make-target.yml](../.github/workflows/make-target.yml) does this; example in
  [Ansible Lint](ansible-lint.md#ci-run-only-when-ansible-content-changes).

### Use Makefile targets

Workflows call Makefile targets, not duplicate commands:

```yaml
- name: Run tests with coverage
  run: make test-coverage
```

This keeps CI configuration simple and ensures local `make check` matches CI behavior.

### Pin the venv to the matrix Python

The install step passes `PY_SYS=python` so the venv is bootstrapped with the Python that `actions/setup-python` put on `PATH`, not the container's default `python3`:

```yaml
- name: Install dependencies
  run: make install-dev PY_SYS=python
```

Without this, [act](local-workflow-testing.md) falls back to the `catthehacker/ubuntu:act-22.04` image's default `python3` and fails with `requires-python >=3.14`. See [Makefile Standards — Pinning the venv interpreter](makefile.md#pinning-the-venv-interpreter-py_sys) for the full rationale.

### Tag-triggered workflows and `GITHUB_TOKEN`

Tag pushes made by a job using the default `GITHUB_TOKEN` do **not** fire any
`on: push: tags:` workflow. GitHub Actions suppresses re-triggering to prevent
recursive runs. Splitting "auto-tag on push-to-main" and "build-release on
tag-push" across two workflows under `GITHUB_TOKEN` silently never fires the
second one.

Pattern: either

1. **Single workflow** on push to main creates the tag *and* builds/releases in
   one run. Use when tagging and release are deterministic from main.
2. **Personal Access Token (PAT) or GitHub App token** pushes the tag. The
   non-`GITHUB_TOKEN` push event fires downstream tag workflows normally. Use
   when tag and release must remain in separate workflows.

When to apply: any release flow that wants tag pushes to drive a downstream
job. Verify by checking the Actions tab — a silently-skipped run leaves no
log trail.

### Reserved `GITHUB_*` runner env vars are read-only

GitHub Actions reserves `GITHUB_*` env vars (`GITHUB_REF`, `GITHUB_REF_NAME`,
`GITHUB_SHA`, `GITHUB_REPOSITORY`, `GITHUB_RUN_*`, `GITHUB_TOKEN`,
`GITHUB_ACTOR`, `GITHUB_EVENT_*`, etc.) as system-assigned and read-only.
Setting them in a step's `env:` block has no effect on what the running
script reads — the runner-assigned value persists. The override does appear
in the step's env listing in the run log, which is doubly misleading: it
looks applied, but the script still reads the original runner value.

Anti-pattern → fix:

```yaml
# BROKEN: GITHUB_REF_NAME stays "main" inside the script on push-to-main.
- run: ./build-manifest.ps1  # reads $env:GITHUB_REF_NAME
  env:
    GITHUB_REF_NAME: ${{ steps.ver.outputs.version }}

# FIXED: any non-GITHUB_* name works.
- run: ./build-manifest.ps1  # reads $env:INSTALLER_URL
  env:
    INSTALLER_URL: https://.../${{ steps.ver.outputs.version }}/asset.zip
```

When to apply: any time a step needs to pass a computed value
(`steps.*.outputs.*`, a derived version, a chosen tag) into a script. Pick a
non-reserved env-var name. A silently-ignored override here produced a
release manifest pointing at `/releases/download/main/...` instead of the
real tag — a broken install for users that left no error in the logs.

### Defensive URL-version assertion in release-artifact builders

When a build script computes both a version string and a URL that should
contain that version (manifest installer URL, release-notes link, redirect
target, registry submission URL), assert the URL contains `/<version>/` (or
the matching version literal) before writing the artifact to disk. One
regex check at the source catches plumbing slips before publication;
without it, the broken artifact ships and is only caught when users hit a
404.

```powershell
if ($InstallerUrl -notmatch [regex]::Escape("/$ver/")) {
    Write-Error "InstallerUrl '$InstallerUrl' does not contain '/$ver/'. Aborting."
    exit 1
}
```

When to apply: any release-time artifact builder where a version string
and an artifact URL are computed independently and must agree — plugin
manifests, package index entries, registry submissions, redirect maps. Pairs
with the [local-orchestrator pattern](#local-orchestrator-pattern-for-cross-repo-pr-submission)
step 4 (schema re-validation): schema validation catches structural drift,
the URL-version assert catches semantic drift between the two values the
script computed.

### Windows runner: `Get-FileHash` under `powershell.exe -File`

`Get-FileHash` (from `Microsoft.PowerShell.Utility`, normally auto-loaded in
Windows PowerShell 5.1) fails with `CommandNotFoundException` on the
`windows-latest` GitHub Actions runner image when invoked via
`powershell.exe -File <script>` in a non-interactive context. The cmdlet is
documented as built-in but is not resolvable in that invocation mode.

Pattern: compute SHA-256 via .NET directly:

```powershell
$sha256 = [System.Security.Cryptography.SHA256]::Create()
try {
    $stream = [System.IO.File]::OpenRead($Path)
    try { $hashBytes = $sha256.ComputeHash($stream) }
    finally { $stream.Dispose() }
}
finally { $sha256.Dispose() }
$hash = ([BitConverter]::ToString($hashBytes)).Replace('-', '')
```

When to apply: any `windows-latest` workflow step that needs a file hash from
a `.ps1` script. The `.NET` path has no dependency on cmdlet auto-loading and
works identically on local Windows and CI.

### Cross-repo PR automation — credential scoping

Fine-grained PATs cannot grant write permissions on repos the user does not
own or administer. GitHub's UI restricts the per-repo permission selector to
repos the token owner has admin access to, so a fine-grained PAT is not a
viable credential for CI that needs to write to (or open PRs against) an
upstream repo.

The two remaining credentials for cross-repo CI automation are:

1. **Classic PAT** — account-wide blast radius; the token has the granted
   scopes (`repo`, `workflow`, etc.) against every repo the owner has
   access to. Acceptable only when the blast radius is acceptable.
2. **GitHub App with explicit installation on the upstream** — narrow scope,
   but requires the upstream maintainer to install the app on their repo.
   Usually impractical for casual cross-repo automation.

Neither is acceptable for casual cross-repo automation against a repo the
user does not control.

**Resolution: orchestrate cross-repo PR submission from the developer's
workstation using `gh` CLI, not from CI.** The workstation already holds a
broadly-scoped `gh` auth that the user has accepted for interactive use; CI
keeps its tightly-scoped default `GITHUB_TOKEN`. See the local-orchestrator
pattern below.

When to apply: any CI flow that proposes "PR into someone else's repo."
Stop and re-architect as a local Make target before issuing or storing a
classic PAT in CI secrets.

### Local-orchestrator pattern for cross-repo PR submission

When CI cannot get clean cross-repo write credentials (see above), implement
the submission as a Make target driven from the workstation. The shape:

1. **Make target** invokes a helper script (PowerShell on Windows, shell
   elsewhere).
2. **Read the version/identifier from the source-of-truth file** in this
   project (e.g., `Properties/AssemblyInfo.cs` for .NET,
   `pyproject.toml` for Python). Do not re-derive from git tags or release
   metadata — the source file is authoritative.
3. **Download the canonical release artifact from the just-cut GitHub
   Release** (`gh release download`). Submitting a locally-rebuilt artifact
   risks checksum drift against what was actually released; downloading the
   release artifact guarantees the submitted metadata matches the bytes
   users will install.
4. **Re-validate the artifact against the target repo's schema before
   submitting.** Catches drift between this project's manifest generator
   and the upstream schema before opening a PR.
5. **`cd` into a local clone of the target repo, verify a clean tree, hard-
   reset local `main` to the upstream remote's `main`.** Stale local state
   is the most common cause of force-pushing the wrong content; resetting
   defensively avoids it.
6. **Create a per-version branch with `git checkout -B <branch>`** so
   re-runs of the same version reuse the same branch rather than piling up
   stale branches on the fork.
7. **Drop the artifact at the target path, commit, force-push to the user's
   fork** (force-push is acceptable here because the branch is per-version
   and owned by the script).
8. **Call `gh pr create --repo <upstream> --head <fork-owner>:<branch>
   --base main`**, or report an existing open PR for the same head if one
   is already open.
9. **Use the user's existing `gh` auth** — no long-lived credentials
   anywhere, no secrets to rotate, no CI blast radius.

When to apply: any release flow that must hand a generated artifact (plugin
manifest, package index entry, registry submission) to a repo the user does
not control. Project-specific applications of the pattern live in each
project's own docs; this is the shape they share.

### Untrusted PRs and privileged work

A workflow that runs PR-controlled code (checkout of the PR head, build,
test, a script from the PR) must not hold secrets or a write token. Fork PRs
and PRs from any non-owner are untrusted input.

1. **Default: `pull_request`, read-only.** Declare `permissions: contents:
   read` explicitly. No secrets in any job that runs PR code. For fork PRs
   GitHub already withholds secrets and downgrades the token on this event;
   do not work around that.
   - A `pull_request` step that writes to the PR with `GITHUB_TOKEN` (for
     example a coverage comment via `github.rest.issues.createComment`)
     must be skipped for fork PRs. The token is read-only there regardless
     of the job's `permissions:` block ([GitHub
     docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflows-in-forked-repositories)),
     so the write fails with `Resource not accessible by integration`
     (HTTP 403) and turns the whole job red even when the checks passed.
     Guard the step:
     `if: always() && github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name == github.repository`.
     Fork PRs get no comment; gating steps (for example the coverage
     threshold check) still run. Do not switch to `pull_request_target`
     to get the comment (item 3).
2. **Privileged follow-up: split into two workflows.** The untrusted
   workflow (`pull_request`) does the work and uploads the result as an
   artifact. A second workflow triggered by `workflow_run` runs in the base
   repo, downloads the artifact, and does the privileged step (post a
   comment, set a label, call an API with a secret).
   - Guard the second job with
     `if: github.event.workflow_run.event == 'pull_request'`.
   - Treat the artifact as data: never `eval`, source, or execute it, and
     never interpolate its content into a `run:` script.
   - Check out the base branch, not the PR head.
   - Take the target of the privileged action (PR number, head SHA, repo)
     from the `workflow_run` event payload (for example
     `github.event.workflow_run.pull_requests` and `head_sha`) or from an
     API lookup, never from artifact content. Also require
     `github.event.workflow_run.conclusion == 'success'` when the step
     depends on the upstream job having passed.
   - Validate every artifact field you do use (expected keys only, numeric
     fields match digits only) before it reaches a `run:` script, an API
     call, or a comment body.
   - Most `workflow_run` payload fields are not trusted either. Use only
     the ones GitHub assigns: `workflow_run.id`, `head_sha`, and
     `pull_requests[].number`. Treat `head_branch`, `display_title`,
     `head_commit.message`, and any other author-controlled text as
     untrusted. Never put a `${{ }}` expression for any of them inside a
     `run:` script; pass it through `env:` and read the environment
     variable.
3. **`pull_request_target` never runs PR-controlled code.** It fits
   labeling and commenting with the base-repo token. Do not check out, build,
   or run PR code in a `pull_request_target` job, and do not give it the AI
   review credential. A flow that must execute PR code uses the
   `pull_request` + `workflow_run` split from item 2, not a gated
   exception here: actor, branch, and label checks do not make PR code safe
   to run with base-repo secrets or a write token.
4. **Pin and scope.** Pin third-party actions to a full commit SHA with the
   version in a trailing comment. Set `permissions: {}` (or
   `contents: read`) at workflow level and grant each job only what it
   needs.
5. **Author-controlled text is untrusted everywhere.** In any job that
   holds a secret or a write token (`pull_request_target`, `workflow_run`),
   treat PR title, body, branch name (`head.ref`), commit messages, and
   labels-from-authors as untrusted. Pass them only through `env:` and read
   the environment variable. Never put a `${{ }}` expression for them inside
   a `run:` script or `actions/github-script` source. This injects commands
   without any PR code being checked out.

Worked example: `syntara-orchestration/syntara` keeps its test workflows on
`pull_request` and posts OpenAPI breaking-change comments from a separate
`workflow_run` workflow (`openapi-breaking-changes.yml` uploads,
`openapi-breaking-changes-comment.yml` posts).

#### AI review jobs

An AI-review job (for example `anthropics/claude-code-action`) holds a
long-lived credential and consumes a subscription or API budget, so apply
the rules above strictly:

- The credential (`CLAUDE_CODE_OAUTH_TOKEN` or an API key) exists only in
  the privileged `workflow_run` job, never in a `pull_request` or
  `pull_request_target` job and never in a job that runs PR code.
- Give the reviewer the diff as data, from the API or an artifact. Do not
  check out and execute PR code. Give the reviewer no shell at all, and
  only file-read tools limited to the diff or artifact directory. The
  credential must not be readable from the tool environment (not in a file
  or environment variable the reviewer's tools can reach). If the job
  checks out the repository, set `persist-credentials: false` on
  `actions/checkout` so `GITHUB_TOKEN` is not left in `.git/config`, or
  skip the checkout. PR title, body,
  and diff content can carry prompt injection, and the review output is
  posted to a public place, so anything the reviewer can read can leak.
- A subscription OAuth token (`claude setup-token`) belongs to the account
  that created it. Scope it as a secret to the specific repos that need it
  rather than an organization-wide secret for all repos, and treat anyone
  with write access to those repos as able to use it.
- Reviews on the reviewing account's subscription share that account's
  usage limits. Standard runner minutes are billed separately by GitHub:
  free on public repos, drawn from the plan's included compute amount on
  private repos.

## Cutting wasted CI time

These rules apply to every repo, public or private. Free minutes are still
wasted time. They remove runs that add no signal.

1. **Run each check once per change.** A check runs on `pull_request` and
   `merge_group`, not also on `push` to the default branch. The merged code
   was already checked on the PR and in the queue, so the `push` run repeats
   it. `push` to the default branch is for jobs that publish, tag or deploy.
2. **Skip irrelevant changes with `paths` or `paths-ignore`**, for example
   docs-only edits. Never do this on a workflow that is a required status
   check, unless a no-op job with the same check name reports on the skipped
   paths. A required check skipped by a path filter stays Pending and blocks
   the merge ([GitHub docs](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
   A job skipped by `if:` reports Success, so prefer a job-level `if:` for
   required checks.
3. **Cancel superseded PR runs** with the concurrency group in
   [Concurrency groups](#concurrency-groups). Never cancel publish or release
   runs.
4. **Use the cheapest runner that proves the claim.** Use `ubuntu-latest`
   unless the code targets another OS. Run Windows or macOS jobs only for code
   that exists for that OS, and not for the whole suite when one test file
   covers it. Standard per-minute rates: Linux 2-core $0.006, Windows 2-core
   $0.010, macOS $0.062
   ([GitHub docs](https://docs.github.com/en/billing/reference/actions-runner-pricing)).
5. **Order cheap before expensive.** Run fast checks (format, lint, unit
   tests) first and gate image builds and matrices on them with `needs:`, or
   run them only on the relevant paths.
6. **Skip CI on draft PRs.** Authors keep a PR in draft while iterating, with
   local `make check` as the gate, and one run starts at `ready_for_review`.
   This saves a run per push. Set `types: [opened, synchronize, reopened,
   ready_for_review]` on the `pull_request` trigger and add
   `if: github.event_name != 'pull_request' || !github.event.pull_request.draft`
   to every job that runs on `pull_request` (combine with `&&` where a job
   already has an `if`). The `event_name` guard leaves `merge_group`, `push`
   and `workflow_dispatch` runs unaffected; keep `merge_group` unfiltered. A
   job skipped by `if:` reports Success, so a required check does not hang
   ([GitHub docs](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
   `ready_for_review` and `converted_to_draft` are `pull_request` activity
   types
   ([GitHub docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)).
   Trade-off: drafts get no CI signal. A ready PR converted to draft stops
   running on push but a run in progress is not cancelled, unless the
   concurrency group cancels it. The templates in `build/templates/workflows/`
   apply this rule.

### Pilot: gate CI on the review label (not a default)

Running CI only after the automated review sets `automated-review/ready`
(see [automated-review.md](automated-review.md)) would skip CI on heads the
review rejects. It is an untested pilot, not a standard. Open traps: a
`labeled` trigger has no per-label filter, so every label add starts a run;
events created with `GITHUB_TOKEN` start no workflow; a required check that
never ran blocks the merge; fork PR heads cannot be reached by
`workflow_dispatch`. Do not adopt it in a repo without checking each one. Draft skipping (rule 6) and label gating compose: a job runs only on a ready PR with the label.

## Reusable workflows

[`make-target.yml`](../.github/workflows/make-target.yml) holds the job body that
`test`, `quality`, `test-links`, `test-markdown-lint` and `test-reachability` share:
checkout, `setup-python`, optional `make install-dev PY_SYS=python`, then `make <targets>`.
A repo keeps a thin caller; the steps live here. See GitHub's
[reuse workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
guide for the mechanics.

The reusable workflow has no trigger other than `workflow_call`. The caller keeps the
trigger, `types`, `paths`, `concurrency`, `permissions` and the draft guard.

Inputs: `targets` (required, space-separated, one `make` call), `install-dev` (default
`false`; also enables the pip cache), `python-version` (default `3.14`),
`cache-dependency-path` (default empty: setup-python's own default), `paths`
(default empty: always run; see [Path filters and required checks](#path-filters-and-required-checks)),
`runner` (default `ubuntu-latest`). Permissions: `contents: read`.

### Caller example

```yaml
name: quality

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    branches: [main]
  merge_group:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quality:
    if: github.event_name != 'pull_request' || !github.event.pull_request.draft
    uses: jewzaam-labs/standards/.github/workflows/make-target.yml@<full-commit-sha> # <date or note>
    with:
      targets: test-format test-lint test-typecheck
      install-dev: true
```

Pin `@<sha>` to a full commit SHA of this repo. Bump by changing the ref. Do not use `@main`: a change here
would reach every repo at once.

### Which reusable workflow replaces which template

| Template / workflow | Caller job `with:` |
|---------------------|--------------------|
| [test.yml](templates/workflows/test.yml) | `targets: test-coverage`, `install-dev: true` |
| [quality.yml](templates/workflows/quality.yml) | `targets: test-format test-lint test-typecheck`, `install-dev: true` |
| [test-reachability.yml](templates/workflows/test-reachability.yml) | `targets: test-reachability` |
| `lint-ansible` (see [Ansible Lint](ansible-lint.md)) | `targets: lint-ansible`, `install-dev: true`, `python-version`, `cache-dependency-path` |
| `test-links`, `test-markdown-lint` | `targets: test-links` / `targets: test-markdown-lint` (add `install-dev: true` when the target needs installed tools) |

Sampled repos whose job bodies match (modulo Python version and target): `ap-common`,
`weather-service` (`quality`, `test`), `my-claude-stuff` (`test`), `knowledgebase`
(`test-reachability`). Repos with other bodies keep their own workflows: .NET, Android,
image build and publish, `version-check` (needs `fetch-depth: 0`, has an `auto-tag` job),
`fabcheck`, `ap-base` (no Python setup, two make calls), and `quality` workflows that run
other targets in a different order (for example `claude-skill-commit`). A repo can migrate only some workflows. So do repos whose
required checks come from the ruleset tooling and no caller-shaped job.

### Required check names

`main-branch-protection` (`apply_ruleset.py`, `job_checks`) derives the required
checks from each `pull_request` workflow's jobs, using the job's `name` or its id.
For a job with `uses:` it warns `reusable workflow call: skipped, use --checks` and
derives nothing.

Migrating a repo therefore changes its required checks:

- The old check (`quality`) is gone: the caller job now reports `<caller job> / make`
  (the called job's id is `make`). A check named `quality` that is still required
  never reports, so PRs cannot merge.
- The tool derives no name for the caller job. Re-applying without `--checks`
  drops it from the ruleset and leaves the repo with fewer required checks, or none.

Do this when migrating a repo:

1. Merge the caller. Wait for the first run and read the exact check names on the PR.
2. Re-apply the ruleset with them:
   `main-branch-protection --repo OWNER/NAME --checks "quality / make,test / make"`
   (include any checks from the repo's remaining non-`uses:` workflows).
3. Keep the caller job id equal to the old check name so the name stays predictable.

The `<caller> / <called>` form is how GitHub names a called job; this repo has not
confirmed it against GitHub documentation, so verify it on the first run. Making the
tool derive names through `uses:` is a separate change in `main-branch-protection`.

## Migration from individual workflows

Projects using the old per-check workflow pattern (5 separate workflows: `test-unit`,
`test-coverage`, `test-lint`, `test-format`, `test-typecheck`) should consolidate:

1. Replace `test-unit.yml` + `test-coverage.yml` with `test.yml`
2. Replace `test-lint.yml` + `test-format.yml` + `test-typecheck.yml` with `quality.yml`
3. Update branch protection rules to require `test` and `quality` instead of the old names
4. Delete the old workflow files
