# Rulings on known divergences

The Curly Message Format was written against an implementation that already
existed, and writing it down turned up places where that implementation's
behavior was undecided, undocumented or self-contradictory. This document
records each one, and the ruling that resolved it.

**It specifies nothing.** [`SPEC.md`](./SPEC.md) is the specification, it
states the current version of the format and nothing else, and every ruling
below is already written into its body as a requirement — sections 4, 6, 7, 8,
9, 10, 11, 13 and 14. Section numbers here are that document's. This one exists
so that a reader who wonders why a rule reads as it does can find the answer
instead of guessing at it.

Each **Observed** block of an A entry is a historical record of the pre-3.0
implementation this format was specified against: what it did before the
ruling landed. It is not re-measured against any current head, and it
describes no conforming implementation. Entries A.1-A.6 correspond to the six
divergences catalogued before the specification was written; the rest were
found while writing it.

Every ruling of the A entries is a breaking change to the implementation it was
observed on and none is a breaking change to a released package: the
specification has carried every ruling since its revision 1.0.0, so every
release made against it has them. No migration note is owed to any user.

The B entries were found later, between the hosts implementations of version 3
run on, where the document left an outcome to the host. Their **Observed**
block records what those hosts do, and their ruling says how far version 3
goes and what it leaves to a later version of the format.

---

## A.1 `default:` is matched case-insensitively, but read case-sensitively

**Observed.** The inline-default scan is case-insensitive, while the payload
lookup and the option filter are case-sensitive.

```curly-example
{{v; DEFAULT:D}}      payload {}                 ->  "D"      (parsed as an inline default)
{{v}}                 payload { DEFAULT: 'PD' }  ->  ""       (not read as the payload default)
{{v; DEFAULT:D}}      payload { v: 'DEFAULT' }   ->  "D"      (also kept as an eq option)
```

`DEFAULT:D` occupies both roles at once: it sets the inline default *and*
survives the option filter, which strips only the exact string `default`. Where
both spellings appear, the first in source order wins:

```curly-example
{{v; DEFAULT:UPPER; default:LOWER}}  ->  "UPPER"
{{v; default:LOWER; DEFAULT:UPPER}}  ->  "LOWER"
```

**Ruling.** `default` is reserved in lowercase only, compared
case-sensitively everywhere. `DEFAULT:x` becomes an ordinary option.

A reserved word is recognized by name, and a name is matched case-sensitively
throughout the format (section 7); one case-insensitive position is an
inconsistency, and its side effect — a segment that is simultaneously a fallback
and an option — cannot be expressed in the grammar.

---

## A.2 An unknown modifier silently becomes `eq`

**Observed.** Any name that was not a registered modifier fell back to `eq`,
with no diagnostic. Modifier lookup was case-sensitive, so case variants fell
back too, silently changing meaning:

```curly-example
{{v:plural; 1:one; default:many}}  payload { v: 1 }  ->  "one"   (eq matched key 1)
{{v:gt;     1:ONE; default:D}}     payload { v: 1 }  ->  "D"     (gt: 1 is not > 1)
{{v:GT;     1:ONE; default:D}}     payload { v: 1 }  ->  "ONE"   (unknown -> eq)
```

**Ruling.** An unknown modifier is a message error (section 14.2).
The placeholder resolves to the fallback chain; the error is reported.

This is the most consequential ruling here, and the reason is
forward compatibility rather than diagnostics. Every message written today as
`{{n:plural}}` renders as an equality selection. If a later version of this
format defines `plural`, all of them change meaning at once — with no error at
any point, before or after. A host that registers `plural` itself overrides the
format there deliberately, and a later version of this format defining `plural`
costs that host nothing (section 11.3).

---

## A.3 `ne` bypasses the fallback and compares against the text `undefined`

**Observed.** `ne` is the only modifier for which an absent value does not take
the inline default. It proceeds to compare, and an absent value converts to the
text `"undefined"`:

```curly-example
{{v:ne; 10:V2; default:D}}         payload {}  ->  "V2"   (10 differs from "undefined")
{{v:eq; 10:V2; default:D}}         payload {}  ->  "D"
{{v:ne; undefined:U; default:D}}   payload {}  ->  "D"    (the option key matches the text)
```

**Ruling.** Remove the special case. An absent value takes the
fallback chain under every modifier, `ne` included.

The behavior is an artifact of one implementation's absent-value spelling, not a
decision about the format. It is also not portable: the text `"undefined"` is a
JavaScript spelling, and an implementation in a language whose absent value
converts to `None`, `nil` or `null` cannot reproduce it without special-casing a
foreign language's vocabulary.

---

## A.4 Valueless options are whitespace-sensitive

**Observed.** An option with no value, or with an empty value, yielded its key
as its own value. An option whose value was whitespace was dropped instead:

```curly-example
{{v:ne; z; default:DEF}}                payload {}          ->  "z"
{{v; 1:; 5:FIVE; default:DEF}}          payload { v: 1 }    ->  "1"
{{v; x: ; 5:FIVE; default:DEF}}         payload { v: 'x' }  ->  "DEF"   (one space after the colon)
```

**Ruling.** Keep the shorthand, and confine it to the form that has
no colon: `z` alone is equivalent to `z:z`. A colon declares a value, so `z:`
and `z:` followed by whitespace both declare the empty string (section 9.4).

The shorthand is useful and already relied upon. The whitespace sensitivity is
not: the difference between `x:` and `x: ` is invisible in every editor a
translator uses, and no message can depend on it deliberately. Reading them both
as empty is what keeps the colon worth writing — an author who types one has
said what the value is, and an author who wants the key back leaves it out.

`whitespace` (section 6) also holds code points a translator does type on
purpose — U+00A0 and U+3000 among them — and the rule trims those as well: an
author who means one as the value escapes it (section 7).

---

## A.5 The canonical escape form is undefined

**Observed.** The runtime consumes a single backslash. The reference README
documents "double backslash", which is the JSON encoding of a single one. Both
descriptions are current, and they describe different layers.

