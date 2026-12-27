---
name: ci-cd
description: >-
  Decides how a repo should test, build and ship: how many CI jobs, whether CI
  needs Docker images, reusing a pull request's CI on deploy, building images
  once and pulling them, blue/green rollouts, migrations without downtime,
  self-hosted runners and full disks, and uploading an iOS app to TestFlight.
  Use when CI is slow, a runner hangs or fills its disk, a deploy causes
  downtime, a deploy job is skipped for no clear reason, or when designing a
  pipeline beyond the basic templates.
---

# CI/CD

The decisions behind a pipeline, with the reason for each, what it costs and when it does not
apply. They come from running small full-stack apps on one or two small servers with self-hosted
runners; a team on hosted runners needs fewer of them.

This skill decides. **github-actions** has the basic workflow files, **hetzner-deploy** the server
layout, and [reference.md](reference.md) the YAML and scripts for what follows.

## Start here

Three questions settle most of the design:

1. **How many jobs can really run at once?** With one runner, parallel jobs are only a longer queue.
2. **Where do images get built?** Not on the server that serves traffic.
3. **What happens to requests during a deploy?** If the answer is "a restart", decide whether that is acceptable.

Measure before changing anything: read the time of every step of the last few runs. The slow part is
often not the tests.

## Continuous integration

### One job when there is one runner

Splitting lint, backend and frontend into jobs only helps when they can run at the same time. On a
single runner each job repeats checkout, tools and services, and the jobs of different pull requests
interleave, so every pull request finishes late.

- **Cost:** a failure early in the job hides later ones. Put the cheap checks first.
- **Not for:** hosted runners, or several of your own. There, parallel jobs are the easy win.

### Run checks without building images

Lint and tests do not need the image that ships. Building, exporting and copying development images
was more than half of a CI run, and what filled the runner's disk. Running the tools on the runner,
with only the database in a container, cut that run to less than half.

- Read the tool versions from the Dockerfiles, so CI and production cannot drift.
- Keep one switch in the Makefile (for example `NATIVE=1`) so the same targets work both ways.
- Build the development images only when Docker or Compose files change.
- **Cost:** CI no longer proves that the production image builds. The deploy does, before it touches
  the live version, so a broken build delays a release but takes nothing down.
- **Not for:** apps whose system libraries differ from the runner's, or where a failed release build
  is expensive. Build the image in CI there.

### Check only what changed, and everything when unsure

A script maps changed paths to parts. Shared code, the root Makefile and the workflows select every
part that depends on them; if the list of changes cannot be read, run everything. Test the script:
a wrong mapping is a check that silently stopped running. Runs outside a pull request check it all.

### Make a failure impossible to hide

A shell loop over sub-projects returns the status of the **last** one. An aggregate `lint` target
built that way was green in CI while one part failed, and the deploy found out. Collect the failure,
or let `set -e` stop. After writing an aggregate, break each part once and see CI go red.

### Tests are slow for boring reasons

Before adding machines, profile. In one Django suite password hashing took most of the time: a fast
hasher in the test settings cut it to about a fifth. Elsewhere, a multi-gigabyte browser image was
being pulled to lint a handful of files.

### Cancel superseded pull request runs, never a rollout

`cancel-in-progress` is right for pull requests and wrong for deploys: stopped halfway, a rollout can
leave two versions running, or none. In a workflow called with `workflow_call`, `github.workflow`,
`github.event_name` and `github.run_id` are the **caller's**. A careless group in `ci.yml` can cancel
the deploy that called it.

## From merge to production

### Reuse the pull request's CI when the tree is identical

If the merged commit has exactly the same git tree as the head of the pull request, its CI already
tested this code. Compare tree hashes, wait if that run has not finished, and run CI again in any
other case: trees differ, no pull request, or a run that failed, was cancelled or is missing.

- **Cost:** some API logic to maintain, and it only pays when branches are up to date with `main`.
- **Not for:** repos where CI takes a minute. Run it again.

### Skipped jobs skip everything after them

When CI is reused, its job is skipped, and GitHub then skips every job that depends on it, directly or
not. Each later job needs a condition with a status function that names what it accepts:

```yaml
if: ${{ !cancelled() && needs.reuse.result == 'success' && (needs.ci.result == 'success' || needs.ci.result == 'skipped') }}
```

`always()` alone would deploy after a failed CI. The deploy job needs its own condition too.

### A separate lane for deploys

A second runner, with its own label, takes only deploy jobs, so a release never waits behind the CI
of other pull requests. It can live on the same machine.

- **Cost:** two jobs can run at once on that machine: size its memory and disk for both. The two
  runners may share a home directory: give each job its own `DOCKER_CONFIG`, and delete it.

### Build once, pull on the server

