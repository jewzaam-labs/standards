# Automated Review and Conversation Resolution

The automated pull request review is not a CI check. It comes from the review
orchestrator (`automated-review[bot]`), which posts a review on the PR and tracks
its progress with labels and commit statuses. No workflow in the repo reports it,
and no branch protection or ruleset requires a status check for it.

## What the orchestrator provides

| Signal | Meaning |
|--------|---------|
| Label `automated-review/<state>` (`pending`, `reviewing`, `ready`, `findings`, `error`) | Where the review of the PR stands. Exactly one per PR. |
| Commit status `automated-review/running`, `automated-review/error` | Review in progress, or failed at that head commit. |
| Label `review-dismissed` | The owner chose to skip the automated review for the PR. |

These signals are informational. They never block a merge and are not required
checks. Tooling that judges PR health must not treat them as CI failures.

## What blocks a merge

Require **conversation resolution before merging** on the default branch
(ruleset rule "Require conversation resolution before merging", API field
`required_review_thread_resolution`, or the classic branch protection option of
the same name). The review posts each critical/important finding as an inline
thread:

- **Fixed:** the author fixes it and resolves the thread.
- **Disagreed:** the author replies with the reason and leaves the thread open.
  The thread stays open and blocks the merge until a code owner decides: resolve
  it, or tell the author to fix it.
- **Re-review:** a new push gets a new review. A finding that matches an open
  thread is not posted again.

Known limits, accepted:

- A PR that was never reviewed has no threads, so the rule passes.
- A finding written only in a review body, not as a thread, does not block.
- Branch protection and rulesets are unavailable on private repos of a free
  organization plan; such repos cannot enforce the rule.

## Opting in

Enable "Require conversation resolution before merging" in the repo's ruleset or
branch protection for the default branch. [`main-branch-protection`](https://github.com/jewzaam-labs/main-branch-protection)
sets it when it applies the org ruleset.
