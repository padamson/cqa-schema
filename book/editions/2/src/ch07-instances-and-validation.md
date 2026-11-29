# Instances and Validation

This chapter applies **Step 7** of *Ontology Development 101* (Noy &
McGuinness, 2001) to cqa.

```admonish quote title="Noy & McGuinness 2001 — §Step 7"
The last step is creating individual instances of classes in the
hierarchy. Defining an individual instance of a class requires (1)
choosing a class, (2) creating an individual instance of that class, and
(3) filling in the slot values.
```

Step 7 instantiates the schema and validates the result. One of the worked
example's questions could not be encoded without a schema change, and that
change is the substance of this chapter.

## The test case: wine

cqa's instance data is always a consumer's. A benchmark record carries IRIs
into the graph it evaluates, and cqa declares no such graph.
[Chapter 4](ch04-classes-and-hierarchy.md) left `DomainRecord` ungrounded for
that reason.

The test case is wine: the worked example that the
[ontology-authoring-template](https://github.com/padamson/ontology-authoring-template)
repository builds by the same method this book follows, and cqa's demand
driver since Step 1. That repository is the template this one was created
from, and wine was built there before cqa existed, for its own purposes. Its
benchmark is authored there too, beside the catalog its anchors resolve into,
and frozen here as [Appendix A](appendix-a-worked-example.md) at
[commit `20cac5f`](https://github.com/padamson/ontology-authoring-template/commit/20cac5fc7996f05be24ab84e96d463b655452216).

## What the encoding found

<!-- LISTING cqa-yaml-v6: diff from cqa-yaml-v5, context 16, caption "Step 7: what encoding demanded". Placeholder until the forward freeze. -->

Six of wine's seven questions are encoded here. Five went in without
touching the schema; CQ-wine 3 did not.

In [Chapter 1](ch01-domain-and-scope.md) we argued that a correct answer of
"nothing on record" still has to retrieve something (the records whose
missing connection is the answer), and [Chapter 5](ch05-slots.md) gave those
records a slot. Encoding the question showed the argument was right and
incomplete. The record named `cabernet-sauvignon` and `seafood-dish`, and
`answer_kind` said the answer was a closed-world negative, and between them
they still did not say *what* was missing. The claim that makes the ground
truth true (that no pairing recommendation joins those two) was nowhere in
the record. It was a hand-written Python check in wine's repository, with
wine's class names hard-coded into it, so it worked for wine and no other
graph.

A benchmark that cannot state its own claim cannot have it checked
generically. Every adopter with a negative question would write that check
again, in their own terms, against their own graph.

So the negative gained a way to say what it claims <!-- callout absence -->.
`unconnected_anchors` names the anchors no single record joins, and
`connecting_class` optionally narrows the claim to one kind of joining
record: "no `PairingRecommendation` joins these" instead of "no record of
any kind does."

`unconnected_anchors` specializes `expected_anchors`, the same relation
Chapter 6 gave `expected_citations`. A claim about a record retrieval was
never required to reach cannot be checked against what was retrieved, so the
absence must be drawn from the anchors. The subslot makes that structural.

Stating the absence is not enough on its own, because a benchmark can
declare a negative and then omit it, which is the state this section started
in. So a question whose `answer_kind` includes `closed_world_negative` must
carry `unconnected_anchors`, enforced by a rule <!-- callout rule -->. That is
the rung Chapter 6 named and had no use for at the time.

```admonish warning title="A slot that arrived at Step 7"
`unconnected_anchors` was added at Step 7. It should have been added
earlier.

The method says the worked example drives the schema from Step 1: a class or
slot exists because a competency question needs it. A slot that first appears
while the data is being written is a warning sign, because it can mean the
schema was shaped to fit the data instead of the questions.

Here the cause was narrower. Chapter 1 identified the negative case and chose
its anchors correctly. What nobody noticed, until a negative was actually
encoded, was that the record still never said which connection it claimed was
absent.
```

## Three more promises the enum was making

Writing that rule showed the same defect three more times, in the place it
was least visible: the `AnswerKindEnum` definitions.

Each permissible value describes what its kind of answer involves, and three
of those descriptions are requirements. `attribution` is "an answer that must
carry the source it rests on." `comparison` is "two or more records set
against each other on a shared slot." `synthesis` is "a pattern across
several records that no single record states." An attribution with no
citation, or a comparison anchoring one record, contradicts the definition of
the kind it claims to be, and until now nothing said so.

These are the same shape as the citation rule Chapter 6 chased and the
absence rule above: a requirement asserted in prose that a reader could
believe was enforced. Three rules now hold each kind to the promise its own
definition makes.

`lookup` is deliberately left alone. Its description, "a value read from a
single record," reads like a maximum of one anchor, but a lookup may have to
traverse records to reach the one it reads, and anchoring those is honest
retrieval rather than padding. The enum describes where the answer is found,
not how few records a correct retrieval touches.

## Verification happens in two places, and cannot happen in one

`panschema verify` reports that the benchmark conforms: every required slot
present, every `answer_kind` a permissible value, every id matching its
class's pattern from [Chapter 6](ch06-slot-usage-and-facets.md), every citation and
every stated absence drawn from the anchors, every answer kind holding to the
promise its own definition makes, every ordered answer stating values to
order, no question holding more anchors than the budget allows, and every
value carrying the type its slot declares.

One of those checks rests on a convention that can look like an omission.
Eleven of this schema's fifteen datatype slots declare no `range:` at all,
taking their type from `default_range` instead, so a reader might reasonably
wonder whether an untyped slot is an unchecked one. It is checked:
`question: 42` is rejected as "an integer, but the slot's range `string`
expects a string." The type is stated once and enforced everywhere it
applies.

What it cannot report is whether the anchors exist. Every one of them names
a record in a graph that is not here, and a cross-graph reference is
exempt from the dangling-reference check by design; without that exemption
every benchmark would be one long list of errors. Conformance and resolution
are different questions, and only the first can be answered in this
repository.

The second is answered where both graphs sit together. In wine's repository
the benchmark and the catalog are siblings in one manifest, so the same
toolchain resolves each anchor against the records wine actually mints,
checks each stated absence by looking for a record that joins the anchors it
claims are unjoined, compares the versions the benchmark declares with the
versions wine is at, and reads each expected value off the record it names.
A false claim fails there. The manifest
configuration is two lines naming the sibling, and the hand-written script
it replaced has been deleted.

The division follows from what a benchmark is: a set of claims about
someone else's graph, well-formed here and true only there.

Expected values depend on it most, because a false one conforms everywhere
else. `slot` and `value` are text, so LinkML's own validator and an editor
accept `slot: verdcit` and `value: purple` without comment. The per-file
check reports that the file conforms and notes the claims it left
unchecked, and only a check that loads the target graph reads them. Which
tool answers which question:

| Question | Command | Where it runs |
|---|---|---|
| Is the schema well-formed LinkML? | `linkml-lint schema/cqa.yaml` | this repository |
| Does a benchmark conform to cqa? | `panschema verify --schema <schema> --data <file>` | wherever the file is |
| Is the benchmark true of its graph: anchors resolve, absences hold, versions agree, values match? | `panschema verify --strict`, with `resolve_against` naming the target in `panschema.toml` | a repository holding both graphs |
| Is this one file true of that graph? | `panschema verify --entry <name> --data <file> --strict` | the same repository |

`panschema verify` checks instance data against a schema. It does not check
the schema against LinkML's metamodel, which is what `linkml-lint` is for.

This repository holds no graph of its own, so to test the value claims it
pins wine's worked example at `0.2.2` as a dependency, beside a benchmark of
four of wine's questions and the ordered question from Chapter 5, stating
ten values wine carries. It sets a floor of one half and a budget of four,
the least the check accepts, since two of its questions have four anchors.
A benchmark meant for grading would set more. Bare `verify` reports all ten
values holding and finds no question over the budget. Each benchmark meant
to fail (a contradicted verdict, a slot the record's class does not carry, a
slot the record leaves unset, a record outside the anchors, a wrong number,
an unreadable one, a value outside the enum) is checked on its own with
`--entry`, and each fails with the one finding it was written to produce,
matched by its kind (`value-claim/differs`, `value-claim/not-among`, and so
on).

## The litmus

Chapter 1 stated its cross-check plainly as a by-eye reading of wine's
prose, and promised this step would make the same claims testable. Run
against the frozen benchmark, every question that benchmark was written
for is answered by a slot carrying a value. It predates the slots for
CQ-cqa 7 to 9, so their rows are empty:

| | answered by | in the encoded benchmark |
|---|---|---|
| CQ-cqa 1 | `question`, `ground_truth` | all six carry both |
| CQ-cqa 2 | `expected_anchors` | all six carry them, one to six records each |
| CQ-cqa 3 | `unconnected_anchors`, `connecting_class` | `cq-03`, the one negative |
| CQ-cqa 4 | `expected_citations` | three of the six: `cq-04`, `cq-05`, `cq-07` |
| CQ-cqa 5 | `answer_kind` | all five kinds used |
| CQ-cqa 6 | `target_datasets` | one, `worked-example` |
| CQ-cqa 7 | `expected_values` | none; the benchmark predates the slot |
| CQ-cqa 8 | `ordered_by` | none; the benchmark predates the slot |
| CQ-cqa 9 | `retrieval_budget`, `citation_precision_floor` | none; the benchmark predates the slots |
| CQ-cqa 10 | benchmark `id`, question `id` | `wine-benchmark`, six questions |
| CQ-cqa 11 | `target_schema`, `target_schema_version`, and each target dataset's `dataset` and `version` | all present |

**All five answer kinds are exercised by six questions**, which is the
closest thing to evidence that the enum is neither too coarse nor padded.
`cq-07` carries two of them, which is why Chapter 5 made `answer_kind`
multivalued.

**CQ-cqa 3 is the row Chapter 1 could not have written.** It asked how a
benchmark says the correct answer is "the graph records no such thing," and
at the time the answer was the anchors plus a label. The answer now includes
the claim itself. A litmus that only confirmed the original design would not
have been worth running.

One question is absent from the benchmark rather than failing in it. CQ-wine
1 asks which characteristics to consider when choosing a wine, which wine's
schema answers before any instance exists. [Chapter
4](ch04-classes-and-hierarchy.md) ruled that questions a schema answers are
out of scope for a retrieval benchmark, and the encoding is where that
ruling either holds or shows itself to be an evasion. It holds: there is no
record to anchor, and inventing one would produce a question that scores a
retrieval that no correct answer performs.

## The target slots, checked against a real target

Chapter 5 gave `Benchmark` two slots for the schema it is asked against and a
list for the datasets. `target_schema` and `target_schema_version` name the
vocabulary the records conform to and the release of it, and each entry in
`target_datasets` names a body of records the anchors resolve in and the
state of it. Chapter 5 also recorded that a dataset carrying its own IRI
could be pointed at rather than named, and Chapter 6 could not settle that,
because no facet turns a name into a reference.

Encoding wine's benchmark answers that question for now, in the negative.
`WineCatalog` is a `tree_root` holding collections, and it carries no
identifier, so neither of wine's two graphs has an IRI a benchmark could
point at. Wine's benchmark names its one dataset, `worked-example`, and
states its version.

Chapter 5 accepted the cost of stating everything. When a benchmark ships
beside the schema it targets, `target_schema_version` and the dataset's
`version` repeat what the package already records. The return is that a
reader can tell what a benchmark targets without also knowing where the
file came from.

## What the schema is for

A benchmark holds IRIs, not the records they name. Load it alongside the
graph it evaluates and those references resolve, so the question, its
expected answer, and the records the answer rests on all sit in one graph,
addressable in the same vocabulary as the data being evaluated. While a set 
of competency questions in a design document cannot be run, this one can be.

## What running it changed

Everything above was written before anyone had used cqa. Adopting it for wine,
which meant wiring the checks in that repository against that graph, found
five places where the contract was underspecified, and the schema changed
before its first release.

<!-- LISTING cqa-yaml-v7: diff from cqa-yaml-v6, context 22, caption "What adoption demanded". Placeholder until the forward freeze. -->

**The absence claim moved onto the slot.** Wine's manifest had been telling
the toolchain which slot carried absence claims and which slot narrowed them.
That is a fact about what `unconnected_anchors` *means*, and it was living in
one consumer's configuration, where the next adopter would restate it and
could restate it more weakly. Omitting the narrowing slot silently widens the
check from "no `PairingRecommendation` joins these" to "no record of any
kind". The slot now says it itself.

**`required` moved from the slot to the class.** `expected_anchors` was
required, and `expected_citations` specializes it. Under LinkML, a
specialization inherits its parent's `required`, so the citation slot was
optional only by accident of how the toolchain resolved it, and a
closed-world negative cites nothing. Declaring the requirement on
`CompetencyQuestionAnswer` instead <!-- callout obliged --> removes the inherited
value rather than cancelling it, so a slot added to that family later is
optional by default.
It is also the truer statement: a competency question answer must name
anchors, which is a fact about the question, not about the slot wherever it
appears.

**`dataset` says where its value comes from.** Wine's benchmark names its
dataset `worked-example`. The slot already described what it was for,
which instance graph the anchors resolve in, but not what kind of name that is
or who assigns it. It now says: a dataset name as the target package publishes
it, from that package's publish manifest. That is a refinement to a
description, not a check. Whether the tooling resolves anchors against the
dataset a benchmark names, rather than against every dataset the target
publishes, is a separate question and still open.

<!-- LISTING cqa-yaml-v8: diff from cqa-yaml-v7, context 3, caption "Anchors expand against the target". Placeholder until the forward freeze. -->

**Anchors are written short.** Wine's benchmark spelled out the full IRI of
every record it named, and all twenty-eight share the namespace that
`target_schema` already declares. The three slots that hold anchors now say
that a bare value expands against it <!-- callout base -->, so `bordeaux-wine` in
a benchmark targeting wine's schema names the same record the full IRI did,
and an absolute IRI is still read as written. The base sits on the benchmark
and the anchors on the questions beneath it, so expansion takes the base from
the nearest containing record that carries one: a benchmark states its target
once. The convention assumes the target graph mints its records under its
schema's namespace, which holds for wine and need not hold for a graph
published elsewhere; a benchmark against such a graph writes its anchors in
full.

<!-- LISTING cqa-yaml-v9: diff from cqa-yaml-v8, context 3, caption "Version slots that are checked". Placeholder until the forward freeze. -->

**The version slots are checked.** Chapter 5 gave `Benchmark` two version
slots, and until now they recorded a fact nothing read. A benchmark written
against one release of its target read green when checked against any later
one, so nothing distinguished a benchmark checked against the release it was
written for from one checked against whatever was installed. Each version
slot now says which sibling's version it records <!-- callout pin -->:
`target_schema_version` is the version of the package `target_schema` names,
and a target dataset's `version` is the version of the one its `dataset`
names. Where both
graphs sit together, the declared version is compared with the version the
target resolved to, and a mismatch is reported per record, naming the slot,
both versions, and the sibling. Bumping wine to `0.3.0` while the benchmark
still says `0.2.0` ends the report with:

```console
$ panschema verify --strict
note: schema `cqa`: 0 of 2 version pin(s) agree with `wine`
Error: 2 version pin(s) disagree with the sibling they name; failing because --strict is set
```

## What the checks cannot see

The checks confirm the benchmark is well formed and that its claims still
hold against the graph. They do not confirm the answers are right.

Chapter 5 predicted how that fails: correct a vintage assessment's verdict,
and every anchor still resolves, every citation still resolves, verification
passes, and the ground truth is false. Reproducing it takes one edit. Clone
wine's repository at [commit `20cac5f`](https://github.com/padamson/ontology-authoring-template/commit/20cac5fc7996f05be24ab84e96d463b655452216)
beside a clone of this one, because its manifest reaches cqa's schema as a
sibling checkout, and change one line of `data/wine-instances.yaml`:

```diff
   - id: va-napa-zin-2018
     name: Napa Zinfandel 2018 assessment
     wine: napa-zinfandel-2018
-    verdict: good
+    verdict: average
```

`cq-07` cites that assessment, and its ground truth says the chart rates 2018
good. The chart now rates it average. Run the checks from wine's repository;
the report ends:

```console
$ panschema verify --strict
note: schema `cqa`: 28 of 28 cross-graph reference(s) into `wine` namespace(s) resolve
note: schema `cqa`: 1 of 1 stated absence claim(s) hold against `wine`
```

Exit code zero. Every anchor resolves, the absence claim holds, and the
benchmark states something the graph contradicts.

The version slots do not help here. A dataset's `version` records which
release of the data a benchmark was written against, and this correction did
not change the release; it changed a record inside one. A benchmark can be
conformant, resolve every anchor, and still be wrong about what the graph
says.

Unless the question states the value. The benchmark this repository checks
against wine has a `cq-07` that states both verdicts, and checked against a
copy of wine with the same one-line edit, the report ends:

```console
$ panschema verify --strict
warning: data/claims/holds.yaml: value claim `cq-07.expected_values[0]`: claims https://w3id.org/wine-linkml/va-napa-zin-2018 carries `good` at `verdict`, but in `wine` it carries `average`
note: schema `cqa`: 28 of 28 cross-graph reference(s) into `wine` namespace(s) resolve
note: schema `cqa`: 0 of 0 stated absence claim(s) hold against `wine`
note: schema `cqa`: 2 of 2 version pin(s) agree with `wine`
note: schema `cqa`: 9 of 10 value claim(s) hold against `wine`
Error: 1 value claim(s) do not hold; failing because --strict is set
```

Every anchor still resolves and both versions still agree, and the check
fails anyway. The finding names the entry by its place, `cq-07` and the
first of its values.

The check cannot tell which side is wrong. Here the graph changed and the
claim is right. In the fixture that claims `average` against the unedited
graph, the claim is wrong and the graph is right, and the finding is the
same with the two values swapped. The quickest way to make either pass is to
copy the graph's value into the claim, and then the check agrees with itself
and tests nothing. A failed claim is settled from the source the answer
rests on, never from the graph, for the same reason a ground truth is never
read off the graph it is checked against.

A question that states no value is still blind to the edit, and so is
wine's benchmark as frozen in Appendix A, which was written before cqa had
the slot.

Wine's catalog carrying no identifier also fixes where its records' IRIs
are minted. Wine's benchmark anchors twelve judgment-side records. Scoping
their classes to their container, with `key: true` as Chapter 5 scopes a
question to its benchmark, leaves the generated graph byte-identical,
because a scoped record mints beneath its container's IRI and the catalog
has none. Giving the catalog an identifier would let a benchmark point at
its dataset rather than name it, which Chapter 6 wanted, and it would move
those twelve anchors at the same time.

## One flag per class

The schema released as `0.1.0` was not one LinkML could load. In Chapter 5
we made the shared `id` slot an `identifier` and narrowed it to a `key` on
`CompetencyQuestionAnswer` through `slot_usage`, reading the class's flag as
replacing the slot's. LinkML's `slot_usage` refines a slot rather than
replacing it, so the question's `id` carried both flags, and a slot cannot be
both. LinkML 1.12 rejects the released schema at load, and every generator
built on its loader fails with it:

```console
$ git show v0.1.0:schema/cqa.yaml > cqa.yaml
$ gen-python cqa.yaml
ValueError:  slot: CompetencyQuestionAnswer_id - A slot cannot be both a key and identifier at the same time
```

For `0.1.1` we took the flag off the shared slot <!-- callout neither --> and
declared one on each class: `identifier` on `Benchmark` <!-- callout global -->
and `DomainRecord`, and `key` alone on `CompetencyQuestionAnswer`. The
version line in the diff moves from `0.1.0-dev`, because the listing before
it was frozen ahead of the `0.1.0` release.

<!-- LISTING cqa-yaml-v10: diff from cqa-yaml-v9, context 3, caption "One flag per class". Placeholder until the forward freeze. -->

No record IRI changes. Turtle generated from wine's benchmark when `0.1.0`
shipped and Turtle generated from it under `0.1.1` both name the benchmark
`cqa:wine-benchmark` and its six questions beneath it, and the benchmark
conforms to `0.1.1` unedited. Adopters change the pin and nothing else.

We also reworded `target_schema_version`. It described the version of the
target schema, and an adopter whose schema file declares `0.1.0-dev`
while its package publishes `0.1.0` wrote the file's version and got a pin
that failed. The pin is compared with the package's release identifier, as
a dataset's `version` already said of its own sibling, and the
description now says so.

## What is left

No system has been evaluated against this benchmark. Everything here checks
the benchmark itself: that it is well formed, that its anchors exist, that
what it claims is absent is absent. None of it scores an answer, which is what
a benchmark is for. That needs a retrieval system to run against, and cqa does
not have one yet.
