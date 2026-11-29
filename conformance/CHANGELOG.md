# Changelog

### 4.3.0 (Unreleased)

The set pins that a number is a double, which revision 3.1.3 of the
specification states (section 4, `RULINGS.md` B.8). Nothing the reference
implementation resolves changes; an implementation whose host reads integer
text as an integer fails some of the new cases, which ones depending on how
it compares and multiplies integers, until it converts that integer to a
double.

* Five cases of `comparisons.json` pin it for the numeric comparisons, over
  `9007199254740993` and `9007199254740992`, which are one double:
  `comparisons/lt-keys-of-one-double-tie` and
  `comparisons/gt-keys-of-one-double-tie` hold two such keys to a tie that
  source order breaks; `comparisons/lt-value-and-key-of-one-double` and
  `comparisons/gt-value-and-key-of-one-double` hold a value of the one to be
  neither less nor greater than a key of the other; and
  `comparisons/lt-fraction-among-keys-of-one-double` puts `9007199254740992.0`
  between the two, the shape whose keys have no one order where an integer
  and a double are compared as each is read.
* `plural/number-key-of-one-double` pins it for the number key of a plural
  selection (section 11.5), and `intl/number-is-a-double` for the number a
  formatting modifier is handed (section 11.2): `number` over
  `9007199254740993` asks for `9007199254740992`.
  `intl/currency-product-is-a-double` pins that `currency` multiplies
  doubles: `123456789` at a `ratio` of `100000007` asks for
  `12345679764197524`, where the integers multiply to `12345679764197523`.
* Each value past 2^53 is written as text and each expected input is a number
  a double holds, so no case depends on what a runner's JSON decoder makes of
  an integer no double holds.

## 4.2.0

The set gains constructions at the limits: a chain of inline defaults nested
far past the nesting limit, which an implementation resolves however deeply it
nests, and placeholders that meet the nesting limit beside the read limit, a
value that cannot be described or another message error, which pin the order
section 9 decides them in, a value whose refused serialization would have
written more than the read budget holds, and a value at the conversion limit,
which it converts. It also stops pinning what the specification leaves to the
host, pins what it settles and no case stated, and says what a runner on a
host other than ECMAScript does with it. An adapter states what its facility
cannot express by value and by condition as well as by property, and states
the bound it keeps on counted reads, against which the set now pins the reads
of an input a modifier kept. Nothing a message resolves to changes.

* `limits/nesting-chain-over-limit`, built from the adapter's declared nesting
  limit like the other limit cases, nests `{{v; default:` twenty thousand levels
  past it around the text `x`. Section 13 says no limit raises: each refused
  placeholder takes its chain, which ends at its inline default, so the message
  resolves to `x` with twenty thousand `nesting-limit` reports of origin
  `message`, one per refused level. The generator is `nesting-chain-over-limit`,
  added to the schema's enum and to the exported `Generator` type.
* `limits/conversion-at-limit` pins the conversion limit at its bound, as the
  other three limits already were: `{{v:ne; nomatch:ok; default:refused;}}`,
  with `v` a value whose serialization visits exactly the declared number of
  nodes, resolves to `ok` with no reports, where an abandoned conversion takes
  the chain to `refused`. The value holds one object several times, whose
  members hold the host's undefined, and further members that hold it too:
  section 13 counts a value reached twice twice, and a member the walk
  visits and then omits, so the serialization meets the limit while writing
  little text. An implementation that abandons a serialization earlier than it
  declares used to pass the whole set; one that counts a shared object once, or
  skips a member it omits, now fails it. The generator is
  `conversion-at-limit`, added to the schema's enum and to the exported
  `Generator` type.
* `limits/conversion-over-limit` is built the same way, to visit one node past
  the limit. It was built from the `nodes` tag, whose value writes hundreds of
  thousands of characters, so an implementation that bounds the text a
  serialization writes and not the nodes it visits passed it.
* The conversion limit an adapter declares is the most nodes a conversion may
  visit and still describe the value: an implementation that abandons a
  serialization on reaching its hundred-thousandth node, as section 13 allows,
  declares 99 999. `README.md` and the `Limits` type say so.
* A runner whose adapter states no stand-in for `undefined` leaves out both
  cases: with their members left out, each value is an object of empty objects
  far short of the limit, and pins none. `RUNNER.md` gives it as a fourth
  reason a case is left out. `limits/conversion-over-limit-continues` holds no
  undefined and is run either way.
