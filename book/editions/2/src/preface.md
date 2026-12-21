# Preface to the Second Edition

The second edition covers `cqa` from `v0.2.0`, which is not yet released.
The first edition covers `v0.1.0` and `v0.1.1`.

This edition starts a new log because `v0.2.0` reverses three decisions that
Chapters 4 through 7 of the first edition built on. Leaving those chapters
as they stood and appending a migration section would walk a new reader
through a model the schema no longer has.

## What changed from the first edition

**A benchmark names a list of target datasets.** The first edition gave
`Benchmark` two scalar slots, `target_dataset` and `target_dataset_version`,
assuming one dataset per benchmark. In `0.2.0` those are replaced by
`target_datasets`, a list of inlined `TargetDataset` records, each carrying
`dataset` and `version` (`slot_uri: pav:version`). A single schema can
publish more than one dataset, and one question's anchors can span them.
This is a breaking change for any `0.1` benchmark.

**A benchmark's `id` is an absolute IRI in its author's namespace.** In the
first edition `Benchmark.id` took a bare kebab-case name such as
`wine-benchmark`, which minted `https://w3id.org/cqa/wine-benchmark` under
cqa's own namespace — putting every consumer's benchmark beside cqa's terms,
and letting a benchmark named `question` collide with the slot `question`.
In `0.2.0`, `Benchmark.id` takes `range: uri` and an `http`/`https` pattern
with a host and no empty path segment, trailing slash, query, or fragment.
Questions still mint beneath their benchmark after a slash. This is a
breaking change for any `0.1` benchmark.

**`closed-world-negative` is now `closed_world_negative`.** Underscores
replace hyphens in the `AnswerKindEnum` permissible value so the schema
passes LinkML's `standard_naming` lint cleanly. This is a breaking change
for any `0.1` record that uses that answer kind.

**Expected values, ordering, and retrieval bounds.** Adoption showed that
prose ground truths alone cannot catch a changed value in the target graph
when every anchor still resolves. `0.2.0` adds three optional constructs:

- `expected_values` on `CompetencyQuestionAnswer`, holding `ExpectedValue`
  records (`record`, `slot`, and `value`) annotated with `asserts_value` so
  a checker confirms each claimed value against the target graph and checks
  that its record is among `expected_anchors`.
- `ordered_by` on `CompetencyQuestionAnswer`, naming the target slot whose
  expected values order a correct answer ascending (with equal values tied
  in any order), backed by a rule requiring at least two `expected_values`.
- `retrieval_budget` (an integer of at least `1`, annotated with
  `bounds_count_of` over `expected_anchors`) and `citation_precision_floor`
  (a float from `0` to `1`) on `Benchmark`.

**Competency questions renumbered in Chapter 1.** Chapter 1 now derives
three new competency questions for cqa itself: `CQ-cqa 7` (values the graph
confirms), `CQ-cqa 8` (order over answers, driven by wine's `CQ-wine 8` on
`rank`), and `CQ-cqa 9` (retrieval bound). The first edition's `CQ-cqa 7`
(benchmark identity) and `CQ-cqa 8` (target schema and dataset) are now
`CQ-cqa 10` and `CQ-cqa 11`.
