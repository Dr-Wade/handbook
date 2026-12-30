# Decisions

One dated entry per decision: what was decided and why. Newest last. Entries are not edited
after the fact; a decision that is reversed gets a new entry.

- **2026-11-03 — A handbook, public and personal.** Conventions were spread over each project's
  docs and had drifted apart (three different CI shapes for the same stack). They live here now,
  in one repo outside any org: the projects span several GitHub orgs, and a public repo can be
  read from all of them and could host reusable workflows that repos in any org can call
  (a private repo's workflows can't be called from another org). Anything naming a server, host,
  customer or person stays in the private infra repo.

- **2026-11-03 — The PR check takes under 2 minutes; the full suite runs on push and gates the
  deploy.** PR checks had grown to run every suite with coverage, E2E, Docker smoke builds and
  browser tests on every push, 5–15 minutes each, and PR runs were the bulk of the Actions bill.
  The PR check is now one job running only what the PR can break, without coverage; the full
  suite runs on push to `develop` / `main` and the deploy `needs:` it. Large projects work the
  same way (Rust, Kubernetes, Chromium, Node.js, CPython, GitLab): fast checks per PR, the full
  suite after merge, a red main stops the line.

- **2026-11-03 — No mandatory full gate before merge; an opt-in `full-ci` label instead.** A
  `ready-to-merge` gate running the full suite on every PR before merge was considered and
  dropped as too heavy for the risk: GitHub's merge queue needs Enterprise Cloud on private
  repositories and required checks need a paid plan, so the gate could not be enforced anyway,
  and the deploy gate already stops a broken commit from shipping. Risky PRs get the full suite on
  demand with the `full-ci` label.

- **2026-11-03 — Coverage is measured on push, not on PRs.** Instrumentation costs 10–20% of a
  test run, and a threshold only means something on the full suite, which the PR check no longer
  runs. Thresholds fail the push and block the deploy.

- **2026-11-03 — GitHub-hosted runners; build once, deploy by image.** Self-hosted runners were
  weighed against the minute budget: after the PR-check change every org fits its free minutes,
  and a self-hosted runner adds a machine to patch and a place for untrusted code to run. They
  are reconsidered only past the thresholds in `deploy.md`. Deploys pull a tested image from
  GHCR; Dokploy never builds from source, and production gets the image staging tested.

- **2026-11-03 — E2E: only what needs a browser, under 5 minutes, against the built app.** One
  project's Playwright suite took 26 minutes for 307 tests: one worker (Playwright's default on a
  2-vCPU private runner), the Vite dev server reloading every module in each test's fresh
  context, about 5 seconds per test with no sleeps anywhere. Locally the same tests ran 2.5×
  faster per test against `vite build` + `vite preview`, and 6× with 4 workers. Most of them
  checked one page against a mocked API, which is a component test's job. Hence the rules in
  `ci.md` § E2E: a budget, the built app, explicit workers, no retries, selection by app when the
  API is mocked, and Playwright only for what needs a real browser.

- **2026-11-03 — Merges in a row share a full-suite run; stacks merge from the top.** An agent
  that works through several issues overnight leaves several PRs, and merging them one after
  another ran the full suite once per merge (13–15 billed minutes each on one project), most of
  them for commits nobody would deploy. A concurrency group without `cancel-in-progress` keeps
  one run going and one waiting, the newest; a cancelled run counts as no verdict so a red-branch
  watcher can't be cleared by it. GitHub's stacked pull requests (generally available since
  2026-10-06) land a whole stack in one push when its top PR is merged.

- **2026-11-04 — New projects start from a template repository, not a CLI or shared packages.**
  Projects that started from an empty folder picked their own stack and had to be moved onto
  this one later. Three remedies were weighed. Versioned shared packages keep apps in sync, but
  they couple projects in different organisations and need release discipline: the one shared
  package that existed had gone stale and was overridden in every consumer. A scaffolding CLI is
  one more tool to maintain. A template repository (`Dr-Wade/starter`) is copied once and owned
  by the project from then on; projects may drift, which is acceptable, and a fix found in one
  project goes back into the starter so the next project starts with it. Its example runs through
  every layer because an agent follows working code more faithfully than prose; a fresh agent
  given only the starter scaffolded a project with it, and the gaps it hit were fixed in the
  starter's notes.

