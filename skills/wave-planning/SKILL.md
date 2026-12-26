---
name: wave-planning
description: Arrange eligible cell plans into waves by dependency and concurrency constraints. Fix a wave only after required test-evidence planning is complete for every cell plan in that wave. Handle requests to reopen an unstarted wave.
---

# Wave Planning

Arrange, fix, or reopen waves for one or more cell plans. Use cross-planning findings where relevant. A single cell or unrelated eligible plans can go directly to wave planning.

Use this skill together with the repository's ordinary plan-driven planning rules.
Those rules own dependency semantics, dependency recording, plan state, plan-readiness semantics, durable state, and general concurrency-conflict recording.
This skill analyzes concurrency across the repository and arranges cell plans into waves.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| 計画 | Cell 計画を wave に割り当てる |

## Determine which waves advance together

Use one wave sequence by default. Independent implementation streams may each arrange, fix, and advance their own sequence of waves.
Run streams concurrently only when each can complete without requiring any result from the other active streams, directly or transitively.
Check dependencies and concrete concurrency conflicts across the repository before scheduling concurrent work. Shared prerequisites already established on the common base are compatible with independent progress.

If one stream needs another's pending result, resolve the dependency during planning before running them concurrently. For example, establish the prerequisite in an earlier phase or move the dependent work into the producing stream.
Check concrete conflicts against work that can overlap, even when wave numbers differ.

Apply wave ordering and fixation within each sequence. When streams have separate sequences, identify each wave by its stream and its position in that sequence.

## Complete plan-level concurrency analysis

Read cell membership, recorded direct dependencies, any available coarse cell implementation order, and wave assignments from the existing planning records.
Inspect wave-unassigned and already future-assigned cell plans together with the repository-wide plan graph.

Before assigning a plan to a wave, confirm that its required direct dependencies are known and finalize its concurrency constraints using the ordinary planning workflow, including conflicts involving shared implementation.
Reassess recorded conflicts against current plan boundaries and repository facts before using them to exclude a same-wave placement; an earlier conflict label alone is not sufficient evidence.
When coordination among several cells reveals an unresolved cross-cell dependency, use cross planning for the affected cells or leave their plans unassigned. Continue arranging independent eligible plans without waiting for unrelated planning to finish.
Use established cell-local and cross-cell dependencies as scheduling inputs without inventing extra ordering constraints.

If concurrency analysis exposes an unresolved requirement or invalid upstream planning result, leave the affected work unassigned and return the issue to its owning planning workflow. Continue with unaffected eligible plans.

## Arrange current and future waves

Assign supported cell plans to synchronized waves and persist each assignment in the same authoritative record used for cell membership.
Plan multiple future waves when known dependencies and conflicts support those placements.
Keep an explicit unassigned value for a cell plan whose placement is not yet justified.

Record each wave's status as future or fixed using the repository's existing wave convention; when none exists, keep one authoritative status record per wave in the implementation index.
Do not duplicate wave fixedness as mutable per-plan state.
Keep assigned waves after the next execution target in future status.
Fix only the earliest not-yet-completed wave selected for execution.
Future wave assignments may be revised until their wave is fixed for implementation.
Only plans in a fixed wave are eligible for implementation through the cell-complete workflow.

Use staircase-shaped diagonal progress when dependencies or concrete conflicts require staggered placement:

- plans from the same cell may share a wave when no direct dependency or concurrency conflict prevents simultaneous execution;
- additional cells may enter later waves when at least one of their wave-unassigned plans is eligible for placement;
- no existing cell must complete before another cell enters;
- a cell may skip a wave when none of its eligible plans can safely run in that wave;
- a wave completes before the next wave in its sequence begins.

Use ordinary plan state and dependency results as inputs to wave construction rather than redefining plan readiness or dependency semantics here.

Place eligible plans in the earliest revisable wave supported by their dependencies and concrete concurrency conflicts. Defer an otherwise placeable plan only for a specific, evidenced constraint recorded in existing planning records; keep execution-capacity limits distinct from plan conflicts.
Among placements that require a choice, prefer lighter cells when useful, without a fixed scoring system or maximum number of active cells.

## Assess shared-part interference while arranging waves

Plans may read or reuse shared implementation in the same wave, including when another plan changes it, if the planned use relies on compatible contracts and their results remain independently establishable.

Assess interactions at the narrowest concrete shared responsibility, interface, data contract, or intended edit supported by the plans and current repository facts.
Check whether a proposed change can invalidate another plan's edits, required behavior, implementation assumptions, or verification.
Sharing a file, module, or dependency, or reading a shared part, does not by itself establish a conflict.
Assess implementation choices left open by the plan through their settled results and contracts rather than assuming that possible edit locations will conflict.

Allow independent changes in the same wave when their edits and behavioral contracts can be integrated without invalidating one another.
Record a concurrency conflict when a concrete, plausible interference would make simultaneous implementation unsafe, and identify the interaction that justifies the constraint.
Use a direct dependency instead when one plan requires the established result of another before implementation.

When concrete concurrency conflicts prevent co-placement, keep safe parallelism by skipping conflicting cells or delaying additional cell introduction.
Do not force every active cell to advance in every wave.

## Reopen a fixed wave before implementation starts

When the user withdraws or revises a pending implementation request, reopen only the latest fixed wave in the affected sequence, and only if it is still pending and no plan in it has started implementation.
Verify actual progress across all assigned plans. An instruction to start implementation alone does not establish that work began.
Once implementation starts on any plan, preserve the entire wave's fixed membership and handle changes through the ordinary replanning workflow.

To reopen the wave, change its authoritative status from `fixed` to `future`. Keep its assignments as revisable placements and reassess affected future waves as needed.
If the repository ties wave fixation to work-number finalization, apply the corresponding reopening rules together so both records stay aligned.

Before fixing the wave again, recheck dependencies, concurrency constraints, and the test-evidence requirements below for its current plans.

## Require test-evidence planning when fixing a wave

Before fixing a wave for implementation, inspect every cell plan assigned to that wave.
Use each plan's settled completion contract as the bounded input to `test-evidence-planning`, or verify that an applicable settled test-evidence planning result already exists.

Require the resulting test definitions and material testing decisions to be complete, recorded using repository conventions, and linked from each plan before fixing the wave.
Ensure the planning scope includes deferred formal coverage that cell planning assigned to a completing plan when its realization condition is present.
Deferred formal coverage whose realization condition is still absent remains outside the current wave's required test-evidence planning scope.

Do not fix the wave or begin its implementation while required test-evidence planning is incomplete.

If test-evidence planning exposes an unresolved requirement or design ambiguity, return that issue to its owning workflow.
If the gate exposes an invalid plan boundary, dependency change, or concurrency conflict, return that issue to its owning planning workflow before fixing the wave.

This skill owns plan-level concurrency completion, wave assignment, and the pre-execution gate that requires completed `test-evidence-planning` for a fixed wave.
Cell-local decomposition and cell-completion criteria belong to cell planning.
Cross-cell result dependencies and coarse cell implementation order, when coordination across cells is needed, belong to cross planning. Completing a separate cross-planning pass is not a gate for unrelated wave arrangement.
Required test cases and expected outcomes belong to `test-evidence-planning`.
Wave execution belongs to cell-complete implementation.
General plan semantics belong to the ordinary planning workflow.
