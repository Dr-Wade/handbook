# Deploy

GitHub Actions builds and tests; Dokploy runs the containers. A deploy ships an image that passed
the full suite, and nothing else.

## Environments

| Branch | Environment | Image tags |
|---|---|---|
| `develop` | staging | `dev`, `dev-<sha>` |
| `main` / `master` | production | `latest`, `<sha>`, and the release's `vX.Y.Z` |
| any, before the suite passed | none | `ci-<sha>` |

A project with a single environment deploys from `main` only. Releasing to production is a PR
from `develop` into `main` / `master`.

## The pipeline

```
push ─┬─▶ suite.yml (full suite) ───────────────────────────┐
      └─▶ changed services ─▶ image job per service ────────┴─▶ deploy job per service
                              build, push as ci-<sha>             re-tag ci-<sha> → <sha>, dev / latest,
                                                                  Dokploy redeploy, wait
```

- **The deploy `needs:` the full suite.** No path, manual trigger included, deploys code whose
  full suite did not pass. A `workflow_dispatch` input that skips tests or E2E is not allowed.
- **Images build beside the suite, not after it.** The image job does not wait for the suite:
  it pushes the image as `ci-<sha>`, a tag nothing deploys from, and the deploy job, which
  `needs:` both the suite and the image, first gives it the commit and environment tags
  (`docker buildx imagetools create`, a re-tag), then redeploys. Merge to deployed takes the longer of the two instead of their sum (85–380 s less per
  project). A red suite leaves a `ci-<sha>` image that nothing points at; `<sha>`, `dev-<sha>` and
  the environment tags only ever name an image whose suite passed. An image that needs
  something the suite produces (a bundle it uploads) is built as soon as the job producing it
  ends, still beside the rest of the suite.
- **Only the services that changed are published**, and "changed" means **since the commit that
  service was last published from** on that branch, not since the previous push. Diffing against
  the previous push loses work: a run whose E2E fails publishes nothing, and the follow-up that
  fixes only the test is green but changed no service, so the first change never ships. Read the
  last publish from the deploy runs themselves (the newest run on the branch, at an ancestor
  commit, whose deploy job for that service succeeded) and diff from there; with none found, or
  runs that can't be read, publish. A change to a shared package publishes every service that
  imports it.
- **A suite step that skips on "nothing changed" uses the same base**: the last commit where it
  passed, not the previous push. Otherwise a push that skips E2E would publish a pending change
  that failed it.
- **Images go to GHCR** as `ghcr.io/<owner>/<repo>/<service>`, tagged with the environment and
  the commit, built with Buildx and the GHA layer cache (`cache-from: type=gha,scope=<service>`,
  `cache-to: type=gha,mode=min,scope=<service>`). `mode=min` caches the final image's layers;
  `mode=max` also exports every intermediate stage, which took 43–153 s on every build and paid
  back in a third of them. Keep `max` only for an image whose intermediate install is reused on
  most builds, measured.
- **What changes on every commit comes last in the Dockerfile.** A build argument's value is
  part of the cache key of every `RUN` after its declaration, so the app version (the commit)
  is declared in the final stage, after the dependency layers; declared at the top, it re-ran a
  67–106 s dependency install on every commit. The dependencies are installed in a layer of
  their own from the manifests and the lockfile alone, so they are reused until those change.
