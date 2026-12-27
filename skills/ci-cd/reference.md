# CI/CD reference

Placeholders: `APP_SLUG`, `APP_HOSTNAME`, `REGISTRY/IMAGE`, and the runner labels `ci` and `deploy`.
Adapt them; these are starting points, not files to paste unread.

## One native CI job

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  workflow_dispatch:
  workflow_call:

concurrency:
  # Inside workflow_call these are the caller's values: the group is then unique and never cancelled.
  group: ci-${{ github.event_name == 'pull_request' && github.event.pull_request.number || github.run_id }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    name: CI
    runs-on: [self-hosted, ci]
    timeout-minutes: 30
    env:
      COMPOSE_PROJECT_NAME: APP_SLUG-ci-${{ github.run_id }}
      NATIVE: "1"
    steps:
      # The disk guard below goes here, before checkout.
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2   # a pull request is checked out merged: its first parent is main
      - id: parts
        run: |
          set -euo pipefail
          if [[ "${GITHUB_EVENT_NAME}" == pull_request ]]; then
            git diff --name-only --no-renames HEAD^1 HEAD | bash .github/ci-parts.sh >> "${GITHUB_OUTPUT}"
          else
            bash .github/ci-parts.sh --all >> "${GITHUB_OUTPUT}"
          fi
      - if: steps.parts.outputs.frontend == 'true'
        run: make lint-frontend test-frontend
      - if: steps.parts.outputs.backend == 'true'
        run: make lint-backend postgres-up test-backend
      - if: always()
        run: make down
```

No `push: main` trigger: the deploy calls this file, or reuses the pull request's run.

`ci-parts.sh` prints `part=true|false` lines. Unknown paths should select everything:

```bash
#!/usr/bin/env bash
set -euo pipefail
backend=false frontend=false
all() { backend=true; frontend=true; }
if [[ "${1:-}" == --all ]]; then all; else
  while IFS= read -r path; do
    case "$path" in
      *.md) ;;
      backend/*) backend=true ;;
      frontend/*) frontend=true ;;
      *) all ;;
    esac
  done
fi
printf 'backend=%s\nfrontend=%s\n' "$backend" "$frontend"
```

## An aggregate target that cannot hide a failure

```makefile
PARTS := backend frontend

lint:
	@failed=; for part in $(PARTS); do \
	  $(MAKE) -C $$part lint || failed="$$failed $$part"; \
	done; \
	if [ -n "$$failed" ]; then echo "lint failed:$$failed" >&2; exit 1; fi
```

## Deploy that reuses the pull request's CI

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: deploy-production
  cancel-in-progress: false

permissions:
  contents: read

jobs:
  reuse:
    runs-on: [self-hosted, deploy]
    timeout-minutes: 35
    permissions:
      actions: read
      contents: read
      pull-requests: read
    outputs:
      ci_passed: ${{ steps.check.outputs.ci_passed }}
    steps:
      - id: check
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          set -euo pipefail
          decide() { echo "ci_passed=$1" >> "$GITHUB_OUTPUT"; echo "$2"; exit 0; }
          api() {
            curl -fsS --retry 3 -H "Authorization: Bearer ${GH_TOKEN}" \
              -H "Accept: application/vnd.github+json" \
              "${GITHUB_API_URL}/repos/${GITHUB_REPOSITORY}/$1"
          }
          [[ "${GITHUB_EVENT_NAME}" == push ]] || decide false "Manual run."
          head="$(api "commits/${GITHUB_SHA}/pulls" | jq -r '[.[] | select(.merged_at != null)][0].head.sha // empty')"
          [[ -n "$head" ]] || decide false "No merged pull request."
          [[ "$(api "git/commits/${GITHUB_SHA}" | jq -r .tree.sha)" == "$(api "git/commits/${head}" | jq -r .tree.sha)" ]] \
            || decide false "The trees differ."
          deadline=$(( $(date +%s) + 1800 ))
          while :; do
            run="$(api "actions/workflows/ci.yml/runs?head_sha=${head}&event=pull_request&per_page=1")"
            status="$(jq -r '.workflow_runs[0].status // "missing"' <<<"$run")"
            [[ "$status" != missing ]] || decide false "No CI run."
            [[ "$status" != completed ]] || break
            (( $(date +%s) < deadline )) || decide false "Still ${status}."
            sleep 20
          done
          [[ "$(jq -r '.workflow_runs[0].conclusion' <<<"$run")" == success ]] || decide false "CI did not pass."
          decide true "Same tree, green CI."

  ci:
    needs: reuse
    if: needs.reuse.outputs.ci_passed != 'true'
    uses: ./.github/workflows/ci.yml

  image:
    needs: [reuse, ci]
    if: ${{ !cancelled() && needs.reuse.result == 'success' && (needs.ci.result == 'success' || needs.ci.result == 'skipped') }}
    runs-on: [self-hosted, deploy]
    timeout-minutes: 45
    permissions:
      contents: read
      packages: write
    env:
      BUILDX_BUILDER: default   # keeps its cache between jobs and leaves no volume behind
    steps:
      - uses: actions/checkout@v4
      - name: Private Docker config
        run: echo "DOCKER_CONFIG=$(mktemp -d "${RUNNER_TEMP}/docker.XXXXXX")" >> "$GITHUB_ENV"
      - env:
          TOKEN: ${{ github.token }}
        run: printf '%s' "$TOKEN" | docker login REGISTRY --username "${GITHUB_ACTOR}" --password-stdin
      - run: |
          set -euo pipefail
          docker buildx build --pull --load --target production --tag "REGISTRY/IMAGE:${GITHUB_SHA}" .
          docker push "REGISTRY/IMAGE:${GITHUB_SHA}"
          docker rmi "REGISTRY/IMAGE:${GITHUB_SHA}" || true   # the layers stay as cache
      - if: always()
        run: docker logout REGISTRY || true; rm -rf "${DOCKER_CONFIG}"

  deploy:
    needs: image
    # A skipped `ci` would skip this job too without a status function.
    if: ${{ !cancelled() && needs.image.result == 'success' }}
    runs-on: [self-hosted, deploy]
    timeout-minutes: 60
    environment:
      name: production
      url: https://APP_HOSTNAME
    permissions:
      contents: read
      packages: read   # the server logs in with this token to pull
    steps:
      - uses: actions/checkout@v4
      # Check the required names, render .env, rsync, then run the rollout script over SSH.
      # See hetzner-deploy for the rsync step. Always stop ssh-agent at the end.
```

If the CLI plugins live in `~/.docker/cli-plugins`, link them into the private config, or `buildx` disappears.

A called workflow cannot ask for more permissions than its caller grants.

## Blue/green rollout

```bash
live="$(cat .active-color 2>/dev/null || echo none)"
[[ "$live" == blue ]] && idle=green || idle=blue
compose=(docker compose -f compose.prod.yaml --env-file .env)

abort() {
  echo "Rollout failed: $1. ${live} keeps serving." >&2
  docker logs --tail 40 "APP_SLUG-backend-${idle}" >&2 || true
  docker rm -f "APP_SLUG-backend-${idle}" || true
  exit 1
}

# .env holds one tag per colour. The live one keeps the tag it is running.
"${compose[@]}" pull "backend-${idle}"
"${compose[@]}" run --rm --no-deps -T --entrypoint "" "backend-${idle}" MIGRATE_COMMAND || exit 1
"${compose[@]}" up -d --no-deps --no-build "backend-${idle}" || abort "start"
wait_healthy "APP_SLUG-backend-${idle}" 180 || abort "unhealthy"
install_proxy_snippet "$idle"     # new colour first; validate, and restore the old file if rejected
sleep 6                           # longer than the proxy's health interval
if [[ "$live" != none ]]; then
  docker stop -t 30 "APP_SLUG-backend-${live}"; docker rm "APP_SLUG-backend-${live}"
fi
echo "$idle" > .active-color
```

`wait_healthy` and `install_proxy_snippet` are yours to write. Exclude `.active-color` and `.env` from
`rsync --delete`. A bare `docker compose up -d` would start both colours: give people one target instead.

Caddy side: both ports in one `reverse_proxy`, `lb_policy first`, an active health check, and
`lb_try_duration` so a failed connection is retried rather than answered with a 502.

## Disk guard for a job

```yaml
- name: Refuse to build when the disk is too full
  run: |
    set -euo pipefail
    read -r size avail < <(df --output=size,avail -B1 / | tail -1)
    pct=$(( (size - avail) * 100 / size ))
    if (( pct >= 85 )); then
      echo "disk guard: / is ${pct}% full. Refusing to build." >&2
      exit 1
    fi
```

A deploy that only copies files and connects over SSH can use a higher limit, so a busy build machine
does not block a release.

## Cleanup after every job

In the runner's `.env` (read when its service starts; the path must end in `.sh`):

```
ACTIONS_RUNNER_HOOK_JOB_COMPLETED=/usr/local/bin/runner-job-cleanup.sh
```

```bash
#!/usr/bin/env bash
# No `set -e`: a failing hook marks a good job as failed.
id="${GITHUB_RUN_ID:-}"
if [[ "$id" =~ ^[0-9]{6,}$ ]]; then
  timeout 60 docker ps -aq --filter "name=${id}" | xargs -r timeout 60 docker rm -fv
  timeout 60 docker images --format '{{.Repository}}:{{.Tag}}' | grep -F "$id" | xargs -r timeout 60 docker rmi
fi
timeout 60 docker image prune -f
exit 0
```

With two runners on one machine, another job of the same run may be using those containers: check that no
other `Runner.Worker` is running before removing anything that is up.

## Files left by root

Containers that write into the workspace leave files the runner cannot delete, and the next checkout fails.
Reclaim them before checkout, because the job that left them may have died:

```yaml
- run: docker run --rm -v "${GITHUB_WORKSPACE}:/w" alpine:3 chown -R "$(id -u):$(id -g)" /w
```

## iOS: archive, symbols, upload

```makefile
ios-archive:
	cd ios && LANG=en_US.UTF-8 pod install
	xcodebuild -workspace ios/APP.xcworkspace -scheme APP -configuration Release \
	  -destination generic/platform=iOS -archivePath $(ARCHIVE) archive CODE_SIGNING_ALLOWED=NO

ios-testflight: ios-archive ios-symbols
	xcodebuild -exportArchive -archivePath $(ARCHIVE) -exportPath build/export \
	  -exportOptionsPlist ios-export.plist -allowProvisioningUpdates
```

`ios-export.plist`: `method` `app-store-connect`, `destination` `upload`, `signingStyle` `automatic`,
`manageAppVersionAndBuildNumber` `true`, and your `teamID`.

`ios-symbols` walks the frameworks of the archive and copies the dSYM with the same UUID:

```bash
ids() { dwarfdump --uuid "$1" | awk '{print $2}' | sort; }
for framework in "$ARCHIVE"/Products/Applications/*.app/Frameworks/*.framework; do
  name="$(basename "$framework" .framework)"
  [[ -d "$ARCHIVE/dSYMs/$name.framework.dSYM" ]] && continue
  while IFS= read -r dsym; do
    if [[ "$(ids "$dsym")" == "$(ids "$framework/$name")" ]]; then
      ditto "$dsym" "$ARCHIVE/dSYMs/$name.framework.dSYM"; break
    fi
  done < <(find node_modules ios/Pods -type d -name "$name*.dSYM" -prune)
done
```

React Native and Hermes publish theirs apart, as `*-dSYM-release.tar.gz` next to their Maven artifacts:
download once per version and cache them. Debug builds swap the frameworks inside `Pods`, so take the
symbols right after a release archive.
