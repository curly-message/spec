# A small message syntax for software translations

Values are interpolated through double-curly placeholders, which may carry a
modifier, a set of options and a fallback. That is the whole of the syntax.

<div class="examples">

```json
{
  "greeting": "Hello, {{name; default:Guest;}}!",
  "inbox": "You have {{count:number;}} {{count:plural; one:message; other:messages;}}."
}
```

```curly-example
locale "en"

greeting  { name: 'Alice' }  ->  "Hello, Alice!"
greeting  {}                 ->  "Hello, Guest!"
inbox     { count: 1 }       ->  "You have 1 message."
inbox     { count: 1234 }    ->  "You have 1,234 messages."
```

</div>

## Deliberately small

A placeholder holds a placeholder in an option value and nowhere else.
Whatever depends on a locale — formatting with `number`, `date`, `currency` and
`ago`, and selecting by the locale's plural categories with `plural` and
`ordinal` — is delegated to the host platform's internationalization
facilities, and renders the empty string where the caller supplied no locale,
which is why the example above names one.

A resolution never raises and never refuses a message. Where a value is missing,
unusable or absent, the placeholder falls through a chain that is the same four
steps everywhere — the entry's own default, the payload's own default, the
placeholder's inline default, then the empty string — and what went wrong is
reported on a channel the host may or may not listen to. A translation that is
wrong should show as a translation that is wrong, not as a blank page.

## Where to start

<div class="cards">

- **[The specification](../SPEC.md)**
  Grammar, escaping, whitespace, resolution order, the modifiers, the fallback
  chain and the error behavior — all of version 3, in one document.

- **[The syntax tree](../CST.md)**
  A companion document: where the parts of a message are, for a tool that shows
  a message rather than resolving it. It adds nothing to the format.

- **[The conformance set](../conformance)**
  Fixtures in JSON, each pinned to the section it tests: the inputs a resolution
  takes and the output and the reports it must produce, and the tree an
  implementation that offers one describes a message with.

- **[The implementations](https://github.com/curly-message/parsers)**
  JavaScript, Go, Rust, Python and PHP, each released to its language's
  registry and held to the whole conformance set, so a message resolves alike
  in all five wherever the set pins it. The JavaScript one is a reference, not
  the definition.

- **[The linter](https://github.com/curly-message/lint)**
  Messages and catalogues checked against the format by one set of rules: on
  npm and as ESLint rules, and as a native command through pip, the go command
  and Composer.

- **[The playground](./playground.html)**
  Resolve a message against a payload in the browser, and see the string, the
  reports and the parameters the message names.

</div>

## Status

The specification is **stable**. Version 3 of the format is settled: within
`curly-message-3`, what a message resolves to does not change, and an amendment
that would change it belongs to a later version of the format rather than to
this one. It has three exceptions. Section 13 of
[the specification](../SPEC.md) bounds the text one serialization writes, and a
value whose text passes the bound an implementation documents is one no
conversion can describe, however few nodes it visits, as a value the host's
serializer refuses already was. And on a host no released implementation runs
on, one that ends the process at its limit on how deep a call stack goes and
gives code neither an identity for a thread of execution nor state kept apart
for each, a message that reaches itself through host code resolves to its
fallback chain only where that code asks through a means the implementation
hands it. And what a resolution answers where a text it would build — the
output, an option's value or a default on the way to it, or the lower case a
comparison maps a key or a value to — is longer than a length the
implementation documents, no shorter than 100 000 000 units and no longer than
the longest string its host holds, is the implementation's to document. Revisions of the document are tagged,
beginning at `v1.0.0`.

The specification states version 3 and nothing else. Every revision of it is in
the [changelog](../CHANGELOG.md), and the path from an earlier version of the
format is in [`MIGRATIONS.md`](../MIGRATIONS.md).

The conformance set and the reference implementation are on npm, each released
on a line of its own against the revision of this document its own changelog
names. An implementation in any language that satisfies section 2 conforms,
whether or not it shares any code with the reference.

## Where it came from

The syntax grew out of `@sveltekit-i18n/parser-default`, where it was defined
implicitly — by the implementation, its README and its test suite, which diverge
in edge cases. This specification exists to give the format a definition that
stands on its own, so that other implementations can target it and agree on the
edges. [`RULINGS.md`](../RULINGS.md) records each of those divergences together
with the ruling that resolved it.