- **Dokploy pulls the image**; it never builds from source on the server. A build there competes
  with the running apps for CPU and disk, and nothing tested what it built. Each service is one
  Dokploy application: source *Docker*, image `ghcr.io/<owner>/<repo>/<service>:<environment
  tag>`, registry credentials of a service identity (never a person's login), and *Autodeploy*
  off: the pipeline triggers the redeploy, Dokploy does not watch the branch.
- **Each repo's jobs are its own**, shaped like the starter's
  ([`ci.md`](ci.md#workflow-files)); what is shared is the deploy action, pinned by commit with
  its version in a comment, like every action from outside GitHub.
- **The redeploy is triggered with
  [`Dr-Wade/dokploy-deploy-action`](https://github.com/Dr-Wade/dokploy-deploy-action) and
  `wait_for_deployment: "true"`**: the pipeline goes red when the deployment itself fails, not
  only when the trigger does.
- **A publish is never cancelled half way** (no `cancel-in-progress` on deploy workflows): it
  would leave some services on the new version and some on the old. A newer push replaces the
  run still waiting instead (see [`ci.md`](ci.md#the-full-suite)).

## Build once

The image that passed staging is the image that reaches production. Promoting means re-tagging
the tested image (`docker buildx imagetools create`, or Dokploy pointed at the commit tag), not
rebuilding it from `main`: a rebuild can pull a different base image or dependency and ships
something nothing tested. Projects that still rebuild on `main` move to promotion when their
deploy workflow is next touched.

**A promotion does not run the suite again.** When `main` releases the exact tree a `develop`
commit had (a fast-forward, a release PR merged as is), and that commit's images carry
`dev-<sha>` (written only once its suite passed), `main` re-tags them and skips the suite: the
code it deploys already passed it, and the images are the ones that did. The release decides
this in a first job, from the tree and the registry; a `main` commit with a tree of its own (a
hotfix) runs the suite and builds as usual. What the skip gives up is a second run of tests that
depend on the date or are flaky, which ci.md asks to fix anyway.

## Configuration

- **One image for every environment.** Runtime configuration comes from the environment and,
  for the client, from `/api/config`. The only build argument is the app version.
- **Secrets and settings live in Infisical**, one project per client, a folder per repo and,
  when a repo deploys several apps, a subfolder per app (`/<repo>/<app>`) that imports the keys
  they share from `/<repo>/_shared`. Environments: `local`, `staging`, `production`, and `ci` for
  what GitHub Actions needs. **Identifiers** stay in Actions variables (`DOKPLOY_URL`,
  `DOKPLOY_<SERVICE>_APP_ID`, `INFISICAL_URL`, `INFISICAL_PROJECT_ID`).
- **The app's config schema is the list of its variables.** It is validated at boot (Nest
  `ConfigModule` with a schema, or zod in `config.ts`), and a missing required variable stops the
  process with its name. A setting that differs between environments (a mail sink, a mode, an
  outside system's URL) has no default, so a deployed app never runs silently on one. Adding a
  variable is a schema change plus a value in each environment's folder; an agent can do the
  first, a person does the second.
- **Dokploy's env is written by the deploy, never by hand.** Dokploy resolves Infisical secrets
  itself as `${{vault.<provider>./<folder>:KEY}}` references, one per key. Before each redeploy,
  [`dokploy-deploy-action`](https://github.com/Dr-Wade/dokploy-deploy-action)'s Infisical inputs
  write one reference per secret in the app's folder (names only, values never pass through the
  job). A variable with no value fails the deploy, not the running app: Dokploy refuses a missing
  reference, and the new container refuses to boot without a required variable while Swarm keeps
  the old one serving. `health_url` with `expected_commit` turns that into a red pipeline.
- **The deploy knows the names the app can't boot without.** They sit next to the workflows, a
  JSON array per deployed service (`.github/env-required/<service>.json`; a single-service repo
  may keep one `.github/env-required.json`), and a test checks each against the config schema's
  required keys, so the two can't drift. The deploy passes it as
  `required_env_file`: when the Infisical folder
  lacks one, the deploy fails naming it, before the env is written or the app redeployed. Names
  only: a value that is blank or invalid still shows as the app's own boot error.
- **CI secrets** live in Infisical's `ci` environment and GitHub stores none. A job logs in with
  its GitHub OIDC token (`permissions: id-token: write`, the identity in the `INFISICAL_IDENTITY_ID`
  variable) and reads them at run time with `Infisical/secrets-action`. `ci:/` holds what every
  repo of the project needs (`DOKPLOY_TOKEN`); a repo with secrets of its own gets
  `ci:/<repo>`, which imports `/`. The identity's OIDC claims name the repositories and the
  branches that deploy, so a workflow anywhere else can't log in.
- **A secret the image build needs** (a read-only token for a private git dependency, such as a
  company's private design repo) is a CI secret too, in `ci:/<repo>`. The image job reads it
  the same way and hands it to `build-push-action` as a BuildKit secret (`secret-envs`), never a
  build argument: a build argument stays in the image's history. The repo's own PR check and suite read it with
  `Infisical/secrets-action` in the job that installs.
- **Local development** reads `.infisical.yaml` at the root (instance, project, `local`, folder):
  `infisical run -- pnpm dev`, or `infisical export > .env`. There is no `.env.example`: the
  schema documents the variables.
- **Access**: a viewer machine identity per consumer (CI over OIDC, each Dokploy instance's
  provider, the agent runner's previews). A viewer reads the whole project, so a project never spans clients.
  Values are entered by people, in Infisical's UI; nothing prints one.

- **Routing** is the reverse proxy's job: `<domain>/api/*` to the API, everything else to the
  client container.

## Redeploying without downtime

Dokploy runs each application, and each database it manages, as a Swarm service. When an app's
*Update Config* is left empty, Dokploy deploys it **start-first** with rollback on failure: the
new container starts, and the old one is stopped as soon as the new one is *running*. Running is
not ready. Without a health check, the old container is stopped while the new one is still
booting, and requests fail for as long as the boot takes, migrations included: 10 seconds of
502s on a small API, webhooks and all.

- **The image carries a `HEALTHCHECK`** that asks the app itself whether it is ready
  (`/api/health` for an API, the index page for a client container). Swarm then waits for
  *healthy* before stopping the old container and sends it no traffic until then. It is in the
  image, not in Dokploy, so it is versioned with the code. Probe with something the image has:
  `node -e "fetch(…)"` in a Node image, `wget` in an Alpine-based nginx one, never `curl` by
  default. Give it a start period that covers the migrations, and a start interval of 2 s
  (`HEALTHCHECK --interval=30s --start-period=60s --start-interval=2s`): during the start period
  Docker checks every start interval, so the new container takes traffic about 2 s after it is
  ready rather than up to a whole `--interval` later (a deploy waited 56 s for its first check at
  `--interval=30s`). The start interval needs Docker Engine 25 or later on the server (an older
  engine ignores it) and Dockerfile syntax 1.6 or later where the file pins one: a
  `# syntax=docker/dockerfile:1.4` line refuses it as an unknown flag.
- **HTTP services keep start-first.** Dokploy's default already is; setting it explicitly
  (*Advanced → Swarm Settings → Update Config*,
  `{"Parallelism": 1, "Order": "start-first", "FailureAction": "rollback", "Monitor": 30000000000}`)
  documents the choice. A new container that never gets healthy is rolled back instead of taking
  over.

**Anything that owns data is set to stop-first, explicitly**:
`{"Parallelism": 1, "Order": "stop-first", "FailureAction": "pause"}`, and the same `Order` in
*Rollback Config*. Dokploy's start-first default applies to databases, Redis, object storage and
apps with a data volume too, so on every redeploy two processes open the same files for a few
seconds. A Postgres data directory, a SQLite file, an AOF or a search index does not survive that
reliably. The same goes for singletons that must never run twice: a sync service that keeps a
cursor, a scheduler, a bot polling for updates.

**A service that keeps state keeps it on a named volume.** An image that declares `VOLUME`
(Redis, Postgres) gets an anonymous volume per container otherwise, and the next container
starts empty. Redis for BullMQ also runs with `--appendonly yes`.

**The process stops when asked.** Swarm stops a container with `SIGTERM` and, 10 seconds later,
`SIGKILL`. A process running as PID 1 has no default action for `SIGTERM`, so unless it handles
the signal it is killed mid-request ("Exited (137)"). The entrypoint `exec`s the process
(`sh -c "migrate && exec node dist/main.js"`, not `… && node dist/main.js`, where the shell gets
the signal), and the app handles `SIGTERM` by closing (finishing in-flight requests and the
current job) and then exiting. A Nest app calls `app.close()` and then `process.exit()` itself:
Nest's `enableShutdownHooks()` re-raises the signal after closing, PID 1 ignores it, and any
timer or open handle left (a heartbeat, a metrics exporter) keeps the process up until the
`SIGKILL`. Dokploy's *Command* field is split on spaces into the entrypoint, without a shell:
`docker-entrypoint.sh redis-server --appendonly yes` keeps the image's entrypoint and PID 1;
a leading `exec` fails.

With start-first, the old and new versions of an app run side by side for a few seconds against
the same database, which is one more reason migrations stay backward-compatible (see below).

## Versions

Every production release gets a SemVer version: a `vX.Y.Z` tag on the commit `main` deployed, a
GitHub Release whose notes are the release PR's text, and the same tag on its images. A version
says what changed for the people and systems that use the project, never how much code moved:

| Bump | When |
|---|---|
| major | Something people or another system rely on breaks or goes away, or the release needs coordinated action: a removed field or endpoint, a changed contract with another repo, a migration that drops data. |
| minor | Something new a user can see: a feature, a page, a field. |
| patch | Everything else: fixes, polish, internal work, dependency updates. The default. |

- **The bump is a label on the PR into `develop`.** `release:major` or `release:minor`; no label
  is a patch. Whoever opens the PR sets it (the agent that built it, for an agent's PR), and
  review can change it.
- **A release takes its biggest change's bump.** The release PR names the version it will get in
  its title, `release: <repo> v1.4.0 (minor)`, and lists each PR with its bump. To overrule it,
  put a `release:*` label on the release PR itself; that label wins over the title.
- **The release workflow tags after the deploy.** `Dr-Wade/dokploy-deploy-action/version` with
  `mode: plan` works out the version early (images get the tag from it) and never fails, so a
  release never waits on its version; a final job with `mode: publish`, which `needs:` every
  production deploy, tags the commit and publishes the GitHub Release. A hotfix PR into `main`
  is versioned the same way, from its own label, a patch by default.
- **The tag is the version.** No version in `package.json`, no `CHANGELOG.md`: either would be a
  commit on `main` that `develop` then has to merge back. The GitHub Release is the changelog.
- **Before going live a project is `v0`.** It starts at `v0.1.0` and a major bump counts as a
  minor; going live is a person writing `v1.0.0` into the release PR title. A project that is
  already in production when it adopts this starts at `v1.0.0`.
- **A new repo starts with one tag by hand**, on the commit production runs, and the three labels
  (`release:major`, `release:minor`, `release:patch`). The action refuses to guess a first version.

## Rolling back

Redeploy the previous image: point the application at the previous release's `vX.Y.Z` (or `<sha>`) tag, or use
Dokploy's rollback. Then revert on the branch so the next push doesn't ship the bad commit again.
A database migration is written so the previous version still runs against the migrated schema
(add, then backfill, then remove in a later release).

## Runners

GitHub-hosted runners (`ubuntu-latest`) for everything. They are clean every run, need no
upkeep, and the PR check is designed to fit the free minutes.

A self-hosted runner is worth it only when, for two months running, an org goes past its free
minutes or deploy runs take longer than about 10 minutes. Even then:

- **Dedicated machine**, amd64, used for nothing else. Never a production Dokploy host (a build
  competes with the apps for CPU and disk, and a compromised job lands on production), never a
  developer machine that also runs agents.
- **Ephemeral runners** (a fresh runner per job), registered to private repositories only: a
  public repo's PR could run code on it.
- **Deploy-time jobs first.** The PR check stays on GitHub-hosted runners.

## Other targets

- **Firebase** projects deploy Hosting and Functions from the same gated pipeline, after the
  full suite with the emulator.
- **Desktop and mobile builds** run on release tags or on demand, not on every push: they are
  the most expensive runners (macOS bills at 10× the Linux rate).