* `defects.json` gains `conversion-limit-overstated` and
  `conversion-limit-understated`, adapters that declare a conversion limit one
  node higher, or one node lower, than the one they enforce. A correct runner
  fails the first on `limits/conversion-at-limit`, and the second on
  `limits/conversion-over-limit` and `limits/conversion-over-limit-continues`;
  the set had no case it could fail the first on before. An audit counts the
  first unreachable where the run holds no case at the limit, and the second
  where it holds none past it. Both are added to the exported `Defect` type and
  to `mutations`, and a runner in another language carries them as well.
* Five constructions and two cases pin where section 9 decides the limits and
  the message errors among a placeholder's steps: the read limit first, then
  the value looked up and converted, then the nesting limit, a modifier nobody
  registered and a selection with no options. No case put two of them at one
  placeholder, so an implementation that refused a placeholder nested too deep
  before reading its value, or decided another message error before the
  nesting limit, passed the set. `limits/nesting-over-limit-converts`
  expects such a placeholder over a value that cannot be described to report
  `unserializable-value` before `nesting-limit`;
  `limits/nesting-over-limit-reads` expects its value to spend the read
  budget, so the placeholder after it reports `read-limit`; and
  `limits/nesting-over-limit-read-spent` expects one reached with the budget
  spent to resolve to the empty string as `read-limit` rather than take its
  chain. `limits/nesting-over-limit-unknown-modifier` and
  `limits/nesting-over-limit-missing-options` expect such a placeholder that
  names a modifier nobody registered, or selects from no options, to report
  `nesting-limit` alone: a placeholder that meets one message error meets none
  after it. The generators are `nesting-over-limit-converts`,
  `nesting-over-limit-reads`, `nesting-over-limit-read-spent`,
  `nesting-over-limit-unknown-modifier` and
  `nesting-over-limit-missing-options`, added to the schema's enum and to the
  exported `Generator` type.
  `reports/value-reports-before-unknown-modifier` and
  `reports/value-reports-before-missing-options` expect `unserializable-value`
  before the message error at one placeholder (section 14.3).
* `limits/conversion-over-limit-continues` pins that a value no conversion can
  describe spends none of the read budget (section 13). `{{v; default:D}}{{w}}`
  holds a `v` one node past the conversion limit whose text, written out,
  would run past the read limit, and expects `Dtail` with one
  `unserializable-value` report: an implementation that charged the refused
  serialization's text to the budget left none for `w`, and no case told the
  two apart. The generator is `conversion-over-limit-continues`, added to the
  schema's enum and to the exported `Generator` type.
* `resolution/wrapper-near-miss-is-value` wrote its object's members as
  `value`, then `unit`, and expected them serialized in that order, which is
  ECMAScript's insertion order: a host that writes a mapping's members sorted
  failed it for a serialization section 4 leaves to the host. The case now
  writes `{"unit":"kg","value":1}`, on which insertion and code-point order
  agree, and still pins that an object owning a key beside the wrapper keys
  serializes whole. *Writing a fixture* in the README gains the rule.
* `comparisons/infinity-compares` leaves the set. It wrote an infinity as the
  text `Infinity`, which is ECMAScript's literal: whether a text converts to an
  infinity is the host's numeric conversion (section 11.2), and a host that
  reads no such literal takes the chain over it. That a numeric comparison
  still compares an infinity stays the specification's rule; no case states it
  in one host's spelling.
* `intl/date-parsed-text` leaves the set. It handed `date` the text
  `2024-03-05T10:00:00.000Z` and expected the instant it names, but which text
  `date` reads is the host's date parsing (section 11.2), and a host whose
  parsing reads another set of forms takes the chain over it, as the
  specification allows. *Writing a fixture* in the README already left that
  parsing out of the set; this was the one case that reached it.
* `comparisons/nan-key-is-not-numeric` pins that a key whose conversion
  yields NaN is not numeric (section 11.1): `{{v:lt; 10:A; NaN:N; 5:B;
  default:D}}` over `"3"` renders `B`. A host whose conversion reads `NaN`
  as a number could order such a key among the numeric ones, where every
  comparison with it is false and the sort leaves `10` ahead of `5`, and no
  case wrote such a key.
