# Changelog

Revisions of the specification, tagged `v<version>` in this repository. The
major is the version of the format: within one version of it what a message
resolves to does not change, so a revision under that version adds only what
leaves the messages written for it alone — a modifier under a name no earlier
revision defines, a conformance level an implementation opts into, and wording
that states more precisely what the body already required. That promise is about
messages: what an implementation answers where there is no message to resolve
is outside it. It has three exceptions. 3.1.1 makes and states two: the bound
on the text one serialization writes, and, on a host that ends the process at
its limit on how deep a call stack goes and gives code neither an identity for
a thread of execution nor state kept apart for each, a resolution that reaches
itself through host code that asks through none of the means the
implementation hands it. 3.1.4 makes the third: what a resolution answers past
a text length the implementation documents, no shorter than 100 000 000 units
and no longer than the longest string its host holds, is the implementation's
to document.

The conformance set keeps its own changelog under `conformance/`, and releases
on its own line: it may release against a document that has not changed, and
the document may be revised without it moving.

### 3.1.4 (Unreleased)

The document stops settling what a resolution answers where a text it would
build — the output, an option's value or a default on the way to it, or the
lower case section 11.1 maps a key or a value to — is longer than a length the
implementation documents. 3.1.3 asked for an output of the message's own text
and 100000 characters more, whatever the message's length, while a host's
strings hold at most a length of their own, 536870888 UTF-16 code units on a
64-bit V8; implementations answered it differently by host: the reference
implementation raised out of `resolve` on V8, ended the process on Node where
the lower case of a key or a value would pass that length, and answered as a
host that holds the text on Bun, and the PHP implementation refused
placeholders below the message at a bound of its own.

* Section 13 lets an implementation document a text length, no longer than the
  longest string its host holds, no shorter than 100 000 000 units and no
  shorter than twice the larger of the output and read limits it documents, and
  says that what a resolution answers past it is the implementation's to
  document. It keeps what holds everywhere: the implementation does not raise
  and the walk carries on, a placeholder refused for it resolves to the empty
  string or its fallback chain and is reported under a code of section 14.2, and
  the text of the message outside any placeholder renders. An implementation
  that documents no such length is held to every rule of the section at any
  length.
* Section 14.3 says the set holds no case that needs a text longer than that
  length: one derived from an output or read limit needs a text shorter than
  twice it, and no other case one longer than 100 000 000 units.
* The preface and the README's *Status* name it as the third exception to the
  promise that what a message resolves to does not change. `RULINGS.md` B.9
  records the hosts, the three designs the design check blocked, why the
  document is narrowed and why the floor is 100 000 000.
* Section 14.3 says that the modifier registry, the formatting defaults and the
  reporting channel may be read once where the implementation is configured
  with them rather than once for each call, each call still counting each of
  them as one input it read and reporting one that refused. The Go, Rust,
  Python and PHP implementations already took them when a parser is built, and
  the reference implementation reads them once from its 4.0.0. Nothing a
  message resolves to, and no report a call makes, changes. `RULINGS.md` B.3
  records why.

## 3.1.3

Nothing the reference implementation resolves changes. What changes is what
an implementation resolves on a host whose numeric conversion reads integer
text as an integer, which 3.1.2 allowed: a numeric comparison there ordered
two integers past 2^53 that are one double, a formatting modifier formatted
such an integer digit for digit and `-0` as `0`, and `currency` multiplied
integers.

* Section 4 says that a number is compared as a double, an IEEE 754 binary64
  value, whatever kind of number the host's conversion yields, and that the
  same double is the number a formatting modifier is handed. 3.1.2 required
  "the host's ordinary numeric conversion" and named no kind of number, so a
  host that reads `9007199254740993` as an integer selected otherwise than one
  that reads it as the double `9007199254740992`:
  `{{v:lt; 9007199254740993:A; 9007199254740992:B}}` rendered `B` over `0` on
  the first and `A` on the second, where the two keys tie and source order
  decides. `RULINGS.md` B.8 records the hosts and why the double is the
  reading.

## 3.1.2

Nothing a message resolves to changes.

