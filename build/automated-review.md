# Automated Review Gate

Opt-in CI check that makes the automated pull request review (jewzaam-reviews,
posted as a review on the PR) a merge requirement. Not every repo uses it:
copy it only where the review is wanted.

## What it checks

The `automated-review` check passes when the PR head commit has a review, posted
by the configured `REVIEWER` account, whose body starts with `Automated review on behalf of` or `Review generated with`
(the marker `post-review.py` writes) and whose `Summary:` line lists no
`critical` or `important` findings (suggestions are fine). Otherwise it fails:

| State | Result |
|-------|--------|
| `review-waived` label on the PR | pass (see Waiving) |
| Draft PR | pass (nothing to gate; the review runs once the PR is ready) |
| No review at the head commit yet | fail ("no automated review ... yet") |
| Review at head with critical or important findings | fail |
| Review at head with no critical or important findings | pass |

Only the most recent matching review at the head commit counts. The check fails
closed: the `(found: ...)` counts in the `Summary:` line must match the known
format (`no findings`, or `N critical|important|suggestion` items), so a missing
or reworded Summary (for example after the plugin changes its text) fails until
the workflow is updated.

A new push changes the head commit, so the old review no longer counts and the
check fails until the new review is posted. The workflow also runs on
`pull_request_review`, so posting the review re-evaluates it with no manual rerun.

## Red until reviewed: tooling must not count this check as CI

A new PR is red until the review lands on its head commit; the only fix is the
review itself, so the author has nothing to act on. Anything that judges PR
health (review automation, CI watchers, "CI failing" notices to the author) must
**exclude `automated-review`**: do not hold a review back while it is the only
red check, and do not report it to the author as a CI failure. GitHub Actions
has no pending state for a job, so the exclusion lives in the consumers.

## Waiving

The review does not read replies, so a finding the author declined stays red on
that head commit. Apply the `review-waived` label to pass the gate without an
admin bypass of the branch rule. Rules:

- Apply it only after replying to each declined finding on the PR with the
  reason; the label is the record that a human accepted the decision.
- It waives the whole check at the current PR, all commits. Remove the label if
  later pushes add findings you do not want to waive.
- The label event shows who applied it in the PR timeline. Restrict who may
  label (triage permission and up) via repo roles; a waiver is as trusted as
  admin bypass but visible.
- Automation that ignores repeat findings (the review re-raises declined ones)
  treats a waived PR as done: it neither re-reviews nor reports the check.

## Opting in

1. Copy [templates/workflows/automated-review.yml](templates/workflows/automated-review.yml)
   to `.github/workflows/` and set `REVIEWER` to the account that posts the
   review (default `thelenorith`).
2. Merge it, then open one PR so the check name `automated-review` exists.
3. Protect the gate itself (see below).
4. In the repo settings, add a branch protection rule or ruleset for the default
   branch with **Require status checks to pass** and select `automated-review`.

## Protecting the gate

The workflow is an ordinary in-repo file, so a PR can edit it (or `REVIEWER`)
and pass its own check. Require CODEOWNERS review for `.github/workflows/` (see
[common/codeowners.md](../common/codeowners.md)) with "Require review from Code
Owners" enabled, or run the check as an organization ruleset required workflow,
which the PR cannot change. Without one of these, anyone who can push a branch
can defeat the gate in the PR it gates.

## Notes

- The review is produced outside Actions (a host-side agent), so the check only
  reads it through the reviews API. It needs `pull-requests: read` and nothing else.
- Admin bypass of the branch rule, the `review-waived` label, and an unprotected
  workflow file (above), are the ways around this gate; it checks only that a clean review exists.
- Fixing a finding means pushing a commit (new head, new review). Resolving the
  thread without a push does not change the result.