* Three cases pin that the whitespace around a number is section 6's class
  and nothing else (section 11.2). The cases that padded a number padded it
  with ASCII spaces, which every host that skips whitespace skips, and no case
  padded an option key, so a host whose own whitespace parts from the class,
  or whose conversion of a key rejects surrounding whitespace, passed the set.
  `comparisons/ufeff-around-a-number` pads a value with `U+FEFF`, which is in
  the class but not in every host's own whitespace, Python's `float`'s among
  them: `{{v:gt; 5:X; default:D}}` over `"<U+FEFF>12"` renders `X`.
  `comparisons/nel-around-a-number-is-part-of-it` begins a value with
  `U+0085`, which a host's own whitespace may hold, Python's `float`'s again,
  but the class does not: `{{v:gt; 1:X; default:D}}` over `"<U+0085>5"`
  renders `D`. `comparisons/whitespace-around-an-option-key` escapes `U+FEFF`
  into an option key, where it stays (section 8), and the comparison removes
  it before converting the key, as around the value: `{{v:lt; \<U+FEFF>5:A;
  default:D}}` over `"3"` renders `A`.
* Seven cases pin that section 11.1's lower-case mapping is Unicode's full one.
  No case used a code point at which it parts from the simple one, so an
  implementation applying the simple mapping passed the set.
  `comparisons/eq-full-mapping-final-sigma` and its near miss key `ΟΔΟΣ` over
  `οδος`, which selects, and over `οδοσ`, which does not.
  `comparisons/eq-full-mapping-final-sigma-after-mark` keys `ΟΔΟ`, a combining
  acute and `Σ` over their lower case ending in `ς`, since the final-sigma
  context skips a case-ignorable character;
  `comparisons/eq-full-mapping-final-sigma-before-space` keys `ΟΣ ΚΑΙ` over
  `ος και`, since a sigma that ends a word is final though another word
  follows.
  `comparisons/eq-full-mapping-dotted-capital-i` and its near miss key
  `U+0130` over `i` followed by `U+0307`, which selects, and over a lone `i`,
  which does not. `comparisons/eq-lone-capital-sigma-is-not-final` keys `σ`
  over a lone `Σ`, which selects, as the section's own example says.
* The runner compares a request's numbers with the sign of zero. It compared
  them as JSON writes them, where `-0` and `0` are one, so an implementation
  that dropped the sign section 11.2 applies to a count of zero, making a
  request that reads `in 0 seconds` where the delta was in the past, passed
  on its request.
  `intl/ago-negative-under-half-second` pins the sign: a delta of -499 under
  `numeric: 'always'` asks for `[-0.0, "second"]`, written so that a decoder
  reading `-0` as an integer keeps the sign. RUNNER.md says so.
* Three cases pin that `date` hands `hourCycle` and `hour12` to its request
  (section 11.2). No case named either, so an implementation that dropped
  them, or read them onto its facility so that the day period stayed the
  locale's own, passed the set. `intl/date-hour-cycle-in-a-style` asks `en`
  for `timeStyle: 'short'` with `hourCycle: 'h23'`, a twenty-four-hour time
  where the locale writes a twelve-hour one; `intl/date-hour12-in-components`
  asks `en` for `hour` and `minute` with `hour12: false`; and
  `intl/date-hour-cycle-in-components` asks `en-GB`, whose own cycle has no
  day period, for them with `hourCycle: 'h12'`. Each states its request, so an
  adapter whose facility cannot express either property states it under
  `unexpressible` and has the case left out.
* The defect `tree-unit-changed` declares a unit other than the adapter's own.
  It declared code points whatever the adapter counted in, which alters
  nothing for an adapter counting code points, so on such a host the audit
  never measured how its runner reads a misdeclared unit and called the
  defect unreachable. A code-point adapter is now misdeclared as UTF-16, and
  every other one as code points, as before; `defects.json` describes it so,
  and RUNNER.md says a defect is realized as it reads for the adapter in
  hand. The audit's example in the README and RUNNER.md lists the defects
  `missed`, where it listed every one not `caught`, the unreachable among
  them.
