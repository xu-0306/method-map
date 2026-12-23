# Visual comparisons

If a visual appears before the reply, make it self-contained with the goal, options and proposed direction or open question.

For a walkthrough, explain what the comparison tests. Show the same input and highlight the first different action. Match option names to the map.

## Choose a visual

Start with Markdown. Use interactive HTML on request or when a static comparison falls short.

| Decision | Static view | Useful interaction |
|---|---|---|
| Flow or routing | Compact flowchart | Trace one input across branches and feedback |
| Timing or concurrency | Aligned timeline in ms or ticks | Vary latency or event timing and replay waits and cutoffs |
| Two independent choices | Matrix sized to the actual options | Select a combination to see its mechanism and dependencies |
| Control flow | Side-by-side pseudocode including different error handling | Toggle the changed behavior |
| Network layers | Frozen and trainable layers | Toggle layers to recalculate parameter counts or receptive fields |
| Loss or scoring | Work one prediction and label through the formulas | Vary error and plot curves or gradients |
| Cache, retrieval or indexing | Trace one query and show where items drop out | Vary thresholds, expiry or result count and step through the trace |
| Multiple measured outcomes | Bars in native units with gaps for missing data | Compare like units. Avoid subjective radar charts |

## Show what the evidence supports

Use the [shared evidence rules](../SKILL.md) for consequential claims. When tagging a visual, pair words with shapes.

- **● E** Observed or reported, with source conditions.
- **◆ P** Derived, with assumptions and an outline.
- **◌ H** Unverified, with dashes or hatching.

Keep missing values visibly unmeasured. Never draw a projection as a measured result or a missing value as zero. Give benefits and failure conditions equal prominence. Distinguish risks from certain failures.

## Interactive HTML

Derive one self-contained HTML file from the Markdown map. Record decisions only in Markdown. Render inline when supported or save for viewing.

- Show all decisions initially and allow focus on one when helpful. Compare mechanisms, benefits, failure conditions and checks side by side. Offer a pseudocode switch when useful.
- Animate only when sequence or timing explains the mechanism. Keep the static comparison visible. Show time or stage for each option. Provide play, pause, step, reset and a draggable timeline. Avoid decorative loops.
- State the question, adjustable inputs, derived results and unknowns. Use one `MAP_SPEC` object for thresholds, measurements, evidence, failure conditions and tests. Render from that object and the stated formulas. Label illustrative inputs and simulated outputs. A slider cannot establish an empirical effect.

## Verify behavior

When browser automation is available and permitted, exercise all controls and check values, diagrams and state at boundaries and after reset. Check for console errors. Disclose untested interactions. If a failure persists, provide a static fallback and explain the limitation.
