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
| Review at head with critical or important findings | fail |
| Review at head with no critical or important findings | pass |

Only the most recent matching review at the head commit counts. The check fails
closed: a review with no `Summary:` line (for example after the plugin changes
its text) fails until the workflow is updated.

A new push changes the head commit, so the old review no longer counts and the
check fails until the new review is posted. The workflow also runs on
`pull_request_review`, so posting the review re-evaluates it with no manual rerun.

## Opting in

1. Copy [templates/workflows/automated-review.yml](templates/workflows/automated-review.yml)
   to `.github/workflows/` and set `REVIEWER` to the account that posts the
   review (default `thelenorith`).
2. Merge it, then open one PR so the check name `automated-review` exists.
3. In the repo settings, add a branch protection rule or ruleset for the default
   branch with **Require status checks to pass** and select `automated-review`.

## Notes

- The review is produced outside Actions (a host-side agent), so the check only
  reads it through the reviews API. It needs `pull-requests: read` and nothing else.
- Merging early is an admin bypass; the check is not a secret store of truth,
  it is a gate on the review existing and being clean.
- Fixing a finding means pushing a commit (new head, new review). Resolving the
  thread without a push does not change the result.