* RUNNER.md states what a runner on a typed host does: the adapter states its
  stand-in for the `undefined` tag, and where it states none the runner leaves
  out what holds the tag, which reads alike everywhere but in a wrapper owning
  that member alone; a case may be decoded into a neutral value the adapter
  maps; an implementation whose ids are text hands an id of another shape on
  as none, which no expectation observes; an `unexpressible` or a `cst` its
  adapter cannot leave out and states empty is no claim, while an empty list
  of reports or of requests is measured as it stands; a runner may rely on a
  release's files holding to the schema and repeating no key in an object,
  and checks files from anywhere else for both, by hand where it has no
  schema validator, which the JavaScript runner's `load` and `--fixtures`
  leave to the caller; and one that reads the release's archive checks it
  against its digest. The set's tests now fail where an object of a JSON file
  the package ships, a fixture file, `index.json`, `defects.json` or a schema,
  repeats a key, which `JSON.parse` hid by keeping the last member.
* RUNNER.md says how a runner reads a case's text on a host whose facility
  does not take ECMA-402's requests: through a performer of its own, which maps
  the request onto the host's facility, imports nothing of the
  implementation's formatting path, maps every request of the cases the run
  holds and ends the run at one it does not, and is documented with the
  library and the version it formats through. A recording of another host's
  answers kept in the port is one; the set ships none.
* The README's catalogue spells two behaviours for every host. `props` writes
  each value as ECMAScript's `JSON.stringify` writes it, so a whole number
  reads `1` and not `1.0` whatever type an implementation hands it on as, and
  `nothing` answers what the implementation reads as an answer that is nothing
  at all.
* *Writing a fixture* in the README says how deep a case nests a value it
  expects serialized: at most four levels, as `conversion/nested-json` does.
  A case that expects a serialization refused expects the same outcome
  whatever depth refuses it. Section 13 sets no minimum for the depth at which
  a serialization is refused, so only an implementation that documents a
  shallower depth fails a case for its depth.
* An adapter's `unexpressible` names a value of a property, or a property in
  the requests whose other properties hold given values, as well as a whole
  property (section 11.2). An entry is a property name, as before, or an
  object naming the `property` with the `values` it cannot express, the
  condition `when` it cannot express it in, or both; a value is compared as a
  request's are. A property was coarser than the gaps hosts have: a facility
  that writes an amount with its currency's own digits cannot express the digit
  properties in the currency style alone, and naming them left out the 25
  decimal requests of the set, which the facility formats as asked, and could
  not say that the gap is the currency style's, where no request of the set
  yet reads them. A case left out for an entry says which value or which
  condition it met. An entry that names no property, lists no value, states an
  empty condition or holds another key is refused with the run; RUNNER.md says
  so, and that a runner on a typed host, whose adapter cannot leave `values`
  or `when` out, reads either stated empty as no narrowing. The exported
  `Unexpressible` type is the entry, and the defect
  `unexpressible-conditional-declared` declares a value of a property in
  requests meeting a condition the set states, which a runner leaves out. The
  set's tests now fail where the shipped set states no request that either
  defect of what an adapter cannot express covers, which would leave a
  correct runner reading as one that missed it.
* The defects of what an adapter cannot express add their entry to the
  adapter's own `unexpressible` rather than replace it. `unexpressible-declared`
  replaced it, which ran the cases the adapter documented a gap in: an audit of
  an adapter that declares it cannot express `currencyDisplay`, and formats
  without it, failed the case that reads it and called the defect missed. Each
  defect is now unreachable where the adapter's own declaration already leaves
  out every case of the run whose request the defect's entry covers, read off
  the set and the levels the audit runs; RUNNER.md says so.
* The release carries `conformance-<version>.zip.sha256` beside the archive:
  its digest as `sha256sum` writes it, so a fetch checks the archive with
  `sha256sum -c` rather than copying the digest out of the release notes,
  which still state it. The README and RUNNER.md name the file, and the
  release it starts at: no earlier release carries one.
