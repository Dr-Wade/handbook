# CI

Fast feedback on every PR, the full suite after merge, and nothing deploys unless the full suite
passed. This is how most large projects work (Rust, Kubernetes, Chromium, Node.js, CPython,
GitLab): a mandatory full run on every PR is the exception, not the norm.

## The model

| When | What runs | Budget |
|---|---|---|
| Every push to a PR | **The PR check**: lint, typecheck and tests of what the PR touches, no coverage | under 2 minutes, one job |
| A PR labelled `full-ci` | The full suite on that PR, on demand | as long as it takes |
| Every push to `develop` / `main` | **The full suite**: every test with coverage thresholds, E2E, image builds | as long as it takes |
| Deploy | Only after the full suite passed on that commit (`needs:`) | — |

**A red `develop` or `main` stops the line.** The deploy is already blocked by `needs:`; the next
work is reverting or fixing forward, before any new PR merges. Revert first when one commit is
clearly to blame and the fix is not obvious.

## Who verifies a PR

Atlas verifies its own PRs on its runner, where minutes cost nothing, and the PR check on GitHub
skips a head Atlas verified. GitHub's runners do what only they can: people's PRs, and the full
suite on the exact commit that deploys.

| Change | Verified by | GitHub minutes |
|---|---|---|
| An Atlas PR head that passed `verify` | Atlas's runner runs `atlas.json#verify` and posts the commit status `atlas/verify` | none: the PR check skips it |
| A person's PR, a person's push to an Atlas PR, Atlas's fix for a red GitHub check | the PR check | under 2 minutes |
| Every merge to `develop` / `main` | the full suite | as long as it takes |