Build on a runner, tag with the commit SHA, push to a registry; the server only pulls. Compiling on a
small server takes the memory it needs to serve traffic, and rebuilding there can ship something
nobody tested. Rolling back becomes running the previous tag.

- Log out of the registry on the server after the pull. A job token expires, and a stale login makes
  later pulls answer "denied", even for public images.
- Values inlined at build time (a public site URL) belong to the image, not to the server's `.env`.
- **Not for:** a static site, or a single app on a server with room to spare. Building there is simpler.

### Blue/green when a restart is not acceptable

Two copies of each stateless service on fixed local ports, one live. The order is what matters:

1. Pull the new images.
2. Migrate once, as a one-off container. The container's entrypoint must not migrate.
3. Start the idle colour and wait until it is healthy. If it is not, remove it and stop: the live
   colour was never touched.
4. Point the proxy at the new colour first, and wait until its health checks have seen it.
5. Stop the old colour with a grace period, so requests in progress finish.

Databases and scheduled workers are not part of it: they must never run twice.

- **Cost:** memory for two versions during the switch, twice the ports, and a script worth rehearsing
  with a toy Compose file.
- **Not for:** internal tools where a few seconds of downtime bother nobody.

### Migrations the previous version can live with

During the switch, and after a rollback, old code runs against the new schema.

- Dropping or renaming takes two releases: add and write both, then remove.
- **A default in the ORM is not a default in the database.** Old code inserting a row does not know
  the new column, so a new `NOT NULL` column needs one in the database (`db_default` in Django).
- Mobile apps are an "old version" that lasts for months. Before removing an endpoint, check which
  installed versions still call it.

### Secrets per environment

Keep one source: the hosting platform's `production` environment, with credentials as secrets and
plain settings as variables. The deploy renders the server's `.env` from it, so nobody edits that file
by hand. Check that required names are present before connecting: some SSH actions only warn when the
key is empty, and the job goes on.

- One deploy key per repo, so one can be revoked without touching the rest.
- **Exception:** a credential that should not pass through CI can live only on the server. The deploy
  then checks that it exists, without printing it.

## Self-hosted runners

The machine survives the job, so whatever a job leaves is there for the next one: containers,
volumes, `ssh-agent` processes, keys, and files owned by root that the next checkout cannot delete.

### Disk: three layers, because each one fails

1. **In the job:** refuse to start above a limit, use a project name per run, and clean up with
   `if: always()`.
2. **After every job:** the runner's job-completed hook. It must always exit 0, or it fails a good job.
3. **On the host:** a scheduled cleanup, and a guard that starts it when the disk crosses a line.

The third is not optional. A full disk kills the worker while it writes its own log, so neither the
job's cleanup nor the hook runs, its containers stay up, and the runner looks online without taking
jobs. It needs a restart once there is space again.

- `docker/setup-buildx-action` creates a builder with a named volume of several gigabytes that Docker's
  prune commands leave behind. On a runner that survives, use the default builder.
- Delete by run id or by project, never "all unused volumes" on a machine that also holds data.
- Whatever else lives there goes down with the disk. Losing monitoring and CI together is the worst case.

### Memory

On a small runner the type checker can be the largest process. The same check used about half the
memory on one JavaScript runtime as on another: measure both before buying a bigger machine.

## Mobile: iOS to TestFlight

- **Ship the server first.** The new app calls endpoints that must already be live.
- **Archive unsigned, sign on export.** Signing the archive needs a registered device; an upload does not.
- Let Apple number the build (`manageAppVersionAndBuildNumber`).
- **Add the symbols of prebuilt frameworks.** Xcode collects only those it compiles; for the rest Apple
  warns "Upload Symbols Failed" and crashes inside them arrive without function names. Match by UUID,
  not by name: one library can be on disk in several builds.
- CocoaPods fails with a confusing Unicode error when the shell is not UTF-8. Set `LANG` in the target.
- "Upload succeeded" is not "installable": Apple still has to process the build.

This was run from a developer's Mac, not from CI.

## Merging and checking

- Merge with `gh pr merge --match-head-commit <sha>`: what goes in is what CI saw.
- "Merged" is not "deployed". Wait for the deploy, then request the real site.
- When a run is stuck, look at the runner before re-running: a queued job with an idle runner means the
  runner is broken, not the code.

## Sibling skills

| Skill | Role |
|-------|------|
| github-actions | Basic `ci.yml`, and every step through `make` |
| makefile-operations | The targets CI calls, and the native/Docker switch |
| hetzner-deploy | Server layout, shared proxy, first deploy |
| dockerization-template | Development images and Compose |
| env-secrets | Local, CI and production secrets |

## Additional resources

- Workflow, rollout, disk and symbol templates: [reference.md](reference.md)