* A fourth tag, `{ "$curly": "refusing", "members": [names] }`, stands for an
  object whose named entries raise where they are read, which JSON cannot
  write. The JavaScript runner builds a plain object of getters that throw,
  and refuses a tag whose `members` is not a list of names. Five cases of the
  Extensions level use it, through the `echo` and `props` behaviours: props
  that refuse to be read under three properties, or in two layers, report
  `unserializable-value` once for the placeholder, and two placeholders over
  them report once each (section 14.3); a layer the host refuses names
  nothing, and a property it refuses leaves the layer beneath it what it
  named (section 11.2). A case of the Intl level uses it too: `plural`'s
  props and the digits it reads under `number` refusing in both report once
  (section 14.3). A runner in another language builds the tag, or
  leaves the cases out under a fifth reason RUNNER.md now gives, where its
  host has no value whose entries raise; a runner that does neither meets a
  tag it does not know.
* The set pins the reads section 13 counts: a read of an input a modifier kept
  past its call. No case kept one, so an implementation that let such a read
  run with no bound, recorded a refused one as produced, or counted the
  walk's own reads toward the bound passed the set. An adapter MAY state
  `reentry`, the most counted reads that may be producing their text at once
  on one thread of execution during one resolution asked for where none was
  in progress, that resolution not counted: an implementation whose
  documented bound counts it states one less. 0 is a bound; a value that is
  not a whole number of 0 or more is refused with the run. An adapter MAY
  state `keeps` as `false`, where no modifier can keep an input past its call.
  Both are optional members of the exported `Adapter` type, so an adapter that
  states neither is measured as before, less the cases below. RUNNER.md says
  how a runner on a typed host tells either left unset from 0 or `false`.
* Eight behaviours over one list of what was kept: `keep` and `keep-default`,
  which keep an input, `keep-nest`, which keeps one and then does what `nest`
  does over a `taking`, `keep-nest-ne`, which does the same over a `taking`
  in the option the format's own `ne` selects, `take`, which claims the input kept last before it
  reads it, `first`, `taking`, whose answer makes `take`'s read as it is
  converted, and `nest`, which asks, on the thread of execution its call runs
  on and while its call is in progress, for a resolution by the implementation whose `take`
  makes it. `take` and `first` answer the text they read, or `empty` where it
  is the empty string, so what a case of them expects does not grow with the
  bound it is built from, and a modifier that went on with a refused read
  shows. They share their state for one resolution and the one a `nest` asks
  for, so the JavaScript runner builds them per resolution with the exported
  `keeping(adapter)`, typed `Keeping`, whose `nest` asks the adapter the case
  runs against, and leaves them out of `behaviours`; the README's catalogue
  says a runner and an adapter hold no modifier across resolutions but for the
  one a `nest` asks for. An adapter's `resolve` must now be re-entrant: the
  README's adapter section and RUNNER.md say so, and how an adapter that builds the
  behaviours from their names builds `nest`, and RUNNER.md how a port builds
  `taking`. A case registers them under a field of their own, `keeping`, which the schema and the exported `ConcreteCase` type
  gain; `modifiers` names the behaviours of `behaviours` alone, as before.
* `limits-extensions.json`, of the Extensions level, holds twelve cases.
  `limits-extensions/kept-default-read-again` reads a kept default, whose
  inline default names a modifier nobody registered, twice after the modifier
  that kept it returned: its own read produced it, each later read answers the
  text recorded, and nothing reports twice. `limits-extensions/kept-default-read-while-produced` has a kept
  default read the input that holds it while its production is in progress,
  which is refused at once.
  `limits-extensions/kept-default-read-by-a-conversion` and
  `limits-extensions/kept-default-read-in-a-nested-resolution` have that read
  made by the conversion of a modifier's answer, and in a resolution a
  modifier asks for on the same thread of execution; it is refused at once
  there as well, and fails nothing. Seven more are generated from `reentry`:
  `reentry-at-limit`, `reentry-over-limit`, `reentry-refused-not-recorded`,
  `reentry-own-reads-free`, `reentry-over-limit-by-a-conversion`, whose read
  past the bound a conversion makes,
  `reentry-own-read-in-a-nested-resolution`, where a modifier keeps its
  default and asks, a place short of the bound, for a resolution in which a
  conversion reads it: the modifier stays current there, so the read counts
  toward no bound, and `reentry-over-limit-beneath-a-defined-modifier`, where
  the resolution asked for has the format's own `ne` produce the option that
  holds the conversion: a modifier the format defines is current as one a host
  defines is, so the read is no modifier's own: it is refused where the
  resolution took the last place, and otherwise takes it and produces the
  same modifier again, whose read is refused. The two
  take their places by resolutions one inside another where the adapter
  states `resolutions` as `true`, which runs them whatever it states of
  `keeps`, and by kept reads otherwise, where they hold whether or not the
  bound counts a resolution; RUNNER.md says how a runner builds
  both, and what a port checks of the second in its own tests. They are added to the schema's enum and to the
  exported `Generator` type, which README.md gives with the others. A runner
  leaves the seven out where the adapter states no `reentry`,
  `reentry-own-reads-free`, `reentry-own-read-in-a-nested-resolution` and
  `reentry-over-limit-beneath-a-defined-modifier` also
  at 0, and at 0 the written case that registers `nest` as well, and every case that reads a kept input after its modifier returned
  where the adapter states `keeps` as `false`; RUNNER.md gives both as the
  seventh and eighth reasons a case is left out, and states what the set
  assumes of a bound across the process, which no adapter statement covers. The set's tests hold every written case
  that reads a kept input after its modifier returned to registering `keep` or
  `first`, which is how a runner tells it.
