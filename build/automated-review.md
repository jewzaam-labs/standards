# Automated Review Gate

Opt-in CI check that makes the automated pull request review (jewzaam-reviews,
posted as a review on the PR) a merge requirement. Not every repo uses it:
copy it only where the review is wanted.

## How findings are settled

The review posts each critical/important finding as an inline thread. The rest
follows from the threads, with no label or command:

- **Fixed:** the author fixes it and resolves the thread.
- **Disagreed:** the author replies with the reason and leaves the thread open.
  A thread the author disagrees with is never resolved by the author.
- **Re-review:** a new push gets a new review. A finding the new review sees again
  that matches an open thread is not posted again. The reviewer stays silent, or
  replies once in that thread with a rebuttal. It never replies twice.
- **No ping-pong:** replies do not trigger a review, and the reviewer never
  resolves a thread. A thread both sides still disagree on stays open, the check
  stays red, and it goes to a code owner, who decides (resolve it, bypass, or
  tell the author to fix it). What owners do is theirs to choose; the standard does
  not script it.

How the reviewer reads open threads is in the review tooling, not here.

## What it checks

The `automated-review` check passes when the PR head commit has a review, posted
by the configured `REVIEWER` account, whose body starts with
`Automated review on behalf of` or `Review generated with` (the marker
`post-review.py` writes), **and** no critical or important finding is open.

| State | Result |
|-------|--------|
| Draft PR | pass (nothing to gate; the review runs once the PR is ready) |
| No review at the head commit yet | fail ("no automated review ... yet") |
| Findings in that review's body (not on a changed line) | fail until a push gets a review without them; they cannot be resolved |
| Unresolved review thread by `REVIEWER` that is not a suggestion (`#### S<n>:`) | fail |
| Otherwise | pass |

Only the most recent matching review at the head commit counts. Threads count
from every review on the PR, not just the head review. A `REVIEWER` thread that
is not a recognisable finding blocks too, so a changed finding format fails
closed. Suggestions never block. The workflow runs on `pull_request`
(opened, reopened, synchronize, ready_for_review) and on `pull_request_review`
(submitted, dismissed), so a push or a posted review re-evaluates the check with
no manual rerun. Resolving a thread starts nothing: GitHub has no workflow
trigger for it (`pull_request_review_thread` is a webhook event only, and a
workflow that lists it fails to load), so re-run the check after resolving a
thread, from the PR checks tab or with `gh run rerun`.

## Red until reviewed: tooling must not count this check as CI

A new PR is red until the review lands on its head commit; the only fix is the
review itself, so the author has nothing to act on. Anything that judges PR
health (review automation, CI watchers, "CI failing" notices to the author) must
**exclude `automated-review`**: do not hold a review back while it is the only
red check, and do not report it to the author as a CI failure. GitHub Actions
has no pending state for a job, so the exclusion lives in the consumers.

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
  reads it through the reviews API and GraphQL review threads. It needs
  `pull-requests: read` and nothing else.
- Admin bypass of the branch rule, a code owner resolving a thread, and an
  unprotected workflow file (above) are the ways around this gate. The PR author can
  also resolve a thread; not resolving a disagreed one is a rule they follow, not
  something the check enforces.
