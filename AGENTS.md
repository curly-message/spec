# AGENTS.md

Behavioral guidelines for LLM coding assistants working on the **Curly Message
Format** family. Applies to anything that drives commits, PRs, issues or file
edits in any of its repositories.

## How the files are laid out

- **This file holds the full rules for the whole family.** Every other
  repository of the family carries a short `AGENTS.md` that defers to it and
  states only what differs there (see *A new repository* at the end). A rule
  lives in one place.
- **`CLAUDE.md` imports `AGENTS.md`** (`@AGENTS.md`), so Claude Code loads it;
  other agents read `AGENTS.md` directly.
- **Precedence:** these repo rules override an agent's own memory or
  preference. If memory conflicts with this file, follow this file.
- **Tradeoff:** the rules bias toward caution, correctness and not breaking a
  published package over speed. For trivial tasks, use judgment.

---

## The family

| Repository | Packages | Role |
|------------|----------|------|
| [`spec`](https://github.com/curly-message/spec) | `SPEC.md`, `CST.md`; `@curly-message/conformance` (`conformance/`); the site (`site/`, private) | the format: the normative document, the conformance set every implementation runs, and the public site with the playground; hosts the **shared issue tracker** |
| [`parsers`](https://github.com/curly-message/parsers) | `@curly-message/parser` (`js/`), `github.com/curly-message/parsers/go` (`go/`), `curly-message-parser` (`rust/`), `curly-message-parser` (`python/`), `curly-message/parser` (`php/`) | the implementations, one directory per language, each a standalone package with no root manifest |
| [`parser-php`](https://github.com/curly-message/parser-php) | `curly-message/parser` for Composer | the tree of `parsers`' `php/`, which Packagist reads at a repository's root: written by `parsers`' publish workflow and by nothing else, tagged `vX.Y.Z` |
| [`lint`](https://github.com/curly-message/lint) | `@curly-message/lint` (`lint/`), `@curly-message/eslint-plugin` (`eslint-plugin/`), `curly-message-lint` (`rust/`), `curly-message-lint` on PyPI (`python/`), `github.com/curly-message/lint-go` (`go/`), `curly-message/lint` for Composer (`php/`) | the linter as a Rust crate, its rules and the `curly-lint` command; beside it, npm workspaces: the library and the command over that crate compiled to WebAssembly, and the ESLint plugin over them; and the crate's command as a native program, in a Python wheel per platform, behind a launcher in a Go module and behind one in a Composer package |
| [`lint-go`](https://github.com/curly-message/lint-go) | `github.com/curly-message/lint-go` for the go command | the tree of `lint`'s `go/` with the native command of each platform, which the go command reads at a repository's root: written by `lint`'s publish workflow and by nothing else, tagged `vX.Y.Z` |
| [`lint-php`](https://github.com/curly-message/lint-php) | `curly-message/lint` for Composer | the tree of `lint`'s `php/` with the native command of each platform, which Packagist reads at a repository's root: written by `lint`'s publish workflow and by nothing else, tagged `vX.Y.Z` |
| [`editors`](https://github.com/curly-message/editors) | `curly-message.curly-message-format` for VS Code, on the VS Marketplace and Open VSX (`vscode/`) | editor support: the TextMate grammars of a message and their injections into JSON and YAML |

Issues for every repository of the family live in
[`curly-message/spec`](https://github.com/curly-message/spec/issues); `parsers`,
`lint` and `editors` take pull requests only, and `parser-php`, `lint-go` and
`lint-php` take neither: a change to the parser's PHP package is a pull
request to `parsers`, and one to the linter's Go module or its Composer
package a pull request to `lint`.

### This repository

Tech stack — **ground truth, do not assume otherwise**:

| | `conformance/` | `site/` |
|---|---|---|
| Language | TypeScript, ESM only | JavaScript, ESM only |
| Package manager | npm, one lockfile per package | npm, one lockfile |
| Build | tsup | `node build.mjs` (`marked`) |
| Tests | vitest | `node --test` |
| Lint | ESLint flat config with `@stylistic`, run by a pre-commit hook | none |
| Runtime dependencies | none | none shipped; the playground runs the parser the lockfile pins |
| Supported runtimes | Node 22+, Bun, Deno 2 | Node 22 to build; any current browser |
| CI | `tests-conformance.yml` (calls `tests.yml`), `bench-conformance.yml` (calls `bench.yml`) and `bench-label.yml`, `publish-conformance.yml` (calls `publish.yml`), `release-spec.yml`, `rerun.yml` | `tests-site.yml`, `bench-site.yml` (calls `bench.yml`) and `bench-label.yml`, `site.yml` |

Commands, run from the package directory:

| Command | What it does |
|---------|--------------|
| `npm ci` | install from the lockfile |
| `npm test` | `conformance/`: build, typecheck the source and the shipped declarations, lint, then the suite against the source and against the build; `site/`: build, then read the pages back |
| `npm run test:bun`, `npm run test:deno` | `conformance/`: build, then the suite on Bun or Deno — what the runtime legs of CI run |
| `npm run bench` | `conformance/`, `site/`: build, then the benchmark (`bench/rows.mjs`); the site's drives the playground in Chromium |
| `npm run bench -- --compare <dir>` | `conformance/`, `site/`: the same, beside the package checked out and built at `<dir>` — what `bench.yml` runs on a PR, called by `bench-conformance.yml` or `bench-site.yml` |
| `npm run lint:fix` | `conformance/`: fix what the formatting contract reports |
| `npm run manifest` | `conformance/`: rewrite `index.json` from the fixtures |
| `npm run serve` | `site/`: build and serve with a rebuild on change |

Repository map:

| Path | Role |
|------|------|
| `SPEC.md` | the specification: version 3 of the format and nothing else |
| `CST.md` | the concrete syntax tree, a companion that adds nothing to the format |
| `CHANGELOG.md`, `MIGRATIONS.md`, `RULINGS.md` | every revision of the document, the path off an earlier version, and why the rules read as they do |
| `conformance/fixtures/`, `conformance/schema/`, `conformance/index.json` | the set: fixtures pinned to sections, their JSON Schema, the manifest |
| `conformance/src/` | the JavaScript runner and the loaders the package exports |
| `conformance/bin/` | the `curly-message-conformance` command and the manifest writer |
| `conformance/bench/` | the rows of the benchmark, the harness that measures them, `check/`, the rows the harness is checked on, and `kept.json`, the messages that size what a parser keeps (§11) |
| `conformance/RUNNER.md`, `conformance/defects.json` | what a runner in another language is held to, and the deliberately wrong adapters it is audited against |
| `site/` | the site's generator, its two own pages and the playground |
| `site/bench/` | the rows of the site's benchmark, and its copies of the harness and of `check/` |
| `brand/` | the marks, under their own terms |

### Dependencies across the family

- `@curly-message/parser` and `@curly-message/conformance` have **no runtime
  dependencies**. The parser tests against the set as a `devDependency`; an
  implementation in another language vendors the set's release archive
  (`conformance-<version>.zip`, attached to each release of the set with its
  digest in the release notes) or fetches it when its tests run, pinned by
  that digest and checked against it before it is read.
- `curly-message-lint` depends on `curly-message-parser`, the Rust parser.
  `@curly-message/lint` runs that crate compiled to WebAssembly, built into
  the package, so it carries its parser and has **no dependency** on
  `@curly-message/parser`; the conformance set's tree cases hold every parser
  to one tree. `@curly-message/eslint-plugin` **pins** the linter
  **exactly**: both release from one repository, together. `curly-message-lint`
  on PyPI is built from the crate in its repository's tree and depends on no
  package: its README and changelog name the crate release each version
  carries. `github.com/curly-message/lint-go` carries the command the same
  way and requires no module, and `curly-message/lint` for Composer does and
  requires no package.
- `curly-message.curly-message-format` tests against `@curly-message/parser`
  and `@curly-message/conformance` as exact `devDependencies`: its suite holds
  the grammar to the parser's tree over the set's messages.
- The site pins the parser through its lockfile; the playground runs that
  release.
- A peer range is **widened, never narrowed**: narrowing fails a project still
  on a version (or prerelease) the old range accepted. A prerelease line needs
  an explicit widening (`^3.1.1 || ^3.2.0-next.0`).

## Architecture you must respect

**The specification is normative; usage decides what it says.** Where an
implementation and `SPEC.md` disagree, that is a bug report against one of
them — decide which, and say so, rather than quietly changing the other. What
the document settles is argued from how messages are written and read, not from
what it happens to say today. Within `curly-message-3`, what a message resolves
to does not change, but for the three exceptions `README.md`'s *Status* names;
an amendment that would change it belongs to a later version of the format.

**Behavior changes are format changes.** Anything that alters what a message
resolves to changes `SPEC.md`, its `CHANGELOG.md`, the conformance set and every
implementation in the same round of work, released together by one plan (§4).

**The conformance set is the contract.** Every fixture cites the section it
tests, and the set's own tests hold each citation to a heading of the document.
An implementation runs the whole set in its tests; a behavior no fixture pins
is a gap in the set, not freedom for the implementation.

**Implementation independence is the point.** The format exists so that
implementations can target it without inheriting a host library. A published
surface of the family implements the format, never a host's calling
convention; an adapter that presents a package to a host belongs in that host's
repository. The family's documents name no host library and no adapter — the
format's origin, `@sveltekit-i18n/parser-default`, is the one host package they
name.

## Invariants — do NOT break these without explicit user sign-off

1. **No runtime dependencies** in the parser or the conformance set. In a
   language whose Intl level needs a library the language does not carry, that
   library is an optional dependency the level opts into — a Python extra, a
   Cargo feature, a Go module of its own, a Composer `suggest` — and the core
   builds, tests and resolves without it. Adding a dependency to the core, or
   an optional one beyond what an Intl level needs, is a blocking change —
   stop and ask. Which library a level opts into is the package's choice, a
   faster one included, so long as it stays optional.
2. **No breaking changes** to a released package's public surface or exported
   types.
3. **No host coupling** (above). A dependency on a host library is a blocking
   change.
4. **Stated runtimes:** the tech-stack table of each package the family
   publishes is the ground truth for the runtimes or toolchains it supports,
   and for a JavaScript package its module format. The source touches no API
   beyond what the stated runtimes all share (for JavaScript, the `node:`
   modules Bun and Deno implement among them), and CI has a leg per stated
   runtime or toolchain on at least one OS. An OS whose runners are scarce,
   macOS, may run only some of them, as the repository's `AGENTS.md` says,
   and runs none on a pull request or a push: its legs run before a release
   is published, and by hand. They run on Intel (`macos-15-intel`), whose
   machines GitHub places sooner than Apple silicon's (`macos-latest`), but
   where a repository's `AGENTS.md` says otherwise, and move to Apple silicon
   before GitHub retires its Intel macOS in 2027.
   Reaching beyond them, dropping a runtime, raising a
   minimum version or changing the module format is a blocking change.
5. **Generated output** — what a build writes (`dist/`, `_site/`, `target/`)
   — is never hand-edited and never committed. Generated source that a
   package format serves from the repository's tree (a Go module, a Composer
   package) is the exception: it is committed, never hand-edited, and CI
   regenerates it and fails where it differs. A tool's built artifact that a
   registry serves only from a repository's tree is the second exception: it
   is committed to a repository that the tool's publish workflow alone writes
   to, built from a tag, with its digest in that release's notes, and never
   to a repository that source is written in: beside the artifact it holds
   only files copied unchanged from that tag, among them the launcher that
   runs it. The parser and the conformance set ship
   as source in every language.

---

## 1. Think before coding

**Don't guess. Don't hide confusion. Surface tradeoffs.**

- State assumptions explicitly; if unsure, ask. Clarifying questions belong in
  chat **before** mistakes show up in the diff.
- If multiple interpretations exist, present them — don't pick silently.
- For non-trivial changes, propose the plan in chat **before** touching files.
- **Refetch before reasoning, don't recall.** In long sessions, fetch current
  state (PR/issue meta, branch state, file content, CI status) instead of
  trusting memory. In-session recall is a cache; the system is the source of
  truth.

## 2. Simplicity first

Minimum code that solves the problem. No speculative features or
abstractions. Validate only at boundaries (a caller's options, a message, a
catalogue) — internal contracts are contracts. A package fails soft at its
public edges: a missing payload key, an unknown modifier or a prototype-named
key degrades to something sensible instead of throwing.

## 3. Surgical changes

**Touch only what you must. Match existing style even if you'd write it
differently.**

- Don't "improve" adjacent code or formatting unrelated to the task.
- Don't refactor what isn't broken.
- Remove only the imports/vars/types **your** change orphaned.
- **A finding in the PR's own change is the PR's.** A defect the PR
  introduces, or one its code is the first to reach, is fixed in that PR
  (§4), never moved to an issue or a follow-up. A finding leaves the PR only
  where it lies in another package or repository, where its fix changes a
  published surface, the format or an invariant, or where `main` has the
  defect without the PR and its fix is larger than the PR.
- **Findings along the way.** Unrelated dead code, a bug or a stale doc is
  not fixed in the same PR, and not left in chat or in the PR's notes alone,
  where it ends with the PR. Once reproduced, a small fix that decides
  nothing gets a PR stacked on the current branch, not one after the current
  PR: its branch starts at the current branch's tip, its PR targets that
  branch and joins its stack (§8), and it goes through the whole cycle with
  the stack. Its branch starts from `main` only where the
  finding lies in another repository, or no branch is in flight. Anything
  larger, or anything the user
  decides, gets an issue in the
  [shared tracker](https://github.com/curly-message/spec/issues) with its
  scenario. Both are opened without asking. The PR that found it links
  either under `## Notes`. An impression not reproduced is neither. An issue
  takes the milestone of the release the current work lands in when that
  release would ship the defect (`parser 3.2.0`), and the package's open
  line's (`parser 3.x`) otherwise; the release plan (§4) lists what its
  milestone holds. Only a finding worth landing in a stable release counts:
  a defect a consumer of a published package, its docs, the site or the
  playground can meet — in behavior, types or cost — or a gap in a
  repository's own checks. A nit, a matter of taste, or friction of the
  agent's own tooling or environment is neither; mention it in chat at most.
  A defect in a package outside the `curly-message` organization (a dependency,
  a runtime, a host library) gets no issue in the shared tracker: it is
  mentioned in chat, and under `## Notes` of the PR that met it where one is
  opened.

## 4. Verify and review

**Every commit's tip is green.**

- Before each code commit, the build **and** the test suite pass. Report the
  real output — never claim done without running them.
- Type, lint and build errors never reach a commit, not even WIP.
- Doc-only changes skip the build and the review cycle, but each statement is
  checked against the code it describes, links resolve and markdown renders.

**Nothing merges unreviewed.** A green suite only proves what it tests. Every
change goes through this cycle:

1. **Design check before code.** For a non-trivial change, a small panel
   argues against the plan before any implementation, above all where it
   leans on behavior it does not own (`Intl`, a runtime, ESLint, a bundler).
   A flawed design costs more than any code bug a later round catches. The
   check ends on a round that raises no objection to the text as it stands.
   A change made after the last round gets a check of that change alone, not
   a new round; a place that draws an objection a third time goes up the
   ladder.
2. **Develop**, verified as above.
3. **Review**, its scope picked by the change's risk and by the planned
   issues it touches. Each finding needs a concrete scenario (input → wrong
   output) and must survive independent skeptics trying to refute it. A
   finding is **blocking** or a **note**. Blocking: a wrong result or report,
   a raise or state that outlives a call, a cost nothing bounds, a type that
   breaks a consumer, a false statement in a document. Anything else is a
   note: a missing test, wording, a time marked `noise`. A cost that
   grows with a value outside the message is measured beside what the
   released parser pays for the same scenario: it is blocking where it is an
   order of magnitude above that, and a note within it, and a bound the
   document lacks gets an issue (§3). Every
   round also reviews **performance** against the base branch, at runtime and
   in the type checker: what the change adds to a hot path, what it retains
   and whether that stays bounded, what it adds to the consumer's bundle, and
   what its types cost the checker. A performance finding needs the same
   concrete scenario, measured by count (calls, instantiations, bytes) and by
   time (see *Benchmarks*). Performance work goes where consumers spend the
   most time first; a change that speeds up a rare shape is taken only when it
   costs the common flows nothing measurable. When a measurement shows that a
   planned item does not pay off, it is reported with that measurement before
   it is implemented, never done anyway.
4. **Ground every claim.** A reviewer proves an assumption from the source
   (the specification, the engine's behavior on every supported runtime) or
   by reproducing it — never from memory.
5. **Fix red → green** (§13), as fixups into the commit that introduced the
   defect (§6).
6. **Review the fix.** Each round of fixups for blocking findings gets a
   review of its own delta, not of the design again, and the rounds go on
   until one confirms nothing blocking. A round is reviewed once every run
   on its head finished and passed: a head red on a runtime or an OS the fix
   was not run on is the fix's to finish, not a finding of its review. Notes
   are fixed in the same PR, in
   one batch, verified as any commit is (above), and start no round; a note
   whose fix changes what the code does is a fix like any other and gets its
   round. Findings that keep coming back in one place or of one kind mean
   the design is wrong there: such a place is not patched a third time, it
   goes up the ladder of *Where a finding is settled* below, which ends
   without waiting on the user. A round that touches only prose gets a
   self-check instead: each changed statement is checked against the code,
   or reproduced, on every version it claims to hold for.
7. **Run it where it is used** when a change touches how a package meets
   something its tests only simulate: the playground against the local build
   of the parser (`site/`), or a scratch project that installs the packed
   tarball for the linter, its command and the ESLint plugin.
8. **Review the release.** Before a minor or major release, review its whole
   diff across the repositories, for the bugs that live between features no
   single PR contains.

The user decides when a PR merges; the cycle decides when it is ready to ask.
A PR is offered for merge only once the whole cycle ran on its final head and
CI is green: every run on that head finished and passed. A head with no test
run is green only where it touches none of a workflow's paths; a PR with a
merge conflict, or retargeted with no push since, runs nothing. The offer lists each step with its outcome — the design check,
each review round and what it found, the run where it is used (or why it does
not apply), CI — and names any step not run, the notes left as they are with
the reason for each, and every issue the PR opened (§3) with why it was not
fixed in the PR.

### Where a finding is settled

**Clean code comes first.** A finding is settled where its fix is clean. One
that no clean fix in a package settles is a defect of the document, though a
single implementation meets it.

- **Pin it first.** A blocking finding gets the case that reproduces it
  before its fix: a fixture of the conformance set where a message and its
  data show it, a test of the package otherwise. A finding no case can pin
  is one about prose: it takes the self-check of step 6 and starts no round.
- **A bend is not written.** A fix is a bend where it emulates what another
  host does and its own language has no counterpart for, models the
  internals of a library or a runtime, needs a paragraph to justify (§12),
  or guards more than the code it guards does. A fix that would be one goes
  up the ladder instead. A bend that neither `SPEC.md` nor a fixture forces
  is no finding against the document: the package drops it, or the case
  that forces it joins the set first.
- **The ladder.** A place is a section of `SPEC.md` or a module of a
  package. A module's findings are counted per PR and a section's across
  every PR of one revision of the document, whatever the rounds are called.
  1. **Fix it in the package**, where the fix is clean — twice in one place
     at most.
  2. **Redesign the place in the package** on its third blocking finding, or
     on a fix that would be a bend: every finding the place drew is read
     together, and two or three designs go through the design check of
     step 1.
  3. **Change the document** where no design is clean. The designs that
     failed are the change's justification, and its PR names them.
  4. **Narrow the document** where a finding comes back after that:
     `SPEC.md` stops settling the question and leaves it to the
     implementation, which documents its bound or its reading, and the
     cases that pinned it become conditional on what an adapter states.
     Nothing follows this step, so every place ends.
- **`SPEC.md` changes on that justification and no other.** A change to it
  comes from step 3 or 4, or from a message two implementations resolve
  differently, with the fixture that pins it. What a released implementation
  resolves a message to stays as it is (§ Architecture), and the changes of
  one wave land as one revision. Wording nobody misread and a case no caller
  can meet change nothing.
- **A conflict is settled in this order**, and the answer is recorded in
  `RULINGS.md` with its reason: a fixture of the released set, where it pins
  the format (one that pins a single host's behavior is rewritten so that
  every host can pass it and the released parser still does); an earlier
  ruling; what the released parser resolves; what most implementations do;
  the reading that prescribes least.
- **Work across implementations runs in waves.** Each implementation's
  runner is first brought up to the set as `spec`'s `main` holds it, since a
  case a runner cannot read tells nothing of the package. Each then runs
  that set and gets one review round. A finding a case of the set fails,
  whose fix is clean, is fixed at once; one the set does not pin, or one
  that touches the document, is recorded, not fixed. A blocking finding no
  fixture can pin is checked once in every other implementation before it is
  settled, so that it does not come back one implementation at a time. The
  recorded findings are then settled together, the
  document and the set change once, the parser follows, then the other
  implementations, and the set and a review of the wave's delta verify it.
  Each wave reports its blocking findings per implementation and per section
  of `SPEC.md`, and the fixtures it changed; the waves go on until one
  confirms nothing blocking, and the release plan follows.
- **The user keeps what cannot be taken back**: a merge, a publish, a change
  to a released public surface, an invariant. Each reaches them with its
  choices, the evidence and a recommendation. Everything else the ladder
  settles, and its PR and `RULINGS.md` say how, for the user to read after.

### Benchmarks

- **Every package has one**, run by the commands its README names: one that
  measures the package, and one that sets it beside the same package checked
  out and built at `<dir>` — `npm run bench` and
  `npm run bench -- --compare <dir>` for a package npm manages.
- **One harness, rows per package.** A package lists its rows in
  `bench/rows.mjs`, each reading what the package ships — over a child
  process where the package is not JavaScript — so each side of a comparison
  measures its own build under the same row name. A row over a child process
  throws when that process fails, since output it never wrote can read as a
  count of 0. A child it keeps open between calls is started in its `run`,
  ends when its standard input closes, so that it ends with the process
  measuring it, writes and flushes each reply before it reads the next
  request, and is given back in its `close`; the row rejects a pending call
  once the child exits or fails to start. A time row over a child sends one
  child a batch per call, since a process started per sample measures its
  start; a row that measures a command end to end starts it per call. A
  package's name and version are each its `package.json`'s where that names
  it, and otherwise the `name` or `version` its `bench/rows.mjs` exports. An
  exported version that copies a manifest or a tag is held to it by the
  package's tests or its release workflow, or is read from the manifest when
  the rows load.
  `bench/harness.mjs` measures them and is the same file in every package
  (`lint` keeps one at its root for both workspaces): change every copy at
  once. A time row returns the function it times, which may return a promise
  the harness awaits; a row that holds something open while it is measured, a
  browser say, gives it back in its `close`. Each process that measures a row
  calls its `run` once, so what a row sets up is paid in each. Beside the
  harness, `bench/check/` holds rows that fail wherever two measurements share
  a process, rows whose measurements are scripted, and the `check.mjs` that
  runs the harness on both, holding the second to the verdict each is owed;
  it is the same in every package too, and each `bench.yml` runs `check.mjs`
  before the benchmark.
- **Counts and times.** A count (calls, instantiations) is deterministic and
  gates, so a count is something that should not grow — never one that grows
  with what the package legitimately holds, such as the cases of the set. It
  is the lowest of four readings, and `noise` where the lowest is the same on
  both sides and another reading is not.
  A time is measured base against change on one machine in one session, each
  side in processes of its own taking samples by turn, and reported with the
  range of its samples without their lowest and highest quarter.
- **What is noise is marked so.** A time is `slower` or `faster` where the
  difference is significant at 99% between the processes of the two sides and
  over 3%, in two measurements in a row; any other is `noise`, its difference
  beside it. The 3% is one for every package, and `slower` by over 10% fails.
  Both numbers stand in the harness: a package sets none of its own, and
  neither is raised to let a change through.
- **CI runs it on every PR** that touches what it measures and posts the
  table as a comment (on a PR from a fork, in the job's summary). A failing
  benchmark of the branch fails the job; so does a count that grew, a row gone
  missing or changing kind, a time `slower` by over 10%, or a failing benchmark
  of the base — unless the PR carries a `bench-accepted` label (a label change
  re-runs the job). The label is a deliberate exception: the PR says which
  rows are slower or grew, and why that is accepted. The workflow reads from
  the base commit whether the base has the package's `bench/rows.mjs`, and
  passes `--compare` only then; where it has none, as for the PR that adds the
  package or its rows, or one that renames its directory, nothing is compared,
  so only a failing benchmark of the branch fails the job. A `<dir>` that does
  not exist or has no `bench/rows.mjs` fails the run, whatever the label. A
  size that grew and a time `slower` by 10% or less are flagged for review.
- A hot path no row covers gets a row in the same PR.
- The release workflow writes `BENCH.md` into the release commit, so each
  published version records its results.

### Releases

**Releases are planned across the family, never one package at a time.** A
publish cannot be undone, and an exact pin or a peer range means a dependency
released after its dependent forces another release of the dependent.

- **Never infer a release.** A request to fix something is not a request to
  publish it; ask what remedy is wanted.
- **Plan before any publish, patches included.** For every package of the
  family, list what `main` holds since its last tag and every fix planned or
  in flight that touches it (the issues of the release's milestone included),
  and decide for each: release now, or defer. Show that table in chat;
  nothing is published until the user approves it.
- **The plan is a table of every step**, each with who takes it and the steps
  it waits on: the issues to resolve, the PRs to open and merge, each range
  bump, the checks below, each publish and each document update. It is
  ordered so that no package is published twice.
- **Leaves first.** The document's revision, then the conformance set, then
  the parsers, then the linter, whose crate and npm package both build on the
  Rust parser, then the ESLint plugin and the linter's Python package, Go
  module and Composer package, which carry the crate, and the VS Code
  extension, which tests against the parser and the set, then the site. A
  package is not published while a package it depends on holds an unreleased
  change or a planned fix it needs, unless the user deferred that fix by name.
- **Bump the family first.** Every range a package holds on the family
  (`devDependencies`, peer ranges, exact pins, lockfiles, the site's, a
  vendored or fetched archive and its digest) and every doc line naming a
  tested version moves to the latest released version in a PR merged before
  the publish.
- **What the registry shows is the version it shows.** Before each publish,
  go through what the registry will serve — the tarball of
  `npm pack --dry-run`, the wheel and sdist the package's own build writes,
  `cargo package --list`, the module zip the Go proxy builds from the tag,
  the archive of the tag Packagist serves, the `.vsix` the extension's build
  writes — with the README, which is the registry's page, and the docs it
  links to. Each statement describes the version being published and each
  link resolves. A mismatch is fixed before the publish, never in the next
  release.
- **Every package is shown in use.** The playground shows the parser, and a
  release that adds to what a message can say shows it there; the parser's
  suite runs the conformance set; the linter and the plugin are shown by the
  usage their READMEs give.
- **Every package is benchmarked** before it is published (see above).
- **Publishing:** one package per workflow run, by the registry's trusted
  publishing where it has one, with `release` as the publisher's
  environment. A run that stops once its tag is pushed is finished by
  re-running its failed jobs before the package releases again: they find
  the tag holding the same tree, push nothing, and publish only what the
  registry and GitHub lack. The PHP parser's run is finished through its
  workflow's `mirror` input instead.
  - **Tags** are namespaced by package directory, `<dir>-vX.Y.Z`
    (`js-v3.1.1`, `conformance-v4.1.0`, `lint-v1.0.0`). A Go module's is
    `<dir>/vX.Y.Z` (`go/v1.0.0`, a nested module's `go/intl/v1.0.0`): the go
    command reads a version only from a tag prefixed with the module's
    directory; a module served from a mirror is tagged `vX.Y.Z` there and
    `<dir>-vX.Y.Z` here, as a PHP package is. Packagist reads only a
    repository's root `composer.json` and
    tags Composer parses as versions (`v1.0.0`, never `php-v1.0.0`), so a PHP
    package is released through a repository it is the root of, tagged
    `vX.Y.Z`.
  - **Prereleases** take each registry's spelling: npm `X.Y.Z-next.N` under
    the `next` dist-tag, crates.io `X.Y.Z-next.N`, Go `vX.Y.Z-next.N`, PyPI
    `X.Y.ZrcN` (PEP 440), Composer `X.Y.Z-RC.N`. A registry with no
    dist-tags has only the spelling to set a prerelease apart. The VS
    Marketplace and Open VSX take plain `X.Y.Z`, so a VS Code extension's
    prerelease is an odd minor (`0.1.0`, `1.1.2`), its `.vsix` packaged with
    `--pre-release`, and a release an even one.
  - **A new package's first version:** on npm and crates.io, published by
    hand (`--tag next` on npm), then its trusted publisher is set to the
    workflow. On PyPI, by the workflow through a pending publisher
    registered beforehand, so no token exists; PyPI cannot name a reusable
    workflow as the publisher, so the job that uploads lives in the
    top-level workflow. Go and Packagist have no publish step: the
    workflow's tag is the release, and Packagist is registered once by hand
    with its GitHub hook. The Go proxy records a version on its first fetch
    for good; a bad one is retracted by a later release, never removed. The
    VS Marketplace is published to by the workflow through a
    trusted-publishing policy on the publisher. Open VSX registers a trusted
    publisher only for an extension it holds, so its first version is
    uploaded by hand from the run's build artifact, checked against the
    digest the build logged, and the workflow publishes the later ones.
- **Close the loop.** After a publish, confirm the version on its registry
  (`npm view`; PyPI's JSON API, `pypi.org/pypi/<name>/<version>/json`; the
  crates.io API, `crates.io/api/v1/crates/<name>/<version>`; the Go proxy's
  `<module>/@v/list`, and the hash `go mod download -json` reports against
  the one the build computed; Packagist's `p2` metadata,
  `repo.packagist.org/p2/<vendor>/<name>.json`; the VS Marketplace's
  gallery query,
  `marketplace.visualstudio.com/_apis/public/gallery/extensionquery`, which
  lists the versions it holds, and Open VSX's
  `open-vsx.org/api/<namespace>/<name>/<version>`, whose `files.download` is
  held to the digest in the release's notes) and update what follows it —
  the ranges and pins above, the site's lockfile, the other repositories'
  lockfiles — as part of the same plan.

## 5. Commit on approval

**Local changes are the default. Committing is the user's call.**

- Respond to requests by editing **locally**; show the diff; ask "ok?".
- Commit only after explicit approval ("ok", "commit it", or a fixup request).
- A modified working tree between turns is the **expected state**, not mess
  to clean up unprompted.
- **Approval is scoped to the named changes.** Approving X doesn't authorize
  bundling unrelated files into the commit.

## 6. Incremental commits & fixup hygiene

- **One concern per commit.** Each commit is self-contained and lands code in
  its **final form**.
- **Never** add code in one commit and refactor it away in a later commit on
  the same branch. Refinement of what the branch already introduced →
  `git commit --fixup=<sha>` + `git rebase -i --autosquash`, not an "address
  review" commit.
- "Fix this"/"amend" within an active branch means the **fixup workflow**.
- After an approved fixup, the autosquash rebase **and** the
  `git push --force-with-lease` are part of the same approved step.
- Commit messages: imperative mood, `type(scope): summary`. The scope is the
  package directory when the change is inside one (`feat(js): …`,
  `fix(lint): …`, `docs(conformance): …`); root-level changes leave it off
  (`docs: …`, `chore: …`).

## 7. Branch & push discipline

- **The default branch is `main`.** Never commit straight to it; never
  force-push a shared branch. Every repository allows rebase merges only, so
  `main` stays linear.
- **`main` carries only finished product.** No temporary bootstraps or
  workarounds for unpublished dependencies, no half-built surfaces.
  Branch-only scaffolding (e.g. a `file:` dev dependency standing in for an
  unpublished package) is removed before merge; until then the PR waits as a
  draft. A link between two packages of one repository that consumers never
  see is not scaffolding, and stays: npm workspaces, or a Go
  `replace … => ../`, which Go applies only in the main module. A Go module's
  release is built and tested without its `replace`, against the released
  version it requires — what a consumer resolves.
- **Branch from an up-to-date `main`**
  (`git fetch origin && git switch main && git pull --ff-only`), with a name
  that says what the work is: `fix/<slug>`, `feat/<slug>`, `chore/<slug>`,
  `docs/<slug>`, `perf/<slug>`.
- Rebase on `main` before pushing; on conflicts, **stop and ask**. Never
  merge `main` into a feature branch.

## 8. PRs

- **Every branch headed for `main` gets a PR**, opened as soon as it is
  pushed, without asking: each push to its head runs the tests of what it
  touches, on the head merged with its base as it stands then. A branch with
  no PR runs them by hand (`workflow_dispatch`). Keep it narrowly scoped;
  link out-of-scope follow-ups (§3) under `## Notes`.
- **A stack is for PRs of several commits each, on related topics.** Work
  too large for one PR is cut where its topics part, and what one commit
  holds joins the PR nearest its topic as a commit (§6): it is not split off
  into a PR of its own, but for a finding along the way (§3).
- **A PR built on another is stacked natively, never by a mention.** A PR
  that needs another open PR of its repository — its code, or only that it
  merges first — starts on that PR's branch, targets it, and is linked with
  it as a native GitHub
  [stack](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-stacked-pull-requests).
  A sentence in its body is not a stack: it shows no stack map and holds no
  merge order. The agent that opens the PR links the stack itself, in the
  step that opens it and without asking, and never leaves the link to the
  user. Where its GitHub tools hold no stack operation, it makes the link
  with `gh` on the endpoints below, though its environment keeps `gh` to
  other uses: the user allows `gh` for a stack's link, and for nothing
  else by this rule. The first PR on another creates the stack from the two
  (`gh stack link <below> <own>`, or `POST /repos/{owner}/{repo}/stacks`
  with the PR numbers bottom first), and each later one is added on top
  (`gh stack link <stack> <own>`, or `POST .../stacks/{number}/add`). A
  stack is one line of PRs, so a PR that several open PRs need at once is
  in no stack: each of them starts on its branch, targets it, and names it
  under `## Notes`. A stack holds the PRs of one repository, so a PR that
  waits on a PR in another repository names it under `## Notes` too. Those
  are the only dependencies a body states. A stack merges into `main` bottom first; after
  each merge, the next PR targets `main` and is rebased onto it — by hand
  where GitHub has not done so — and merges only once the runs on its new
  head are green. A branch force-pushed in a stack is followed by a rebase
  of each PR above it onto the one below it, bottom up, before anything else
  is pushed to them.
- Title ≤ 70 chars, describing the overarching scope. Body: a short summary,
  what was tested (real results), and the linked issue via closing keywords
  (`Closes curly-message/spec#N`).
- **An issue is closed by its full name.** The tracker lives in `spec`, so a
  PR or commit in another repository closes one with
  `Closes curly-message/spec#N`: a bare `#N` names an issue of the
  repository it is written in.
- **Keep PR meta in lockstep with the branch.** After every push, re-check
  that the title, summary, test results and scope still match the diff.
  Drift is a defect, not a follow-up.

## 9. Docs track code

Update docs in the same PR that invalidates them: `AGENTS.md`, each
`README.md` (a package's README is its npm page), each `CHANGELOG.md`, and the
doc comments on exported types. A code change that contradicts a doc updates
the doc, ideally in the same commit. Remove a feature → remove its docs.
Stale docs found along the way → §3. A change to what a message resolves to
also updates `SPEC.md` and its `CHANGELOG.md` (§ Architecture).

- **Links within the family** are relative inside a repository and GitHub
  URLs across repositories. The site's address appears only in a package's
  `homepage`, in a repository's Website field and in the site's own canonical
  URLs — never in a document, which reads the same on GitHub, on npm and on
  the site.
- **Names:** the format is the *Curly Message Format*; its machine-readable
  identifier is `curly-message`, versioned as `curly-message-3`.

## 10. Coding conventions

- Formatting is the linter's contract (the `@stylistic` block of each
  package's `eslint.config.js`: 2-space indent, single quotes, semicolons,
  trailing commas on multiline, spaced object braces, no trailing whitespace,
  at most one consecutive blank line, newline at EOF). `npm run lint` reports
  what breaks it and `npm run lint:fix` fixes it; a pre-commit hook runs it,
  and CI runs it without `--fix`. A package in another language takes its
  language's formatter and linter, configured in the package, as the
  contract (gofmt and `go vet`, rustfmt and Clippy, Ruff, PHP-CS-Fixer), with
  a command that reports, one that fixes where the tool can, the hook, and CI
  without fixing; its repository's `AGENTS.md` names them.
- Prefer the **functional, immutable** style for shared state (computed-key
  spread, `reduce`, `Object.fromEntries` for a level built from entries — a
  spread per key is quadratic). On a **measured hot path** a function-local
  accumulator may be mutated, but only into a null-prototype object, given a
  normal prototype before it escapes. Another language follows the same
  shape through its own idioms: a level is built once from its entries, never
  copied per key.
- Keep orchestration and pure logic apart: pure, testable helpers live in a
  `utils` module.
- **A package writes nowhere itself.** What it has to say leaves through its
  API — the parser's `onReport`, the linter's findings — and the caller
  decides where that goes. Never raw `console` in a library.
- **Write a character outside ASCII in a string or a regular expression as an
  escape**, never as itself: a literal line separator is invisible to review
  and ends a JavaScript line.
- **Reuse before reimplementing.** Grep before adding a helper; bend an
  existing one rather than forking it.
- **Abstraction beats duplication** that already exists (as opposed to §2's
  speculative abstraction). When a fix would add a second copy of an existing
  structure, extract the shared core; if that reshapes call sites, recommend
  it in chat rather than refactoring silently.

## 11. Security & robustness posture

The packages have no eval, DOM or network of their own; they turn
consumer-supplied text and data into strings, trees and findings. The
realistic risks are **DoS, robustness and the prototype chain** (or, in
another language, the host's reserved members).

- **Prototype keys are missing data.** Reads of a table by a key a message or
  a catalogue supplies use an own-property check, so `toString`, `__proto__`
  and `constructor` are missing, not inherited. In a language with no
  prototype chain, the analogue is a host's reserved or magic member — a
  Python dunder, a PHP magic method or property — and the rule is the same:
  a table is read by its own entries only, never through attribute or member
  lookup, so `__class__` or `__get` is a missing key like any other.
- **Never bracket-assign a user-supplied key onto a plain object** —
  `table[key] = value` routes `'__proto__'` through the prototype setter.
  Write with a computed-key spread (`DefineProperty`) or into a
  null-prototype object. In another language, a key a message or a catalogue
  supplies is written into a map, never set as an object's member.
- **Bounded work.** What a call costs grows with its input, never with a
  value outside it; a limit that keeps it so is load-bearing, and changing one
  is a format change in the parser and a blocking change elsewhere.
- **What a parser keeps between calls is sized by measurement, in memory.** A
  parser need not keep anything. One that keeps what it read of a message, so
  that a message resolved again is not read again, has room for the 10 000
  typical messages of `conformance/bench/kept.json`, within a bound on
  everything its keeping retains (records, their table, marks and sightings),
  per parser, or per process where the process keeps it, whatever the number
  of threads, but for a fixed state each thread keeps to pace its lookups.
  What it keeps beyond what a message's text settles, such as a request an
  Intl modifier read, is inside that bound or under a fixed bound of its own,
  in entries of bounded size. The bound counts bytes, or a unit each piece is
  charged by at no less than the runtime holds for it; the tests measure that
  where the runtime reports the memory retained, a heap total after a
  collection included, and the README calls the charge an estimate where it
  reports none. It is no resolution limit: raising or lowering it is no format
  change, and a minor release of the package. A package whose most frequent
  paths that room would make slower keeps the bound it had instead, and its
  repository's `AGENTS.md` says so, with the counts that showed it; the bullet
  below does not hold there.
- **The bound is the typical messages' cost, with a fifth more.** Their cost
  is measured on each 64-bit runtime version and OS the package's CI runs, in
  the bound's unit; the tests pin the largest, and the bound lies between 1.1
  and 1.3 times the pin: no more, since a host whose messages never come back
  may spend all of it. The package's README states the bound and that it holds
  the typical messages. Its tests admit each typical message directly, past
  any draw or pacing, and assert that all 10 000 are kept and that their cost
  on that leg is no more than the pin; a runtime that moves it past the pin is
  measured again in the PR that brings it or that fixes the leg it turned red.
  They also fill the bound with messages of each heaviest shape, repeated as
  long as the package keeps a record of the message, whole or in part (a mark
  alone is no record), and assert that what is retained stays within the
  bound. The package holds a copy of the file where its tests read it, checked
  against a sha256 it pins; a change to `spec`'s file changes every copy and
  every pin in the same round, and a shape a package finds heavier for its
  length joins `spec`'s file.
- **Fail soft at the edges.** One throwing callback must not wipe a batch.
- **Consumer-controlled text never meets a pattern that backtracks** — the
  parser's scan is hand-written for that reason. Don't add one that could;
  flag it if touched.

## 12. Comments & language

- Default to **no** comment; code says *what*, comments say *why* (a hidden
  constraint, an invariant, a non-obvious workaround). Never reference the
  current task, a fixed bug or a PR number — that rots.
- A name that needs a comment to explain it is the wrong name.
- If a workaround needs a paragraph to justify it, the code is wrong — fix
  the code.
- **Everything committed or published is in English** — code, comments,
  commit messages, PRs, issues, docs. Chat may use the user's language.

## 13. Tests

- Drive behavior through the **public API**; import a pure helper directly
  only where that makes a test more deterministic.
- A test shows what the code does and what it leaves alone: the near miss is
  the test.
- **Bug fixes are red → green.** Write the test that reproduces the bug,
  confirm it **fails** on the unfixed code, fix, watch it pass, and state that
  both directions were verified. The test lands with the fix, never apart.
- An assertion that contradicts the specification is a bug in one of them.
  Decide which, and say so — don't quietly reshape the test to match the code.
- **Never wait on wall-clock time**, and never assert on it. Await promises or
  observable state; the CI matrix (OS × runtime versions) is slow on some legs
  and timing flakes. Cost is asserted by count; time belongs to the benchmark.
- **Never assume what a runtime leaves unspecified** — how deep a call stack
  goes, the order `Intl` lists something in. Derive it on the runtime the test
  runs on.
- **Test the shipped artifact**, not only the source: the suite imports the
  package by its name, and `npm test` runs it once against the source and
  once, under `--mode dist`, against `dist/`. In another language, the
  packaged artifact stands in for `dist/` — the wheel, the crate
  `cargo package` builds, the module zip, the Composer archive — taken as a
  consumer gets it, and the suite runs once more against it.
- **Types are tested by compiling.** Type fixtures assert with
  `@ts-expect-error` and a type-level `Equal`, compiled with `tsc` at
  `skipLibCheck: false` against both the source and the shipped declarations.
  A package in another language compiles them with its own checker at its
  strictest setting (`mypy --strict`, PHPStan at `level: max`, the compiler
  in Go and Rust), against the source and, where it differs from the
  source, the packaged artifact. A type test that runs must exercise the
  value it types: a closure declared and never invoked asserts nothing.
- **What a type costs the checker is tested by count, never by time**,
  wherever a type computes over what a consumer passes (a generic, a
  conditional or mapped type): `program.getInstantiationCount()` across
  inputs of two sizes, each call site written as a consumer writes it so the
  checker cannot reuse one call's work for the next. Another language counts
  by instantiation where its checker reports a count, and has no such test
  where it reports none.
- Every repository runs the same suite on every supported runtime and OS in
  CI, plus lint without `--fix`.

## 14. Output style

- Terse. Lead with results. No "I'll do X" preamble, no trailing recap.
- **One file = one visible operation** — each file edit is its own diff, not
  a shell loop that writes many.
- **No emojis** in code, commit messages or PR descriptions unless requested.

---

**These guidelines are working if:** PRs review easily, commits read as a
single coherent story, the published API never breaks by accident, an
implementation never drifts from the specification by accident, and
clarifying questions show up in chat before mistakes show up in the diff.

---

## A new repository

Its `AGENTS.md` defers to this one and keeps only what differs:

```markdown
# AGENTS.md

Behavioral guidelines for LLM coding assistants working on **<repo>**.

**Precedence:** These repo rules override individual LLM memory or personal
preference. If your own memory conflicts with this file, follow this file.

This repository follows the rules of the Curly Message Format family in
[`spec`'s AGENTS.md](https://github.com/curly-message/spec/blob/main/AGENTS.md)
(sections 1-14). What follows is only what differs here.

Those rules are not in this file, and nothing loads them for you: before any
change, read `spec`'s AGENTS.md in full — `../spec/AGENTS.md` when it is
checked out beside this repository on an up-to-date `main`, otherwise
[the raw file](https://raw.githubusercontent.com/curly-message/spec/main/AGENTS.md)
— and follow it as fully as the rules below.

## The repository
<!-- layout, stack, commands, map, how it depends on the family, its release position -->

## Architecture you must respect
<!-- this repository's own invariants -->

## Tests
<!-- what this suite proves and what it leaves to the others -->
```

Its `CLAUDE.md`:

```markdown
# CLAUDE.md

The agent rules for this repository live in **[AGENTS.md](./AGENTS.md)**,
imported here so they load automatically:

@AGENTS.md
```

Its CI:

- `tests.yml`: the suite on each supported Node version × ubuntu, macOS,
  Windows, plus a leg each on Bun and Deno, plus lint without `--fix`;
  macOS, whose jobs GitHub places few of at once, on Intel, before a release
  and by hand alone. The workflow runs on every pull request whatever its base (no
  `branches` filter, so a stacked one is tested, and a fork's is once
  approved), on a push to `main` and by hand. A workflow filtered by path is
  never a required check: one it skips stays pending and blocks the merge.
- `bench.yml`: the benchmark of the PR against its base, posted as a comment;
  `bench-label.yml` re-runs it when `bench-accepted` changes.
- `rerun.yml`: re-runs once the failed jobs of a test or publish run that failed
  only because GitHub found no runner for them, unless its `release` job was
  reached.
- A publish workflow per package: trusted publishing, with `release` as the
  publisher's environment; `BENCH.md` written into the release commit; a
  GitHub release per package tag; and, after the tests, three jobs —
  `version`, `build` and `release` — so that of them only `build` runs a
  dependency's code and only `release` holds the credentials (but where a
  registry is published to only through its own tool: `editors`' `release`
  runs `@vscode/vsce` and `ovsx`, as its `AGENTS.md` says); and a re-run
  of its failed jobs finishes a release that stopped after its tag was pushed.
- Repository settings: rebase merges only; issues off, pointing to the shared
  tracker; the release App's client ID as the `APP_CLIENT_ID` variable, and its
  private key as the `APP_PRIVATE_KEY` secret of a `release` environment that
  only `main` can deploy to.