* `limits-extensions/reentry-resolutions-over-limit` pins that a resolution
  asked for inside another is counted, where an adapter states `resolutions` as
  `true`: `[{{x:renest; default:F}}]`, whose modifier asks for a resolution of
  the same message, resolves to `reentry + 1` brackets around `F`, the
  resolution asked for past the bound being refused. It is left out where the
  adapter states no `reentry`, does not state `resolutions` as `true`, or states
  an output limit that does not hold those brackets. The generator is
  `reentry-resolutions-over-limit`, added to the schema's enum and to the
  exported `Generator` type, and the adapter's optional `resolutions` to the
  exported `Adapter`; a `resolutions` that is not true or false refuses the run.
  `defects.json` gains `resolutions-overstated`, an adapter that states it over
  an implementation whose bound counts reads alone, which a correct runner fails
  on that case and on `reentry-over-limit-beneath-a-defined-modifier`, and
  `claims-non-boolean-resolutions`, which it refuses.
* `defects.json` gains `reentry-limit-overstated` and
  `reentry-limit-understated`, adapters that state a bound on counted reads one
  higher, or one lower, than the one they keep, and `claims-negative-reentry`,
  one that states a bound below 0. A correct runner fails the first on the
  five constructions of kept reads that stand at the bound or past it, the second on `reentry-over-limit`,
  `reentry-refused-not-recorded`, `reentry-over-limit-by-a-conversion` and
  `reentry-over-limit-beneath-a-defined-modifier`, and
  refuses the third; the two built around a resolution a modifier asks for
  show no bound stated higher built from kept reads, and built from resolutions, where the adapter
  states `resolutions` as `true`, the last shows either by its output, and
  `reentry-own-read-in-a-nested-resolution` only the first, at a stated bound
  of 1 and through the reports the adapter observes. An audit counts the
  first two unreachable where the adapter states no `reentry`, or states
  `keeps` as `false` without stating `resolutions` as `true`, or the run holds none of the cases that would fail
  them, and the second at a bound of 0 as well. All three are added to
  the exported `Defect` type and to `mutations`, and a runner in another
  language carries them as well.

## 4.1.0

The set gains the plural selections of revision 3.1.0 of the specification,
`plural` and `ordinal`, and the one kind of request they make: a request whose
result is a category rather than text.

* `fixtures/plural.json` pins section 11.5 at the Intl level: the cardinal
  categories of Russian, Polish, Arabic, Czech, Latvian, French and English;
  the ordinal ones of English, Swedish, Italian, Welsh and Czech; a number
  winning over a category wherever it is written; keys that are neither; the
  fallback chain where nothing is selected; the locale tested first; the digits
  `plural` reads from `number`, from every layer, beneath its own; the rule type
  pinned; a fraction refused by `ordinal`; and a selection declaring no option
  as a message error.
* A case at the Intl level may state a `PluralRules` request. Its result on the
  running host is a category, and the case names the output each of the six
  categories selects under `categories`, so the choice of option is pinned and
  the category stays the host's. An adapter that exposes its requests exposes a
  selection request with the `category` its host answered, and the output is
  held to the one the case names for it.
* `extensions.json` pins a host's own `plural`: it replaces the format's, is
  handed the props under its own name alone, and is no message error declaring
  no option.