* Section 7 says for every carrier what it said for JSON: the message is the
  string the carrier's own reader yields, after that carrier's escapes, line
  joins and trimming, and the format adds nothing to that reading. The JSON
  table stays, as one carrier's example.
* `CST.md` section 4 says a span counts the message, not the source a carrier
  spells it with.

* `CST.md` section 2 says the tree is settled: implementations in three string
  units, UTF-16, UTF-8 and code points, offer it, so a node name or an
  arrangement changes only with a version of the format, no longer in a
  revision of the document. Its properties change in neither, as before.

## 3.1.1

Nothing a message resolves to changes, but for one kind of value and, on a
host no released implementation runs on, one kind of recursion, named below. A
value whose
serialization writes more text than an implementation permits, though it visits
fewer nodes than the conversion limit counts, is now one no conversion can
describe, as one the host's serializer refuses already was, where 3.1.0 had the
implementation serialize it. Where the document spelled a rule for ECMAScript
alone, or left a host's reading of it unstated, it now states for every host
what it already settled, and where it left another question open, it answers it
without changing what 3.1.0 settled that any message resolves to. Two answers
do change what an implementation renders where 3.1.0 settled nothing: a chain
of reads of inputs that host-defined modifiers kept now stops at a bound the
implementation keeps, where it went as deep as the host's stack allowed; and an
entry that refuses to name its keys is now absent, where an implementation
could convert it as a value by a conversion that never asked for them. And one
requirement of 3.1.0 is narrowed, on a host no released implementation runs on:
where the host ends the process at its limit on how deep a call stack goes and
gives code neither an identity for a thread of execution nor state kept apart
for each, section 13's containment of a resolution that reaches itself holds
for every resolution host code asks for through a means the implementation
hands it, and no longer for one it asks for through none, which no
implementation there could contain. There, a message that reaches itself that
way no longer resolves to its fallback chain.

* Section 4 says what the host's JSON serialization holds: no insignificant
  whitespace, as sections 4.1 and 7 write it, and an object's members in the
  order the host's mapping holds them in, or the serializer's where the mapping
  holds none. Escaping, the spelling of a number and what the serializer
  refuses stay the host's, and a host with no JSON serialization converts with
  an RFC 8259 one the implementation documents. Section 4.1's example of an
  object that is a value writes its members in code-point order, which a
  mapping that keeps insertion order and one that sorts its keys both write.
* Sections 4 and 11 say what the host's undefined is on a host with a single
  null: an entry the mapping does not hold, an argument the caller omitted, or
  a stand-in the implementation documents. The null stays a value wherever the
  document holds it present, a payload entry among them, and where the host's
  functions answer nothing with it, it is a modifier's answer that is nothing
  at all.
* Sections 4 and 11.1 say that a numeric conversion yielding NaN yields no
  number, though a host may type NaN as one: a value compared numerically fails
  the comparison, and an option key is not numeric, so no numeric comparison
  selects it.
* Section 11.2 says that the whitespace around a number is the class of
  section 6 and nothing else, for a formatting modifier and a numeric
  comparison alike, and around an option key a numeric comparison orders by as
  around the value it compares. An implementation removes the class from both
  ends of the text before converting wherever the host's conversion does not
  skip it, and reads text that begins or ends with a code point outside the
  class as no number wherever the conversion skips that code point, as
  Python's `float` skips `U+0085`. What the conversion reads beyond its
  whitespace stays the host's. Section 6's note 8 names both uses.
* Section 11.2's example of an infinity is a value the host's conversion reads
  as one, `Infinity` being ECMAScript's spelling of it rather than a literal
  every host reads. The rule is unchanged: a formatting modifier does not
  format an infinity, and a numeric comparison still compares it.
* Section 4 says which values are plain on hosts whose value model is not
  ECMAScript's. A type that holds both shapes is plain, and its serialization
  decides the shape; where several types fit one shape, the implementation
  documents which are plain, the types the host's JSON decoding produces among
  them; and a host with no type for dynamic data reads the implementation's
  documented value model as its own.
