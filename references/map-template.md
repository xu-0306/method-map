# Full method map

Keep one Markdown source, normally `docs/method-map-<topic>.md`. Follow the [shared rules](../SKILL.md).

## First screen

Write this last. Aim for one screen, keeping facts that affect the decision visible. Move detailed statistics and internal identifiers into the work record.

- Frame the goal, what is settled and what remains open. Compare complete options by their effect on the goal. Show which choices can work together. Include step 5's public-solution list here, not in an appendix.
- Mark a justified recommendation ★. Explain what the key mechanism adds over the strongest alternative, or why that remains unknown. Flag unsupported premises and their consequences here and in chat.
- Give one **Current choice** line. Identify any material default still open to change. Include a reply example only if it helps the reader choose.

## Architecture report

Work from the system down. Combine sections when useful.

1. **Options.** Show viable designs and what changes for the user. Put step 4's public baseline first; if none exists, include a simple baseline. If none qualifies, identify the conflict and what could resolve it.
2. **Evidence.** Separate demonstrated capability from comparative results. Keep findings needed to judge the recommendation in the body.
3. **Trade-offs.** Explain costs, risks, dependencies and conditions that favor each option.
4. **Recommendation.** Apply step 5 of the shared rules. Show compatible defaults, who can revise decisions and how mistakes are detected and corrected. Explain what to build, investigate and test first.
5. **Technical walkthrough.** Explain shared steps once. Use the same event to show where the designs diverge. Explain what the example establishes and its limits. Use short option labels only when they help readers refer to variants.

When timing, data flow or a calculation separates options, illustrate the common input with the [visual guide](visual-html-guide.md). Keep the first visible graphic understandable on its own.

## Alternatives and work record

Keep worthwhile alternatives near the relevant decision. Record purpose, status and the observable signal to reconsider. Link to existing explanations. Omit empty sections.

Use `<details>` for supporting evidence, assumptions, counterevidence and reproducibility notes. Connect each source or calculation to the claim it supports. Lead with the biggest uncertainty and give a feasible check that could overturn the recommendation. One check may cover several claims.

| Uncertainty | Matched baseline and change | Predictions under each explanation | Decision and stopping condition |
|---|---|---|---|
| What might reverse the choice? | What stays fixed? | What differs? | Include inconclusive results. |

If predictions coincide, change the test or record what remains unresolved. For possible interactions, compare neither, each alone and both where feasible. Attribute inseparable changes to the bundle. Similar results alone cannot establish equivalence. Check whether uncertainty still allows a meaningful difference.

## Delivery

Read the opening and any leading graphic in isolation. Can a newcomer identify the decision, options and direction before seeing a local example? Check that the recommendation works with its defaults and that chat, report and visuals retain the same caveats. Link the map in chat. After a selection, update the current choice, alternatives and tests. Regenerate derived views or mark them stale.