- **2026-11-04 — The stack moves to the current majors: Node 26, pnpm 12, TypeScript 7, NestJS 12,
  BullMQ 6, Vitest 5, ESLint 10, Sentry 11.** Taken together in the starter rather than project by
  project. TypeScript 7 costs three workarounds (root TypeScript 6 for typescript-eslint, a
  `vue-tsc` shim, a hey-api snapshot), recorded in `stack.md` with the condition that removes
  each. Prisma stays on 7: npm's `latest` tag points at an 8.0 release candidate.

- **2026-11-04 — Validation through NestJS's built-in Standard Schema support.** NestJS 12 validates
  parameters against a Zod schema given to the decorator and `@nestjs/swagger` 12 documents it,
  so the shared Zod schemas serve the API, the OpenAPI document and the client's forms with no
  DTO classes. class-validator would have meant a second definition of every contract, and
  nestjs-zod no longer adds anything (and had not declared NestJS 12 support).

- **2026-11-04 — PrimeVue held at 4.** PrimeVue 5 and its themes and icons moved to a commercial
  licence with a key per project, free only below a revenue, headcount and funding threshold
  that several projects exceed. Version 4 is MIT and what every project runs. Moving off it is a
  choice between licensing and another component library, to be made when 4 stops being enough.

- **2026-11-18 — A health check in every image; stop-first for anything that owns data.** A
  routine redeploy of one project's API returned 502 for about 10 seconds, dropping webhook
  deliveries along with user requests. Dokploy already deploys start-first by default, but
  without a health check Swarm treats a container as ready the moment it starts. An audit of 70
  Dokploy applications across three servers found only 10 images with a health check, Node
  services that ignored `SIGTERM` and were killed after the grace period, a Redis holding BullMQ
  queues on an anonymous volume, and every database and data volume on the start-first default,
  so two processes shared the same files during each redeploy. HTTP services now carry a
  `HEALTHCHECK` in the image and exit cleanly on `SIGTERM`; services that own data are set to
  stop-first explicitly and keep it on a named volume. The rules are in `deploy.md`
  § Redeploying without downtime.

- **2026-11-18 — Atlas verifies its own PRs; every image is built in GitHub Actions from shared
  workflows.** Dokploy still built 23 repositories from source on the production hosts, competing
  with the apps for CPU (one build took 21 minutes), while GitHub-hosted builds for all of them
  come to a few dollars a month above the free minutes. A self-hosted runner on the machine that
  runs Atlas was ruled out: it runs agents and is not amd64. PR verification moves the other way:
  Atlas's runner already runs each repo's `verify` commands and marks the head it verified, so the
  PR check on GitHub skips those heads and runs only for people's PRs. Release workflows call
  three shared reusable workflows in this public repository (publish, promote, deploy), so every
  repo in every org builds and deploys the same way, and the deploy-wait job runs on the 1-vCPU
  runner. The full suite on the merged commit stays on GitHub and still gates every deploy.

- **2026-11-24 — `atlas.json` only where there is something to verify.** Rolling `atlas.json` out
  to every repo Atlas works in turned up repos with nothing a command could check (Grafana
  dashboards and a compose file, a specs repo) and repos whose checks need a toolchain the runner
  may not have (dotnet, php). An empty or near-empty `verify` adds a setup step to every run and
  checks nothing, and a command missing on the runner is an infrastructure failure that fails the
  run outright. The rule is now: every repo with a PR check, or with a build, typecheck or tests
  the runner can run, has one; the rest have none until that changes.

- **2026-12-01 — UI gates in Atlas's verify: axe and visual baselines, not in CI.** A design pass
  on one app was checked by hand: two copies of the app side by side, the same pages screenshotted
  and diffed. It found a 3 px layout shift and a colour change nobody had asked for, and an axe
  check existed but ran only when someone remembered to start it. Both checks now run in
  `atlas.json#verify` on every Atlas PR, through one command that brings up a private sandbox.
  They stay out of GitHub Actions: they need the seeded app with its emulators or database, which
  the runner already starts for journeys, and on the runner they cost nothing. Baselines are kept
  per platform because Chromium draws text differently on macOS and Linux, and the runner is a
  Mac: one shared set would fail on one of them every time. The rules are in `ci.md` § UI gates.