- **Every repo Atlas works in has an `atlas.json`** whose `verify` lists at least what the PR
  check runs: lint, typecheck and the unit tests, plus the [UI gates](#ui-gates) for an app with a
  web UI. On the runner the whole unit suite is free, so list it rather than the affected subset.
  Set `"verifySkipsPrCheck": true`, and make the variable `ATLAS_BOT_LOGIN`, holding the bot's
  login, visible to the repo: once per org as an organisation variable shared with all
  repositories (private ones included, on the Free plan too), or on the repository itself when a
  personal account owns it. A repo made from a template does not inherit it. Unset, the skip never
  fires and every Atlas head runs the PR check on GitHub;
  `gh api repos/<owner>/<repo>/actions/organization-variables` shows whether a repo sees it.
  A repo with no PR check still gets one when it has something to check (a build, a typecheck, tests):
  `verify` is then the only check its changes get before merge. A repo with nothing to check
  (dashboards and compose files, specs) gets none, and neither does one whose checks need a tool
  the runner lacks: a missing command fails the run instead of sending it back for a fix.
- **The PR check opts in with a job-level `if:`**, which bills nothing when it skips:
  ```yaml
  jobs:
    check:
      # Skip a head Atlas verified (atlas.json#verifySkipsPrCheck); unset variable = always run.
      if: >-
        !(github.event.pull_request.user.login == vars.ATLAS_BOT_LOGIN &&
          contains(github.event.pull_request.body, format('atlas:verified {0}', github.event.pull_request.head.sha)))
  ```
  The marker names one sha, and the login test reads the PR's author, so a person's push or
  someone else's PR always runs the check.
- **What stays on GitHub**: image builds (the runner is a developer machine that runs agents,
  and not amd64; see [`deploy.md`](deploy.md#runners)), people's PRs, and the full suite. Verify
  runs on the runner's OS against the branch head; the full suite runs on Linux against the merged
  commit, and only it gates a deploy.

## Workflow files

Each file does one thing. A repo's own files hold its own test commands; everything generic is a
shared reusable workflow in this repository, called at the `workflows-v1` tag.

The tag follows `main`: [`workflows-tag.yml`](.github/workflows/workflows-tag.yml) moves it each
time a change to the workflows is merged, so a compatible change (a new optional input, a fix)
reaches every repo with no pin to move. A change a caller has to follow (a new required input, a
removed one, a permission the caller must now grant) is the next major: the same PR sets `MAJOR`
in that file to `v2`, `workflows-v1` stays where it was, and each repo moves when it adopts the
change. A repo that pins a commit instead, from before the tag existed, moves to the tag when its
workflows are next touched.

| File | Trigger | Does | Never |
|---|---|---|---|
| `pr-check.yml` | `pull_request` | The PR check, below | builds images, deploys, measures coverage |
| `suite.yml` | `workflow_call`, and the `full-ci` label | The full suite, below | pushes images, deploys |
| `release.yml` | push to `develop` / `main` | Calls the others in order: `suite.yml`, then [`publish-image.yml`](.github/workflows/publish-image.yml) per changed service, then [`deploy-dokploy.yml`](.github/workflows/deploy-dokploy.yml), or [`promote-image.yml`](.github/workflows/promote-image.yml) and a deploy for production | holds test or build steps of its own |

`release.yml` is the only file a push triggers. A repo whose full suite is still called
`build.yml` renames it to `suite.yml` when its workflows are next touched: "build" reads as the
image build.

```yaml
# release.yml, one image
on:
  push:
    branches: [ main ]
    paths-ignore: [ 'docs/**', '**/*.md' ]
concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false
permissions:
  contents: read
jobs:
  suite:
    uses: ./.github/workflows/suite.yml
  image:
    needs: suite
    permissions: { contents: read, packages: write, id-token: write }
    uses: Dr-Wade/handbook/.github/workflows/publish-image.yml@workflows-v1
    with: { service: app, tag: latest }
  deploy:
    needs: image
    if: vars.DOKPLOY_URL != ''
    permissions: { contents: read, id-token: write }
    uses: Dr-Wade/handbook/.github/workflows/deploy-dokploy.yml@workflows-v1
    with:
      dokploy-url: ${{ vars.DOKPLOY_URL }}
      application-id: ${{ vars.DOKPLOY_APP_ID }}
      infisical-url: ${{ vars.INFISICAL_URL }}
      infisical-project-id: ${{ vars.INFISICAL_PROJECT_ID }}
      infisical-identity-id: ${{ vars.INFISICAL_IDENTITY_ID }}
```

Both shared jobs log in to Infisical with the job's OIDC token (`id-token: write`, deploy.md
§ Configuration): the deploy for `DOKPLOY_TOKEN`, the image build for a secret it needs, such as a
read-only token for a private dependency (`infisical-ci-path` and `secret-envs`; the header of
[`publish-image.yml`](.github/workflows/publish-image.yml) has an example). A called workflow can
ask for no more than its caller grants, so the caller grants `id-token: write` to both even when
the build needs no secret.

A repo with no tests yet still has a `suite.yml`: its typecheck and build, so that a broken build
stops at the suite and not half way through a deploy.

## The PR check

- **One job.** GitHub bills every job rounded up to a whole minute, so three 20-second jobs cost
  three minutes and one 60-second job costs one. Split jobs only when one of them needs a
  different runner or a service container the others don't.
- **Only what the PR can break.** A "what changed" step diffs the PR against its base and sets
  flags; each later step runs only for its area. Changes to install inputs (lockfile,
  `package.json`, workspace file, tsconfig, ESLint config, workflows) run everything, still
  without coverage.
- **Lint the changed files only.** ESLint rules without type information are per file.
- **Typecheck what the PR touches**, or all of it when that is cheap; it catches what the
  affected-tests selection misses.
- **Affected tests only.** In order of preference: the tool's import graph
  (`vitest run --changed HEAD^1`), the workspace graph (`pnpm --filter "...[<base>]"`), or a
  directory mapping in the workflow when neither works (virtual modules, `.vue` files the graph
  walker can't read).
- **No coverage.** Instrumentation costs 10–20% and a threshold is only meaningful on the full
  suite; coverage is measured on push.
- **No E2E, no image builds, no browser component tests.** They run on push.
- **Cancel superseded runs**: a new push makes the run in flight worthless.
- **Skip docs-only changes** with `paths-ignore`.
- **Databases only when needed.** A Postgres or emulator service container starts only when a
  suite that needs it runs; otherwise it is a second job, path-filtered.

### Recipes

The merge commit and its parents, so `HEAD^1` is the base:

```yaml
on:
  pull_request:
    paths-ignore: [ 'docs/**', '**/*.md' ]

concurrency:
  group: pr-check-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 2
```

What changed, as step outputs. File names never go into a script through `${{ }}`: a PR names
its own files.

```yaml
      - name: What changed
        id: changed
        run: |
          files=$(git diff --name-only HEAD^1 HEAD)
          touched () { printf '%s\n' "$files" | grep -qE "$1"; }
          all=false
          if touched '^(pnpm-lock\.yaml|pnpm-workspace\.yaml|(.*/)?package\.json|tsconfig[^/]*\.json|eslint\.config\.js|\.github/workflows/)'; then all=true; fi
          echo "all=$all" >> "$GITHUB_OUTPUT"
          if [ "$all" = true ] || touched '^services/api/'; then echo "api=true"; else echo "api=false"; fi >> "$GITHUB_OUTPUT"
          printf '%s\n' "$files" | grep -E '\.(ts|vue|js|mjs|cjs)$' \
            | while IFS= read -r f; do [ -f "$f" ] && printf '%s\n' "$f"; done > "$RUNNER_TEMP/lint.txt" || true

      - name: Lint changed files
        run: xargs -r -d '\n' pnpm exec eslint --max-warnings 0 --no-warn-ignored -- < "$RUNNER_TEMP/lint.txt"
```

`xargs -r` matters: without it an empty list runs ESLint on the whole repo.

Related tests with Vitest:

```bash
pnpm exec vitest run --changed HEAD^1 --passWithNoTests
```

Vitest reruns everything when a file in `forceRerunTriggers` changed (by default any
`package.json` and Vitest/Vite config). Files the import graph can't see (a rules file read
from disk, a package consumed through its build) need their own flag that runs the whole suite.

**Vitest's workers on the runner: measured, not assumed.** Vitest defaults to the cores minus
one, which is one worker on a private repo's 2-vCPU runner. A second worker buys far less there
than on a laptop: the two vCPUs are likely hyperthreads of one core, and a database or an
emulator in the same job competes for them. Measured on CI across eleven repos (December 2026,
one run each against the median of the previous ones): about a third off for a Nest suite
waiting on Postgres, 10–30% off for three others, no change for most, and 15% slower for a
suite sharing the runner with the Firebase emulator. Set `maxWorkers` where a CI run shows the
gain, then at the root and again on each project that `extends` a file: such a project does not
take the root's value, so it stays on one worker, and on a machine with more cores Vitest refuses
to start when the values differ ("Projects … have different 'maxWorkers'").

```ts
import { availableParallelism } from "node:os";

// Vitest's default, cores − 1, is a single worker on the 2-vCPU runner.
const maxWorkers = process.env.CI ? availableParallelism() : undefined;

export default defineConfig({
  test: {
    maxWorkers,
    projects: [
      { test: { name: "node" } },
      { extends: "./services/client/vite.config.ts", test: { name: "client", maxWorkers } },
    ],
  },
});
```

A worker-count change is measured on the runner, never on a laptop pinned to two cores: in
that same audit two pinned laptop cores showed 35–45% off for suites that gained nothing on CI.
A project that can't run its files side by side (one database, one queue) says so itself with
`fileParallelism: false`.

`vitest run --no-isolate` roughly halves the time of a suite whose tests don't leak global
state. Try it per package; keep it only where the suite passes the same both ways and nothing a
test creates outlives it. In a shared worker, whatever a test leaves reachable stays until the
run ends: a mounted app, a Pinia, a query client, a server, a `vi.fn` whose implementation
closes over one of them (`@vitest/spy` keeps every mock it ever made, `restoreAllMocks`
included). It adds up file after file, and once a worker nears V8's heap ceiling (about a
quarter of the machine's memory: 2 GB on the runner, 4 GB on a 16 GB laptop) the suite spends
its time collecting garbage, so the leak shows on CI first. Release them after each test:
unmount, dispose the Pinia and unset the active one, give a test query client `gcTime: Infinity`
(its 5-minute timer holds the client), close servers, let a fetch stub drop its handler when its
test ends. The check is a run under the runner's ceiling, which must pass:
`NODE_OPTIONS=--max-old-space-size=1024 CI=1 pnpm test`.

## The `full-ci` label

For a PR that is risky enough to deserve the full suite before merge: a migration, a large
refactor, a dependency major. Adding the label runs it; pushes while the label is on run it
again. It costs nothing unless used.

```yaml
on:
  pull_request:
    types: [ labeled, synchronize ]

jobs:
  full:
    if: >-
      (github.event.action == 'labeled' && github.event.label.name == 'full-ci') ||
      (github.event.action == 'synchronize' && contains(github.event.pull_request.labels.*.name, 'full-ci'))
    uses: ./.github/workflows/build.yml
```

A project may also escalate by path (database migrations run the full suite without a label),
as long as ordinary PRs stay under 2 minutes.

## The full suite

- Every test, with **coverage thresholds**. A threshold fails the push, not the PR.
- E2E (Playwright) against the built app.
- The images the deploy will ship, built once (see [`deploy.md`](deploy.md)).
- It is a reusable workflow (`build.yml` with `on: workflow_call`) that the deploy workflow
  calls, so the gate and the deploy can't drift apart.
- **Merges in a row share a run.** One concurrency group per branch, without
  `cancel-in-progress`: a running suite is never stopped, at most one run waits behind it, and a
  newer push replaces the waiting one. Four merges in a row cost two suites, not four. The
  commits in between get no verdict and can't be deployed; the newest one is what deploys anyway.

  ```yaml
  concurrency:
    group: full-${{ github.ref }}
    cancel-in-progress: false
  ```
- **A cancelled run is no verdict.** Anything that reads CI results (a deploy gate, a red-branch
  watcher) treats a commit whose run was cancelled as untested, never as green.

## E2E

Playwright is the most expensive suite per test, so it holds only what needs a real browser.

- **What earns a Playwright test**: a journey across pages, layout at a breakpoint, a browser API
  (file picker, camera, clipboard, service worker), an auth redirect, a payment or signature
  flow, and a few smoke tests against the real API and database. A page's behaviour against a
  mocked API is a component test (Vitest + Vue Test Utils): milliseconds instead of seconds.
- **Budget**: the whole E2E suite stays under 5 minutes on the CI runner. Past it, move tests
  down a layer before reaching for more machines.
- **Against the built app** (`vite build` + `vite preview`), never the dev server. The dev server
  serves hundreds of unbundled modules and each test's fresh browser context reloads them all:
  the same tests ran 2.5× slower per test on it.
- **Workers set explicitly.** Playwright defaults to half the cores, which is 1 worker on a
  private repo's 2-vCPU runner: the suite then runs serially. Tests are isolated per browser
  context so they can run in parallel; when a shared fake backend prevents it, start one per
  worker.
- **No retries.** A retry hides a flaky test and doubles the cost of a real failure.
- **Run what the change can affect.** E2E against a mocked API only runs for the apps whose code
  changed: the selection is exact, since nothing else reaches the browser. E2E against a real
  backend runs when anything it exercises changed.
- **Shard last.** Each shard pays checkout, install and browser setup again.

## UI gates

Every app with a web UI has three, and none of them compares screenshots:

- **Design-system lint**: the `ui` block of [`@drwade/eslint-config`](https://github.com/Dr-Wade/eslint-config)
  fails on a colour typed in place of a token (a Tailwind palette class such as `text-gray-500`,
  an arbitrary `bg-[#1f2937]`, a `"#fff"` in code). It runs in `pnpm lint`, so the PR check sees
  a person's change and `verify` sees Atlas's. The file that defines the tokens is exempted in the
  project's ESLint config, and a fixed colour that must not follow the theme (a QR code) is
  disabled on its line with the reason.
- **Accessibility**: axe (`@axe-core/playwright`, WCAG 2.1 A + AA, contrast included) on every
  page each role works on, at desktop and phone width, in each theme the app has, plus the states
  a page alone does not show (an open dialog, a menu, a search with results). A violation fails
  the gate. A disabled rule carries its reason on the line above it. Axe's contrast rule checks
  the colours actually drawn; there is no separate contrast test on the tokens.
- **Atlas's UI check**: after the code review, an agent opens the screens the change touches at
  desktop and phone width and sends back what is visibly broken (cut-off text, a control that does
  nothing, console errors), never taste. It needs nothing in the repo beyond what Atlas needs to
  show the app: a preview recipe or an `atlas.json#sandbox`.

How axe runs:

- **In Atlas's `verify`, not in a workflow**: it needs the seeded app, which the runner already
  knows how to start, and on the runner it costs nothing.
- **One command, one private copy of the app**: `pnpm test:gates` picks free ports, starts the
  app's services on them (its own database, through the `atlas.json#sandbox` recipe where the
  project has one), seeds and signs its users in, runs axe and stops everything it started, so
  worktrees running it at once never collide. Exit 0 passed, 1 a gate failed, 3 the environment
  did not come up; `verify` lists it with `"retryOn": [1]`, so a broken environment fails the run
  instead of burning fix rounds. Where there is a sandbox, the same Playwright config is a
  `sandbox.scripted` check too, so journey rounds run it against the sandbox.
- **Tests that need a database get a private one in `verify`** the same way (the starter's
  `scripts/with-services.mjs <command>`): never the developer's, never a shared port.
- **The starter has all of it**: the `ui` block in `eslint.config.js`, `e2e/gates/`,
  `scripts/services.mjs` and the `atlas.json` entries.

## Coverage

Coverage is a signal, not a merge gate. Thresholds live in the full suite; a PR can show a
coverage report as information. Exclude wiring (bootstrap, config, auth glue, health) from the
measured set rather than writing tests for it.

## Flaky tests

A flaky test is fixed, not retried and not marked slow. A test that needs a timeout or a sleep to
pass is wrong: inject the clock. A quarantined test carries the issue number and the reason on
the line above it.

## Minutes

Private repositories on a free org get 2,000 Actions minutes a month; public repositories are
free. The number of runs is what drives the bill, and runs scale with pushes:

- **Commit often, push once per finished unit of work.**
- **Every job costs at least a minute**, even one that does nothing: fewer, longer jobs beat many
  short ones.
- **A workflow that only needs to run for some paths says so** with `paths` / `paths-ignore`.
- **Scheduled workflows are budgeted** like pushes: a nightly run is 30 runs a month.
- **Merge a stack from its top PR.** With GitHub's stacked pull requests, merging the top PR
  lands every PR below it in one push: one full-suite run. Merging them one by one runs the full
  suite per PR, and GitHub's rebase of the PRs above reruns each of their PR checks.
- **An agent asks before a push that starts a billed run**, and says what it costs.

## What we don't use

- **GitHub merge queue**: on private repositories it needs GitHub Enterprise Cloud.
- **Required status checks / rulesets**: on a free org's private repositories they need a paid
  plan. The deploy gate (`needs:`) is the hard gate instead; merges are guarded by review and,
  where an agent merges, by the agent's merge policy.
- **Self-hosted runners for PR checks.** See [`deploy.md`](deploy.md#runners).
