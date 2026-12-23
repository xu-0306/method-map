---
name: method-map
description: Discover and compare technical approaches for unfamiliar domains, architecture decisions (ML, backend, frontend, competitions), agent and automation design, simplifying or removing a mechanism, or a partial design choice (方法地圖、從零設計、有哪些做法、為什麼這樣設計、為什麼有效、不想只照抄文獻). Use for trade-offs, combinations, and revisiting unchosen options after a recorded signal or two similar failed fixes. Skip routine implementation of settled decisions and literature-only reviews.
---

# Method Map

Use the user's language and plain names before identifiers. Scale the answer to the decision.

## 1. Define the problem

Identify the outcome, constraints, preferences and prior decisions. Separate requirements from suggested means. Leave unknown metrics and bottlenecks open.

- Answer narrow, reversible questions directly in chat. Test only if the result could change the choice.
- For consequential decisions or a requested map or visual, use the [full map](references/map-template.md).
- For first designs, unfamiliar methods or architectural rethinks, use [research exploration](references/research-exploration.md) with the full map before shortlisting. One missing fact needs only a lookup.

## 2. Separate the decisions

Group options by the question they answer. Identify what can vary independently, what can be combined, what depends on another choice and what truly conflicts. Name the constraint behind a dependency or exclusion.

**A selection settles only what it covers.** When recommending a design or moving to implementation, proactively surface independent choices that could materially change the outcome, cost or risk. Give the working default and a viable alternative for each. Keep settled work moving.

## 3. Explore mechanisms

Consider keeping, removing, simplifying or improving the current mechanism. Look for credible alternatives and useful combinations. Where judgment matters, compare who sets the strategy, chooses an action, executes it and can intervene. Enforce permissions, hard limits and required checks independently of that policy.

## 4. Compare and verify

**Run the strongest public solution first.** Where public solutions, reference implementations or a leaderboard exist, the first option is running the strongest one unmodified as the baseline. Judge strength by repeated or independently reproduced results, not a best single score, and state the noise. It is the starting point and opponent, not the destination. If licence, cost, hardware or rules prevent the run, say why and use the next best. Recommend refining the user's own version only after comparing it with that baseline under the same conditions; respect a user's choice to refine anyway. When an affordable run would settle the choice, propose it instead of another map.

Compare whole approaches on the same input and constraints. Trace the first different action, its consequences, costs and when the advantage disappears. Verify the premises and inference behind consequential claims.

Use evidence tags only on claims that could change the decision, cost or risk. Classify each such claim separately.

- `[E]` Observed or reported. Check the original in context. Give the locator, conditions and reading depth. Flag secondhand evidence and cross-check disputed facts when possible.
- `[P]` Derived. State assumptions, recompute decisive numbers with units and denominators, and test necessity or bounds against counterexamples. A median cannot bound one case.
- `[H]` Unverified. Check what else changed, give a plausible rival explanation and identify evidence that would distinguish them. Describe risks as possibilities.

Trace thresholds to evidence or constraints. Label illustrations, estimates and unknowns. Avoid invented ratings.

## 5. Recommend and preserve options

Lead with the user's decision, the recommendation and why. State the strongest alternative or objection, the key uncertainty and what would change the choice. Justify added complexity, or a change in who decides, by its benefits and error costs against the strongest viable alternative. With limited evidence, separate what to use now from what to test first. Prefer simplicity only in a tested tie, never over an untested public baseline. Distinguish the baseline, a provisional default and an agreed choice.

Where a public baseline exists, list in chat and on a map's first screen each part of the strongest public solution, what it does, and whether the user's version has it, lacks it or is unknown.

**Every option can be picked by its label.** Whenever the user could choose, in chat or in a map, give each option a short unique label (`2`, `2A`) beside its plain name and mark the recommendation ★. Replying with the label alone is enough. The text must still make sense without it.

Introduce examples only after explaining the decision they inform. Keep local symptoms, traces and calculations with their technical explanation. The opening must stand alone.

Resolve reversible details. Ask only when a preference, cost, permission, external effect or irreversible step requires it. Advice and silence grant no authorization.

Revisit alternatives on request, a recorded signal, two similar failed fixes or material new evidence. Explain why now and the cheapest useful check. If a direction-changing proposal went unanswered because the topic moved on, raise it once more at the next decision or summary. Otherwise, avoid repeated reminders without new evidence. Update affected recommendations and decisions wherever they appear.