* Section 11.1 says that the lower-case mapping is Unicode's full one, final
  sigma included and tailored to no language, as ECMAScript's conversion
  applies it; that its Unicode version is the host's ordinary conversion's and
  documented by the implementation; and that a host whose ordinary conversion
  is ASCII-only, or applies the simple mapping, has its implementation supply
  the full one.
* Section 13 says where a report's excerpt is cut in a host's own string unit:
  on a code-point boundary, so neither between the halves of a surrogate pair
  nor inside a UTF-8 sequence, with an example in UTF-8. The rule stays a
  SHOULD, as the surrogate-pair rule it generalizes was.
* Sections 11.3 and 14.2 say what containment covers: what the host signals
  as a failure in code the implementation called, a modifier, a value's
  conversion or a reporting handler. The host interrupting the process, or the
  thread a resolution runs on, is not such a failure and passes through, and
  neither is the host ending the script it runs, or the process, at a memory
  limit it enforces. Where such a limit is what ends a resolution that reaches
  itself, section 13's containment still applies.
* Sections 4 and 13 say that a serialization the host's serializer refuses for
  the value's depth is a serialization that raises or yields nothing, however
  few nodes it holds. Where the call stack running out would end the process,
  the implementation refuses at a depth of its own short of that, and a depth
  at which it refuses a value, there or in a serialization it documents, is
  the serializer's refusal. Section 13's node minimum binds the limit the
  implementation imposes on the nodes it visits; the document sets no minimum
  for either depth, which is documented with the limits the implementation
  permits.
* Section 11.2 says what the host's internationalization facility is on a
  platform with none of its own: the library the implementation formats
  through, with the implementation's code applying that library's data. What
  the library's data lacks is locale data, and what it cannot be asked is a
  property the facility cannot express.
* Section 11.2 recommends that an implementation judge a formatting request,
  and section 11.5's plural request, by the validity rules of ECMAScript's
  facilities, whose vocabulary it is written in, whatever its own facility
  accepts: a locale that is not a well-formed Unicode BCP 47 locale identifier,
  a currency that is not three ASCII letters and a currency style with no
  currency are a request the host rejects, and the placeholder takes the
  fallback chain. It is a SHOULD, because the rules it narrows leave both
  outcomes to the host, and `RULINGS.md` records why.
* Section 13 says what stands in for the host's own limit on a resolution that
  reaches itself, where the host ends the script or the process at that limit
  rather than signal a failure: a bound the implementation documents on how
  many resolutions are in progress at once on one thread of execution, a
  thread, a goroutine or a fiber. Optionally it also bounds, across the
  process, those asked for while another was in progress on the same thread of
  execution, where one suspended part way keeps its place. One asked for where
  none is in progress is never refused, and a resolution's own walk reaches
  neither bound within section 13's minima. A refusal is a failure signalled to
  the host code that asked for it, which that code may handle as any other and
  which is contained where it lets it pass. An implementation on such a host
  that sets no bound still does not meet the requirement, as section 14.2
  says. Where a chain's host code resolves on another thread of execution, one
  it starts or one it hands the request to, the resolution there carries
  nothing that links it to the one that asked, so neither bound reaches what
  the chain does across threads: the bound on one thread counts each part of
  the chain that stays on one call stack, and the bound across the process adds
  those parts up. Where such a chain goes on without end past every bound the
  implementation keeps and the host ends the script or the process as it runs
  out of memory or of threads, the chain is the host code's to bound, and
  section 14.2 names it as an exception; an implementation that keeps only
  the bound on one thread meets the requirement. That is no change to what a
  message resolves to: 3.1.0 had an implementation contain the host reaching
  its limit on how deep one call stack goes, which no part of such a chain
  reaches, and said nothing of a host that runs out of memory or of threads.
  The document sets no minimum for the bound.