- **2026-12-02 — Infisical holds every project's secrets; each app's config schema is the list.**
  Keyway stored the values for local development, but Dokploy cannot read it, so every deployed
  environment was a second copy kept by hand in Dokploy's UI, and `.env.example` a third. They
  drifted: a variable added in code reached one environment and not the other, and a deploy
  failed at run time instead of at deploy time. Self-hosted Infisical replaces Keyway because
  Dokploy (v0.30 and later) resolves its secrets natively as vault references, and Infisical syncs
  them to GitHub Actions secrets. One project per client, so a viewer identity never reads another
  client's secrets (scoped roles are a paid feature). The one gap, that Dokploy takes references
  one key at a time and Infisical has no Dokploy sync, is closed in the deploy action, not in each
  repo: a first version kept a names list (`env.keys.json`) in every repo with a CLI checking the
  code and the store against it, and was dropped after review as a custom layer the industry
  doesn't use. Apps validate their config at boot, the standard way, and deploys wait for the new
  commit to serve. Repos whose runtime settings live in Azure (app settings, Key Vault through a
  managed identity) or Dataverse stay there: moving them would add a copy, not remove one.

- **2026-12-03 — CI reads its secrets from Infisical over GitHub OIDC; GitHub stores none.**
  The first plan synced `ci:/<repo>` into each repo's GitHub secrets, which put one long-lived
  client secret in every repo, needed a sync and a folder per repo, and let a sync delete any
  GitHub secret it didn't hold. Organization secrets would have needed one sync per org, but
  GitHub's free plan doesn't share them with private repos. With OIDC the job's own token is the
  credential: nothing is copied, and the identity's claims limit logins to named repositories
  and their deploy branches. The Dokploy providers stay on universal auth: Dokploy's Infisical
  provider takes only a client id and secret.

- **2026-12-04 — UI gates without screenshot comparison; design-system lint in every app.**
  Committed visual baselines (2026-12-01) are dropped. Most changes to an app built by Atlas
  change how it looks on purpose, so a baseline diff was nearly always expected and would be
  approved without being read; one token change rewrote every image, twice, once per platform;
  and an agent seeing a failed baseline could not tell whether to update it or undo the design.
  What stays catches what can be decided without a reference image: axe on the running app,
  Atlas's UI check for what is visibly broken, and a lint block in the shared ESLint config for a
  colour that bypasses the tokens. The lint block uses ESLint's own rules (`vue/no-restricted-class`,
  `no-restricted-syntax`) rather than a package of its own. Two pieces of Atlas's console were
  left out: a contrast test on the tokens, since axe checks the colours actually drawn, and an
  advisory AI check for primitives overridden at a call site, too narrow to earn a run's time once
  raw colours fail lint. A rule against raw `<button>`s was tried and dropped: most are legitimate
  (menu items, rows that expand), and lint cannot tell them from a hand-made control.

- **2026-12-04 — OpenVue replaces PrimeVue; Reka UI is the fallback.** PrimeVue was held at 4
  (2026-11-04) because its next majors need a licence. The same app was rebuilt on three
  candidates and deployed side by side: OpenVue, Reka UI with a component layer of our own, and
  shadcn-vue. OpenVue, an MIT fork of PrimeVue 4.5, took its codemod and renames only, with no
  API differences: presets, `--p-` variables, `p-` classes and services carried over, so an
  org's existing preset and CSS keep its look. A tuned preset also answered the complaint that
  PrimeVue apps all look alike: most of that came from the default preset, not the library. Reka
  UI gave the cleanest re-theming per org and a smaller bundle, at the cost of owning every
  component, the data table included. shadcn-vue is Reka plus generated code to own, and its CLI
  and defaults needed the most fixing. OpenVue is younger than the library it forks, so Reka UI
  stays the fallback: move when OpenVue stops shipping releases, falls behind a Vue minor, or
  changes its licence.

- **2026-12-07 — One identity per app writes its head; tabs read «Page — App».** An org's apps
  had drifted: one with a full icon set and manifest, one with a single PNG, two with the
  browser's default globe, two sharing an identical icon, and titles in three formats (one app
  appended its environment, where a narrow tab cut it off). Each app now has an entry in one
  identity file next to the org's design tokens, and a Vite plugin generates the head and the
  files from it, so there is nothing left to copy by hand and nothing to drift. Icons are the
  org's mark recoloured onto one background per app, so the apps stay one family and remain
  distinguishable in a tab strip or on a home screen. The environment goes in front of the title
  (`[dev] `), where a tab still shows it.

- **2026-12-08 — The deploy checks the app's required variable names before it writes the env.**
  A variable a new release made required, set in no environment, took a staging deploy down to a
  health timeout: Dokploy reported the deployment done, the new container refused to boot, Swarm
  kept the old one, and the cause was only in the container's log. A per-repo check that logged in
  to the vault and compared names was written once and dropped: it copied the deploy action's
  vault code into the app. The action now takes the list itself (`required_env_file`) and fails
  before writing anything when the folder lacks a name. The list sits next to the workflows and a
  test ties it to the config schema; names only, since nothing in CI reads a value.

