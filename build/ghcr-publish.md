# GitHub Container Registry (GHCR) Publishing

Conventions for publishing container images to `ghcr.io/<owner>/<image>`,
both from a developer workstation and from GitHub Actions.

> Why fine-grained PATs are unsupported, why the OCI source label is
> load-bearing, and why first-publish defaults to private live in
> [knowledgebase/build/ghcr-publish.md](https://github.com/jewzaam/knowledgebase/blob/main/build/ghcr-publish.md).

## Rules

1. **Do not** use a fine-grained PAT to authenticate to `ghcr.io`. No
   Packages scope exists in fine-grained PATs.
2. **Manual workstation pushes:** use a classic PAT with the `write:packages`
   scope. Pair with the shortest expiry that matches your push cadence and
   rotate aggressively.
3. **Automated Actions pushes:** use the auto-issued `GITHUB_TOKEN`. Declare
   the package write permission explicitly:

   ```yaml
   permissions:
     contents: read
     packages: write
   ```

4. **Every Dockerfile** that ships to GHCR must include the
   `org.opencontainers.image.source` LABEL pointing at the repo HTTPS URL:

   ```dockerfile
   LABEL org.opencontainers.image.source="https://github.com/<owner>/<repo>"
   ```

   The label is what links the package to its repo. Add at first push or
   re-publish.
5. **First-push checklist for OSS images:** flip package visibility to public
   via Package Settings → Change visibility → Public. Skip for
   private/internal images.

6. **Publish only when the image content can change.** A push to the default
   branch builds, pushes and bumps (see
   [gitops-image-bump.md](gitops-image-bump.md)) only when a file that goes
   into the image changed. Each image repo asserts those files in the `paths`
   filter of the `push` trigger of its image workflow: every file or directory
   the Dockerfile `COPY`/`ADD`s, the Dockerfile itself, and any file the build
   reads (a lock file, a version file). Do not list docs, tests, other
   workflows or the image workflow file itself: a workflow edit builds nothing
   new, and a new digest opens a pin PR for an unchanged image.
   - The `pull_request` trigger uses the same list plus the image workflow
     file, so a broken Dockerfile or workflow fails on the PR and not on main.
   - When a `COPY` source is added or removed, change the `paths` list in the
     same PR.
   - Keep `build` (no push) and `publish` as separate jobs; only `publish` and
     the bump run on `push`.

   ```yaml
   on:
     push:
       branches: [main]
       paths: [Dockerfile, pyproject.toml, src/**]          # the image inputs
     pull_request:
       paths: [Dockerfile, pyproject.toml, src/**, .github/workflows/image.yml]
   ```

## Manual push recipe

`podman` and `docker` are interchangeable in the recipe below.

```sh
echo $GHCR_PAT | podman login ghcr.io -u <username> --password-stdin
podman tag local-image:tag ghcr.io/<owner>/<image>:<tag>
podman push ghcr.io/<owner>/<image>:<tag>
```

`--password-stdin` keeps the PAT out of process listings and shell history.
Never embed the PAT in scripts or commit it to an env file. Source it from a
secrets manager or paste it into an interactive shell session.

## Automated push recipe (Actions skeleton)

This is the workflow shape, not a copy-paste-ready file — fill in triggers,
build context, and tag computation per project.

```yaml
permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

`github.actor` is the user that triggered the workflow run.
`secrets.GITHUB_TOKEN` is the auto-issued, run-scoped token — no need to
create or store anything.

## When to apply

Every project that publishes images to GHCR.