* Section 13 says what a read of an option's value or of a default costs, the
  default being an inline one or one the payload declares. During a resolution
  each is produced at most once, and a later read answers the text recorded. A
  modifier is current on a thread of execution while its call is the innermost
  modifier call there that has not returned, one this document defines and one a
  host defines alike, through whatever host code runs beneath the call. Two
  kinds of read are the walk and cost nesting alone: taking a placeholder's
  fallback chain, and, while a modifier is current, a read of an option's value
  or of the default of the placeholder it was called for, unless one of that
  placeholder is already being produced there. Any other read by host
  code, of an input a host-defined modifier kept or handed on, counts while it
  produces its text as one more resolution in progress toward the bound on its
  thread of execution; a read of text already produced holds no place. A counted
  read past the bound produces nothing and answers the empty string. So does a
  read of what is being produced on the same thread of execution, with or
  without a bound. A refused read is not recorded, so a later read that is not
  refused produces the text, but for the one the section names where the bound
  is kept along a lineage. A refused read fails nothing: the code that made
  it is handed the empty string and goes on. An implementation whose host signals its limit as a
  failure it contains may keep the bound on one thread of execution too, and for
  these reads alone; no minimum is set for it. 3.1.0 said nothing of a modifier
  reading an input it kept, so no text it settled changes, but what an
  implementation renders may: one that keeps the bound now stops a chain of such
  reads at it, where before the text was whatever the host's stack allowed, and
  a read of what is being produced now answers the empty string where it went on
  to the host's limit.
* Section 13 lets an implementation take a call stack a library switches to
  beneath the host, which the host does not itself run, as part of the thread of
  execution it runs on, documented. A resolution asked for on such a stack can
  then be refused while resolutions are in progress on others of that thread,
  what is being produced on one is being produced on the thread, and which
  modifier is current where their calls interleave is the implementation's to
  say. An implementation cannot see a switch its host knows nothing of, and
  `RULINGS.md` B.4 records the designs that failed.
* Section 13 says how the bound is kept on a host that ends the process at its
  limit on how deep a call stack goes and gives code neither an identity for a
  thread of execution nor state kept apart for each: along a lineage, one
  resolution asked for through no means together with every resolution asked
  for through a means handed out in one of the lineage, whichever thread asks
  or reads. An implementation that keeps its bound so hands a means to ask to
  every piece of host code it calls — a modifier, a reporting handler, the
  Intl facility, a value's conversion in a form it defines beside the host's
  own — and what the section says of one thread it says there of one lineage.
  A read by host code waits for no production there: one of text being
  produced, or one that meets a value being converted, is refused, and the
  second is the one production of what it read, recorded as the empty string. A
  resolution that begins a lineage is never refused, and host code that
  resolves through none of the means, whether or not it was handed one, bounds
  its own recursion: section 14.2 names it as the second exception, for an
  implementation that hands out each means, and one there that hands out none
  or keeps no bound does not conform. `RULINGS.md` B.5 records the designs
  that failed and why the residue is accepted.
* Section 13's exception to a modifier's own reads being the walk's names what
  it meant, one of that placeholder's option values or its default already being
  produced, where "an option's value or the default of that placeholder" read
  two ways. An implementation may count such a read as well while one of another
  placeholder's option values or its default, whose production began beneath the
  modifier's call, is in progress on the thread, and documents which it does:
  the document no longer settles that case, and `RULINGS.md` B.6 records why.
* Section 13 says that the conversion limit bounds the serialization alone,
  and section 4 says it beside the conversions it defines. What the ordinary
  string conversion costs is the value's own type's, a sequence that walks
  members of its own included: no limit bounds the work of that walk, though
  the text it writes is value text the read and output limits count, and only
  a value the application built reaches it, since a payload decoded from JSON
  holds plain values.
* Section 13 says that no limit of it counts the work an implementation does
  on what a modifier is handed before the modifier answers: removing the
  padding around an option's value or an inline default, converting an option
  key to a number, reading a property as one and composing the props from
  their layers. The section sets no limit for that work and no minimum for
  one; bounding it is the implementation's, by how it does the work, and it
  documents what that work grows with, and no bound it keeps there changes
  what a placeholder resolves to. 3.1.0 did not say whose that cost is, and
  `RULINGS.md` B.7 records why no limit is added.
