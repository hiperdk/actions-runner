# Updating runner dependencies

Every dependency update requires a **new branch** from the latest `origin/main`
and a **new pull request** targeting `main`. Never push directly to `main` or
reuse an earlier update branch or PR. Leave the PR open for review.

## Start a fresh branch

Check `git status --short` and preserve any unrelated work. From a clean
checkout, choose a unique branch name for this update.

```sh
git fetch origin main
git switch --no-track -c "chore/runner-deps-$(date -u +%Y%m%d-%H%M%S)" origin/main
```

## Check upstream releases

Read the current pins in `Dockerfile` and the `uses:` entries in
`.github/workflows/push.yml`. Check the latest stable releases and review
breaking changes before editing.

```sh
for repo in docker/compose docker/buildx $(awk '/uses:/ {split($2,a,"@"); print a[1]}' .github/workflows/push.yml); do
  gh release view --repo "$repo" --json tagName,url
done
```

Update the Dockerfile arguments with the full release tags, including the
leading `v`. Use `gh release view TAG --repo OWNER/REPO --json assets` to
confirm both Linux downloads exist for each selected tag.

| Argument | Repository | amd64 asset | arm64 asset |
| --- | --- | --- | --- |
| `DOCKER_COMPOSE_VERSION` | `docker/compose` | `docker-compose-linux-x86_64` | `docker-compose-linux-aarch64` |
| `DOCKER_BUILDX_VERSION` | `docker/buildx` | `buildx-TAG.linux-amd64` | `buildx-TAG.linux-arm64` |

Keep workflow actions on major tags. When a new major is compatible, update
the tag and adapt any changed inputs. The base image, apt packages, AWS CLI
and Makefile lint image use floating versions. Preserve that policy unless
asked to change it.

## Validate locally

The publishing workflow runs on pushes to `main` and manual dispatches.
Opening a PR does not run it. Do not trigger a publish to test a bump.

```sh
git diff --check
docker buildx bake --print
docker build --pull --no-cache -t actions-runner:deps-test .
docker run --rm --network none --entrypoint sh actions-runner:deps-test -ec '
  id -un
  docker compose version
  docker buildx version
  aws --version
'
```

Confirm the user is `runner` and both plugin versions match the new pins.
Check that Bake lists `linux/amd64` and `linux/arm64`. On a builder that
supports both platforms, run `docker buildx bake --pull --set '*.output=type=cacheonly'`
to build both without publishing. Report any platforms you could not build.

## Push and open a new PR

Stage only the intended changes, review the staged diff, then commit and push.
Use the PR description to list old and new versions, compatibility changes,
tests run and any gaps in validation.

```sh
git add -p Dockerfile .github/workflows/push.yml
git diff --cached --check
git diff --cached
git commit -m "Update runner dependencies"
git push -u origin HEAD
gh pr create --base main --head "$(git branch --show-current)" --title "Update runner dependencies"
gh pr view --json url,state,baseRefName
```

Return the verified PR link to the requester.
