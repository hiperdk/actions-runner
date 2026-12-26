# Updating runner dependencies

Every dependency bump requires a **new branch from the latest origin/main**
and a **new pull request targeting main**. Never push directly to main.
Leave the PR open for review.

## Find updates

Run `scripts/check-deps check` with an authenticated GitHub CLI and jq.
It compares current pins with stable releases and checks that the latest
Compose and Buildx releases include both Linux architectures.

- In `Dockerfile`, set `DOCKER_COMPOSE_VERSION` and `DOCKER_BUILDX_VERSION`
  to the full release tags, including the leading `v`.
- In `.github/workflows/push.yml`, keep actions on major tags. Review migration
  notes and adjust inputs before adopting a new major.
- Keep the base image, apt packages, AWS CLI and Hadolint on floating versions
  unless asked to change that policy.

## Validate before opening the PR

Run `scripts/check-deps test` with Docker Buildx and jq. It checks the Bake
platforms, builds a fresh native image and verifies the runner user, both
plugin versions and the AWS CLI.

On a builder supporting both amd64 and arm64, also run
`docker buildx bake --pull --set '*.output=type=cacheonly'`.
The publishing workflow runs on main pushes and manual dispatches. Opening
a PR does not trigger it. Avoid manual dispatch for validation.

Push the new branch and open the PR with old and new versions, compatibility
changes, test results and any untested platforms. Return the PR link.