* Section 9 says where section 13's bounds and the message errors fall among a
  placeholder's steps: the read limit is tested first, so a placeholder
  reached with the budget spent resolves to the empty string however deeply it
  nests; every other placeholder looks its value up and converts it, spending
  the budget and reporting, and only then meets the nesting limit, an unknown
  modifier or a selection with no options, in that order. Section 11.2 says
  that a formatting modifier's locale test comes after that read too, so a
  placeholder that renders nothing for a missing locale has still spent the
  budget on its value. Section 14.3 says that within a placeholder its value's
  report comes before a message error's.
* Section 13 says that the line terminators a report must not emit from its
  text are the members of `line-term`. An implementation may escape more and
  documents what it does, and a code point a consumer's log reader also ends a
  line at, U+0085 among them, is the consumer's to escape.
* Section 13's conversion limit measures the text a serialization writes as
  well as the nodes it visits, since a node may be a string of any length: a
  serialization is not abandoned while it has visited fewer than 100 000 nodes
  and written fewer than 100 000 characters, in the unit the output limit
  counts, and one that reaches either limit the implementation imposes is a
  conversion that cannot describe the value. This is one of the two changes of this
  revision to what a message resolves to: 3.1.0 bounded only the nodes, so an
  implementation serialized a value of fewer than 100 000 nodes however much
  text it wrote, unless the host's serializer refused it, and one whose bound
  on the text sits at the minimum now takes the fallback chain for a value
  whose text reaches 100 000 characters. The implementations of the family
  permit more, and section 13 requires each to document what it permits, as it
  requires of every limit.
* Section 13 says that a value no conversion can describe spends none of the
  read budget, however much its conversion wrote before it was abandoned.
* Section 11.2 says that the text forms `date` reads are the host's, which an
  implementation documents, and recommends two of them: the text the host's
  own date type converts to, and an RFC 3339 date-time with an uppercase `T`,
  its year from `0001` to `9999`, its seconds from `00` to `59` and an
  explicit offset. Text whose instant depends on when it is read, such as
  `next monday`, is better not read as a date; a form with no offset stays the
  host's to read as UTC or as local time, and a year of `0000` or a leap
  second's `60` the host's to read or not.
* Section 11.2 says what an implementation leaves unexpressed at a finer grain
  than a property: a value of one, and a property or a value only in requests
  whose other properties hold given values, such as the digit properties in
  the currency style. Each goes unapplied as such a property does, and is
  documented and stated to the conformance set with its condition.
* Section 11.3 says what an option's value or the default answers when a
  host-defined modifier kept it and reads it after the resolution returned:
  the text a read during the resolution produced, or the empty string, so that
  nothing resolves, reports or runs host code once a resolution has returned.
  Section 13 says what a read made during the resolution counts as, and when it
  is refused.
* Section 14.3 says what it bounds the reports of one placeholder by: one per
  condition for each input the placeholder reads, its value, its props, its
  modifier's answer and each link of its fallback chain it reaches. It said one
  per placeholder per condition, where section 14.2 and section 13 already had a
  placeholder report each link of its chain that no conversion can describe.
  Sections 4.1, 9.2 and 11.2 say what an entry or a property the host raises on
  where it is read is: a payload entry or a wrapper's key is a value no
  conversion can describe, and so is an entry that refuses to name its keys,
  which is not then converted, though a conversion that never asks for its
  keys could have described it; a property of the props, or a whole layer, names
  nothing, and the modifier is handed what the other layers name. Each is
  reported as `unserializable-value`, and the props once for the placeholder
  however many of their properties refused, and a wrapper's props are read
  only where a modifier is handed them. 3.1.0 settled none of these reads
  in so many words. Section 14.2's input a modifier cannot process could be read
  to cover a property the host refuses, which would take the fallback chain;
  this revision rules that out, and ruling B.3 records why.
* Section 14.3 says what a read of the call's own configuration reports: the
  modifier registry, the formatting defaults, the reporting channel and the
  call's own inputs are each one input of the call, read once for it. One the
  host raises on where it is read, or an entry of the registry it raises on, is
  absent, and is reported at most once for each of those inputs, however many
  of the registry's entries refused, naming the message rather than a
  placeholder. 3.1.0 said every report is met at a placeholder, which no read
  of the configuration is, and did not say what such a read is.

## 3.1.0

