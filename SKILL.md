---
name: method-map
description: Compare design options for a technical project (ML, agents, backend/frontend, competitions) against the user's goals and constraints, with evidence tiers [E]/[P]/[H] and failure conditions. Local comparisons get a short reply; major, hard-to-reverse, or high-risk decisions, or an explicit request, get a full method map with visual decision cards. Use when comparing approaches or trade-offs, or weighing whether to remove or simplify a mechanism (方法地圖, 有哪些做法可以選, 為什麼這樣設計, 不想只照抄文獻). Not for literature-review papers, or routine planning and implementation once the direction is decided.
---

# Method Map

Goal: give the user just enough to judge a design choice: which options exist, how their mechanisms differ, when each fails, and why one fits their constraints. Effort scales with what is at stake.

## Route First

| Situation | Do this | Read |
|---|---|---|
| Direction already decided: routine planning or implementation | No map, no comparison. Do the work. | Nothing more |
| Local, reversible comparison, and evidence on hand can separate the options | **Lean path** | Nothing more |
| Major architecture, hard to reverse, or high risk; or the user asks for a method map or its visuals | **Full map** | [references/map-template.md](references/map-template.md) |

High stakes or an explicit request wins over "it looks local". Switch to the full map if a choice turns out to be hard to reverse or high risk; one missing fact only calls for looking up that fact. Reopen a decided direction only when new evidence conflicts with it.

## Rules for Both Paths

### Language

- Write deliverables and chat in the **user's language**, and follow the user's or host's plain-language rules. Keep decision codes (`1-A`), evidence shortcodes, and code identifiers unchanged.
- The subject of a sentence is a plain noun saying what the thing does; codes, variable names, and formulas go in parentheses. The prose must still read without the parentheses.
- **Concrete Scene Rule**: when asking the user to decide, and for high-impact failure conditions, show one visible event: (1) when/where; (2) what is visible; (3) the first diverging action of each option; (4) the observable outcome and its scope (real units if measured, otherwise "illustrative, rate unmeasured"). Example: "使用者按下儲存後立刻重新整理，畫面仍是舊資料". One scene shows one divergence.

### Direction and evidence

- The user's goals and constraints set the direction. Papers, top solutions, and conventions supply options and evidence, never defaults or the architecture split. Never invent the goal or scoring metric.
- Three evidence tiers, no fourth:
  - `[E]` Empirical: read directly from the cited source or a recorded measurement, with locator (section, table, run, version) and reading depth. Notes or summaries not re-checked against the original are marked `secondary`; delegated results count only when read verbatim.
  - `[P]` Principle: follows from a stated mechanism, formula, or hard system/protocol rule. No mechanism means `[H]`.
  - `[H]` Hypothesis: unverified, unmeasured, or convention (`[H·convention]`; check that the problem it solved still exists).
- Every number or threshold traces to a user constraint, cited source, or recorded measurement, with units and conditions; otherwise write **Unmeasured**. No synthetic numbers or subjectively normalized scores.
- Search only to fill a gap that could change the decision, or when asked; start from what is on hand. Verification required by higher-level instructions (system, project, user) always applies; no path here waives it.

### Failure conditions

Each option compared states when it fails, as prominently as its benefit, and which kind it is:

- **Certain**: the mechanism or a hard rule entails failure under the stated condition `[P]`; show why.
- **Risk, needs measurement**: plausible (`[H]`), or observed elsewhere with transfer unverified (`[E]`). Name the check that would settle it.

Never upgrade a risk to certain or invent a condition to fill a cell; "no certain failure known" is a valid entry.

### Options and testing

- Before adding anything, weigh keeping things as they are, not adding, removing, disabling, or simplifying a mechanism. List the viable ones as options.
- A proposed test changes one hypothesis at a time (coupled edits bundled) and states the baseline, measurement, flip condition (what would change the choice), and stop condition.

### Who decides

- Reversible engineering choices without an important trade-off: decide, and say in one line what you chose.
- Important preferences, significant spend/compute/time, external effects, permissions, rule or license exposure, irreversible steps: ask the user, and only when that decision is actually needed.
- Do not manufacture questions. Silence is not consent: an unanswered item stays pending, and only work that does not depend on it continues.

## Lean Path

Answer in the conversation, as briefly as the question allows, with no fixed template: the recommendation and its mechanism; viable alternatives (including subtraction) in a line each; failure conditions and their kind; evidence tags; and, if something needs testing, the baseline and stop condition. No broad search, decision cards, HTML, new document, or ballot.

If a decision record already exists, update only the affected entries (choice, evidence, flip and stop conditions). If an HTML view was derived from it, regenerate that view or say it is out of date.

## Full Map

Read [references/map-template.md](references/map-template.md) before starting: workflow, file format, decision request, and verification gate. It links the visual guide. Deliver only after every gate item passes, or state which item failed and why.