- **2026-12-15 — The `workflows-v1` tag exists and follows `main`; build secrets come from
  Infisical.** `ci.md` had always told repos to call the shared workflows at `workflows-v1`, but
  the tag was never made, so each repo pinned a commit of its own and fell behind. A tag that a
  person moves after each merge would fall behind the same way; a workflow moves it when the
  workflows change, and a change callers must follow is a new major rather than a moved tag.
  `publish-image.yml` took build secrets only from the caller's GitHub secrets, so a repo needing
  one (a token for a private design repo) had to store it in GitHub against `deploy.md`; it now
  logs in to Infisical with the job's OIDC token, as `deploy-dokploy.yml` does. That makes
  `id-token: write` a permission every caller grants; it went in with the tag's first move, and
  the repos already calling the tag were written to grant it.

- **2026-12-17 — Vitest's worker count is measured on the runner; shared workers release what
  each test made; `ATLAS_BOT_LOGIN` is an organisation variable.** An audit of the PR checks
  found three things. Vitest's default worker count, the cores minus one, is one worker on a
  private repo's 2-vCPU runner. Two workers took 35–45% off on two pinned laptop cores, but on
  the runner itself the gain ranged from a third off to 15% slower, and was nothing for most
  suites, so the count is set where a CI run shows the gain, not everywhere. A component suite
  sharing its workers (`--no-isolate`) kept every test's app alive, and its CI time grew three
  times faster than its tests once the workers reached the runner's 2 GB heap ceiling, while a
  laptop's 4 GB ceiling hid it; releasing what each test makes halved the suite on CI. And the
  skip for Atlas-verified heads named a repository variable that only one of the 21 repositories
  using it had set, so it never fired; an organisation variable reaches every repository of the
  org, private ones included on the Free plan, and a new repository needs nothing.

- **2026-12-17 — Images build beside the full suite; the suite gets as many jobs as its slow
  parts; setup is measured, not assumed.** A review of the projects' runs found that the longest
  wait between a merge and the deploy was scheduling, not slow tests: every image job started
  when the whole suite had ended, so build time was added to test time (85–380 s per project), and
  every full suite ran its lint, tests, browser tests and E2E one after another in one job
  (50–350 s more than its longest part). Images are now built beside the suite and pushed as
  `ci-<sha>`, a tag nothing deploys; once the suite passed, the deploy job gives them the commit
  and environment tags before it redeploys, so the deploy gate is unchanged and `<sha>` still only names an image that
  passed. A part of the full suite that takes more than about two minutes and needs nothing the
  others build is its own job; the PR check stays one job. Setup steps were timed in the same
  runs, and each rule in ci.md § Setting up a job replaces a step that cost 3–48 s per job: pnpm
  from its release instead of `pnpm/action-setup`, the lockfile checked against
  `minimumReleaseAge` once per run, Playwright's cached headless shell without apt, databases
  started in the background, image builds that keep their builder. The GHA layer cache exports
  `mode=min`: `max` took 43–153 s per build and paid back in a third of them. Health checks get a
  2 s start interval, since the first check came up to `--interval` after the app was ready.

- **2026-12-17 — A `main` that promotes `develop`'s tested images skips the suite.** A release
  whose tree is the tree a `develop` commit had already passed the suite there, and the images it
  deploys are the ones that did; running the suite again on `main` delayed production by 10
  minutes to tell nothing new, apart from tests that depend on the date or are flaky, which are
  bugs to fix. A `main` commit with a tree of its own (a hotfix) still runs the suite and builds.

- **2026-12-17 — The shared reusable workflows are retired; each repo holds its pipeline, shaped
  like the starter's.** They were made on 2026-11-18 so every repo would build and deploy the same
  way and a fix would land once. A month later three repos of about twenty-five called them, one
  pinned to a commit from before the tag existed, and the starter carried jobs of its own, so
  every project made from it did too. The rollout of the same day showed that sharing would not
  have saved much: what changed in each repo was its job graph, the split of its suite, its
  Dockerfile and the setup steps inside its jobs, none of which a reusable workflow can hold, while
  what it does hold came to a dozen lines around `build-push-action`. Its constraints made the
  pipelines that used it worse: every call is a job of its own (a re-tag became an extra job
  before the deploy), a caller grants permissions even to jobs that are skipped, and steps can't
  be shared. And a moving tag changes every repo's production release at once, run for the first
  time in a release after the merge. A repo's pipeline is now all in the repo, reviewed in its PRs
  and run first by its own runs; a convention change reaches the repos as one PR each, made from
  the starter's diff. Logic worth sharing is an action with versions that each repo pins, as
  `dokploy-deploy-action` already is. The `workflows-v1` tag no longer moves and stays for the
  repos still calling it until they move.