Two modifiers are added under names no earlier revision defined. A message
that names neither resolves as it did; one that names either was a message
error under 3.0.1, an unknown modifier that took the fallback chain and was
reported, and now selects.

* Section 11.5 adds `plural` and `ordinal`, which select an option by the
  plural category the locale puts a number in: the categories of the Unicode
  CLDR plural rules, cardinal and ordinal, as the host's internationalization
  facilities expose them. An option key is a category, a number, or neither. A
  number selects for the value it equals and wins over a category wherever the
  two are written, and where nothing is selected the placeholder takes the
  fallback chain. A comparison could not do this work: most languages with
  more than two forms for a count choose among them by the remainder of the
  count, no key a comparison orders spells a remainder, and
  `{{n}} {{n; 1:файл; 2:файла; 3:файла; 4:файла; default:файлов;}}` rendered
  `21 файлов` where Russian says `21 файл`.
* `plural` takes its category from the number as `number` would show it. It
  reads the digit properties of `number`'s layers beneath its own, so
  `{{n:number}}` and `{{n:plural; …}}` agree on `1,0 souboru`, and on the `2`
  that `1.999` is shown as. `ordinal` takes integers only, and a fraction is an
  input it cannot process.
* Both are Intl (section 2) and follow section 11.2's rule for a locale that is
  not available. A selection naming either with no options is a message error,
  as one naming a comparison is, and section 9.5 now says what it left
  unstated: a selection with no options takes the fallback chain before any
  modifier is asked, so the locale is not tested. The codes `failed-modifier`,
  `missing-locale` and `missing-options` reach them (section 14.2), and no code
  is added.
* Section 1 no longer says the format has no plural categories, and section
  11.1's worked example no longer rests on it. Section 11.4's example of a name
  a later version may define is now `duration`.

## 3.0.1

Nothing a message resolves to changes. `SPEC.md` states the current version of
the format and nothing else, and what it carried besides now stands beside it.

* Appendix A moves to `RULINGS.md`: each behavior of the pre-3.0 reference
  parser the format was specified against, and the ruling that resolved it. It
  specifies nothing — every ruling it records is already stated in the body as
  a requirement — so the eighteen citations the body made of it go with it.
  Each pointed at the reasoning behind a requirement the sentence beside it
  already states, and no requirement changes.
* Appendices C and D move to `MIGRATIONS.md`, the path between versions of the
  format: version 1 to version 2 and version 2 to version 3, each step saying
  what it changes, what it costs a message or a payload, and what to do about
  it. Every entry below that opens a version points at it.
* The two paragraphs of the header that said what versions 3 and 2 each
  changed are gone, this changelog being where a revision says what it
  changed. Section 12 no longer draws its contrast with version 1, and its
  example states what this version does rather than what an earlier one did;
  `CST.md` loses two sentences on version 1's tree and its encoding for the
  same reason.
* Appendix B is the only appendix left, so it loses its letter, and with it a
  paragraph about a line of the reference implementation that predates this
  document.

Neither new document is part of the specification, and neither is a page of
the format's site, so every page it renders describes the current version
alone.

## 3.0.0

**Version 3 of the format. It is not compatible with version 2.**

Section 4 reads a plain array as narrowly as it already read a plain object.
The reading of keyed data has been narrow since revision 1.0.0 and narrows by
the value's own type — a class, a struct or a record converts as a string
rather than as JSON — while nothing of the kind was ever written about an
array, so a value of any array type serialized, one of a type an application
derived and one built in another realm included. Both shapes are held to one
test now, and a sequence that is not of the host's own type converts as a
string. Section 9.2 names the pair and `CST.md` records that the tree is
unchanged. Nothing a message spells changes, so no message needs migrating;
[`MIGRATIONS.md`](./MIGRATIONS.md) is what it costs a payload.

Section 4.1 asks an implementation to offer a way to turn wrapper recognition
off for a resolution, and section 14.1's rule about untrusted data now names
it. The rule was already there — a caller that passes untrusted data must not
pass it where a wrapper is recognized — but the document never said there was
anywhere else to pass it, so a caller that had to obey had nothing to obey
with. Nothing a message resolves to changes: with recognition on, which is
where a caller that says nothing stands, a payload reads exactly as it did.

