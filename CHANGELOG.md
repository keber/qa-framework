# Changelog

All notable changes to `qa-framework` will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

---

## [1.14.0] - 2026-12-10

### Added

- **Rule 13: ADO work item full-content read (BLOCKING).** Both agent rule files
  (`.claude/rules/qa-framework.md` and `.github/instructions/qa-framework.instructions.md`)
  now require reading a work item in full before any conclusion about it - Type, Title,
  State and Reason, every content field (Description, Repro Steps, Acceptance Criteria),
  every embedded or attached image, every comment, and the parent/child hierarchy - as
  defined by the shipped `qa-ado-integration/references/ado-workitem-full-read-protocol.md`,
  which the rule names at its installed path. A sub-agent's conclusion without the full
  read is provisional. Two consumer projects had hand-added this rule.
- **Rule 14: PowerShell authorization travels to sub-agents (BLOCKING).** When the
  project authorizes PowerShell for its QA scripts the agent may run it, and it must copy
  that authorization verbatim into every sub-agent prompt: sub-agents do not inherit it
  and otherwise refuse the work. Grants nothing when the project has not authorized
  PowerShell. The Claude Code dispatcher protocol carries it in the worker prompt.
  Rules are appended, so rules 0 to 12 keep their numbers.
- **Framework-owned header in both rule files.** Each file now says that upgrade
  overwrites it (an edited copy is backed up under `.claude/qa-framework-backup/`) and
  that project rules belong in `.claude/rules/<project>.md` or
  `.github/instructions/<project>.instructions.md`.
- **Cross-module and cascading-field dependency discovery (module analysis and specs).**
  New section 2.7 of `skills/qa-module-analysis/references/exploration-checklist.md`,
  linked from Phase 2 and Phase 4 of the skill: for every dynamic field, identify what
  feeds its options, exercise the driver with 2-3 values and the network capture,
  record the real endpoint, and find the validity condition of the upstream record when
  the data comes from another module. Findings become a business rule of the new type
  `Dependency` (depends on, scoping field, upstream validity condition, real endpoint
  observed, values tried) in `spec-file-formats.md` and `qa-spec-generation`, and a row
  of a new "Upstream dependencies" table in the `04-test-data.md` format. New
  anti-pattern in both skills: declaring a field empty or unused after one value.
- **ADO Conditional Access warning.** `qa-ado-integration` explains error `VS403463`
  (an Entra Conditional Access policy rejected the network or device; the PAT is not the
  cause and regenerating it does not help), how to read the `X-TFS-ServiceError` header
  in PowerShell 5.1 and 7, and what to do, with a troubleshooting row. The skill also
  states its direction: local to ADO only; execution results are pulled by the
  `qa-reporte-ejecucion` agent.
- **Folder guide.** `docs/folder-structure-guide.md` (installed as
  `qa/QA-STRUCTURE-GUIDE.md`) shows the `historical/sprint-{N}/` tree and the three
  sprint closeout documents, separates them from the run-level execution report, and
  adds a "Project additions" section: project rules go in `.claude/rules/<project>.md`
  and `.github/instructions/<project>.instructions.md`, project documents in
  `qa/00-standards/`, instead of framework-owned files that `upgrade` overwrites.