* Four cases of `grammar.json` and `reports.json` named `plural` as a modifier
  nobody registered. The name is now defined, so they name `duration`.

## 4.0.1

Nothing a case states changes: every input, every expected output and every
report is the one 4.0.0 shipped. What changes is where twenty-five of them
point, the heading they pointed at having left the specification.

* Twenty-five cases of `grammar.json` and `whitespace.json` pinned a ruling —
  `section: "A.10"` and the like — as the section they test. A case's section
  is a heading of the specification, and the specification now keeps its
  rulings in a document of its own, so the pins go. Both files already pin a
  section — 6 and 8 — and neither has a subsection to name more precisely, so
  each of the twenty-five reports its file's instead. They were the only pins
  in the set that named a ruling rather than a rule; the other 551 name a
  section of `SPEC.md` or of `CST.md` and are untouched.
* Twelve descriptions in `fallback-intl.json`, `intl.json` and
  `resolution.json` name the rulings they cite as rulings rather than as
  appendix entries.

## 4.0.0

The set targets `curly-message-3`. A runner that reads only `curly-message-2`
refuses it rather than skipping it, which is why this is a major release even
though no case changed.

* Every fixture file, the manifest and the defect catalogue declare
  `curly-message-3`, and both schemas hold them to it.
* **No case changed.** What version 3 revises is which values serialize as
  JSON (specification, section 4): a value of a sequence type an application
  derived, or one built in another realm, converts as a string where it used to
  serialize. A case's inputs are JSON and its expectations are text, so neither
  value can be written down, and neither conversion has a text a case could
  state without pinning one host's string conversion on every other. The narrow
  reading of a plain object, which the document has carried since revision
  1.0.0, is absent from the set for the same reason. An implementation that
  passed the set against version 2 passes it against version 3, and the set
  does not measure what version 3 changed.
* What the set still pins is the half that did not move: a value of the host's
  own sequence type serializes, its serialization is what reaches the output,
  and it is that text an option comparison sees.

## 3.0.0

The set targets `curly-message-2`. Version 2 resolves a message in one walk
over its own text, so every case that turned on a payload value being read as
syntax states the opposite now, and the limits are four rather than three.
An implementation that passes version 1 of the set does not pass this one.

* Every file targets `curly-message-2`, and a runner that reads only
  `curly-message-1` refuses the set rather than skipping it.
* An adapter declares four limits — `output`, `read`, `conversion` and
  `nesting` — in place of `passes`, `output` and `conversion`, and the
  generated constructions are eight rather than six: each limit is built at
  its bound and one past it. Each construction spends one budget alone, so a
  case built at one limit cannot be failed by another.
* The report codes `output-limit` and `pass-limit` become `output-limit`,
  `read-limit` and `nesting-limit`. A nesting limit is a defect of the
  message, so its report declares the `message` origin; the other two declare
  `limit`.
* `output-over-limit-stops` is gone, and with it the one check the comparison
  could not make: a result the output has no room for is now the empty string
  and what follows it still resolves, which is observable in the output.
  A case is left out for three reasons rather than four.
* `fixtures/nesting.json` and `fixtures/escaping.json` are rewritten around
  the rule that a value is data: a placeholder a payload value spells is text
  the output carries, and nothing unescapes a value. `fixtures/grammar.json`
  pins where a placeholder derives — inside an option value and nowhere else
  — and that a refused construct resumes the scan at the very next code point.
* `fixtures/reports.json` pins the walk order of section 14.3: where neither
  of two reporting placeholders holds the other, the one the message writes
  first reports first, and where one holds the other, the inner reports while
  the outer's value is being read.
* `fixtures/cst.json` states no `name` on an `option-value`: a value answers
  to nobody, so it carries the subtree the message spells and no string to
  compare. The runner compares a name on `key`, `modifier` and `option-key`.

## 1.1.0

Two things a set written in one language could not give an implementation in
another: the request a locale-dependent case pins, and a way to tell whether the
runner reading the set is reading it right. The set also reaches a second
document, `CST.md`, which until now had nothing holding an implementation to it.

* `fixtures/cst.json` pins the concrete syntax tree of `CST.md`: the nodes an
  implementation that offers a tree describes a message with. A file declares
  `kind: "tree"` and no level, because that document is not one of the
  conformance levels of section 2; its cases run wherever the adapter offers a
  `cst` and are left out, with that reason, wherever it does not. A case states
  the text a node spans rather than a number, so an implementation is measured
  in the unit it declares rather than in the one the set was written in — which
  is what makes that declaration observable at all.
