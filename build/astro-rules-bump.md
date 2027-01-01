# Astro Rules Bumps

When a rule source repo pushes to main, CI opens (or updates) the one pull
request in the GitOps repo that moves the pinned SHAs in
`scripts/astro-rules.sources` and regenerates the PrometheusRules. It does
exactly what `make bump-astro-rules` does. The PR carries the label
`automated-review/skipped`, so the review orchestrator does not review it. A
person still merges the PR.

## Rules

1. **The source repo's workflow calls the shared workflow** on push to main,
   limited by `paths` to the rule files the GitOps repo pins, pinned by
   commit SHA:

   ```yaml
   on:
     push:
       branches: [main]
       paths: ['prometheus/<pinned file>.yml']
   jobs:
     bump:
       uses: jewzaam-labs/standards/.github/workflows/astro-rules-bump.yml@<commit sha>
       with:
         client-id: ${{ vars.IMAGE_BUMP_CLIENT_ID }}
       secrets:
         private-key: ${{ secrets.IMAGE_BUMP_PRIVATE_KEY }}
   ```

   `gitops-repo` defaults to `jewzaam-labs/setup-k3s`, `reviewer` to
   `jewzaam`, `label` to `automated-review/skipped` (the PR is generated
   content with a drift check, like an image pin; pass `label: ''` to review it).
2. **Keep `paths` equal to the files listed in
   `scripts/astro-rules.sources` for that repo.** A file added to the sources
   file needs its path added to the caller. A path outside the list never
   triggers a bump.
3. **One PR for all sources.** The workflow rebuilds branch
   `bot/astro-rules-bump` from the GitOps repo's main, moves every source repo
   to its current main, regenerates, and force-pushes. A push to any source
   repo updates the same PR; no repo's move is dropped.
4. **Credentials:** the same GitHub App and the same repository-level
   variable `IMAGE_BUMP_CLIENT_ID` and secret `IMAGE_BUMP_PRIVATE_KEY` as
   [gitops-image-bump.md](gitops-image-bump.md), set on each source repo.
   The App is installed on the GitOps repo only; the source repos need no
   installation. Do not use `GITHUB_TOKEN` or a personal token.
5. **PR body contract.** The body lists each moved repo with its compare
   range and commit titles, and ends with one line per source commit:

   ```text
   Source: <owner>/<repo>@<40-hex sha>
   ```

6. **Merge gate.** `check-astro-rules` in the GitOps repo rebuilds the files
   at the pinned SHAs and must pass. Upstream rules are checked in the
   upstream repos; the PR is the last check before Argo CD applies them.
7. **The bump fails** (no PR) when a pinned file is missing or does not start
   with `groups:` at the new main.

## Files

- [.github/workflows/astro-rules-bump.yml](../.github/workflows/astro-rules-bump.yml)
  — the reusable workflow.
- `scripts/build-astro-rules.sh bump` in the GitOps repo — moves the pins and
  rebuilds.
