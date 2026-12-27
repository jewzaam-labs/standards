# GitOps Image Bumps

When an image repo pushes a new image, CI opens (or updates) the pull request
in the GitOps repo that pins the new digest. No agent or person watches
builds to do it. A person still reviews and merges the pin PR.

## Rules

1. **Pin by digest only.** In the GitOps repo, an image you build is written
   `<registry>/<owner>/<name>@sha256:<digest>`. Do not use a tag, and do not
   use `tag@digest` (the bump drops the tag). A trailing `# <version>`
   comment is allowed for people; the bump keeps it current.
2. **The image repo's publish workflow calls the shared workflow** after a
   successful push to main, pinned by commit SHA:

   ```yaml
   jobs:
     publish:
       # ... builds and pushes; exposes the digest:
       outputs:
         digest: ${{ steps.build.outputs.digest }}
     bump:
       needs: publish
       uses: jewzaam-labs/standards/.github/workflows/gitops-image-bump.yml@<commit sha>
       with:
         image: ghcr.io/<owner>/<name>
         digest: ${{ needs.publish.outputs.digest }}
         files: gitops/apps/<app>/deployment.yaml
         scope: <app>
         client-id: ${{ vars.IMAGE_BUMP_CLIENT_ID }}
         # version: <release version>   only when this build has one
       secrets:
         private-key: ${{ secrets.IMAGE_BUMP_PRIVATE_KEY }}
   ```

   `files` lists every GitOps file that pins the image (one image can be
   pinned in several files; they move together). `gitops-repo` defaults to
   `jewzaam-labs/setup-k3s`, `reviewer` to `jewzaam`, `label` to
   `automated-review/skipped`.
3. **No automated code review on pin PRs.** The PR is labelled
   `automated-review/skipped` (colour `0E8A55`) when it is opened (and again
   when it is updated): the review orchestrator does not review it, and the
   Discord hub files it as ready. The diff is only a digest, and the code
   behind it was reviewed in the image repo's own PR. Do not use
   `review-dismissed` for this; that is the manual opt-out and files the PR
   as manual. The label must exist in the GitOps repo; pass `label: ""` to
   opt a caller back in.
4. **Credentials:** the jewzaam-labs GitHub App `jewzaam-labs-image-bump`,
   installed on the GitOps repo only, with Contents and Pull requests read and
   write. Each image repo holds its Client ID as the Actions variable
   `IMAGE_BUMP_CLIENT_ID` and its private key as the secret
   `IMAGE_BUMP_PRIVATE_KEY`. Use repository-level values: organization
   secrets and variables are not readable by private repositories on GitHub
   Free. Do not use `GITHUB_TOKEN` (it cannot write to another repo, and PRs
   it opens start no workflows) or a personal token.
5. **One PR per image.** The shared workflow rebuilds branch
   `bot/bump-<name>` from the GitOps repo's main and force-pushes it, so a
   newer build updates the open PR instead of opening another. The branch
   lives in the GitOps repo itself (an App has no fork).
6. **PR body contract.** The body ends with one line per source commit the
   PR carries, newest last:

   ```text
   Source: <owner>/<repo>@<40-hex sha>
   ```

   The Discord hub reads these lines to give the pin PR to the thread that
   owned the source PR, with a merge notice, so that thread checks the
   rollout. Keep the format exact.
7. **The pin script fails** when a listed file has no pin of the image. A
   moved or renamed manifest then fails the bump job instead of opening an
   empty PR. Fix the caller's `files` list.

## Version comments

Pass `version` when the build has a release version (for example the tag the
workflow also pushes). The script sets the pin line's trailing comment to it,
or adds one. Without `version`, a version-looking trailing comment
(`# 0.1.0`, `# v1.2.3`, `# 0.1.61-12c2e63`) is removed, because it would no
longer describe the pinned digest. Other comments are kept.

## Files

- [.github/workflows/gitops-image-bump.yml](../.github/workflows/gitops-image-bump.yml)
  — the reusable workflow. It checks out this repo at its own commit
  (`job.workflow_sha`) for the script, so a caller pinned to a SHA gets the
  matching script.
- [build/templates/pin-digest.sh](templates/pin-digest.sh) — rewrites the
  pins; `make test-pin-digest` runs its tests (`tests/pin-digest/`).