* An adapter MAY offer `cst`: the unit its spans are counted in and the call
  that produces a tree. A unit outside the three `CST.md` names is an error
  rather than a skip, the way an unknown level is.
* The catalogue gains a fifth family, the defects of the tree: a node dropped,
  a node retyped, a span moved, a name left as the message spells it, an escape
  read the other way, and the unit misdeclared or unnamed. A defect now names
  the `document` its section is a heading of, where that is not `SPEC.md`.

* An adapter MAY answer with `formats`, the formatting requests the resolution
  made — what section 11.2 has always permitted an implementation to expose and
  the contract had no field for. A case that states a request compares that
  request where the adapter supplies one, so a host whose CLDR data differs from
  the runner's is measured on what the specification pins rather than on text
  only the two hosts' data could agree on.
* An adapter MAY declare `unexpressible`, the formatting properties its host's
  facility cannot express, under the request that reads them. Every case whose
  request reads one is skipped rather than failed.
* `RUNNER.md` states what a runner is held to, so a second one can be written
  against the contract rather than against a reading of this package's source:
  what it decodes, what it plans, the order it compares in, what it leaves out
  and why, and what it does not get to decide.
* `defects.json` is the catalogue a runner is audited with: ways an adapter can
  be wrong, each with what a correct runner answers where it is present. A
  runner that compares nothing passes every implementation and reports the same
  summary either way, and until now nothing said so. `schema/defect.schema.json`
  describes the file; `defects()` reads it, `mutations` carries it, and `audit`
  runs it against an adapter that passes the set and answers, defect by defect,
  whether this runner caught it, missed it, or was never given anything to
  catch.
* The release archive carries the catalogue, both schemas and both documents
  beside the fixtures, so a language npm does not reach gets the whole contract
  rather than the data alone.
* A fixture file targeting a format this set does not read is refused rather
  than run, which is what `RUNNER.md` says a runner does. `--fixtures` may point
  at a set of another version, and a run over one this set could not read was
  reported as a run that passed.

## 1.0.1

Targets revision 1.0.1 of the specification, where the message's key became the
message's **id** and stopped reaching the output.

* A case names the message's id under `messageId` rather than `key`, spelled out
  because a case's own `id` names the case, and an expected report names it
  under `id`. An adapter is handed `id` in place of `key`.
* The cases for the chain a missing message took are gone, and section 4's
  cases say what replaces it: a message the caller did not supply resolves to
  the empty string, whatever the payload's `default` holds, and nothing is read
  or reported on its account. An id carrying a placeholder is neither echoed nor
  resolved over, because no step of resolution reads it.
* The release carries the set as `conformance-<version>.zip` — the fixtures,
  the manifest and the schema — so an implementation in a language npm does not
  reach has the same files the runner reads.

## 1.0.0

First stable release. The set targets `curly-message-1` — version 1 of the
Curly Message Format, which the specification states is stable — so what a
fixture expects is settled with it.

* The key of an expected report is text. A tagged value is read on a case's
  inputs and never in its expectations, so one written in an expectation would
  have been compared as the object it is spelled as; the schema now rules it
  out, and a case whose key is not text leaves the key unobserved.
* A case for what a host-defined modifier receives as its locale where the
  caller supplied an empty one, which section 11.3 now states.

## 1.0.0-next.2

* The version bump regenerates the manifest, so `index.json` cannot fall
  behind `package.json` the way the shipped `1.0.0-next.1` does.

## 1.0.0-next.1

Initial version line for `@curly-message/conformance`.

* The fixture set: implementation-independent cases, each the inputs one
  resolution takes and the output and reports it must produce, grouped by the
  section of the specification they pin and marked with the conformance level
  that requires them.
* A JSON Schema for the fixture files and a manifest listing them, so a runner
  in any language validates the set before it reads it.
* A JavaScript runner that drives an implementation through the adapter of
  section 14.3, computes the locale-dependent expectations on the host it runs
  on, derives the cases that sit at the limits the adapter declares, and reports
  what passed, failed and was skipped; usable from a test suite or from the
  `curly-message-conformance` command.
