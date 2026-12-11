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
| Draft PR | pass (nothing to gate; the review runs once the PR is ready) |
| No review at the head commit yet | fail ("no automated review ... yet") |
| Review at head with critical or important findings | fail, except findings waived by reply (see Waiving) |
| Review at head with no critical or important findings | pass |

Only the most recent matching review at the head commit counts. The check fails
closed: the `(found: ...)` counts in the `Summary:` line must match the known
format (`no findings`, or `N critical|important|suggestion` items), so a missing
or reworded Summary (for example after the plugin changes its text) fails until
the workflow is updated.

A new push changes the head commit, so the old review no longer counts and the
check fails until the new review is posted. The workflow also runs on
`pull_request_review` and `pull_request_review_comment`, so posting the review or a
`/waive` reply re-evaluates it with no manual rerun.

## Red until reviewed: tooling must not count this check as CI

A new PR is red until the review lands on its head commit; the only fix is the
review itself, so the author has nothing to act on. Anything that judges PR
health (review automation, CI watchers, "CI failing" notices to the author) must
**exclude `automated-review`**: do not hold a review back while it is the only
red check, and do not report it to the author as a CI failure. GitHub Actions
has no pending state for a job, so the exclusion lives in the consumers.

## Waiving a finding

The review does not read replies, so a finding the author declined stays red on
that head commit. Waive that finding, not the PR: reply in the finding's inline
thread with a line `/waive <reason>`. The check passes when every critical or
important finding has such a reply.

- The reply must come from a repository `OWNER` or `MEMBER` (GitHub's
  `author_association`) who is not the PR author. The author cannot waive their
  own findings. In an organization, `MEMBER` is any org member: that is the
  trust boundary, so it is weaker than admin bypass.
- Only inline findings can be waived. A finding the review put in its body
  (it was not on a changed line) cannot, and neither can one the workflow cannot
  find as a `#### C<n>:` / `#### I<n>:` block; the check fails closed when the
  Summary counts more critical/important findings than it finds blocks.
- A waiver belongs to one finding on one review. A push produces a new review
  and new threads, so a repeated finding must be waived again. Findings not
  waived stay blocking.
- Automation that ignores repeat findings (the review re-raises declined ones)
  must treat a `/waive` reply as the decline record.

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
- Admin bypass of the branch rule, a `/waive` reply from an org `MEMBER`, and an
  unprotected workflow file (above), are the ways around this gate; it checks only that a clean review exists.
- Fixing a finding means pushing a commit (new head, new review). Resolving the
  thread without a push does not change the result.