Two passages left over from version 1 now say what version 2 requires. Section
13's bound on the text a report identifies gave its reason as that text being
derived from the payload; under section 5 that text is the placeholder the
message spells, so the bound is restated over the text a report carries rather
than over where it came from, and section 14.3 no longer reads as though a
report only has to be bounded where it carries payload text. The requirement is
the one it always was. Ruling A.10 records that the question it deferred to
issue #3 — whether a later version should admit a placeholder that spans lines
— was answered no for this version, and why.

## 2.0.0

**Version 2 of the format. It is not compatible with version 1.**

Message text is syntax, and payload text is data. Version 1 resolved a message
by repeated passes of substitution over the whole current text, so whatever a
payload value contributed was read back as message source on the next pass: a
value could name a payload entry the message never named, add an option to a
construct the message wrote, or close that construct early. Version 2 resolves
a message in one walk and reads nothing it has emitted, and a placeholder nests
where the message spells it nesting rather than where a payload arranges one.

In short: stop composing messages through the payload, stop building a key, an
option key or a modifier name out of it, and stop escaping payload values —
those backslashes now render. [`MIGRATIONS.md`](./MIGRATIONS.md) spells the
whole of it out.

* Section 5 is rewritten. A message is resolved in **one walk**: section 6
  parses it once, and the walk emits the message's own text and what section 9
  resolves each placeholder to. The walk reaches the outermost placeholders
  first, and a placeholder written inside an option value is reached only where
  the enclosing placeholder selects the option holding it — so an option the
  modifier passes over is never rendered, nothing in it is resolved, no payload
  entry it names is read, no modifier it names is called, and no report it
  would have made is made.
* Section 6's `value` production admits a placeholder, and two notes are added.
  Note 10 says a placeholder derives inside an option value and nowhere else,
  so a `{{` in a key, an option key or a modifier name opens none; and that a
  `{{` in a value must open a **complete** placeholder or the construct around
  it does not derive at all. Nesting is not otherwise limited. Note 11 says a
  verdict is final — whether a placeholder derives at a position is a function
  of the message and that position alone — which licenses the record that keeps
  the scan linear in the length of the message.
* Section 7 gains **Payload text is not escaped text**. Escape sequences are
  removed once, when the message is parsed, from the message's own text and the
  names it writes, and from nothing else. A value, a props value, a payload
  `default`, a wrapper's `default` and a modifier's answer are data, and a
  backslash any of them carries is a backslash. A serialization therefore
  reaches the output parsable as the conversion made it, where version 1 read
  its backslashes as escape sequences; section 4 says so too, and names the
  one exception: a message is not a value the walk reads but the text the walk
  is over, so what section 5 converted it to is the message's own text and is
  parsed and unescaped like any other.
* Section 8 reads its rules over the **spelling**, before anything is resolved.
  A placeholder an option value holds is content wherever it stands, and the
  text it resolves to is never padding however it is spelled.
* Sections 9.2 to 9.4 and section 11 make an option's value and the inline
  default **lazy**: collecting an option does not read its value, and a value
  and the default reach a modifier unread. What a modifier answers with is
  data, and nothing parses or unescapes it.
* Section 12 is rewritten around nesting the message spells, and says which
  construct a semicolon belongs to.
* Section 13 states **four** limits: output, read, conversion and nesting. The
  **pass limit is gone**, and with it the `pass-limit` report code — one walk
  has no passes, and what the limit held back a payload can no longer do. A
  **read limit** bounds the value text a resolution reads whether or not any of
  it reaches the output. A **nesting limit** of at least eight levels bounds
  resolution and not derivation: a placeholder nested deeper is a message error
  that takes its fallback chain. No limit raises and none ends the walk.
* Section 14.1 adds two properties: **Data is not syntax**, and **Bounded
  work** — an implementation must derive a message in time bounded by a
  polynomial in the length of that message.