- **`upgrade` keeps every project edit to a framework-owned file recoverable (WP5.3).**
  The skills, `.claude/commands/qa-*.md`, `.claude/rules/qa-framework.md`,
  `.github/instructions/qa-framework.instructions.md` and `qa/QA-STRUCTURE-GUIDE.md` are
  still overwritten, so framework improvements keep arriving, but only after an ownership
  check:
  - A file equal to a version the framework shipped (BOM, CRLF and the rendered version
    number ignored), or carrying an intact generated marker, is overwritten as before.
  - Any other file is the project's edit (including a hand-written command): it is copied
    to `.claude/qa-framework-backup/upgrade-to-<version>/`, under its relative path without
    the leading dot (`.claude/rules/qa-framework.md` -> `claude/rules/qa-framework.md`),
    then overwritten, and `upgrade` warns with the backup path. No agent loads that folder.
    A folder that already exists is never reused (`-run2`, `-run3`, ...), so no backup is
    overwritten; a run with nothing to back up creates nothing.
  - `TRIAGE.md` in that folder lists, per file, the lines the project added to the
    shipped version it came from (the closest by line overlap, named in the report), to
    decide line by line: already in the framework, move to a project-owned file, or
    propose upstream. Characters outside ASCII and Latin letters appear as `<U+XXXX>`.
    Every block of quoted project lines is a fenced code block, so the project's own
    headings (`## ...`, `# ...`) never compete with the report's per-file headings; the
    fence is one backtick longer than the longest backtick run in the block (minimum 3),
    so quoted ```` ``` ```` fences cannot close it.
  - Every path that removes or moves a project file goes through the same backup first,
    and the change happens only once the copy (`COPYFILE_EXCL`) has succeeded; if it
    fails, the file is left untouched and `upgrade` exits with an error. This covers
    removing a QA-only `.github/copilot-instructions.md` and stripping the QA section
    from one with custom content (both listed whole in `TRIAGE.md`, since that file has
    no shipped baseline), and the v1.5.x and v1.6.x layout migrations that move
    `qa/07-automation/` files and folders and pre-v1.7.0 test plans (backed up as they
    were, and listed in `TRIAGE.md` with their new location).
  - A marker-less agent is now backed up to the same run folder
    (`claude/agents/<name>.md`) instead of `.claude/qa-framework-backup/agents/`; backups
    already there stay where they are.
  - What was shipped comes from `scripts/lib/ownership-manifest.json` (about 30 KB): whole
    file and per-line hashes of every released version of each file, generated from the
    release tags by `npm run build:ownership-manifest` (a repository script, not
    published; `upgrade` never runs git). A test fails until it is regenerated after any
    change to a skill, one of those templates, the guide or the command text.
- **Generated commands carry the ownership marker** (`<!-- qa-framework:generated
  sha256=... -->`), like the agents since 1.14.0-rc.6.

- **Credential policy for Azure DevOps access (guidance).** New reference
  `skills/qa-ado-integration/references/credential-policy.md`, linked from the skill:
  three tiers by lifetime and blast radius (identity: the organization-wide PAT;
  context: non-secret project and variable names, versioned in
  `qa/qa-framework.config.json`; secrets: per-project values), where each tier lives on
  a developer machine and in CI (process environment variable, file outside the
  repository or gitignored, vault or pipeline secret), least privilege, rotation and
  revocation, and hard rules (no secret persisted as a user environment variable, no
  credential file copied into a worktree, variables reported by name, never by value).
  It defines the read/write split: `ADO_PROJECT_READ` / `ADO_PROJECT_WRITE` for the
  target projects and `ADO_PAT_READ` / `ADO_PAT_WRITE` so read-only tooling never holds
  write scope, with `ADO_PROJECT` / `ADO_PAT` set per process as the fallback the
  current scripts read. The shipped ADO scripts now read the write variables (see
  "ADO scripts: read/write credential split" under Changed).
- **ADO: `publish-results.ps1` and idempotent `create-issue.ps1`.** Verified with mocks
  only; real Azure DevOps verification pending.
  - `integrations/ado-powershell/scripts/publish-results.ps1` publishes manual results
    from a JSON file (outcome and comment per test case or test point) as a test run
    bound to the suite's test points, the way the Test Runner does: it reads the points
    (following `x-ms-continuationtoken`), creates the run, records the outcomes and
    closes the run. Everything is validated before the first write (outcomes, plan and
    suite, exactly one point per test case); points that already have an outcome stop it
    before a run is created unless `-Force`; a failure after the run exists names the run.
  - `integrations/ado-powershell/scripts/create-issue.ps1` creates a Bug (or Issue) only
    when no item for the same defect exists: a WIQL search by exact title and type, or by
    a stable `-DedupKey` stored as a tag (checked exactly after the search), returns the
    existing item instead. Supports priority, tags, area, iteration, Tested By and
    Related links.
  - Both have `-DryRun` (prints and returns every request, sends nothing, needs no PAT),
    send every request through one `Invoke-AdoRest` function (UTF-8 byte bodies, UTF-8
    decoded responses, Authorization never printed) and prefer
    `ADO_PROJECT_WRITE` / `ADO_PAT_WRITE`. Documented in
    `skills/qa-ado-integration/references/scripts-and-config.md` and the integration
    README; `test/ado-powershell.test.js` covers them with mocked HTTP.
- **PR review rubric template: `qa/00-standards/pr-review-rubric.md`.** What QA
  certifies when it approves a pull request: the work item (not the PR) as the review
  unit, criteria with citable codes in three escalation levels (Blocking -> Waiting for
  author, Warning -> approve with a warning, Informational -> measured only), promotion
  by team agreement, a suspended-criteria table with the reason and the condition to
  resume, vote and comment rules (one comment per PR; a warning comment is published
  Closed or Resolved where policy requires resolved comments, or it blocks the merge),
  and a review report template that keeps "Observations for QA" and "Limitations of
  this analysis" apart from the verdict. `init` installs it when missing and `upgrade`
  delivers it to existing projects when missing; neither ever overwrites it (a
  `STANDARDS_DOCS` entry). The `qa-ado-integration` skill points to it.

- **Fourth defect category: `qa/06-defects/recommendations/`.** For findings that
  violate no business rule (technical debt, usability, accessibility, testability,
  latent risk). A recommendation has its own `REC-{PREFIX}-NNN` numbering, never
  justifies a `test.fail()` or a defect marker and is not opened as a Bug; a defect
  reclassified as a recommendation leaves its `DEF-` number retired. `init` creates the
  folder with a README; `upgrade` adds it to existing projects that have `06-defects/`
  (only a missing folder or README is written, nothing existing is touched) and skips it
  when the project already keeps the same category in `06-defects/improvements/`.
  Rule 8 of `qa-framework.instructions.md` and `.claude/rules/qa-framework.rules.md`,
  `qa-automation` (Step 4b and `references/defect-polarity.md`), `qa-maintenance`
  (`references/update-rules.md`), `qa-test-cases`, `qa-test-stabilization`, the defect
  report template, the `AGENTS.md` template, the `qa-reporte-ejecucion` agent and the
  docs now list the four categories. The folder list and READMEs live in
  `scripts/lib/defect-categories.js`, shared by `init` and `upgrade`.
- **`qa-framework clock`: real date and time from the OS clock.** Agents have no
  perception of the current date and invent one when a report needs a stamp. The new
  command prints the OS time in an explicit IANA time zone and always names it
  (`--tz`, else `QA_TIMEZONE`, else the OS zone; an invalid zone is an error, never a
  silent fallback); `--date` prints `YYYY-MM-DD`, `--json` the full record. It is fully
  offline: it reads the OS clock only and loads no network module (a test reads the
  source to keep it that way). Ships with the package CLI, so there is
  no scaffold file to upgrade. Documented in `qa-maintenance`, `qa-test-stabilization`,
  the `AGENTS.md` template (rule H1) and the `qa-reporte-ejecucion` agent.

- **Opt-in Playwright projects in the automation scaffold.** Suites that write, slow
  suites and the login flow (`*.writes.spec.ts`, `*.slow.spec.ts`, `*.login.spec.ts`)
  run in the projects `writes`, `slow` and `login-flow`, which `npm test` never
  registers: they run only with `npm run test:<name>`, `--project <name>` or
  `QA_RUN_<NAME>=1`. Every lane project ignores those suffixes. The new
  `e2e/scripts/run-opt-in.js` launcher starts Playwright with `spawnSync` and no shell,
  so the npm scripts work the same on Windows and Linux. The config writes the
  selection back to the environment so Playwright workers register the same projects
  (`resolveOptInProjects()` and `optInEnvVar()` in `global-setup-guards.js`). New
  projects get the `test:login-flow`, `test:writes` and `test:slow` scripts from `init`;
  `upgrade` never edits `package.json` and prints the lines to add instead.
- **Login only in global setup.** `global-setup.ts` is documented as the only place a
  login happens, in a browser that records nothing; tests start from the lane
  `storageState`, so credentials and the login request never reach a trace, video or
  screenshot. The `setup` project records nothing. `fixtures/auth.ts` `loginAs()` is
  now only for tests of the login flow itself: it refuses to run, before touching the
  page, in a project that records trace, video or screenshot, or outside a running test
  (`capturedArtifacts()` is exported). Guide in `qa-automation`
  (`references/session-and-opt-in-projects.md`).
- **`upgrade` reports in-test logins.** Every `loginAs(` call outside a
  `*.login.spec.ts` is listed with file and line ("Login safety"). While any exists, a
  pristine `fixtures/auth.ts` is not refreshed, so those tests keep running until they
  move to `storageState`. `run-opt-in.js` is delivered per file: installed when absent,
  refreshed when pristine, kept with a warning when edited. A pristine
  `playwright.config.ts` is not refreshed while a spec under `tests/` already ends in
  `.login.spec.ts`, `.writes.spec.ts` or `.slow.spec.ts`, because the new config would
  silently move it out of the default suite; the files are listed with what to do. In a
  project without lane scripts this keeps the whole older setup.

- **`AGENTS.md` review-rulebook template (`qa/00-standards/agents-md-template.md`).** The
  ten-section structure that several projects converged on independently: security (`S*`),
  character encoding, assertion integrity (`A*`), specification traceability (`T*`),
  framework structure (`E*`), verification tools (`H*`), scope restrictions (`L*`),
  automation (`P*`), commit messages (`C*`) and "what NOT to report as a finding", an
  anti-noise table for recurring false positives from AI reviewers. Automation carries a
  tracked exceptions register: no exception without an ID, a live-verified justification
  and a new-callers clause, so reviewers stop re-reporting known exceptions. English with
  `{{PLACEHOLDER}}` values. `init` installs it under `qa/00-standards/` when missing and
  points to it from `qa/AGENT-NEXT-STEPS.md`; it never writes a root `AGENTS.md`, which
  several coding agents load automatically and which belongs to the project. `upgrade`
  delivers the template under `qa/00-standards/` to projects that do not have it, never
  overwrites an existing copy and never creates or edits a root `AGENTS.md`.
- **Defect-suite polarity helper (`qa/07-automation/e2e/fixtures/defects.ts`).** A test
  asserts what the specification requires; when an open defect makes it fail, it is
  marked instead of being bent to the current behaviour, so the run stays green while
  the defect reproduces and goes red the day the behaviour changes.
  `expectOpenDefect(id, reason, assertions)` marks the test as an expected failure only
  when an assertion fails, rethrows an `InfraError` unmarked and fails with
  `<id> no longer reproduces` when every assertion passes; `openDefect(id, reason)` is
  the bare `test.fail` marker; `InfraError` separates session, availability,
  response-shape, timeout and selector failures from product defects. Both markers
  refuse to hide a failure that happened before them. `DEFECTS_DIAG=1` disables the
  markers to confirm a test fails because of the defect. TypeScript, no new dependency.
  Guide in `qa-automation` (`references/defect-polarity.md`, prescribed order and
  example); the skill now points API tests to `qa-api-integration`. `init` installs the
  helper; `upgrade` delivers it to projects that do not have it and never overwrites a
  project's own `defects.ts`. The `00-standards` table of the folder-structure guide
  now lists `write-safety-policy.md` and `api-testing-conventions.md`.
- **`qa-performance-k6` skill and k6 load scaffold (`qa/07-automation/load/k6/`).** A tenth
  skill, an optional stage with no pipeline order dependency, for targeted performance runs
  of one or a few named endpoints: single-endpoint timing, or baseline vs candidate under
  concurrent load. It carries the ISTQB (CT-PT) framing: the test type named before the run
  (`testType` is required); percentiles and throughput, never the average alone; exit
  criteria declared before the run, with their source, never fitted to the result; baseline
  vs candidate with a declared comparison criterion; the data volume behind each result;
  server-side monitoring. It implements sections 6 and 7 of the write-safety policy instead
  of restating them, and the runner enforces them before k6 starts: the plan's `baseUrl`
  must be on the host of `project.qaBaseUrl` and never contain `prod`; a write endpoint
  (POST, PUT, PATCH, DELETE; a POST may be declared a query with who confirmed it and how)
  runs as one call unless the plan carries a `concurrentWrite` authorization from the write
  approver, dated the day of the run, with a cap on VUs and on iterations or duration that
  the load must respect, the records it leaves behind and where the confirmation is
  recorded; a plan with any write runs only with `--allow-writes`; a write names its write
  catalog entry. Each refusal names the rule and the policy section. Credentials never go in
  a plan: `auth.sessions` names an environment variable or a gitignored file (the runner
  refuses a session file that git does not ignore), values reach k6 only through the child
  process environment and are never printed. Without k6 the runner stops and installs
  nothing. The report (summary against the exit criteria, baseline vs candidate,
  configuration, per-endpoint avg/min/med/p90/p95/p99/max and throughput, status codes,
  checks, global metrics, limitations, all metrics, the plan) marks an endpoint with any
  failed call as INVALID, never met; it is rebuilt from saved files with `build-report.js`.
  The k6 script imports no remote module. `init` installs the scaffold and the skill;
  `upgrade` delivers the skill and its `/qa-performance-k6` command to existing projects,
  but not the scaffold (the skill says how to copy it from the package). Ported from the
  k6 performance skill written by `marcela.berriosc` in a consumer project; its
  project-specific acceptance criteria were not carried over.
- **`qa-api-integration` skill and API testing conventions (`qa/00-standards/api-testing-conventions.md`).**
  A ninth skill, for the API track of stage 5 (automation; not a new stage), written
  against the integration scaffold and the write-safety policy as they ship: adding a read
  endpoint (append at the end when ids follow catalog order; stable ids derived from the
  route for generated catalogs); the response contract and why "responds 200" proves
  nothing; asserting what the specification requires, with `test.fail()` and an open
  defect when the API departs from it; the session (its validity decided by the server,
  not by the age of a file; tests that need it fail instead of skipping); enabling a
  write for a new entity (`references/enabling-writes.md`); the four-step endpoint
  discovery method with its known limits (`references/endpoint-discovery.md`, a
  documented method, no shipped code); case ids `API-{GROUP}-{NNN}` and file names. The
  conventions document holds the project's own values and observations and refers to the
  skill and the policy instead of restating them. Listed in the pipeline tables of both
  rules templates, with its `/qa-api-integration` command. Ported from the API testing
  conventions written by `marcela.berriosc` in a consumer project. `init` installs both;
  `upgrade` delivers the skill and its command to existing projects, but not the
  conventions document (standards documents are not handled by `upgrade` yet).
- **Write-safety policy (`qa/00-standards/write-safety-policy.md`).** One written policy
  for every automated test that can change data, referenced by API and by load and
  performance testing instead of two separate rule sets. Read-only by default; four write
  gates in order (opt-in variable, catalog entry with recorded approval and scope, hard
  exclusions in code independent of the catalog, writes only to records the test created,
  with an ambiguous lookup failing); the `isolated` / `syncs` / `forbidden` scope taxonomy;
  default exclusion categories that a project may extend but never shrink; the idempotent
  lifecycle of a test record when the system has no delete, with its declared cost; writes
  under load limited to a single timed call unless explicitly requested, capped and
  confirmed; runs only against `project.qaBaseUrl`; and an explicit slot for each project
  to name its write approver. Ported from the work of `marcela.berriosc` in a consumer
  project. Installed by `init` for new projects and by `upgrade` for existing ones when
  missing (an existing copy is never touched).
- **API integration scaffold implements the write-safety policy (`qa/07-automation/integration/`).**
  The scaffold was a skeleton with one placeholder test; it is now a read-only API test
  project with an explicit write opt-in. `scripts/api-guard.js` (plain JavaScript, unit-tested
  with `node --test`) decides every call before anything is sent: reads only from
  `fixtures/read-catalog.ts` with the catalogued method; writes only through the four gates
  in the policy's order (`QA_API_WRITE=1`, set only by the new `npm run test:write`; an
  approved entry in `fixtures/write-catalog.ts` with who, when, scope and revert, `forbidden`
  never passing; hard exclusions; a target record carrying the test prefix), then the
  policy's environment check (host of `project.qaBaseUrl`, never production). Each
  rejection names its gate. The hard exclusions ship as five default categories in
  `scripts/hard-exclusions.js`; a project adds its own patterns in
  `fixtures/project-exclusions.ts` and cannot remove or narrow the framework's (frozen
  list, snapshot at load, removal keys refused). Fixtures `api` (authenticated) and
  `anonymous`; a configurable response contract in `fixtures/contract.ts` whose default
  requires JSON, because a gateway or single-page app can answer an unknown route with
  HTTP 200 and its HTML page; offline security tests that run on every `npm test`; a model
  write cycle for systems without delete. Tests that call the API skip with a message when
  `QA_BASE_URL` is not set, and the config no longer fails at load time without a URL or
  credentials. Mechanism ported from the work of `marcela.berriosc` in a consumer
  project. Installed by `init` for new projects; `upgrade` refreshes a pristine
  `playwright.config.ts` and `global-setup.ts` (both kept self-contained for that reason)
  and delivers the new files as described below.
- **`upgrade` delivers the 1.14 standards documents and the API guard to existing projects.**
  Until now both reached new projects only, through `init`.
  - `qa/00-standards/`: `init` and `upgrade` read one list,
    `scripts/lib/standards-docs.js`. `upgrade` creates each missing document and never
    touches an existing one, even when it differs from the template (the project edits
    these: `write-safety-policy.md` names its write approver). The report says which were
    created, which are up to date and which are kept as the project's own.
  - Integration scaffold: the scripts, fixtures and tests of the API guard, listed with
    their owner and imports in `scripts/lib/integration-guard-files.js`. A file is
    delivered only together with every scaffold file it imports, so an upgraded project
    never imports something missing or foreign. Framework logic (`scripts/*.js`,
    `fixtures/base.ts`) is installed when missing and refreshed while pristine; catalogs,
    exclusions, the response contract and the tests are the project's and are only
    installed when missing. The first delivery is all-or-nothing for the scripts,
    `base.ts` and the files `base.ts` imports. A project with its own `fixtures/base.ts`
    receives nothing that imports it, and is told which files were not installed.
  - A pristine pre-1.14 `tests/example.spec.ts`, which fails with "Invalid URL" under the
    1.14 config when `QA_BASE_URL` is not set, is refreshed together with what it now
    imports; when that is not possible the report says so. `package.json` is never
    edited: a missing `test:write` script is reported with the line to add.
- **ADO work item full-content read protocol (`qa-ado-integration`).** New reference
  `skills/qa-ado-integration/references/ado-workitem-full-read-protocol.md`, linked from
  the skill as a BLOCKING read rule: before classifying, scoping or concluding anything
  about a Task, Bug, Issue or User Story, read Type, Title, State and Reason, the full
  content fields, every embedded image, all comments and the parent/child hierarchy.
  Three consumer projects had written this protocol separately after verdicts reached
  from titles alone proved wrong. The contract is tool-agnostic; a PowerShell example
  (depending on the separate `@keber/ado-powershell` package) and the equivalent REST
  calls are given as one way to apply it.
- **Rule 11 now ships both halves (`qa-framework.instructions.md` and `qa-framework.rules.md`).**
  The rule only listed forbidden characters, so agents read it as "produce ASCII" and wrote
  accent-free Spanish - a 98-99% incidence measured in four consumer projects, which each
  patched it locally. Rule 11 (same number and title) now also requires content in the
  project language (`conventions.language`) to be written correctly with its accents and
  signs, says both halves travel together when the rule is restated for a sub-agent, skill,
  agent definition or rubric, and defines verification as running
  `check-forbidden-chars.js` and `check-spanish-accents.js` from
  `node_modules/@keber/qa-framework/scripts/` and reporting their output. Guarded by
  `test/rule-11.test.js`.

- **Lane lock rule for Claude Code projects (`.claude/rules/qa-framework.md`).** Claude
  Code does not read `.github/instructions/`, and the rules file it does read did not
  mention lanes, so Claude Code projects got the stale-lane sweep with no rule saying who
  keeps a lane alive - the setup of the 2026-08-22 incident. `templates/qa-framework.rules.md`
  now carries rule 12 (same number and title as in `qa-framework.instructions.md`) and a
  "Lane lock - Claude Code dispatcher protocol" section implementing
  `docs/decisions/lane-heartbeat-caller.md`: the dispatcher runs a background heartbeat
  pump (holder check, `heartbeat` every `min(5 min, QA_LANE_STALE_MINUTES / 4)`, ~20 min
  lease), renews it only while the worker's output grows, stops a worker that went
  silent for two leases before releasing, and always releases on completion. It also
  defines how to verify a held lane, how to clear an orphaned one, and what travels in a
  worker prompt (the worker is never made responsible for liveness). It does not use
  `TaskOutput`, which consumer projects' local rules still name and Claude Code removed in
  v2.1.277. `upgrade` overwrites the file, so existing projects receive it. Guarded by
  `test/claude-rules.test.js`.

### Changed

- **Rule 8 renders the project's defect prefix.** `init` and `upgrade` render both rule
  files through `scripts/lib/rules-template.js`, which takes the prefix from
  `conventions.defectIdPattern`: `DEF-ABC-{NUM}` (or `DEF-ABC-NNN`) renders
  `DEF-ABC-NNN` and `REC-ABC-NNN`, `DEF-{MODULE}-{NNN}` renders `DEF-{MODULE}-NNN`, and
  `DEF-{NUM}` renders `DEF-NNN`. A missing pattern, or one that does not start with
  `DEF-`, end with a number token and use plain or `{PLACEHOLDER}` segments, keeps the
  generic `DEF-{PREFIX}-NNN`. Ownership normalization puts the rendered prefix back to
  `{{DEFECT_PREFIX}}` (the generic one always, the project's own from its config), so a
  file rendered with the project's prefix stays a recognised shipped version and later
  upgrades do not back it up. A prefix typed by hand that the config does not produce is
  still an edit and is backed up. The ownership manifest was regenerated.
- **ADO scripts: read/write credential split.** Verified with mocks only; real Azure
  DevOps verification pending. Following `references/credential-policy.md`, the shipped
  scripts that write to ADO prefer `ADO_PROJECT_WRITE` / `ADO_PAT_WRITE` and fall back to
  `ADO_PROJECT` / `ADO_PAT`; read-only recipes prefer `ADO_PROJECT_READ` / `ADO_PAT_READ`.
  - `sync-ado-titles.ps1`: `-OrgUrl`, `-ProjectName` and `-Token` are no longer mandatory;
    they default to `ADO_ORG` (a name or a URL) and the write variables. Explicit values
    still win. `-WhatIf` needs no PAT.
  - `create-testplan-from-mapping.ps1`: an explicit `-Session` is used as given; a loader
    `$AdoSession` gets its `Project` / `Authorization` replaced by `ADO_PROJECT_WRITE` /
    `ADO_PAT_WRITE` when those are set; with no session at all it builds one from
    `ADO_ORG` and the write variables instead of failing.
  - `ado-workitem-full-read-protocol.md` reads from `ADO_PROJECT_READ` with the read PAT,
    falling back to `ADO_PROJECT` / `ADO_PAT`; `scripts-and-config.md` documents the four
    variables.
- **Encoding policy is per file type.** The formatting rules of
  `qa-framework.instructions.md` and `qa-framework.rules.md` said UTF-8 without BOM for
  everything. `.ps1` files now require UTF-8 WITH BOM, because Windows PowerShell 5.1
  reads a BOM-less script with the ANSI codepage and corrupts every accented literal;
  every other file stays without BOM. PowerShell request bodies must be sent as
  `[Text.Encoding]::UTF8.GetBytes($json)`, never a raw string. The published `.ps1`
  files gained the BOM (no other byte changed) and `test/bom-policy.test.js` guards
  the policy over everything `npm pack` ships.
- **Scaffold `playwright.config.ts` no longer needs credentials at load time.**
  `QA_BASE_URL` from the environment wins; when it is missing the base URL comes from
  `project.qaBaseUrl` in `qa/qa-framework.config.json`, and with neither the config
  fails with a clear message. Requiring `QA_USER_EMAIL` and `QA_USER_PASSWORD` while
  loading the config broke the parallel-lane model: a lane that is not logging in
  should not need credentials. A missing credential now fails in `global-setup.ts`
  when that lane logs in, naming the variable, never its value.

### Fixed

- **CLI suggests the command an unknown token meant.** `qa-framework --upgrade`,
  `qa-framework upgade` or `qa-framework -validate` used to print only "Unknown command"
  and the help. When the token, without its leading dashes, is a command or within 2
  edits of one, the CLI now prints `Did you mean "upgrade"?` before the help. The exit
  code stays 1 and nothing runs. A token that is not close to any command (`init`,
  `upgrade`, `generate`, `validate`, `clock`) gets no suggestion.
- **`build-ownership-manifest.js --check` on a Windows checkout.** With
  `core.autocrlf=true` the manifest on disk has CRLF endings, and `--check` reported it
  stale although the content was identical. The comparison now ignores line endings; a
  real content change still fails. The hashes inside the manifest were already
  line-ending agnostic (every content is normalized before hashing, as `upgrade` does
  with a project's files). Repository tool only: not published.
- **`04-test-data.md` template carries the "Upstream dependencies" table.** The spec
  template now has the table the `qa-module-analysis` format describes (Upstream entity
  (module), Validity condition, Consumed by, Rule), with the same guidance, so a spec
  started from the template matches the skill. A test keeps the columns and the guidance
  in sync.
- **Sprint numbers are unpadded everywhere: `Sprint-{N}`.** The folder guide (installed
  as `qa/QA-STRUCTURE-GUIDE.md`) prescribed a zero-padded `Sprint-{NNN}`, while `init`,
  `upgrade`, the ADO scripts' examples and the sprint agents use the plain number
  (`Sprint-12`). The guide, `plan-de-pruebas-template.md` and the test plan, sprint plan,
  execution report and Playwright config templates now use `{N}`. No framework script
  parses the sprint number, so folders already created with padding keep working. A test
  fails if a padded sprint placeholder returns to a shipped skill, template, doc or the
  README.

- **ASCII-only CLI output.** `upgrade` and `validate` printed emoji (a check mark, a
  warning sign, a cross) that became mojibake when Windows PowerShell 5.1 redirected the
  output to a file. They now print `[ok]`, `[!]` and `[error]`. A test runs `init`,
  `upgrade` and `validate` and fails on any non-ASCII output line, and another fails on
  any `console` call in `scripts/` that carries a non-ASCII character. The emoji in the
  heading of the generated `qa/AGENT-NEXT-STEPS.md` is file content, not console output,
  and is unchanged.

- **`upgrade` no longer overwrites edited sprint agents silently.** With
  `sprintCycle.enabled`, every `.claude/agents/qa-*.md` was force-written, so edits to an
  agent were lost. Each generated agent now ends with an ownership marker,
  `<!-- qa-framework:generated sha256=<hex> -->`, holding the hash of the content above
  it (BOM and CRLF agnostic); `init` writes it too. On `upgrade`: marker present and
  matching, the file is overwritten; marker present but the content was edited, the file
  is kept and a warning names the template to merge from; no marker (files generated by
  earlier versions), the current file is first copied to
  `.claude/qa-framework-backup/agents/<name>.<YYYYMMDD-HHMMSS>.md`, then regenerated, and
  a warning names the backup. A file without marker that already equals the new render is
  just stamped, without a backup. The backup folder is outside `.claude/agents/` because
  Claude Code loads agents from that folder recursively and by frontmatter name, so a
  copy inside it would load as a duplicate agent. A second `upgrade` changes zero bytes.

- **`upgrade` progress lines match what was written.** Scaffold files that were already
  byte-identical were announced as `[updated]` although nothing was written (the Results
  section was right). A progress line is now printed only when the file changed:
  `[created]` for a new file, `[updated]` for a changed one, nothing for an unchanged
  one. An unchanged file is no longer rewritten either, so its timestamp stays as it was.

- **`qa-framework --version` / `-v`.** The help listed both flags, but they fell
  through to "Unknown command" and exited 1. They now print the package version and
  exit 0.

- **`mcpNamespace` accepts the bare MCP server name.** Since 1.13.0
  `parallelLanes.lanes[].mcpNamespace` had to be the tool prefix `mcp__<name>__`, so a
  1.12 config holding the server name as written in `.mcp.json` (for example
  `"playwright-gmo-lane1"`) never got `qa-investigador` and made every `upgrade` exit 1.
  Both forms are valid now: a server name (`[A-Za-z0-9_-]+`) is normalized to
  `mcp__<name>__`, a prefix is kept as is, and anything else (spaces, an incomplete prefix
  such as `"mcp__playwright"`) is still an error. Generation, `validate` and the docs
  apply the same rule. The lane scripts keep reporting the configured value unchanged.

- **ADO scripts: BOM-less output, intact spec files, helper auto-load.** Verified with
  mocks only; real Azure DevOps verification pending.
  - `inject-ado-ids.ps1` read spec files and mappings without an encoding (Windows
    PowerShell 5.1 read them as ANSI and corrupted accents) and wrote them back WITH a
    UTF-8 BOM. It now reads UTF-8 and writes a modified spec file as UTF-8 without BOM
    (a BOM the file had is dropped), keeping its CRLF or LF line endings; unchanged files
    are not rewritten. A mapping with a single entry no longer fails on 5.1.
  - `md-to-tc-mapping.ps1` and `create-testplan-from-mapping.ps1` wrote their JSON with a
    UTF-8 BOM on 5.1; both now write UTF-8 without BOM. `ado-ids.json` is always a JSON
    array (a single created test case used to be written as a bare object, and none as
    an empty file).
  - `create-testplan-from-mapping.ps1` looked for `@keber/ado-powershell` relative to its
    own folder, which resolves inside `node_modules/@keber/qa-framework/` and never finds
    it. It now walks up from the current directory (the project root), then from its own
    folder, to the nearest `node_modules/@keber/ado-powershell`, and stops with an error
    that says how to install it when there is none.
  - A static test now rejects any shipped `.ps1` that writes a file with
    `Set-Content`/`Out-File -Encoding UTF8` or `[Text.Encoding]::UTF8`.
- **ADO scripts: explicit session, UTF-8 request bodies, no truncated suite lists.**
  Verified with mocks only; real Azure DevOps verification pending.
  - `create-testplan-from-mapping.ps1` passes the session (`Org`, `Project`, `ApiV`,
    `Headers`) explicitly to `New-AdoTestCase` and `Add-AdoTestCaseToSuite`. Their
    defaults read `$script:AdoSession`, which they do not see in every call pattern, so
    every Test Case failed with only a per-item warning. New optional `-Session`
    parameter; without it a visible `$AdoSession` is used. With no usable session
    (missing `Org`, `Project` or `Headers.Authorization`) the script now stops before
    any ADO call with an error that names what is missing, instead of logging one
    failure per Test Case and writing an empty `ado-ids.json`. A helper version without
    the session parameters still runs, with a warning. The mapping is read as UTF-8.
  - `sync-ado-titles.ps1` sends every request through one `Invoke-AdoRest` function that
    encodes the body as UTF-8 bytes (Windows PowerShell 5.1 sent the raw string in the
    system codepage), no longer uses the PowerShell 7-only `ConvertTo-Json -AsArray`
    (the script failed on 5.1), reads spec files and the mapping as UTF-8 (accented
    titles were corrupted on 5.1), and matches a `specFile` given with `/` on Windows.
  - Suite listing: the shipped scripts never list suites (their only REST call is a
    single-item PATCH). The README and the `qa-ado-integration` skill now prescribe
    `suites/{parentSuiteId}?expand=children`, or following `x-ms-continuationtoken`,
    because the flat suite list of a plan returns at most 200 suites and silently
    truncates; they also warn that `Get-AdoTestSuites` in `@keber/ado-powershell` 1.5.0
    uses that flat list. The usage examples in `references/scripts-and-config.md` now
    show the scripts' real parameters.
  - `test/ado-powershell.test.js`: static guards (BOM on every shipped `.ps1`, no raw
    string REST body, no `-AsArray`, no flat suite listing without continuation) and
    behaviour tests that run the scripts in PowerShell with every HTTP call and ADO
    helper mocked; the behaviour tests skip when no PowerShell is installed.
- **`upgrade` reported user-owned files as "already up to date".** A user-edited
  `playwright.config.ts` next to pristine lane scripts was left untouched (correct) but
  listed under "Skipped (already up to date)", telling the user there was nothing to do
  while the file was missing this release's change. That category now means only "identical
  (BOM/CRLF-normalised) to the current template". A user-owned file that differs - lane host
  files, fixtures, integration scaffold, `.env.example` - is reported as a warning that says
  it was left untouched, that this release's changes were NOT applied, and which template
  under `node_modules/@keber/qa-framework/templates/` to merge from. Framework copies held
  back by a blocked lane group are named in that group's warning instead of being called up
  to date, and files that were never installed are no longer listed at all. Edited
  `qa/memory/` seed files are listed under a new "Kept (your content, never overwritten)"
  heading. Only the report changed: which files are written, and the pristine/user-owned
  classification, are unchanged.
- **Published files violated rule 11.** `test/rule-11.test.js` now runs the forbidden-character
  check over every file in the real `npm pack` list, so a template, skill or doc can no
  longer ship with an em-dash again (1.10.0 shipped `qa-framework.instructions.md` with
  em-dashes). The only published file still in violation was `CHANGELOG.md` (90
  occurrences in pre-1.12 entries: em-dashes, one en-dash, arrows), now ASCII.
- **Installed rules always show the installed package version.** `init` and `upgrade`
  stamped `v{{VERSION}}` in `.github/instructions/qa-framework.instructions.md` and
  `.claude/rules/qa-framework.md` (and `v{VERSION}` in `qa/README.md`) from the
  consumer's `frameworkVersion`, a copy written once at scaffold time that nothing
  updates. After `npm update` plus `upgrade`, both files kept the original version. They
  now take the version from the package's own `package.json`. The consumer config is
  still never rewritten.
- **`lane-lock.js` `heartbeat` and `release` can check the holder.** After a sweep and a
  re-acquisition by someone else, a late `heartbeat` from the previous owner kept the new
  holder's lane alive and a late `release` freed it under them. Both now accept an
  optional `request_id` (`heartbeat <lane> [request_id]`, `release <lane> [request_id]`):
  on a mismatch they exit 1 and leave the state untouched. Without it they work as
  before and print a warning on stderr (exit code unchanged), so existing callers do not
  break. `force-release` is unchanged. The Claude Code dispatcher protocol now passes the
  `request_id` to both verbs.
- **`upgrade` refreshes the framework's own lane scripts again.** Two defects made every
  lane script installed by v1.12.0 to v1.13.2 undeliverable as soon as a template
  changed:
  - `SHIPPED_SCAFFOLD_HASHES` stopped at v1.11.3. All twelve entries lacked their
    v1.12.0 hash (the three lane scripts had an empty list), and
    `automation-scaffold/playwright.config.ts` also lacked v1.0.1 to v1.6.1. Pristine
    copies were classified as user code. The table now holds every released hash, and
    a test fails until the current template's hash is appended, so it cannot go stale
    again.
  - The lane scripts were refreshed only together with `playwright.config.ts` and
    `global-setup.ts`, which almost every project edits. That all-or-nothing rule now
    applies to the installation only (v1.11 -> v1.12). Once the three scripts exist,
    they are refreshed together whenever all three are pristine, and a user-owned
    config or global-setup is kept. A second test pins that no released script export
    is ever removed, since those host files `require()` the scripts.
  Hand-written or edited lane scripts are still never touched and are now reported as
  "Lane scripts NOT refreshed - user-owned".

- **`upgrade` moves a path only with positive evidence that it is a framework leftover.**
  The field report against v1.12.0 (`lib/` and `node_modules/` moved into `e2e/tests/`,
  flat plans moved to `sprints/legacy/`) no longer reproduces since 1.13.2, and is now
  pinned by regression tests built from real consumer layouts. The same guessing pattern
  survived in three other places and is closed here:
  - `e2e/{folder}/` holding `*.spec.*` files was moved into `tests/` even in projects
    already on `testDir: './tests'` (e.g. `temp/`, `archive/` kept outside the suite on
    purpose). It is now moved only while `playwright.config.ts` still has the v1.5.x
    `testDir: '.'`; otherwise it stays and is reported.
  - `07-automation/{playwright.config.ts,global-setup.ts,package.json,.env.example,package-lock.json}`
    and `07-automation/fixtures/` were moved into `e2e/` whenever the target was missing,
    which also caught a user's workspace `package.json` or shared `fixtures/`. They now
    move only when `07-automation/playwright.config.ts` (the v1.5.x location) exists.
  - `02-test-plans/automated/` and `02-test-plans/manual/` were moved to
    `sprints/legacy-*/` by name alone. They now move only when they hold at least one
    pre-v1.7.0 plan (`*-test-plan.md` or the `**Plan ID**: TP-` header).
  Anything left in place is listed under Warnings so the user can decide.

---

## [1.13.2] - 2026-11-06

### Fixed

- **`upgrade` no longer moves user-owned content during the legacy layout migrations.**
  Section 5c used to move every unknown folder under `07-automation/e2e/` into `tests/`
  (including `lib/`, `node_modules/`, `.auth/` and `test-results/`). It now moves a folder
  only when it contains `*.spec.*` files and is not a tooling folder (`node_modules`, `lib`,
  `test-results`, `playwright-report`, `blob-report`) or a dot-folder. Section 6 used to move
  every flat `.md` in `02-test-plans/` to `sprints/legacy/`; it now moves only pre-v1.7.0
  plans: files named `*-test-plan.md` or carrying the old `**Plan ID**: TP-` header.
  A path that cannot be read is reported as a warning and left alone: unproven means
  untouched.

---

## [1.13.1] - 2026-11-06

### Fixed

- **`package.json`** - `docs/visuals/` no longer ships to npm. The `files` allow list
  carried a blanket `docs/` entry, so the 25 presentation images added in `f1064e1`
  started being published without anyone deciding to: the tarball went from 410 KB
  unpacked in 1.11.3 to 51.8 MB in 1.12.0, and every `npm install` has paid for it
  since. The entry is now `docs/**/*.md`, which keeps all eight documents - including
  `docs/folder-structure-guide.md` and `docs/spec-driven-philosophy.md`, both named in
  text that `scripts/` writes into consuming projects - and drops the images. The
  images stay in the repository; they are reference material, not runtime content.
  Unpacked size: 51.8 MB -> 630 KB. Exactly the 25 images leave the package and
  nothing else moves.
- **`package.json`** - removed `agent-instructions/` from `files`. The directory does
  not exist, so the entry had been matching nothing.

---

## [1.13.0] - 2026-11-04

Dated by its release, not by its bump. `package.json` was moved to `1.13.0` on 2026-10-16,
but the version was never tagged or published, so everything below ships together under
this number. The infrastructure fixes listed in Added and Fixed were written later, on the
branch that unblocked this release.

### Added

- `templates/agents/qa-reporte-ejecucion.md` - new Claude Code agent that exports the ADO
  test plan results, versions the raw export under `ado-export-<YYYY-MM-DD>/` and writes the
  sprint `Reporte-de-Ejecucion-de-Pruebas-<project>-Sprint-<N>.md` (summary with executed,
  success and coverage metrics, plus promoted findings).
- `templates/agents/qa-investigador.md` - new Claude Code agent that investigates one root
  cause against the real environment. Its tools are generated from `parallelLanes`: each lane
  with an `mcpNamespace` adds 15 Playwright MCP browser tools, a lane table and the mandatory
  heartbeat protocol; with no MCP lane it gets a no-browser section instead.
- Agent template engine: `{{#if FLAG}}` / `{{#unless FLAG}}` blocks, single-pass placeholder
  replacement and a guard that fails on any unresolved `{{...}}` token.
- New placeholders: `INVESTIGATOR_TOOLS`, `LANE_MCP_TABLE`, `APPROVAL_THRESHOLD_PERCENT`,
  `APPROVAL_THRESHOLD_RATIO`, `DECIMAL_SEPARATOR`, `TC_ID_PATTERN`, `QA_BASE_URL`,
  `LOGIN_PATH`, `TECH_STACK`.
- Config keys: `integrations.azureDevOps.sprintCycle.approvalThresholdPercent` (default 85),
  optional `conventions.decimalSeparator` and `conventions.defectIdPrefix`. Documented in
  `qa-framework.config.schema.json`, together with the `mcpNamespace` pattern.
- `qa-framework validate` checks present-but-invalid values of those keys and of
  `parallelLanes`, and now finds the config under `qa/` as well as at the project root.
- **`scripts/lib/module-keys.js`** - single source of truth for how a module key maps
  to a spec folder (prefixed) and to an automation folder (bare). Shared by `init.js`
  and `validate.js` so the two cannot drift apart again.
- **`scripts/sync-version.js`** - now also rewrites `frameworkVersion` in
  `qa-framework.config.json`, by field rather than by the loose `vX.Y.Z` prose pattern.
- **`test/module-keys.test.js`, `test/sync-version.test.js`** - unit coverage for the
  key helpers plus a drift guard that fails CI whenever a published version surface
  disagrees with `package.json`.
- **`.github/workflows/publish.yml`** - the suite now runs before `npm publish`.
  `ci.yml` triggers on pushes to `main` and on pull requests, so it never sees a tag,
  and publishing is triggered by a tag push: nothing was verified on the path that
  actually reaches npm. The drift guard above only protects a release once it runs
  there.

### Changed

- `init` and `upgrade` generate six agents (was four) when `sprintCycle.enabled` is true.
  Agents are rendered independently: an invalid lane config fails `qa-investigador` only,
  the other five are still written and the command exits 1.
- As npm postinstall (`init --skip-if-exists`), an agent that cannot be rendered is reported
  as a WARNING naming the agent and asking to fix the config and run
  `npx qa-framework upgrade`; postinstall exits 0 so `npm install` does not fail. Explicit
  `init` and `upgrade` keep exit code 1.
- `qa-informe-resultados` reads its approval threshold from config instead of a hardcoded
  85% and states the decimal separator rule.

### Fixed

- `qa-informe-resultados` looked for `Reporte-de-Ejecucion-de-Pruebas-...` and pointed to the
  `qa-ado-integration` skill, which does not produce that file. It now names the
  `qa-reporte-ejecucion` agent, the canonical filename (active and historical sprint folders)
  and accepts the older `Reporte-ejecución-de-pruebas-*` files.
- `templates/qa-framework.instructions.md` and `templates/qa-framework.rules.md` carried a
  project-specific `DEF-SIS-NNN` example; it is now `DEF-{PREFIX}-NNN`.
- **`scripts/init.js`** - module spec folders are now scaffolded as
  `qa/01-specifications/module-{name}/submodule-{name}/`, the layout declared by every
  skill, by `docs/folder-structure-guide.md` and by the `specPath` field of
  `qa-framework.config.json`. init.js wrote the bare key, so a freshly scaffolded
  project violated the spec-path convention its own agent instructions impose.
  Prefixing is idempotent: a config whose key already reads `module-suppliers` is not
  turned into `module-module-suppliers`.
- **`scripts/init.js`** - automation stubs and test case ids keep using the **bare**
  key (`e2e/tests/suppliers/create.spec.ts`, `TC-SUPPLIERS-CREATE-001`), matching the
  `automationPath` field and the live consuming projects. Only the spec tree is
  prefixed.
- **`scripts/validate.js`** - `--strict` strips the `module-` / `submodule-` prefix
  before deriving the automation path. It was pointing the warning at
  `e2e/tests/module-{name}/`, a folder no project has ever created.
- **`qa-framework.config.json`** - `frameworkVersion` was stuck at `1.10.0` while the
  package shipped `1.12.0`. The file is published and is the template copied into every
  consuming project, where the value is injected into `{{VERSION}}` of the generated
  agent instructions, so every fresh install since 1.11.0 reported the wrong version.
- **`package.json`** - the npm `version` lifecycle script now also stages
  `qa-framework.config.json`. sync-version.js rewrites it, but the staging list did not
  include it, so the release commit and its tag would have carried the OLD
  frameworkVersion - and the publish workflow builds from a clean checkout of that tag,
  reintroducing the exact drift this change set out to fix.
- **`test/sync-version.test.js`** - two tests compared files against their starting bytes,
  which assumed the tree was already synced. On a drifted tree one of them ran
  `sync-version` and left `qa-framework.config.json` rewritten: the first run failed, the
  retry passed, and the drift vanished from the working tree unnoticed. A suite that edits
  tracked files turns a red run green on the retry and hides what it exists to catch.
- **`test/init.test.js`** - the agent summary assertion matched only the forward-slash form
  of `.claude/agents/` and took the first matching line. `init.js` prints those lines
  through `path.relative`, so on Windows the per-file `[created]` lines never matched and it
  landed on the summary line, while on Linux it landed on the first `[created]` line. The
  test passed locally and failed the first time it ran on CI.

---

## [1.12.0] - 2026-09-08

Reconstructed from `4fe32fb..f52257a` (39 commits). Minor rather than major: a project
with no `parallelLanes` block behaves exactly as before, `PENDING-BROWSER` adds an enum
value without removing any, and the spec-path change affects what `init` generates from
then on, not what already exists. The one user-visible break is `engines` moving from
`>=18` to `>=20`.

### Added

- **`parallelLanes` lane table** - `qa-framework.config.json` gains a lane block and
  `qa-framework.config.schema.json` is published alongside it. A lane is four coupled
  values (account env prefix, `storageState`, MCP namespace, runner project), none of
  which can be inferred from the others, plus per-lane capabilities: a project can have
  six accounts but only three MCP servers. A project with no block, or `enabled: false`,
  resolves a single implicit default lane.
- **`templates/automation-scaffold/scripts/lane-lock.js`** - config-driven lane lock
  ported from the reference implementation. `acquire` (random free lane, queues) and
  `reserve` (exact lane, no queue, throws when busy) stay two separate verbs; staleness
  is a composite predicate (past the threshold AND no recent heartbeat); the lock
  directory resolves by shell > `.env` > per-checkout precedence and the resolved path
  and its source are reported on stderr. Reads `.env` with `dotenv.parse()`, never
  `config()`, so a script whose only job is choosing a directory never gains ambient
  access to the QA account passwords in the same file.
- **`templates/automation-scaffold/scripts/global-setup-guards.js`** - `global-setup`
  performs the only login, so it is the last point at which a run about to drive an
  account it does not hold can be stopped. `assertColdSetupIsIntentional` throws before
  any login when neither `QA_LANE_ONLY` nor `QA_COLD_SETUP=1` is set, since a cold setup
  re-logs in every lane and invalidates other running sessions; `assertLaneIsLocked`
  verifies outside CI that the lane is held; `assertProjectsMatchLane` catches a
  `--project` whose `storageState` points at a different lane than the one reserved.
  Plain CommonJS so it is testable with `node --test` without adding `ts-node`.
- **`templates/automation-scaffold/scripts/lane-config.js`** - lane table resolver shared
  by the config and the guards.
- **`templates/qa-framework.rules.md`** plus **`templates/agents/`** - four agent
  templates (`qa-analisis.md`, `qa-asesoria.md`, `qa-plan.md`,
  `qa-informe-resultados.md`) for analysis, sprint advisory, test planning and ADO result
  reporting, deployed through `scripts/lib/claude-agents.js` and
  `scripts/lib/claude-commands.js`.
- **`scripts/check-forbidden-chars.js`** (`npm run check-chars`) - enforces the BLOCKING
  character-safety rule the package stated but never checked. Flags em-dash, en-dash,
  ellipsis, smart quotes and arrows; leaves Latin Extended and emoji alone. Reports
  `file:line:column` with the code point and its ASCII replacement.
- **`scripts/check-spanish-accents.js`** (`npm run check-accents`) - language-aware accent
  gate for Markdown. Classification is the hard part, not detection: it measures the
  density of Spanish function words in prose only, after stripping fenced code, inline
  code, link targets, tags, placeholders and paths. Against this package's corpus English
  lands at 0.000-0.001 and Spanish templates at 0.125-0.165, with the threshold at 0.07;
  a test asserts the gap stays wide.
- **`scripts/sync-version.js`** - wired into the `npm version` lifecycle to keep
  `README.md` and `.github/copilot-instructions.md` aligned with `package.json`.
- **Test suite and CI** - black-box tests for `cli.js`, `init.js`, `validate.js`,
  `upgrade.js`, the lane scripts and both character gates, using Node's built-in runner
  with no new devDependency, plus `.github/workflows/ci.yml`.
- **`scripts/upgrade.js` section 9** - carries the v1.12.0 scaffold into existing
  projects. `upgrade` force-copied only `.github/skills/`, `copilot-instructions.md` and
  `QA-STRUCTURE-GUIDE.md`, so everything this release changed under `templates/` reached
  new projects through `init.js` alone and existing installations kept the old scaffold,
  including the login that types the password with `fill()`. The rule is per file:
  overwrite what is framework-owned, warn and continue where overwriting would destroy
  working user code, and treat a dependency group as all-or-nothing, since
  `playwright.config.ts` and `global-setup.ts` both `require()` the lane scripts and a
  partial install leaves a project that cannot start Playwright. Baseline detection is
  content-hash based, not `frameworkVersion` based: the recorded values in live projects
  were `1.10.0`, `1.1.3`, `1.1.3` and `1.0.0`, two of them malformed. Files left
  user-owned are scanned for `.fill(password)` and reported with file and line, without a
  textual patch.
- **`PENDING-BROWSER`** - fourth value in the TC Origin vocabulary, for an element
  observed and confirmed to exist whose behavior could not be exercised end to end.
  Without it agents either overclaim with `UI-OBSERVED` or misuse `PENDING-CODE`, which
  pollutes gap tracking downstream.
- **Known-issues lookup before defect creation** - nothing required checking whether a
  defect had already been filed. The gate distinguishes the two outcomes that matter: an
  open match is referenced instead of refiled, a closed match is filed as a regression.
  `templates/defect-report.md` gains the section that records the search.
- **Stage 5 gates** - `tsc --noEmit` plus a single smoke run of a newly written spec
  before the submodule is marked complete. Both run before the completion checklist; a
  full green suite remains Stage 5b's job.
- **Closing measurement for doc-generating stages** - the four skills that write Markdown
  now end on evidence (accent count, forbidden characters, BOM) rather than a compliance
  claim, with the language boundary stated so English artifacts are not asked for accents
  they should not have.
- **`skills/qa-automation/references/pom-template.md`** - page-object template taken from
  real project use: an abstract per-module CRUD base plus thin per-submodule classes,
  with the accent-insensitive label matching that pattern needs against Spanish UIs.
- **`MIGRATION-NOTES.md`**, **`docs/decisions/lane-heartbeat-caller.md`** and
  **`docs/visuals/`** - embedded-QA migration guidance, the record that the dispatcher
  (not the executor) calls heartbeat, and the diagrams referenced from the architecture
  docs.

### Changed

- **`engines`** - `>=18` becomes `>=20`, and CI tests Node 20, 22 and 24. The matrix had
  been testing 18 and 20, both out of maintenance, while `publish.yml` released on 24,
  which no job tested. Users on 18 now get an npm warning, which is the point.
- **`templates/*/playwright.config.ts`** - both configs called `dotenv.config()`, which
  injects the entire `.env` into `process.env`. In a real project that file holds every QA
  account password plus ADO tokens (82 lines in one case) while these configs need a
  handful of non-secret values. They now read an explicit key list with `dotenv.parse()`,
  which returns a plain object and never touches `process.env`, and only fill keys the
  environment has not already set, so shell and CI variables still win.
- **`templates/automation-scaffold/playwright.config.ts`** - runner projects and auth are
  generated from the lane table, replacing the commented-out
  `chromium-user1` / `chromium-user2` block that sat outside the `projects` array and
  could not have worked as written. `storageState` is derived through lane-lock rather
  than hardcoded: a parallel hardcoded mapping caused real evidence corruption once, a run
  recorded under the wrong account because the project was pinned to one lane while
  `QA_LANE_ONLY` named another.
- **`global-setup.ts`** - `resolveAuthUsers` resolved lanes by substring
  (`storageState.includes('user-2')`, which also matches `user-20`) and had no branch for
  a third lane. It now matches the lane table exactly and reads credentials from each
  lane's declared account prefix.
- **Agent behavior rules** - a BLOCKING lane-lock rule states the requirement only
  (acquire before dispatching, release when done, dispatcher keeps the lane alive, queue
  or reject at the cap, never force past it), agent-agnostic so each agent's adaptation
  prescribes its own mechanism.
- **`qa-test-plan` / `qa-test-cases`** - skill content consolidated into the templates;
  `priority-and-feasibility.md` merged into `plan-de-pruebas-template.md`.
- **Typographic characters** - em-dashes, en-dashes, arrows, smart quotes and ellipses
  replaced with ASCII across `scripts/`, `skills/`, `templates/`, `docs/`, `examples/`,
  `integrations/` and the PowerShell scripts. Substitution is context-sensitive: padded
  prose dashes become ` - `, numeric and label ranges keep a tight hyphen, standalone
  table cells become a bare `-`, and ASCII rules keep their original column width.
  `CHANGELOG.md` keeps its historical occurrences deliberately - rewriting past entries to
  satisfy a rule adopted later would falsify the log.

### Fixed

- **`scripts/init.js`** - module specs are scaffolded under
  `qa/01-specifications/{module}/{submodule}/`. init wrote them to `qa/{module}/`, leaving
  `01-specifications/` permanently empty while scattering specs as siblings of the
  numbered folders. The existing tests ran with no config, so the module loop iterated
  zero times and no spec path was ever asserted.
- **`scripts/validate.js`** - check 2 walked all of `qa/`, treating every top-level
  directory as a module, so it read `01-specifications/` as the module and demanded the 6
  spec files one level above where they exist. The scan is now rooted at
  `01-specifications/`, which also stops sibling folders such as `02-test-plans/` and
  `memory/` from being mistaken for submodules; the `SKIP_DIRS` denylist is removed rather
  than extended.
- **`scripts/validate.js`** - `--strict` looked for automation specs at
  `e2e/{module}/{submodule}.spec.ts`, a path nothing creates. `init.js` writes to
  `e2e/tests/{module}/` and `upgrade.js` documents the v1.6.0 migration that moved them
  there, so `--strict` emitted a permanently false warning for every submodule in all
  three live projects.
- **`scripts/validate.js`** - stopped requiring `05-test-plans`, a stale name from an
  older convention; the current structure uses `05-test-execution` with test plans under
  `02-test-plans`.
- **`templates/*/fixtures` and both scaffolds** - the four remaining `fill(password)` call
  sites are listed under Security below.
- **`templates/agents/`** - the four Spanish-language agent templates shipped entirely
  accent-stripped (144, 190, 88 and 52 Spanish markers, 0 to 2 accented characters between
  them). This is functional, not cosmetic: page objects locate fields by visible label, so
  a spec written as `Codigo` never matches a UI rendering the accented form. In one
  project that cost 24 of 39 failing smoke tests and two wrong mitigations before the
  cause was found.
- **`templates/defect-report.md`** - the defect ID prefix is a placeholder. The template
  hardcoded `DEF-{{NNN}}` while `defectIdPattern` carried `DEF-{NUM}`, and real projects
  use a project prefix such as `DEF-SIS-014`.
- **`templates/qa-framework.instructions.md` and `qa-framework.rules.md`** - referenced
  `integrations.ado.enabled`, a config path that never existed. The real schema is
  `integrations.azureDevOps.enabled`.
- **`skills/qa-spec-generation`** - pointed at `references/spec-file-formats.md`, which
  only exists under `qa-module-analysis/references/`, so Stage 2 could not find the
  template it is told to use. `skills/qa-automation` referenced a `pom-template.md` that
  did not exist.
- **`qa-test-stabilization`** - the official suite is the only source of truth. A polling
  diagnostic script saw a toast 4 of 4 times while the official suite saw none, 6 of 6
  across two independent runs, and the defect had already been closed on that standalone
  evidence. Standalone output is now diagnostic input, never a verdict.
- **`templates/*/.env.example`** - both files carried a UTF-8 BOM and three em-dashes. A
  BOM in a `.env` is not cosmetic: some parsers read the first key as `﻿QA_BASE_URL`
  and silently fail to find it, and these files ship to every consuming project as the
  template developers copy to `.env`. The character gate's extension list gains
  `.example` and `.ps1`, both previous blind spots.
- **CI** - the test script used `test/**/*.test.js`, which needs globstar the runner's
  shell does not enable, and the follow-up fix kept the pattern quoted so node received a
  literal path. The validate step ran against this repository's own gitignored `qa/`
  directory and failed with four missing-folder errors; it now scaffolds a throwaway
  project and validates that, which exercises the contract that actually matters - what
  `init.js` generates must pass `validate.js`.

### Security

- **Password no longer reaches Playwright traces.** Both scaffolds typed the QA password
  with `locator().fill(password)`, and the automation scaffold ships `trace` and `video`
  set to `retain-on-failure`, so any failed CI run persisted an artifact containing the
  plaintext password. All four call sites - `global-setup.ts` in both scaffolds,
  `fixtures/base.ts` (TTL-aware reauth) and `fixtures/auth.ts` (`loginAs`) - now set the
  value through `page.evaluate()`, the mechanism this package already documented as
  "Pattern 7: Password Injection (Trace Safety)". The fixture sites carried more exposure
  than `global-setup`, which runs once per run, since reauth runs for every test past the
  TTL and `loginAs` for every test that logs in as a role. Bubbling `input` and `change`
  events are dispatched after the assignment because a bare `.value` write does not notify
  the Blazor/Radzen-style frameworks these scaffolds target, and an explicit visible
  `waitFor` replaces the auto-wait `fill()` provided. Email `fill()` calls are left in
  place: emails are not secret and aid debugging. There are no remaining
  `fill(password)` call sites in `templates/`.
- **`.env` is no longer loaded wholesale** by the Playwright configs or the lane lock. See
  Changed above.

---

## [1.11.3] - 2026-06-24

Reconstructed from `5507f1a..4fe32fb`. Release plumbing only.

### Changed

- **`.github/workflows/publish.yml`** - `actions/checkout` and `actions/setup-node` move
  from v4 to v6, and the publish job's Node version from 20 to 24.

### Removed

- **`NODE_AUTH_TOKEN` / `secrets.NPM_TOKEN`** from the publish step, completing the move
  to npm trusted publishing begun in 1.11.1: the job now authenticates with the
  short-lived OIDC token the `id-token: write` permission grants, so no long-lived npm
  token is stored in the repository.

No package content changed. Nothing reached consuming projects.

---

## [1.11.2] - 2026-06-24

Version bump only - a republish of 1.11.1 after a failed publish run. No source,
template, skill or script change; the diff is `package.json` and `package-lock.json`.

---

## [1.11.1] - 2026-06-24

Reconstructed from `3a29617..59f6fe0`. Release plumbing only.

### Added

- **`.github/workflows/publish.yml`** - `id-token: write` permission on the publish job,
  the prerequisite for npm trusted publishing. The long-lived token it replaces is dropped in
  1.11.3.

No package content changed. Nothing reached consuming projects.

---

## [1.11.0] - 2026-06-24

### Added

- **`templates/automation-scaffold/fixtures/base.ts`** - new fixture with TTL-aware session
  refresh. Replaces the plain `@playwright/test` import in long-running suites where the
  server-side session may expire before the suite finishes.
- **`templates/automation-scaffold/global-setup.ts`** - hardened login flow:
  - `resolveVar()` with source logging (`param` / `env:KEY` / `default`)
  - Login retry loop (up to 3 attempts) with crash-page detection and recovery
  - `resolveAuthUsers()` - derives which users to authenticate from `QA_AUTH_USER` env var
    or from configured `storageState` paths in `playwright.config.ts`
  - `dismissOnboardingFlow()` - configurable via `QA_DISMISS_ONBOARDING_LABELS`
    (comma-separated button labels); no-op by default
  - Support for a second test user (`.auth/user-2.json`) via `QA_USER2_EMAIL` /
    `QA_USER2_PASSWORD`
- **`templates/automation-scaffold/playwright.config.ts`** - exports `SESSION_TTL_MS`
  (default 2 h, overridable via `QA_SESSION_TTL_MS`); commented-out parallel 2-user variant
  (`chromium-user1` / `chromium-user2`).
- **`templates/automation-scaffold/.env.example`** - new variables: `QA_SESSION_TTL_MS`,
  `QA_AUTH_USER`, `QA_USER2_EMAIL`, `QA_USER2_PASSWORD`, `QA_DISMISS_ONBOARDING_LABELS`,
  `PLAYWRIGHT_SERVICE_URL`.
- **`templates/integration-scaffold/`** - new scaffold for API testing with Playwright
  `APIRequestContext`. Includes `package.json`, `playwright.config.ts`, `global-setup.ts`
  (token-based or browser-login auth), `tests/example.spec.ts`, `README.md`, `.env.example`.
  Deployed to `qa/07-automation/integration/` on `init` and `upgrade`.
- **`templates/memory/`** - three semi-guided operational memory templates:
  `ci-pipeline-findings.md`, `e2e-stabilization-patterns.md`, `data-volatility-strategies.md`.
  Seeded into `qa/memory/` on `init` and `upgrade`.
- **`qa/06-defects/disputed/`** - third defect state for cases where QA has evidence but the
  business or dev team disputes the expected behavior. Created on `init` and `upgrade`.
- **`integrations/ado-powershell/pipelines/azure-pipeline-qa.yml`** - operational hardening:
  - `suiteFilter` pipeline parameter (default `all`); auto-overridden to `all` on scheduled runs
  - Bash array (`GREP_ARGS`) for safe grep pattern expansion with bracket characters
  - `PublishTestResults@2` scoped to exact XML path instead of `**/*.xml`
  - `publishRunAttachments: false` on both E2E and API stages
  - Artifact names suffixed with `$(System.JobAttempt)` to prevent collision on retries
  - `QA_AUTH_USER` documented as commented example for the 2-job parallel model
- **`integrations/playwright/README.md`** - new section: Visual AI helper optional pattern.
- **`templates/qa-readme.md`** - new fields: `ADO Project`, `Last Run` summary table,
  `Flaky Tests` inline annotation convention.

### Changed

- **`scripts/init.js`** - `fixtures/base.ts` added to e2e scaffold copy list; integration
  scaffold replaces the `integration/README.md` placeholder; memory template files seeded
  from `templates/memory/` via `fs.readFileSync`.
- **`scripts/upgrade.js`** - integration scaffold, `disputed/` defect folder, and memory
  templates are all seeded idempotently on upgrade for existing projects.
- **`docs/folder-structure-guide.md`** - `06-defects/` updated to document `disputed/`.
- **`templates/defect-report.md`** - `Status` field extended with `Disputed` value.
- **`qa/memory/INDEX.md`** template updated to pre-populate rows for the three new memory
  template files.

---

## [1.10.0] - 2026-05-19

### Added

- **`integrations/ado-powershell/pipelines/azure-pipeline-qa.yml`** - pipeline template
  significantly expanded:
  - New **Stage 3: API Integration Tests** - separate stage for `qa/07-automation/integration`,
    with its own `PublishTestResults` and `PublishPipelineArtifact` tasks.
  - **Cross-project repository checkout** via `resources.repositories` block; each stage
    now performs an explicit `checkout: source`.
  - **Smoke test step** in the E2E stage - validates `QA_BASE_URL` is reachable via `curl`
    before running the suite.
  - **Commented placeholder** for `AzureCLI@2` login task (Playwright Workspaces / Entra ID)
    in both E2E and API stages, with `PLAYWRIGHT_SERVICE_URL` env var placeholder.
  - Optional nightly schedule block (commented out).
  - `PublishPipelineArtifact` tasks for HTML report and trace artifacts in both stages.
- **`integrations/playwright-azure-reporter/README.md`** - fully rewritten:
  - Variables split into local (PAT) vs CI/CD (`SYSTEM_ACCESSTOKEN`) sections.
  - Config snippet updated to use `ADO_ORG`, `ADO_PROJECT`, `orgUrl` constructed from
    `ADO_ORG`, and `SYSTEM_ACCESSTOKEN ?? AZURE_TOKEN` token fallback.
  - New **Playwright Workspaces reporter** section (`@azure/playwright` +
    `playwright.service.config.ts` + Entra ID authentication notes).
  - Troubleshooting table expanded with pipeline-specific `401` scenario.

### Changed

- **`azure-pipeline-qa.yml`** - variable names aligned with current conventions:
  `AZURE_TOKEN` / `ADO_ORG_URL` / `ADO_PROJECT_NAME` replaced by `ADO_ORG` / `ADO_PROJECT`;
  `ADO_PLAN_ID` split into `ADO_E2E_PLAN_ID` / `ADO_API_PLAN_ID`; `SYSTEM_ACCESSTOKEN`
  replaces PAT for ADO reporter authentication.
- **`azure-pipeline-qa.yml`** - E2E job `timeoutInMinutes` increased from 60 to 90.
- **`azure-pipeline-qa.yml`** - trigger reduced to `main` only (removed `qa` and
  `release/*` branches); trigger rationale documented in comments.
- **`azure-pipeline-qa.yml`** - E2E test run consolidated from two `@grep`-tag steps
  (P0 + P1/P2) into a single `--grep-invert "_inspect|_diag"` run with `continueOnError: true`.
- **`azure-pipeline-qa.yml`** - cache target changed from `~/.cache/ms-playwright` to
  `node_modules` per workspace; `cacheHitVar` added to both cache tasks.
- **`azure-pipeline-qa.yml`** - `pool` block moved above `variables` for readability;
  `ADO_SYNC_DISABLED` variable removed.

---

## [1.9.1] - 2026-05-15

### Added

- **`integrations/ado-powershell/scripts/md-to-tc-mapping.ps1`** - new script that parses a
  Plan-de-Pruebas markdown file and generates `tc-mapping.json`. Reads the Tabla de Pruebas
  table, detects columns dynamically, skips Bloqueado rows (PENDING-CODE), splits steps by
  `<br>`, and strips leading numbering. Supports a `-TableSection` parameter for plans with
  non-standard headings. This was previously missing from the framework, forcing agents to
  implement ad-hoc parsers in each project.

### Fixed

- **`create-testplan-from-mapping.ps1`** - removed Unicode characters that caused
  `MissingArrayIndexExpression` parser errors in PowerShell 5.1.
- **`create-testplan-from-mapping.ps1`** - added auto-load of `ado-powershell` skill when
  `New-AdoTestCase` is not yet in scope; script no longer requires manual dot-sourcing before
  invocation.
- **`create-testplan-from-mapping.ps1`** - added fallback to `$mapping.items` when
  `$mapping.testCases` is absent, for compatibility with mappings generated by older sessions.
- **`inject-ado-ids.ps1`** - fixed broken regex (`\Q...\E` is not valid PowerShell); replaced
  with `[regex]::Escape()`. Added `-AdonIdsDir` parameter to process all `ado-ids-*.json`
  files in a directory in one pass. Added `-DryRun` switch. Fixed UTF-8 encoding on write.

---

## [1.9.0] - 2026-05-15

### Changed

- **`create-testplan-from-mapping.ps1` refactored** - removed all ADO-specific logic (auth headers,
  `Invoke-RestMethod` calls, XML step construction). The script now delegates to `New-AdoTestCase`
  and `Add-AdoTestCaseToSuite` from `@keber/ado-powershell`, keeping `qa-framework` free of
  ADO implementation details. Requires `@keber/ado-powershell` ≥ 1.3.0.
- **Script parameters simplified** - `-OrgUrl`, `-ProjectName`, and `-Token` removed from
  `create-testplan-from-mapping.ps1`. Caller is responsible for loading the ADO session via
  `. .github/skills/ado-powershell/load.ps1` before invoking the script.
- **`tc-mapping.json` schema extended** - added optional `steps` (string array) and
  `expectedResult` (string) fields per test case. When present, steps are sent to ADO as
  `Microsoft.VSTS.TCM.Steps`; all steps except the last are `ActionStep`, the last is
  `ValidateStep` with `expectedResult`.
- **`qa-ado-integration` SKILL.md updated** - Step 3 now specifies exactly how to parse the
  Tabla de Pruebas columns (`Steps` split on `<br>`, strip numbering prefix) to produce
  `tc-mapping.json` with steps.

### Added

- **Guard in `create-testplan-from-mapping.ps1`** - fails fast with a clear message if
  `New-AdoTestCase` is not available (ADO session not loaded).

### Requires

- `@keber/ado-powershell` ≥ **1.3.0** - adds `$ExpectedResult` parameter to `New-AdoTestCase`
  and `ValidateStep` support in the generated TCM steps XML.

---

## [1.8.0] - 2026-05-07

### Changed

- **Pipeline Stage 3 now produces "Plan de Pruebas"** - a single document per sprint+module
  that combines test plan context (scope, strategy, preconditions, test data) with a full TC
  table including numbered steps and expected results. Replaces the previous split between a
  high-level plan and separate TC-{ID}.md files for most workflows.
- **Stage 4 (`qa-test-cases`) role redefined** - from "generate TC-{ID}.md files" to
  "expand steps in Plan de Pruebas table when Stage 3 produced summary-level steps". Standalone
  `TC-{ID}.md` files are now optional and used only for complex/reusable TCs.
- **ADO integration prerequisite updated** - `qa-ado-integration` now reads from
  `Plan-de-Pruebas-{proyecto}-Sprint-{N}-{modulo}.md` (Tabla de Pruebas) instead of
  `qa/03-test-cases/automated/`. Each module file -> one ADO Test Suite; each table row -> one
  ADO Test Case with steps.
- **`02-test-plans/` restructured** - from flat `automated/` and `manual/` subdirectories to
  `sprints/Sprint-{N}/` per-sprint structure. Both tracks share the same Plan de Pruebas document.

### Added

- **`templates/test-plan-sprint.md`** - new primary Plan de Pruebas template. Includes header,
  12 sections, and Tabla de Pruebas with column guide. Uses `{{PLACEHOLDERS}}` throughout.
- **`skills/qa-test-plan/references/plan-de-pruebas-template.md`** - full template with example
  table rows, steps writing conventions, priority decision tree, and automation feasibility rules.
  Replaces `references/priority-and-feasibility.md` (old file kept for reference, now legacy).
- **`upgrade` Section 6** - non-destructive migration of old `02-test-plans/` structure:
  moves `automated/` -> `sprints/legacy-automated/`, `manual/` -> `sprints/legacy-manual/`, and
  flat `.md` plan files -> `sprints/legacy/`. Creates `03-test-cases/README.md` if missing.

### Deprecated

- **`templates/test-plan.md`** - use `templates/test-plan-sprint.md` instead.
  Old file kept for reference; contains deprecation notice at top.
- **`02-test-plans/automated/` and `02-test-plans/manual/` subdirectory convention** -
  replaced by `02-test-plans/sprints/Sprint-{N}/` per-sprint structure.

### Migration

Run `npx qa-framework upgrade`. Section 6 of the upgrade script handles the `02-test-plans/`
migration non-destructively: existing plan files are moved, not deleted.

---

## [1.7.2] - 2026-05-06

### Fixed

- **`init` no longer overwrites `qa/AGENT-NEXT-STEPS.md`** on already-initialized projects.
  The file was written with a bare `fs.writeFileSync` (no existence check), causing active sprint
  checklists to be silently replaced. Changed to `writeIfMissing` - consistent with all other
  project-owned files.

---

## [1.7.1] - 2026-05-06

### Fixed

- **Agent instructions template extracted** - `templates/qa-framework.instructions.md` is now
  the single source of truth for QA agent rules. Both `init` and `upgrade` read and interpolate
  this file instead of maintaining separate hardcoded strings, eliminating the rule divergence
  that caused `upgrade` to deploy only 7 rules instead of 11.
- `upgrade.js` - removed `buildCopilotInstructions()` function (dead code after template extraction).

---

## [1.7.0] - 2026-05-06

### Changed

- **Agent instructions moved to `.github/instructions/qa-framework.instructions.md`** - the
  framework no longer writes to `.github/copilot-instructions.md`. The new file is a VS Code
  `*.instructions.md` file with `applyTo: '**'` frontmatter, which Copilot loads automatically.
  This eliminates the conflict between framework-owned rules and project-owned custom instructions:
  both files coexist independently and the framework file is freely upgradeable.

### Added

- **`upgrade` step 2b - automatic migration of old `copilot-instructions.md`**:
  - If the file contains only QA Framework content (any previous version) -> the file is deleted.
  - If the file contains custom instructions and a QA Framework section -> the QA section is stripped and the custom content is preserved.
  - If the file contains no QA Framework content -> the file is left untouched.
  The detection marker is the heading `# QA Framework Instructions`, consistent across all versions.

### Migration

Run `npx qa-framework upgrade`. No manual steps required.
See `MIGRATION-NOTES.md` - section "Upgrading from a version that used `.github/copilot-instructions.md`".

---

## [1.6.2] - 2026-05-05

### Added

- **`tests/helpers/debug/`** - diagnostic scripts directory created by `init` and `upgrade` inside
  `07-automation/e2e/tests/`. Scripts here are excluded from test runs via `testIgnore`.
- **`tests/seeds/`** - data seeding specs directory created by `init` and `upgrade` inside
  `07-automation/e2e/tests/`. Excluded from test runs via `testIgnore`.
- **`testIgnore`** in `playwright.config.ts` template - excludes `**/helpers/debug/**` and
  `**/seeds/**` from Playwright test discovery.
- **`upgrade` step 5e** - patches existing `playwright.config.ts` in `e2e/`: replaces
  `testDir: '.'` with `'./tests'`, injects `testIgnore` if missing, creates `helpers/debug/`
  and `seeds/` if absent.
- **Dual-Track Pipeline** section in `docs/folder-structure-guide.md` and `qa/QA-STRUCTURE-GUIDE.md`
  - documents the automation track and manual track as parallel paths sharing `01-specifications/`
  as source of truth. Includes entry point table (3 scenarios) and track selection guidance.
  Clarifies that `03-test-cases/` is the manual track artifact and `04-test-data/` is optional.

### Fixed

- `qa/QA-STRUCTURE-GUIDE.md` - removed stale reference to deleted `docs/generalization-decisions.md`
  from the `06-defects/` section.
- `README.md` - pipeline table updated with Track column; `03-test-cases/` and `04-test-data/`
  annotated as manual-track / optional in the directory tree.

---

## [1.6.0] - 2026-04-29

### Changed (breaking - automated by `upgrade`)

- **`07-automation/` restructured**: the Playwright project root moves from `07-automation/` to
  `07-automation/e2e/`. Affected files: `playwright.config.ts`, `global-setup.ts`, `package.json`,
  `.env.example`, `fixtures/`. Spec stubs move from `07-automation/e2e/{module}/` to
  `07-automation/e2e/tests/{module}/`. Run `npx qa-framework upgrade` to migrate automatically.
- `testDir` in `playwright.config.ts` template is now `'./tests'` (was `'.'`).
- `QA_DIR` in the Azure Pipeline template now points to `qa/07-automation/e2e` (was `qa/07-automation`).
- CI commands: `cd qa/07-automation/e2e && npm install && npx playwright install chromium`.

### Removed

- `agent-instructions/` directory (legacy monolithic per-task instruction files) - superseded by `skills/`
  architecture since v1.5.0. All behavior is now in `skills/*/SKILL.md` + `references/`.
- `docs/comparison-matrix.md` - superseded by `docs/skills-architecture.md`.
- `docs/generalization-decisions.md` - internal design notes; no longer relevant.

### Documentation

- `docs/architecture.md` - updated for v1.6.0: correct 07-automation/e2e/ tree, removed blazor-radzen
  stub, added `.github/skills/` and `memory/` to target project box.
- `docs/installation.md` - rewritten: correct `npm install` command, no interactive prompts, correct
  directory tree with e2e/integration/load, added `upgrade` command section.
- `docs/usage-with-agent.md` - rewritten: all `00-guides/` references replaced with `.github/skills/`,
  session workflows updated to reflect skills model, DO/DON'T list corrected (e2e/ is now correct run location).
- `README.md` - version bumped, `agent-instructions/` entry removed from package tree.

### Added

- `07-automation/integration/` - placeholder for API/integration tests (k6, JMeter, Azure Load Testing);
  created on `init` and `upgrade`.
- `07-automation/load/` - placeholder for load and performance tests; created on `init` and `upgrade`.
- **`scripts/upgrade.js` migration section 5** - detects old v1.5.x structure and relocates all
  affected files non-destructively (moves only when destination does not exist; warns on conflict).
- **Stage 5b - Test Stabilization** (`skills/qa-test-stabilization/`) - skill for exhaustively
  reviewing and stabilizing generated Playwright tests before ADO integration. Covers baseline
  collection, failure classification (9 categories), false-positive validation, confidence scoring
  (>=90% exit threshold), `STABILIZATION-REPORT.md` schema, and upstream artifact update rules.

### Planned

- `qa-framework generate spec <module-name>` - scaffold a full spec set from CLI
- `qa-framework validate` - check `qa/` structure for compliance with conventions
- Integration: `jest` support alongside Playwright
- Integration: GitHub Actions pipeline template (alongside existing Azure Pipelines template)

---

## [1.0.0] - 2026-03-04

### Added

- **Framework scaffold** - initial `qa/` directory tree with 9 numbered folders (00-08)
- **6-file submodule template set** - `00-inventory` through `05-test-scenarios`
- **Agent instructions** - 7 purpose-specific Markdown instruction files for IDE agents
- **Standards** - naming conventions, bug report template, test case template, test data guidelines
- **Automation scaffold** - generalized Playwright `playwright.config.ts`, `global-setup.ts`, `.env.example`, `fixtures/auth.ts`
- **Optional integrations** - stubs and READMEs for Playwright, `playwright-azure-reporter`, and ADO PowerShell
- **CLI entry point** - `qa-framework init`, `generate`, `validate` commands
- **Documentation** - architecture, comparison matrix, generalization decisions, installation guide, usage-with-agent guide, spec-driven philosophy, folder structure guide
- **Migration notes** - `MIGRATION-NOTES.md` for projects moving from embedded to package-based framework

---
