---
name: wave-planning-review
description: Use when reviewing the wave arrangement for a set of planned cells. Diagnose possible avoidable serialization.
---

# Wave Planning Review

Review the complete future arrangement for the known set of planned cells. Investigate a suspicious count or serialization pattern when it appears. Required dependencies or concurrency conflicts can justify the arrangement.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| レビュー | Cell wave の配置をレビューする |

## Check concurrent streams

For all concurrent implementation streams, including those sharing a wave sequence, verify that each can complete independently and that the schedule accounts for concrete conflicts across streams.
Report any direct or transitive dependency between concurrent streams to planning.

## Check the wave-count warning threshold

When implementation streams have separate wave sequences, assess serialization and calculate the warning threshold separately for each implementation stream.
For a shared sequence, assess the combined arrangement.

Let:

- `C` be the number of cells covered by the reviewed arrangement;
- `Pmax` be the largest number of implementation plans belonging to any one of those cells; and
- `W` be the number of waves required by the reviewed arrangement.

When `W > C + Pmax`, treat the arrangement as having a high likelihood of avoidable serialization and investigate why the extra waves are required.

Do not reject an arrangement solely because it exceeds this threshold.
Dependencies and genuine concurrency conflicts may justify a larger wave count.
Inspect a suspicious pattern of isolated shared-part plans even below the threshold when the arrangement itself suggests avoidable serialization.

## Locate the source of avoidable serialization

Inspect the causes that prevent plans from sharing earlier waves.
For each suspicious concurrency conflict, look for concrete incompatible edits, changed contracts, or invalidated implementation and verification assumptions.
A shared file, module, dependency, or read access alone is not enough to justify separating plans; check recorded conflicts against current plan boundaries rather than inheriting broad exclusions unexamined.
Distinguish simultaneous-implementation interference from a true prerequisite result that requires a direct dependency.

When a cell contains multiple independently establishable and verifiable results inside one plan, direct the user back to cell planning.

When cross-cell dependencies or the coarse implementation order are stronger than the required result relationships support, direct the user back to cross planning.

When plan-level concurrency conflicts or wave placement are more restrictive than established plan-level interference justifies, direct the user back to wave planning.

When genuine concurrency interference comes from independently meaningful responsibilities concentrated in one shared implementation concept, report the coupling as a possible design concern separately from conflict-label or wave-placement errors.
Recommend evaluating the shared concept through established meaning and whole-path simplification, referring to `concept-introduction-threshold` when available without requiring it to complete this review.
Preserve confirmed concurrency constraints unless a settled redesign removes their cause.

If the observed wave count is justified by required dependencies and genuine conflicts, report that conclusion without requiring replanning.

## Keep replanning under user control

Report the evidence for suspected inefficiency, whether it points to a planning-layer issue or a possible shared-implementation design concern, and the expected effect of reconsidering the responsible area.
Ask the user to revisit the identified planning layer or evaluate the shared design as appropriate, rather than silently changing upstream plans or implementation during review.

This skill owns only diagnostic review of the completed wave arrangement.
It does not create cell plans, establish cross-cell dependencies, assign waves, or modify the reviewed planning records.