* Section 14.2 states **eight** report codes where it stated seven:
  `unknown-modifier`, `missing-options` and `nesting-limit` declare the origin
  `message`; `failed-modifier`, `unserializable-value` and `missing-locale`
  declare `payload`; `output-limit` and `read-limit` declare `limit`.
* Section 14.3 identifies a placeholder for every condition, limits included,
  fixes the order reports are emitted in as **walk order**, and bounds the
  count by the message: at most one report per placeholder per condition.
* `CST.md` revises with the document. An `option-value` node carries children,
  `placeholder` among them, and no longer carries `name`; the name kinds are
  `key`, `modifier` and `option-key`. Agreement and determinism cover every
  level of nesting, and the tree does not depend on a host's nesting limit.

## 1.1.0

Nothing a message resolves to changes. A companion document is added, and what
otherwise changes is what a document written against one language left an
implementation in another to guess.

* `CST.md` is added: a concrete syntax tree for a message, for a tool that
  shows a message rather than resolving it — a highlighter, an editor that
  completes a key, a linter, a formatter. It is a companion to `SPEC.md` and
  adds nothing to the format: sections 6, 7 and 8 already say where every
  character of a message belongs, and the tree only gives that answer a shape
  two implementations can hand to the same tool. It is not one of the
  conformance levels of section 2, and an implementation conforms without
  offering a tree. Section 1 points to it, section 2 of it points at the
  conformance set that holds an implementation to it, and it travels with
  revisions of this document rather than on a line of its own.
* Section 4 no longer defines a plain object in ECMAScript alone. The reading
  is stated as what that test is an instance of — a value of the type a host
  offers for arbitrary keyed data, carrying no meaning beyond the entries it
  holds — and the prototype test stays as what the reading is in ECMAScript. A
  host without prototypes had no rule to read, only one language's spelling of
  it, and two implementations could spell it back differently; section 4.1
  recognizes a wrapper by the same reading, so the guess reached that far too.
* Section 11.2 says that its property names are ECMAScript's vocabulary used to
  describe a request, which a host reads onto its own facility, and says what an
  implementation does with a property its facility cannot express: it formats
  with the properties the facility does express, the placeholder does not take
  the fallback chain over a property, and the implementation documents what it
  cannot express and states it to the conformance set. The section already let
  an implementation expose the request it makes; what it did not say was what to
  do where the request cannot be made in full.
* The rulings record no longer says that nothing has been released against
  this specification. Releases have been made against it since revision 1.0.0.
  What the passage states is unchanged — no ruling is a breaking change to a
  released package, and no migration note is owed to any user — because the
  body has carried every ruling since that first revision, so every release
  made against this document already has them.

## 1.0.1

The message's key is the message's **id**, and it names the message for
diagnostics only: reports carry it (section 14.3) and no step of resolution
reads it.

* The chain a message that does not exist took — the payload's own `default`
  entry, then the key echoed verbatim — is gone. A caller that supplies no
  message has supplied nothing to resolve, and the resolution is the empty
  string (section 4). What a host shows where its catalogue holds no message is
  the host's own, which section 1 already declined to specify along with the
  catalogue itself, and a host that shows the identifier keeps it out of
  resolution by construction.
* Ruling A.17 is revised rather than dropped. The divergence it records is the
  key being resolved over instead of echoed; the echo it ruled for is what this
  revision removes, and the entry now says what an implementation written
  against revision 1.0.0 does differently.
* What `curly-message-1` settles is stated more precisely in the header: the
  promise is about messages, and a caller that supplied none wrote nothing for
  the document to settle. Every message that exists resolves exactly as it did
  under revision 1.0.0 — the change is observable only where a caller supplies
  no message at all.
* Section 2 no longer says the conformance set is unpublished. It is released
  from this repository.

## 1.0.0

First stable revision. `SPEC.md` states version 1 of the Curly Message Format:
the grammar, the escaping and whitespace rules, the order a message resolves
in, the modifiers and what each one answers, the fallback chain, the error
behavior, the conformance levels an implementation claims, and the adapter the
conformance set drives an implementation through. The rulings record — now
[`RULINGS.md`](./RULINGS.md) — carries each divergence found while the document
was written against the pre-3.0 reference parser, and the ruling that resolved
it.