- **2026-12-20 — "Changed" is measured since the last success, not since the previous push.** A
  deploy that published the services changed by the push alone lost work twice in a row: a run
  whose E2E failed published nothing, the follow-up that fixed only the test was green but
  changed no service, and the merged change never reached staging until someone noticed it
  missing. Each service is now diffed from the commit it was last published from, read from the
  deploy runs, and any suite step that skips when nothing changed is diffed from its last pass,
  so a red run's changes ship with the next green push and never skip the tests that failed them.

- **2026-12-21 — An Atlas preview's `start` is one supervisor, and its health is the API's.** Two
  apps' previews reported healthy while every `/api/*` answered 502: their API was started in
  `prepare` with `nohup … &`, which exits at once under launchd on macOS (no console), and
  `healthPath` was `/`, which the dev server answers on its own. A third had the same recipe
  behind an Infisical pull that failed, because a machine identity has no default project. The
  API also ran on a fixed port, outside the process group the preview CLI tracks, stopped by
  `pkill -f`. A recipe now starts one supervisor that runs the built API, then the dev server,
  as its children and exits when either dies; ports are named and handed out by the CLI;
  `healthPath` is the API's health route through the proxy; the Infisical pull names its project.
  The rules are in `ci.md` § Atlas previews.

- **2026-12-21 — Forms, feedback, errors and logs have one standard.** A survey of the apps found
  four ways to build a form (a form library, two home-made composables, ad hoc refs), validation
  in the API only, the client only or both with different rules, four toast systems, five error
  body shapes and no request id anywhere, so a message a person saw could not be traced to a log
  line. One server logged its errors as plain text, which the error alert, reading JSON levels,
  never saw. The form library (FormKit) was where its app worked around its tools the most:
  attributes it owned and overwrote, a debounce tests had to wait out, a polling loop to know when
  validation was done, built-in messages in English. The standard (stack.md, Backend and
  Frontend) takes the best of what the apps already had: the starter's `useForm` on the shared
  Zod schema, a field that wires its control through a slot, a focus-taking error summary, one
  toast behaviour on vue-sonner behind the kit's `notify`, one action wrapper and a global error
  net, one error body with a request id, and one log line contract. A form library was kept out
  rather than spread: it would bring its own theme and validation to every app that uses the kit.

- **2026-12-28 — Every production release gets a SemVer version, its bump set by what it
  changes.** Releases were named by date, so nobody could say which release a bug arrived in or
  whether a release needed coordinating. The size of a release in lines or PRs was rejected as
  the measure: a one-line change can break an API, and forty fixes are still a patch. The bump is
  a label on each PR (no label is a patch), the release takes the biggest, and a label on the
  release PR overrules it. The tag is made by the release workflow after the production deploy,
  from the merged PR, by a sub-action of `dokploy-deploy-action` that each repo pins; working the
  version out never fails a deploy. No version file and no changelog in the repo, because either
  means a commit on `main` that `develop` must merge back. Conventional Commits with
  release-please was rejected: a release PR already exists, and a second bot would fight it.

- **2026-12-30 — No error tracker: Sentry leaves the stack.** It was in every project from the
  starter on, configured in one, and its reports were never opened. The logs already hold every
  unhandled server error with its stack, and an alert on them reaches a phone; a second copy in a
  tool nobody opens adds an SDK to three packages, settings to keep request data out of it, and
  yearly major upgrades. A self-hosted tracker with the same SDK (Bugsink, GlitchTip) was rejected
  for the same reason, plus a service to run. What is given up is the grouping of equal errors and
  "new since this release"; a log query that counts by message covers the first. Browser errors
  are the real gap, since they reach no server by themselves: an app that customers use posts them
  to its own API, which writes them to the log. To be reconsidered when there are more errors, or
  more developers, than reading the log can serve. One trap when removing it: Sentry's Node SDK
  listens for unhandled promise rejections, which keeps the process alive. An app that ran with a
  DSN needs a listener of its own, or Node exits on the first one.