**Ruling.** A backslash cancels the structural meaning of the
character that follows it, uniformly across the whole message string; the
characters that carry one are `:`, `;`, `{`, `}`, `\` and whitespace
(section 7). Escaping is defined at the level of the message string. JSON
encoding is a property of the catalogue file, documented as a note with a
conversion table, not as part of the format.

---

## A.6 The interpolation limits are undocumented

**Observed.** Interpolation stopped after 10 passes, and discarded a pass whose
output would exceed 100 000 characters. Both reported through `console.warn` and
returned the last settled text. Verified:

```curly-example
chain of 10 references   ->  fully resolved, no report
chain of 11 references   ->  "{{v11}}", one report
self-multiplying value   ->  27 968 characters, one report
```

The output limit discarded the offending pass whole rather than truncating to
the limit, so the result was the last text that stayed within it — not a 100 000
character prefix.

**Ruling.** Specify the bounds as normative minima (section 13), not as
implementation details.

They are a denial-of-service bound on attacker-influenced input, which makes
them a property of the format: a message that renders on one conforming
implementation must not hang another. Stating them as minima leaves
implementations free to be more generous while guaranteeing a floor.

The pass limit the observation names is not among them. This format resolves a
message in one walk and repeats nothing (section 5), so there are no passes to
count — and what a pass limit was holding back was a payload writing message
text, which section 14.1 forbids outright. Section 13 states four bounds
instead: an output limit, a read limit, a conversion limit and a nesting
limit.

---

## A.7 An option value is truncated at its last unescaped colon

**Observed.** An option segment was split on every unescaped colon; the key was
the first field and the value the **last**. Everything between was discarded:

```curly-example
{{v; a:http://x; default:D}}    payload { v: 'a' }  ->  "//x"
{{v; a:10:30;    default:D}}    payload { v: 'a' }  ->  "30"
{{v; a:b:c:d;    default:D}}    payload { v: 'a' }  ->  "d"
{{v; a:10\:30;   default:D}}    payload { v: 'a' }  ->  "10:30"   (escaped: correct)
```

Inline defaults were not affected — `{{v; default:10:30}}` yielded `10:30` — so
the two constructs disagreed about the same character.

**Ruling.** Only the first unescaped colon separates an option key
from its value; the value runs to the end of the segment (section 6, note 4).

This silently corrupts URLs, clock times, ratios and Windows paths in
translated text. No message can rely on the current behavior deliberately, and
the inconsistency with inline defaults shows it was never intended.

---

## A.8 Falsy values are treated as absent

**Observed.** Several places tested truthiness where they meant presence, so
zero, empty string and `false` behaved as though the key were missing:

```curly-example
{{v:number; default:99}}   payload { v: 0 }         ->  "99"       (expected "0")
{{v:currency; default:7}}  payload { v: 0 }, currency USD  ->  "$7.00"  (expected "$0.00")
{{v}}                      payload { default: 0 }   ->  ""         (expected "0")
```

**Ruling.** Only an absent value triggers a fallback. Zero, empty
string and `false` are values (sections 9.2 and 10). Absence is a property of
the value, not of the key: an own entry that is the host's undefined, and a
present value that no conversion can describe, are absent too (section 9.2).

Presence is not formattability: an empty or whitespace-only value is present,
and a formatting modifier that cannot read it as a number still takes the
fallback chain (section 11.2).

A count of zero is the most common numeric case in translated text — "0 items",
"0 unread" — and it is exactly the case this turns into the default. The bug is
invisible in testing precisely because the default is usually a plausible
string.

---

## A.9 Naming `eq` changes the result of an otherwise identical placeholder

**Observed.** A placeholder with no modifier and no options substitutes its
value. Naming the default modifier, or adding a non-matching option, produces
the empty string instead:

```curly-example
{{v}}         payload { v: 'RAW' }  ->  "RAW"
{{v:eq}}      payload { v: 'RAW' }  ->  ""
{{v; a:A}}    payload { v: 'RAW' }  ->  ""
```

**Ruling.** Keep the two behaviors, but name them: plain
substitution and selection are distinct constructs (section 9.5). A comparison
with no options at all is a message error, since a modifier that selects with
nothing to select from cannot have been intended.

Once named, the difference is coherent rather than surprising: `{{v}}` asks for
a value, `{{v:eq; …}}` asks which option matches it. The error covers the one
case that is never deliberate.

---

## A.10 A placeholder containing a line terminator is context-dependent

**Observed.** The scanner that decides whether to run a pass rejects line
terminators; the pattern that replaces placeholders accepts them as padding. A
placeholder spanning a newline is therefore inert on its own, and resolves when
some other placeholder in the same message triggers a pass:

```
"{{\nv\n}}"            payload { v: 'HIT' }             ->  "{{\nv\n}}"   (literal)
"{{a}} {{\nv\n}}"      payload { a: 'A', v: 'HIT' }     ->  "A HIT"       (resolved)
```

The same holds for carriage return, U+2028 and U+2029. A line terminator inside
the key rather than around it stays literal in both cases.

**Ruling.** A placeholder must not contain a line terminator, in any
position. Such a construct is literal text unconditionally (section 6, note 1).

Which substrings of a message are placeholders must be fixed by the message
text alone. The behavior observed above makes it depend on whether some other
placeholder in the message resolved, and so on the payload, which no static
tool can honor — and a static grammar is a prerequisite for extracting a
message's parameters at build time.

Whether a later version should admit a placeholder that spans lines — decidably,
in that same single scan (section 6, note 7) — was asked in
[issue #3](https://github.com/curly-message/spec/issues/3) and answered no for
this version. Note 7 already contains an opening pair that does not complete:
the brace is a `literal-char` and the scan resumes one code point along, so
nothing runs away. What the line terminator bounds is the reading that decides
it — forward to a closing pair, and recursively, because an option value may
hold a placeholder (note 10). A version that admitted terminators would have to
end that reading some other way, and would reopen note 2 and section 7 with it.

---

## A.11 A non-string message is returned unchanged

**Observed.** A message that was not a string and carried no placeholders was
returned as it arrived, so the parser's declared string return type was not
always honored:

```curly-example
parse(42)    ->  42     (the number, not "42")
parse(null)  ->  null
```

**Ruling.** An implementation must return a string (section 4).

This one is an implementation defect rather than a question about the format,
recorded here so it is not lost.

---

## A.12 Formatting and host-defined modifiers raise

**Observed.** The formatting modifiers propagated host errors, and host-defined
modifiers propagated their own. A single misconfigured placeholder aborted
rendering of the whole message:

```curly-example
{{v:currency}}   with no currency code       ->  raises TypeError
{{v:currency}}   with an invalid code        ->  raises RangeError
{{v:date}}       with an invalid property    ->  raises RangeError
{{v:x-boom}}     whose modifier raises       ->  raises
```

**Ruling.** A modifier that cannot produce a result resolves to the
fallback chain and reports; it must not raise (sections 11.2, 11.3, 14.2).

Failing soft matters more here than elsewhere: currency and date properties
come from the caller at render time, so the failure surfaces in production on a
code path a translator never exercised.

---

## A.13 A value that cannot be converted is formatted anyway

**Observed.** No formatting modifier tested whether its input was a number.
`number`, `date` and `ago` computed `+value || +default`, so a value that
converted to `NaN` was discarded as falsy and the declared default was converted
in its place — or zero, where none was declared. `currency` selected with
`value || default` instead, so a value that was not empty was multiplied by the
ratio and formatted whatever it was:

```curly-example
{{v:number}}               payload { v: 'nope' }  ->  "0"      (expected "")
{{v:number; default:n/a}}  payload { v: 'nope' }  ->  "NaN"    (expected "n/a")
{{v:ago}}                  payload { v: 'nope' }  ->  "now"    (expected "")
{{v:currency}}             payload { v: 'nope' }, currency USD  ->  "$NaN"  (expected "")
{{v:number}}               payload { v: '' }      ->  "0"      (expected "")
{{v:date}}                 payload { v: '' }      ->  the epoch date  (expected "")
```

Empty text took the same path from the other side: numeric conversion turned an
empty or whitespace-only value into zero rather than into a failure, so it
formatted as a count of zero or as the epoch instead of falling through.

The divergence hid wherever the declared default was itself a number:
`{{v:number; default:5}}` over the same payload rendered `"5"`, which is what
the fallback chain would have produced anyway. Where the default was not a
number, `date` and `ago` raised rather than rendered, and those are A.12 cases.

**Ruling.** A value a modifier cannot convert is a value it cannot
format: the placeholder resolves to the fallback chain and yields the default
itself, never a number computed from it (sections 10 and 11.2). Text that is
empty or whitespace-only is not a number either, whatever the host's numeric
conversion makes of it.

This is the case A.12 does not reach. A.12 records the properties that make a
formatter raise; here the formatter succeeds, and the message renders a count
of zero, an epoch date or a default read as a number — none of which a caller
can tell apart from a real value.

---

## A.14 `{{}}` is literal text while `{{ }}` resolves

**Observed.** An empty placeholder was not recognized. The same construct with a
single space between the braces was:

```curly-example
{{}}     payload {}                ->  "{{}}"   (literal)
{{}}     payload { default: 'D' }  ->  "{{}}"   (literal)
{{ }}    payload {}                ->  ""
{{ }}    payload { default: 'D' }  ->  "D"
```

The same held wherever an empty pair stood inside another construct:
`{{;a:{{}}` over the payload `{ default: 'D' }` was literal in full, because the
inner `{{}}` that would have closed the outer one was not a placeholder either.

**Ruling.** An empty placeholder is a placeholder. `{{}}` is
recognized exactly as `{{ }}` is; it names no key, so it resolves to the
fallback chain (sections 6 and 9.1).

One construct answered two ways, and what separates the two spellings is a
space that no translator can see and no editor displays. Whitespace around a
key is insignificant everywhere else (section 8), so a key that is only
whitespace and a key that is nothing must read alike. The grammar states this
by making the key optional inside the selector rather than the selector
optional inside the placeholder, which settles `{{:eq}}` and `{{ ; x:1 }}` by
the same rule: each is a placeholder that names no key, and each resolves to
the fallback chain. The inner pair of `{{;a:{{}}` resolves under it too, so that
text renders `{{;a:D`.

---

## A.15 A backslash before the opening pair does not suppress it

**Observed.** A backslash in front of `{{` did not stop the pair from opening a
placeholder. It stayed where it was, to be read by the unescaping pass against
whatever the resolved value put after it:

```curly-example
\{{v}}     payload { v: 'HIT' }  ->  "\HIT"
\{{v}}     payload {}            ->  "\"
\\{{v}}    payload { v: 'HIT' }  ->  "\HIT"   (the two spellings agree)
```

**Ruling.** A backslash before the opening pair suppresses it.
`\{{v}}` is literal text and renders `{{v}}` (section 6, note 6).

Section 7 states one uniform rule — a backslash cancels the structural
meaning of the character that follows it — and `{` carries such a meaning. The
first brace of an opening pair was the single position where that rule did not
hold. Nothing about a brace's neighbor changes what the backslash in front of
it does, and a leading backslash that renders or vanishes according to a
payload value is not something the author of the message can reason about.

---

## A.16 The closing pair is found by a different rule than the opening one

**Observed.** A backslash before `}` did not stop the pair from closing. The
backslash was taken into the key instead, so `\}` and `\\` yielded the same key
and no key could hold a closing brace:

```curly-example
{{v\}}     payload { v: 'HIT' }                  ->  ""
{{v\}}     payload { 'v\': 'BS', v: 'V' }        ->  "BS"   (the key is read as "v\")
{{v\\}}    payload { 'v\': 'BS', 'v\\': 'BS2' }  ->  "BS"   (the same key, a different spelling)
{{v\}}}    payload { 'v}': 'HIT' }               ->  "}"    (key "v\" again, one brace left over)
```

**Ruling.** A `}` that a backslash consumed is content, not half of
the closing pair: the closing pair is found by the same rule as the opening one
(section 6, note 6). `{{v\}}` is literal text, and `{{v\}}}` is a placeholder
whose key is `v}`.

Section 7 already lists `\}` among the sequences that write a character as
text, and note 2 admits a brace into a key wherever it does not form a
delimiter. Reading the backslash into the key instead left `}` reserved with no
escape at all: `\}` and `\\` collapsed onto one key, so `v\` was reachable by
two spellings and `v}` by none. With A.15 ruling the opening pair the same way,
a single statement now covers both ends of a placeholder — a backslash consumes
the character after it — where each end previously had a rule of its own.

---

## A.17 A message that does not exist resolves to its key

**Observed.** Where no message existed, the key the message had been requested
under was handed to interpolation in the message's place, so it was scanned for
placeholders and unescaped like a message. Every line below resolves a message
that does not exist:

```curly-example
key "{{name}}"  payload { name: "Alice" }  ->  "Alice"
key "{{name}}"  no payload                 ->  ""
key "a\;b"      no payload                 ->  "a;b"
key "{{a}}"     payload { a: "{{a}}" }     ->  "{{a}}", and a limit reported
key "{{name}}"  payload { default: <circular> }  ->  "", and a second report
```

**Ruling.** There is no echo, and there is no chain a missing message takes. A
caller that supplies no message has supplied nothing to resolve, and the
resolution is the empty string (section 4).

What to show where a catalogue holds no message for an identifier is a question
about the catalogue, and section 1 declines it along with the catalogue's file
format and its id-namespacing scheme. A host that answers it with the
identifier — as hosts commonly do — answers it in a line of its own, and answers
it correctly by construction: an identifier that never reaches resolution is
never scanned for placeholders, so the divergence observed above has nowhere
left to occur.

The identifier survives as the message's **id** (sections 4 and 14.3), which
reports name so that a report says which message went looking. No step of
resolution reads it and it does not reach the output.

Revision 1.0.0 of the specification ruled the other way: it kept the echo and
required it to be verbatim. An implementation written against that revision
answers a caller who supplies no message with the identifier where this one
answers with the empty string, and the payload's own `default` entry outranked
the identifier there. Nothing else about such an implementation changes.

---

## A.18 A registration that is not a modifier answers to its name

**Observed.** A name counted as registered because the host's table carried it,
whatever it carried under it. An entry that could not be called therefore
answered to its name and failed on the call rather than at registration: the
placeholder resolved to the fallback chain and reported nothing, where a name
nobody registered resolves there and reports.

```curly-example
foo: [1, 2]   {{v:foo; default:D}}        ->  "D", no report
foo: "text"   {{v:foo; default:D}}        ->  "D", no report
eq:  "text"   {{v:eq; X:HIT; default:D}}  ->  "D", no report
eq:  "text"   {{v; X:HIT; default:D}}     ->  "D", no report
nothing       {{v:nosuch; default:D}}     ->  "D", unknown-modifier
```

The two `eq` lines are the sharper ones: registering a non-modifier under a
specified name took the name away from the modifier that held it, so `eq` — the
comparison a placeholder writing options gets whether or not it names one —
stopped comparing. The last line is what the two `foo` lines should have read
as. The two `eq` lines should have compared instead: `eq` is specified, so a
message may write it whether or not a host registers anything under the name
(section 11.4). What a comparison answers turns on the value, which this block
does not state: the two rows are a divergence for a value the comparison
selects `HIT` for — `X`, and `x`, which `eq` reads as the same text
(section 11.1) — and none for a value it selects nothing for, which reaches
`D` with no report whether `eq` compares or not.

A host's table is not the only one. An implementation's own exports are the
layer a host's table composes with, and one implementation exported the `ago`
unit ladder alongside its modifiers, so `{{v:agoMap}}` answered to a private
data table the format never named.

**Ruling.** A name a message may write is one the specification names or one a
host registered a modifier under, so an entry that is not a modifier registers
none (section 11.3). It takes no name of its own, and it does not replace a
modifier already answering to that name. Where nothing else answers to that
name, a message writing it names a modifier nobody registered, which is what it
is: the fallback chain and a report, by section 11.4. Where the specification
names a modifier under it, that modifier answers, which is the case the two
`eq` rows above record.

Composition follows from that rather than needing a rule of its own. Each layer
contributes the modifiers it holds and nothing else, so a bad entry costs a host
the name it wrote and nothing further; a layer read for its modifiers only after
composing would let that entry take the modifier it named down with it.

---

## B.1 A request the host accepts that ECMAScript would refuse

**Observed.** Section 11.2 makes a rejected locale and a missing currency the
host's to decide: a locale the caller supplied "that the host then rejects"
takes the fallback chain, and so does a currency missing "where the host's
facility requires one". ECMAScript's facilities refuse both, so the reference
implementation takes the chain. A facility that is a library, on a platform
with none built in, need not:

```notation
{{n:number; default:D}}     locale "not a locale", n 1234.5
    ECMAScript                        ->  "D", failed-modifier
    an ICU binding                    ->  "1,234.5", in the root locale's data
{{n:currency; default:D}}   locale "en", n 10
    currency none     ECMAScript      ->  "D", failed-modifier
                      a library       ->  "¤10.00"
    currency ""       a library       ->  "10.00"
    currency "US"     a library       ->  "US10.00"
```

**Ruling.** An implementation SHOULD judge a request by the validity rules of
the vocabulary it is written in (section 11.2): what ECMAScript's facilities
refuse is a request the host rejects, however lenient the facility, and the
placeholder takes the fallback chain. The same holds of the request a plural
selection makes (section 11.5).

It is a SHOULD rather than a MUST because the words it narrows let a lenient
host conform: under 3.1.0 an implementation that rendered
`¤10.00` met every requirement the document states, and within version 3 what
a message resolves to does not change, but for the exceptions the README's
*Status* names, the bound on the text one serialization writes and a recursion
on a host no released implementation runs on among them. A later
version of the format makes it
a MUST, with cases in the conformance set for a malformed locale and a
missing currency; an implementation that already validates loses nothing by
it.

---

## B.2 A kept option renders outside both bounds

**Observed.** A host-defined modifier may keep what it was handed and read it
later (section 11.3). Register `k`, which keeps the option it is handed and
answers `k`, and `m`, which takes the option kept last, removing it from what is
kept and reading its value, and answers that value, or `e` where none is kept.
Write `{{x:k; o:{{x:m}}}}` 33 times, then `{{x:m}}`, and resolve it over
`{ x: 1 }`. The message nests two levels deep however long it is. Its last `m`
reads the option the last `k` kept, the `m` that option holds reads the option
the `k` before that kept, and so on: 33 reads stand one inside another, and the
innermost `m` finds nothing kept. Unbounded, the message renders `k` 33 times
and then `e`. Section 13 as first written for 3.1.1 left every such read to the
walk of the resolution, which reaches neither bound on resolutions in progress,
and the nesting limit never meets a message of two levels. What ended a longer
chain was the host's own limit.

**Ruling.** Such a read counts toward the bound on resolutions in progress on
its thread of execution (section 13). The walk reads an option's value or a
default in two ways only: it takes a placeholder's fallback chain, and, while a
modifier's call is the innermost modifier call on its thread that has not
returned, which makes that modifier the current one, an option value or the
default of the placeholder it was called for is read, while none of that
placeholder is being produced there already. One of those stands inside
another only as deep as the message nests, which is a fact about the message
alone (section 12). Any other read renders text nested no deeper than the
placeholder that wrote it, whatever host code makes it, so a flat message of n
placeholders could stack n renders that the nesting limit never meets. It is
counted as a resolution in progress, and not charged to the nesting limit,
because `nesting-limit` declares the origin `message` (section 14.2): the depth
of the host code that made the read is no fact about the message, and a
translator could not repair it by rewriting one. An implementation that lets 32
such reads stand one inside another refuses the 33rd above: the `m` that made it
is handed the empty string and answers it, and the message renders `k` 33 times
and nothing after.

What is counted is the production of text, not the read. An option's value or a
default is produced at most once in a resolution, and a later read answers the
text recorded: it renders nothing and stands inside nothing, so it holds no
place and is never refused, however many counted reads are in progress.

A read of what is being produced on the same thread of execution is refused at
once, with or without a bound. A placeholder is reached at most once (sections 5
and 14.3), and rendering an option's value inside itself would reach its
placeholders again, and again inside that, with nothing to end it but the host's
limit. What is refused is that placeholder's option or default, not its text:
every `k` above writes the same `{{x:m}}`, and each is rendered.

A refused read is not recorded. The refusal says where the read was made, not
what the option's value is, and a record of the empty string would answer a
later reader that has the room. B.5 has the one exception, a read that had
produced text before it was refused.

A refused read answers the empty string, since a read is an accessor and some
hosts' accessors have no way to fail, and it fails nothing further. A rule that
failed a modifier for a read refused beneath it would have to say which modifier
a read made by a conversion method, a getter or a reporting handler belongs to.
The code that made the read is the one place that knows what the empty string
means to it.

A read the current modifier makes of its own placeholder is the walk's only
while nothing of that placeholder is being produced on the thread. A modifier
stays current through the host code beneath its call, and the conversion of a
value nested in the option being produced is such code: without the condition
it could read the next option of the same placeholder, uncounted, and a
placeholder of n options would stack n renders at one level of nesting.

An implementation may keep the bound on one thread of execution whatever its
host does at its own limit, and for these reads alone. Section 13 first offered
a bound only where the host ends the script or the process at its limit. A host
that signals a failure ends the chain too, but where it happens to set its
limit, which differs between engines of one language and with how deep the stack
already stood where the resolution was asked for. A bound of the
implementation's own ends the chain at one documented depth. Where an
implementation keeps none, a chain of such reads ends at the host's limit,
contained as a resolution that reaches itself is (section 13).

3.1.0 said nothing of a modifier that reads an input it kept: section 11.3's
rule for one is new in 3.1.1, so no text 3.1.0 settled for a message changes.
What an implementation renders may change: one that keeps the bound stops a
chain at it, where before the text was whatever the host's stack allowed. The
ruling stops at reads of an option's value or of a default. What a request
answers for a value's conversion or an entry's enumeration that is in progress,
or for a production on another thread of execution or one suspended part way, is
not ruled here, and neither is a bound across the process.

---

## B.3 A read the host refuses, and how often it is reported

**Observed.** Section 14.3 bounded the reports of a resolution at one per
placeholder per condition, while section 14.2 and section 13 had a placeholder
report each link of its fallback chain that no conversion can describe, and the
conformance set pinned two reports from one placeholder whose two payload links
are undescribable. The reference implementation went further: it reported a
read of the props the host refused once per property. Write
`{{n:number}}`, and resolve it over `{ n: 1.5 }` with the caller's props
holding, under `number`, three properties whose reads raise:

```notation
{{n:number}}   n 1.5, props number: three properties that raise on read
    reference implementation  ->  "1.5", unserializable-value three times
```

What such a property is, the document did not say. Section 11.2 settles only a
property the layer holds the host's null or undefined under, and section 14.2's
input a modifier cannot process could be read to cover it, which would take the
fallback chain with `failed-modifier`.

**Ruling.** A placeholder reports a condition at most once for each input it
reads: its value, its props, its modifier's answer and each link of its chain it
reaches (section 14.3). The props are one input however many layers compose
them, so the case above reports once. A property, or a whole layer, the host
raises on where it is read names nothing, as one the layer does not hold does,
and the modifier formats with what the other layers name (section 11.2): props
are the caller's configuration, and a defect in one property is no reason to
withhold the rest, nor one a message's author can repair. It is reported as
`unserializable-value`, whose origin, `payload`, names the code that supplied
the props. A payload entry, or a wrapper's key, the host raises on where it is
read is a value no conversion can describe (section 9.2), and so is an entry
that refuses to name its keys, which is not converted after it refused (section
4.1): one read, one report.

The count stays a fact about the message. A placeholder reads one value, one set
of props, one answer and at most the links section 10 gives its chain, so
nothing a payload or the props hold multiplies the reports, as a count per
property would.

What a call configures is read once for the call and is no placeholder's input,
so the same reasoning makes each of its inputs — the modifier registry, the
formatting defaults, the reporting channel, the payload, the props, the locale,
the message id — one input of the call: a registry three of whose entries
refuse to be read reports once, naming the message, and the count of a call's
reports grows with the message and a fixed set of inputs, never with how many
modifiers a host registered (section 14.3).

Where a host configures an implementation once and calls it many times, the
registry, the defaults and the channel are what it configured, not what it
passed to the call: the Go and Rust implementations take them when a parser is
built, the PHP implementation reads them once for each resolution, and the
reference and Python implementations read them once, when a parser is created,
from the reference's 4.0.0 and Python's 2.0.0 on. The count above holds every
way. A call reads none of them again, and one that refused where it was read is
still one input of every call, reported once by each, naming that call's
message and id: a report says what a resolution lacked, and every resolution of
that parser lacks it. Read once per call instead, a getter on a host's options
ran on every call for what no call could change; that read is what the
reference implementation stopped making.

## B.4 A call stack the implementation cannot see

**Observed.** Section 13 counts resolutions in progress on one thread of
execution, "whatever runs on a call stack of its own", and never refuses one
asked for where none is in progress. A library may switch call stacks beneath a
host that knows nothing of it: the host runs one thread, and what an
implementation keeps for a thread it keeps for every stack the library switches
to on it. On one host, with a bound of 8, eight such stacks each suspended
inside a resolution made a resolution asked for on a ninth, where none was in
progress, be refused; on another, what the implementation keeps for a thread is
shared between such stacks the same way.

**Ruling.** An implementation MAY take a stack a library switches to beneath the
host as part of the thread of execution it runs on, and documents so (section
13). A resolution there can then be refused though none is in progress on its
own stack, what is being produced on one such stack is being produced on the
thread, and which modifier is current where calls on them interleave is the
implementation's to say and to document.

Three designs that kept the sentence failed. Asking the library which stack runs
makes the implementation depend on a library its host does not carry, and models
that library's internals. Letting an implementation keep its bound along a chain
of resolutions, one asked for through no modifier's input beginning a chain and
never refused, made a process death legal: a catalogue entry that includes
itself through a modifier resolving directly recursed until the host ended the
process. B.5 takes that design up for the one host that has no other, and says
what it adds and why this reason gives way there. Counting every resolution in
progress in the process refuses resolutions on threads the host does run. The
definition itself stays: a host that runs fibers of its own counts on each.

## B.5 A host with no name for a thread of execution

**Observed.** Keeping the count of section 13 "needs to know only which thread
of execution asks". One host ends the process at its limit on how deep a call
stack goes and gives code neither an identity for the thread of execution it
runs on nor state kept apart for each. The second half is what sets it apart: a
host that names no thread but keeps a variable for each, as one with a single
thread of execution for each instance of a module does, counts in that variable
and needs no name. An implementation there can count only along what it hands
out: a means to ask for a resolution names the resolution whose host code was
handed it, so a resolution asked for through it can be counted with that one. A
resolution asked for any other way carries nothing: from inside the call, one
that host code beneath a modifier asks for and one a caller asks for on a thread
of its own are the same call.

**Ruling.** On such a host the bound of section 13 is kept along a lineage: a
resolution asked for through no means, and every resolution asked for through a
means handed out in a resolution of the lineage. An implementation that keeps
its bound so hands a means to every piece of host code it calls — a modifier, a
reporting handler, the Intl facility, and a value's conversion in a form it
defines beside the host's own — and what section 13 says of one thread of
execution it says there of one lineage. A read by host code waits for no
production, since a read beside a production cannot be told from one beneath it:
one of text being produced, and one that meets a value being converted, is
refused whichever thread makes it. One that meets a value being converted
reports nothing for that value and is the one production of what it read: the
empty string is recorded, and every later read answers it. Two earlier forms
failed. One had such a read take the value as one no conversion describes, which
reported a value that converts as one that does not. The other dropped what the
read had produced and left it to a later read, so host code that read an option
a thousand times while a value converted had each placeholder before that value
reached, reported and charged to the read budget a thousand times, against
section 14.3's count of reports bounded by the message. A resolution that begins a lineage is never
refused. An implementation there that hands out no means, or keeps no bound
along the lineage, does not conform. No other host of an implementation is
reached: each either signals its limit or keeps state for each thread.

**The residue, and why it is accepted.** Host code that resolves through none of
the means is counted nowhere, whether or not the call it runs in was handed one,
and where it recurses that way the host ends the process: section 14.2 names it
beside the chain that leaves a thread of execution. A value that resolves in the
host's own conversion, which takes no argument, is such code: its author takes
the form that is handed a means, or bounds the recursion. Section 13 of 3.1.0
said of every resolution that reaches itself that reaching the host's limit
"MUST be contained"; on this host no implementation could meet that as written,
since the host signals nothing to contain and a bound needs a count. B.4
rejected a count along what is handed out because it "made a process death
legal" from a catalogue entry alone. That reason gives way here for two reasons.
No other count exists on this host: each of the designs below that kept the
requirement whole is a bend, or refuses resolutions the section says are never
refused. And a catalogue entry alone does not end the process where every piece
of host code it reaches asks through the means it is handed, a value's
conversion in the form that is handed one included; it does where a value
resolves in the host's own conversion or other host code asks another way, which
is the kind of choice the section already leaves to host code that starts
threads. The cost of waiting for nothing is that one of two threads reading at
once, where producing the text runs host code, may be handed the empty string,
and where the two met at a value being converted, that is what the option or
default is for the rest of the resolution; host code that reads it once before
it starts its threads never meets the refusal.

Five designs failed first. Reading a thread's identity out of the text of a
stack trace models the internals of a runtime that documents no such identity.
Counting the implementation's own frames on the stack at each read keeps no
count, and costs a walk of the stack per read, quadratic in the depth of a
chain. A first form of this ruling kept the requirement for a direct
resolution, counted through the modifier's input, and asked of the call stack
whether host code runs beneath a resolution, bounding those across the process.
It drew five findings in one round: the two counts multiplied, so an entry
including itself through the input, whose default converted a value that
resolved directly, stood about 300 000 resolutions deep and ended the process
the bound was kept to save; every resolution in the process paid a walk of its
caller's whole stack while any modifier ran anywhere; and the rules it took to
place a read or a resolution made on another thread refused two the section
does not and admitted one it refuses. A second form counted along the
modifier's input alone and left every other resolution to host code: a lazily
translated payload value, which is handed no input, resolved the entry that
names it until the process ended, with no modifier in the message at all. And
a count of every resolution in progress in the process, kept behind that one,
refused resolutions under ordinary load, had no lawful answer for a refused
resolution asked for where none is in progress, and still ended the process
where each resolution held counted reads of its own, at about 214 levels on a
stack limited to 256 MiB, a quarter of the host's default.

No released fixture changes, and the cases of kept reads stay conditional on
the `reentry` an adapter states. One construction is added, conditional on an
adapter's `resolutions`: it pins that a resolution asked for through the means
is counted, which is this host's only guard.

## B.6 An own read beneath a counted read

**Observed.** Section 13 made a read of the current modifier's own option or
default the walk's "unless an option's value or the default of that placeholder
is already being produced" on the thread, which reads two ways: nothing of that
placeholder, or no option's value of any placeholder. Register `k`, which keeps
its option and answers `k`, and `h`, which reads the option kept and answers it
in brackets, and let `g` be a value whose conversion reads `h`'s own option `o`
and answers it in angle brackets:

```notation
{{x:k; a:{{g}}}}{{x:h; o:O}}     inside as many counted reads as the bound
    the read of o is the walk's   ->  "k[<O>]"
    the read of o is counted      ->  "k[<>]"
```

Implementations answered both ways. B.2 had settled the first reading, "while
nothing of that placeholder is being produced".

**Ruling.** The base sentence now says so without the ambiguity: the read is the
walk's unless one of that placeholder's option values or its default is already
being produced. And an implementation MAY count it as well while one of another
placeholder's option values or its default, whose production began beneath that
modifier's call, is in progress on the thread, and documents which it does
(section 13). Both answers above conform.

The document stops settling the question because no clean design settled it in
every host. One implementation's module for it took five fixes and one redesign,
and the finding came back: tracking, for each read, which placeholder's
production it stands in is state the hosts that hand a modifier plain data do
not otherwise keep, and the rule that needs none of it — no modifier is current
while a read made beneath its call produces its text, until a modifier called
inside it is — gives the second answer. The permission adds counting only, so no
chain grows by it, and it reaches no read made where nothing began beneath the
modifier's call: a stack of own reads inside counted reads stays free, and so
does an own read made in a resolution the modifier asked for.

## B.7 The work done on what a modifier is handed

**Observed.** Section 13 bounds a resolution by its output, its reads, its
conversions, its nesting and the resolutions in progress at once. None of them
counts the work done on an option's value, a default or the props before a
modifier answers, and that work grows with their length. Three implementations
each met it in a different place; the first two were measured on a 1 MB input,
the first beside the released parser:

```notation
one option value of 1 MB of U+00A0 padding, one placeholder
    one implementation                ->  6.7 to 10.5 ms
    the released parser               ->  0.40 ms

minimumFractionDigits of 1 MB, number and plural read 100 times, ICU Intl level
    one implementation                ->  430 to 450 ms, converted at each request

props that alternate between two wrappers
    one implementation                ->  composed from their layers at each placeholder
```

Nothing any of them resolves differs: the cost is the whole of the difference.

**Ruling.** Section 13 says that no limit of it counts this work, sets no limit
for it and no minimum for one, and leaves bounding it to the implementation, by
how it does the work, and it documents what that work grows with. No bound an
implementation keeps there changes what a placeholder resolves to.

Two designs that would have bounded it in the document were set aside. Charging
the length of what a modifier is handed to the read budget, or giving it a
limit of its own, makes a placeholder that resolves today resolve to the empty
string once the budget is spent, which changes what a released resolution
answers and so belongs to a later version of the format. Requiring the work be
done once for a resolution prescribes a record of every padded text and every
composed layer to each implementation, and the one whose padding stayed an
order of magnitude above the released parser had already been redesigned once
for it: every design measured that removed the rest was either a workaround for
its host or moved the cost to the common shapes. The cost is also no answer a
case could hold an implementation to, so no fixture is added and none changes:
the conformance set pins what a message resolves to, and a time is not
asserted.

## B.8 The kind of number a conversion yields

**Observed.** Section 4 has a numeric comparison convert a value and a key by
"the host's ordinary numeric conversion", and section 11.2 hands a formatting
modifier the number that same conversion yields. Neither said what kind of
number that is. Four implementations read text as a double; one read integer
text as its host does, as an integer of 64 bits, and the two kinds part past
2^53, where a double no longer holds every integer:

```notation
{{v:lt; 9007199254740993:A; 9007199254740992:B}}     v 0
    a double                          ->  "A", the keys tie and the first wins
    an integer                        ->  "B", the second key is the lesser
{{v:lt; 9007199254740993:A; default:B}}              v "9007199254740992"
    a double                          ->  "B"
    an integer                        ->  "A"
{{v:gt; 9007199254740992:A}}                         v "9007199254740993"
    a double                          ->  ""
    an integer                        ->  "A"
{{v:number}}                                         v "9007199254740993", locale "en"
    a double                          ->  "9,007,199,254,740,992"
    an integer                        ->  "9,007,199,254,740,993"
```

The integer reading does not order every key either. That host reads
`9007199254740992.0` as a double and compares an integer with a double as
doubles, so among `9007199254740993`, `9007199254740992.0` and
`9007199254740992` the first equals the second and the second the third while
the first is greater than the third: the keys have no one order, and the
option selected is whichever the host's sort happens to leave first.

**Ruling.** A number is compared as a double, an IEEE 754 binary64 value,
whatever kind of number the host's conversion yields, and that double is the
number a formatting modifier is handed (section 4). An implementation whose
host yields another kind converts it to the double nearest it first, the even
one of two as near, which is the double a host that reads the text as a
double arrives at: `9007199254740993` lies halfway between two doubles and is
`9007199254740992` on each. What text is a number, and which double a text of
more digits than a double holds reads as, stay the host's conversion's
(section 11.2); the ruling settles the kind of number and nothing else.

Two more answers follow from it and were the integer's until now. The double
of `-0` is negative zero, as that of `-0.0` is, where an integer has one zero:
a formatting modifier is handed negative zero for both. And `currency`
multiplies doubles, so the product of two integers that passes 2^53 is the
double of it: `123456789` at a `ratio` of `100000007` is
`12345679764197524`, not the `12345679764197523` of integers. A fixture
pins the product; none states the zero, since a fixture is JSON, whose `-0`
not every host's reader of JSON keeps.

The document did not settle it, and what does settle a conflict, taken in
order, did: no fixture of the released set and no earlier ruling reached past
2^53, the released reference implementation compares doubles, and so do three
of the four other implementations. Every host the format has an
implementation on has the double, so the reading asks nothing of a host but a
conversion it already has, and the cases that pin it are ones every host can
pass.

Two other answers were set aside. Leaving the kind of number to the host, as
the literal forms a conversion reads are left to it (section 11.2), would have
one message select one option on one host and another on the next for a
difference no author can see in the message, and would keep the comparison
that has no order. Requiring that integers be compared exactly, at any width,
is the answer a reader of digits might expect, but it changes what the
released reference implementation resolves, asks every host for arithmetic
its numbers do not have, and still leaves `9007199254740993` and
`9007199254740992.0` to be compared as something: it belongs to a later
version of the format, if to any.

It changes what a released implementation resolves, and that implementation
was not wrong by 3.1.2: its host's ordinary numeric conversion does yield an
integer, and "the numeric value of the key" (section 11.1) reads as naturally
of the integer as of the double. But a message two implementations resolve
differently is one the format had not settled, and what the released
reference implementation resolves stays as it was; the one implementation
that parts from it follows, for integers past 2^53, for `-0` and for such a
product. A message that must tell two integers past 2^53 apart compares them
as text, with `eq` or `ne`, which never convert them.

## B.9 Text longer than an implementation holds

**Observed.** Section 13 charges a placeholder's result to the output limit
and leaves the message's own text uncounted, so 3.1.3 asked for an output of a
message of any length and 100000 characters more. A host's strings do not
hold any length: V8 on a 64-bit machine holds 536870888 UTF-16 code units in
one string, a 32-bit V8 2^28 - 16, and Bun's JavaScriptCore 2^31 - 1, while
the Go, Rust and Python hosts hold what memory does. The texts the walk builds
below the message, an option's value or a default, meet the same length
before the output limit refuses the result that carries them, and so does the
lower case section 11.1 maps a key or a value to: `İ` (U+0130) lowers to two
code units, and V8 ends the process rather than raise where `toLowerCase`
would build a string longer than it holds. `M` is 536870888, `x` a payload
value of the length it names, `bbbbbbbbbb` ten characters of the message's own
text:

```notation
"b" x (M - 10) + "{{x}}"                       x 100 characters
    Bun, Go, Rust, Python             ->  the message and x, M + 90 characters
    the reference implementation, V8  ->  throws RangeError
{{a; default:{{x}}bbbbbbbbbb{{q:zz}};}}after   x M - 5 characters, a absent
    Bun, Go, Rust, Python             ->  "after"; read-limit at {{q:zz}},
                                          output-limit (100000) at {{a}}
    the reference implementation, V8  ->  throws RangeError
    PHP                               ->  "after"; read-limit (100000) and
                                          output-limit (M) at {{q:zz}},
                                          output-limit (100000) at {{a}}
{{a; default:bbbbbbbbbb{{x}};}}after           x M - 5 characters, a absent
    Bun, Go, Rust, Python             ->  "after"; output-limit (100000)
                                          at {{a}}
    the reference implementation, V8  ->  throws RangeError
    PHP                               ->  "bbbbbbbbbbafter"; output-limit (M)
                                          at {{x}}
{{v:gt; 0:{{x}}bbbbbbbbbb; default:D;}}        v 1, x M - 5 characters
    Bun, Go, Rust, Python, PHP        ->  ""; output-limit (100000) at {{v}}
    the reference implementation, V8  ->  "D"; failed-modifier
{{v:eq; a:A; default:D;}}                      v "İ" x 268435445
    Bun                               ->  "D"
    the reference implementation,
      Node 22                         ->  the process ends (SIGSEGV)
      Deno 2.9.6                      ->  "D"; failed-modifier
```

The reference implementation on V8 raised out of `resolve`, which section 13
forbids, wherever the text it built at the message or on a fallback chain no
modifier call encloses passed what V8 holds, and took the fallback chain with
`failed-modifier` where the text was built inside a modifier call. Where the
lower case of a key or a value passed what V8 holds, Node ended the process,
which nothing a resolution does can contain, and Deno 2.9.6 raised, contained
as `failed-modifier`. PHP bounds
every level below the message at its documented `MAX_TEXT_LENGTH`, 536870888
bytes, refusing a result that would carry its level's text past it. It
answers `"after"` in the second shape only because `{{x}}` comes before the
ten characters: `x` fits, and the default is refused whole at `{{a}}`. Written
after them, in the third shape, `x` is the result refused, and the default
renders without it. Its second limit at `{{q:zz}}` is a defect of that package
against its own README, which refuses a placeholder below the message only
where its result would carry its level's text past `MAX_TEXT_LENGTH`: the
result of `{{q:zz}}`, already past the read limit, is empty and carries its
level past nothing. Under this ruling that level is past the length PHP
documents, so what it answers there is PHP's to document, and the defect
stands against that documentation alone, apart from this ruling.

**Ruling.** An implementation may document a text length, in the unit the output
limit counts, no longer than the longest string its host holds, no shorter than
100 000 000, and no shorter than twice the larger of the output and read limits
it documents. The document stops settling what a resolution answers where a text
it would build — the output, an option's value or a default on the way to it, or
the lower case section 11.1 maps a key or a value to — is longer than that
length: the implementation documents it (section 13). What holds everywhere is
kept. The implementation does not raise, and the walk carries on; a placeholder
refused for that reason resolves to the empty string or to its fallback chain,
reported, where it is, under one of the codes of section 14.2; and the text of
the message outside any placeholder renders, whatever its length, since a
message the host holds is a string it holds. An implementation that documents no
length is held to every rule of section 13 at any length, so one that raises
past its host's longest string without documenting a length below it still
breaks the section. The set holds no case that needs a text longer than that
length (section 14.3): a case derived from an output or read limit needs one
shorter than twice it, and no other case one longer than 100 000 000 units.

A length the host alone sets would not have been enough. The reference
implementation's pull request for this ruling documents 268435440 UTF-16 code
units, 2^28 - 16, the longest string a 32-bit V8 holds, on every runtime, a
64-bit V8 and Bun included, so that Node, Deno and Bun hold texts to one length
on every machine Node 22 is built for, `linux-armv7l` and `win-x86` among them
(the bound on a serialization stays the engine's own where that is shorter);
the PHP implementation documents its `MAX_TEXT_LENGTH`, 536870888 bytes, far
below what a PHP string holds. Each refuses texts a host it runs on holds, which
a bound at the host's longest string would have made a defect again. The floor
is what keeps the freedom from reaching the messages people write: every host
named above holds more than 100 000 000 units, the least of them, a 32-bit V8,
2^28 - 16; and below it every rule of section 13 holds as written, so a message
whose own text and the values it reads leave room within it is owed the output
limit's minimum in full.

Three designs were tried first, each through the design check, and each was
blocked.

- **Room at every level** bounded each text the walk builds, the message's and
  every option's and default's, at the host's longest string, refused as
  `output-limit` naming that length. It reports at a placeholder whose text a
  host that holds it never refused, and it changes what such a host answers:
  the second shape's `"after"` becomes `"bbbbbbbbbbafter"`, the default
  rendered without its first placeholder.
- **A bound at the message alone**, with every level below it answering as a
  host that holds the text, but where host code reads that text, which was a
  failure in that code and so `failed-modifier`. "Host code" read two ways:
  the document names by it the code the host supplies, and `gt` is the
  format's own, so the `gt` row above resolved to `"D"` under one reading and
  to `""` under the other. Taking `"D"` adopted the answer of the one host
  that cannot hold the text against five that answer `""`, changed what the
  reference implementation answers on Bun below the message without saying
  so, and had it refuse there a text Bun holds, which the design's own "nothing
  below the message is bounded so" forbade. It also left open what a message
  whose own text alone passes the bound renders.
- **The same bound, with every level below the message held to the answer of
  a host that holds the text**, a MUST per host, is the second design read
  the other way. It asks a host that cannot hold a text to answer what holding
  it would have answered, which it can only do by modelling a host it is not,
  a bend, and it would have made the PHP
  implementation's documented bound below the message a defect on no case the
  set can hold.

`SPEC.md` was never changed for this finding. What drew the findings were
these three changes to the document, each proposed at the ladder's third step
and blocked in the design check, the later ones on what the earlier had drawn.
`AGENTS.md` (section 4, step 1) has "a place that draws an objection a third
time goes up the ladder", and above the third step is only the last, so the
document is narrowed. The order in which a conflict is settled does not decide
it: no fixture of the released set and no earlier ruling speaks to such a
text, the released parser has no one answer, raising on V8 and answering as a
host that holds the text on Bun, and what most implementations do is the
answer of a host that holds the text, which a host that cannot gives only by
the bend the third design was. What the document gives up is an answer no
fixture can pin and no two hosts' strings agree on; what it keeps is what
every host can meet.
