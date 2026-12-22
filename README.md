# Curly Message Format

A small message syntax for software translations. Values are interpolated
through double-curly placeholders, which may carry a modifier, a set of options
and a fallback.

```json
{
  "greeting": "Hello, {{name; default:Guest;}}!",
  "inbox": "You have {{count:number;}} {{count:plural; one:message; other:messages;}}."
}
```

```
locale "en"

greeting  { name: 'Alice' }  ->  "Hello, Alice!"
greeting  {}                 ->  "Hello, Guest!"
inbox     { count: 1 }       ->  "You have 1 message."
inbox     { count: 1234 }    ->  "You have 1,234 messages."
```

The format is deliberately small. A placeholder holds a placeholder in an
option value and nowhere else, and whatever depends on a locale — formatting
with `number`, `date`, `currency` and `ago`, and selecting by the locale's
plural categories with `plural` and `ordinal` — is delegated to the host
platform's internationalization facilities, and renders the empty string where
the caller supplied no locale, which is why the example above names one.

## Status

The specification is **stable**. Version 3 of the format is settled: within
`curly-message-3`, what a message resolves to does not change, and an amendment
that would change it belongs to a later version of the format rather than to
this one. The promise is about messages: a caller that supplied none wrote
nothing for the document to settle. It has three exceptions. Revision 3.1.1
makes two. Section 13 of
[`SPEC.md`](./SPEC.md) bounds the text one serialization writes, and a value
whose text passes the bound an implementation documents is one no conversion can
describe, however few nodes it visits, as a value the host's serializer refuses
already was. And on a host no released implementation runs on, one that ends the
process at its limit on how deep a call stack goes and gives code neither an
identity for a thread of execution nor state kept apart for each, a message that
reaches itself through host code resolves to its fallback chain only where that
code asks through a means the implementation hands it: asked for through none,
the recursion is that code's to bound, where 3.1.0 had the implementation
contain it and no implementation there could. Revision 3.1.4 makes the third:
what a resolution answers where a text it would build — the output, an
option's value or a default on the way to it, or the lower case a comparison
maps a key or a value to — would be longer than a length the implementation
documents, no shorter than 100 000 000 units and no longer than the longest
string its host holds, is the implementation's to document. Revisions of the document are tagged in
this repository, beginning at `v1.0.0`, and [`CHANGELOG.md`](./CHANGELOG.md)
says what each one changed. `SPEC.md` states version 3 and nothing else, and
[`MIGRATIONS.md`](./MIGRATIONS.md) is the path from an earlier version of the
format.

The conformance set and the reference implementation are on npm. Each releases
on a line of its own, against the revision of this document its own changelog
names.

The syntax grew out of `@sveltekit-i18n/parser-default`, where it was defined
implicitly — by the implementation, its README and its test suite, which diverge
in edge cases. This repository exists to give the format a specification that
stands on its own, so that other implementations can target it and agree on the
edges.

Contents:

| Path | State | Purpose |
| --- | --- | --- |
| [`SPEC.md`](./SPEC.md) | Stable | The specification: grammar, escaping, whitespace, resolution order, modifier semantics, fallback chain, error behavior |
| [`CST.md`](./CST.md) | Settled | A companion document: the concrete syntax tree for a message, for a tool that shows a message rather than resolving it. It adds nothing to the format — sections 6, 7 and 8 of `SPEC.md` already say where every character belongs, and the tree gives that answer a shape two implementations can hand to the same tool. It is not a conformance level, and an implementation conforms without offering a tree |
| [`conformance/`](./conformance) | Stable, on npm | The conformance set, published as `@curly-message/conformance`: implementation-independent fixtures — the inputs a resolution takes and the output and reports it must produce, each pinned to the section it tests, and the tree of `CST.md` for an implementation that offers one — with the JSON Schema they validate against, a manifest, and a JavaScript runner that drives an implementation through the adapter of section 14.3. For the locale-dependent modifiers a fixture states the formatting request, and the runner performs it on the host it runs on. `RUNNER.md` states what a runner in another language is held to, and `defects.json` is the catalogue of deliberately wrong adapters it is audited against |
| [`CHANGELOG.md`](./CHANGELOG.md) | Per revision | Every revision of the specification and what it changed |
| [`MIGRATIONS.md`](./MIGRATIONS.md) | Per version of the format | The path from one version of the format to the next: what each step changes, what it costs a message or a payload, and what to do about it |
| [`RULINGS.md`](./RULINGS.md) | Historical | Why the rules read as they do: each behavior of the pre-3.0 implementation the format was specified against, and each outcome the hosts of version 3 were found to differ on where the document left it to them, with the ruling that resolved it. It specifies nothing — every ruling is already stated in the body of `SPEC.md` |
| [`brand/`](./brand) | Stable | The visual identity: the icon and the wordmark as SVGs, and the palette they are used in, under [their own terms](./brand/LICENSE) |
| [`site/`](./site) | Stable | Source of the format's public site: six pages rendered from the markdown already in this repository, plus a playground that runs the reference implementation in the browser, deployed to GitHub Pages by the **Site** workflow |
| [`AGENTS.md`](./AGENTS.md) | Per change | How the family's repositories are worked on: the rules every one of them follows, and what is particular to this one. Issues for every repository of the family are filed [here](https://github.com/curly-message/spec/issues) |

`SPEC.md` states the current version of the format and nothing else. The three
documents beside it carry what it does not: every revision, the path off an
earlier version, and why the rules read as they do.

The machine-readable identifier for the format is `curly-message`; versioned
references use `curly-message-3`, and so on.

## Implementations

The format has five official implementations, one per language, in the
[curly-message/parsers](https://github.com/curly-message/parsers) repository.
Each runs the whole conformance set in its tests, so they resolve a message
alike wherever the set pins the result, and part only where the format leaves it
to the host, as in what a locale's formatting renders.

| Language | Package | Registry |
| --- | --- | --- |
| [JavaScript](https://github.com/curly-message/parsers/tree/main/js) | `@curly-message/parser` | npm |
| [Go](https://github.com/curly-message/parsers/tree/main/go) | `github.com/curly-message/parsers/go` | the Go module proxy |
| [Rust](https://github.com/curly-message/parsers/tree/main/rust) | `curly-message-parser` | crates.io |
| [Python](https://github.com/curly-message/parsers/tree/main/python) | `curly-message-parser` | PyPI |
| [PHP](https://github.com/curly-message/parsers/tree/main/php) | `curly-message/parser` | Packagist |

The JavaScript implementation is the reference rather than the definition — an
implementation in any language that satisfies section 2 conforms, whether or
not it shares any code with it.

The linter, in the [curly-message/lint](https://github.com/curly-message/lint)
repository, checks messages and catalogues against the format. Its rules are
written once, in the Rust crate `curly-message-lint`, and run unchanged as a library and command on npm (`@curly-message/lint`), as rules
for ESLint (`@curly-message/eslint-plugin`), and as the native `curly-lint`
command for projects that install their tools with pip, the go command or
Composer.

## Editor support

The TextMate grammars that colour a message in an editor, alone and in the
strings of a JSON document and the scalars of a YAML catalogue, live in the
[curly-message/editors](https://github.com/curly-message/editors) repository,
with the VS Code extension that registers them.

## The site

The format's public site is built from this repository by the **Site** workflow
(`.github/workflows/site.yml`) and served from GitHub Pages. Its pages are
`SPEC.md`, `CST.md`, `conformance/README.md`, `conformance/RUNNER.md` and
`brand/README.md` rendered as they stand, plus a landing page and a playground
written for it, so a change to any of those documents is a change to the site.
The playground resolves a message in the reader's browser against the release
of `@curly-message/parser` the site's lockfile pins, and shows the reports and
the parameters alongside the string. [`site/README.md`](./site/README.md) says
how it is built and what it needs.

## Releasing the specification

A revision of the document is cut from `main` by the **Specification release**
workflow (`.github/workflows/release-spec.yml`, started by hand). A document has
no manifest to bump, so it takes the revision as `major.minor.patch` and reads
it back against the document: one whose major is not the version of the
format `SPEC.md` specifies is refused, and so is one whose tag holds other
files than the run commits. It runs
the conformance set — which is what holds every section a fixture cites to a
heading of the document — turns the changelog's pending section into the
revision's, commits, tags (`v2.0.0`), pushes, and publishes a GitHub release
carrying that changelog section. That section names the revision it will be
cut as — `### 2.0.0 (Unreleased)` — so a revision is settled in the commit
that writes the section rather than in the dispatch: a run dispatched as
anything else is refused, and so is a changelog that holds no such section.

A run that stops after its tag exists is finished by re-running its failed
jobs, before the next revision is cut and within the 30 days GitHub allows a
re-run: the job makes the same commit, finds it tagged, pushes nothing and
publishes the GitHub release unless it is published already. A run that stops
before its tag exists is dispatched again with the same revision. A revision
that cannot be finished this way — a defect in the workflow's own steps after
the push, or a run past that window — has no GitHub release, and the next
revision is cut.

The document's line and the conformance set's are separate: the set may release
against a document that has not changed, and the document may be revised
without the set moving. Each keeps its own changelog.

## Releasing the conformance set

`@curly-message/conformance` is released from `main` by the **Conformance
package publish** workflow (`.github/workflows/publish-conformance.yml`,
started by hand). The changelog's pending section names the version it will be
released as — `### 3.0.0 (Unreleased)` — so a version is settled in the commit
that writes the section rather than in the dispatch. `patch`, `minor` and
`major` cut that section under the `latest` dist-tag, and the dispatch names
the step that section is a step of: the run is refused unless the section names
the version the step reaches or one further along the same field. It is the
same field because a number spent on a release that was withdrawn cannot be
published again, so the line has to step over it — which is why `major` over
`1.1.0` released `3.0.0` rather than `2.0.0`. Over an open prerelease line the
step is the one that drops the prerelease rather than the one that opened it,
so `1.1.0-next.3` reaches `1.1.0` under `patch`. `next` publishes a prerelease
of the version the section names — `3.0.0-next.0`, then `.1` — under the `next`
dist-tag and leaves the section open, because a prerelease has not released
what the section names. The workflow runs the package's test matrix, bumps the
version, cuts the section where the release closes it, writes the benchmark of
the build into `BENCH.md`, commits, tags (`conformance-v3.0.0`), pushes, publishes to npm, and publishes a GitHub
release carrying that changelog section.

That release also carries the set as a file: `conformance-<version>.zip`,
holding the fixtures, the manifest, the defect catalogue a runner is audited
against, both schemas and the two documents that state what they hold, under one
directory, for an implementation in a language npm does not reach, and
beside it `conformance-<version>.zip.sha256`, its digest as `sha256sum` writes
it, which the notes state too. It is packed before anything is pushed or
published, so a path that has moved fails the run rather than dropping out of
the archive.

After the tests, the release runs in three jobs, so that no code a dependency
ships runs where the release's credentials are: one settles the version, one
installs, builds and benchmarks with no credential that can push or publish,
and the last takes that build as files. Of the three, only the second runs a
dependency's code, and only the last holds the credentials, in the `release`
environment.

A release that GitHub finds no runner for before its `release` job is reached,
macOS above all, is re-run once by itself (`rerun.yml`): nothing is published
yet, and the jobs that passed are kept. A second time, **Re-run failed jobs** by
hand. So a release is dispatched again only after its run's latest attempt has
ended: one dispatched as `next` beside it would cut a second prerelease.

A release that stops after its tag exists is finished by **Re-run failed
jobs** on its run, before any further release of the package and within 30
days of the run or the build artifact's retention, whichever ends first: the
re-run reuses the run's version and build, makes the same commit, finds it
tagged, pushes nothing, and publishes to npm and to GitHub what is not there
yet. Re-running all jobs does not finish it, since a new build writes another
benchmark than the tag holds. A release that stops before its tag exists is
dispatched again, and cuts the same version. A publish that fails saying the
version is published already, right after npm took it, is re-run once more. A
release that cannot be finished this way — a defect in the workflow's own
steps after the push, or a run past that window — stays as far as it got, its
tag and whatever npm took, and the next version is released.

The commit, the tag and the release, of the set and of the document alike,
are made as a GitHub App, whose client ID and private key the repository holds
as the `APP_CLIENT_ID` variable and the `APP_PRIVATE_KEY` secret; kept in the
`release` environment alone, which only `main` can deploy to, the key is out
of every other job's reach. npm holds no token: the workflow is the package's
[trusted publisher](https://docs.npmjs.com/trusted-publishers), registered,
with `release` as its environment, in the package's settings on npmjs.com or
with
`npm trust github --file publish-conformance.yml --repository curly-message/spec --environment release --allow-publish`
— the calling workflow's filename, which is the one the registry checks — and
the registry attaches provenance itself. A trusted publisher can be
registered only for a package that exists, so the first version,
`1.0.0-next.0`, was published by hand from `main` by a maintainer of the scope
(`cd conformance && npm ci && npm publish --access public --tag next`); the
workflow refuses to run for a package the registry does not know.

## License

The specification and the code are [MIT](./LICENSE).

The marks are not. The name *Curly Message Format*, the icon and the wordmark
in [`brand/`](./brand) are © 2026 G.A.W.Group, s.r.o., all rights reserved,
under the terms in [`brand/LICENSE`](./brand/LICENSE): use them to refer to the
format, unchanged; do not change them or make them your own.
