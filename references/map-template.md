# Full Method Map: Workflow, Format, and Verification Gate

For full maps only (routing and shared rules: [SKILL.md](../SKILL.md)). Sections: Workflow, Delivery, File Format, Verification Gate.

The deliverable is one auditable Markdown file (the single source of truth, "SSOT"), e.g. `docs/method-map-<topic>.md`, plus a one-way derived HTML view only when static diagrams fall short. No wall of prose, no literature review.

## Workflow

For a single component, skip step 2.

1. **Capture goals and constraints** before reading external material: goal and scoring metric; hard constraints (data, compute, time, latency, deployment, rules; a violation eliminates an option); negotiable preferences. Ask only for a missing item that could flip the choice and cannot be found in the project; mark other unknowns `[H]`. Pin the **biggest unknown** (the one that could flip the most decisions).
2. **Derive components from constraints**: ask "what functions must the system perform?", not "what layers did paper X use?". Split into 3–8 components with data flow, branches, and feedback in Mermaid `flowchart LR` (<=12 nodes; D2 above that). If the split matches one paper or framework verbatim, justify why or re-derive.
3. **Draft mechanism candidates** before deep search: what each component must achieve and how it could. Independent choices get separate decision cards, one question per card.
4. **Fill evidence gaps**: check what is on hand first. A gap is an unfamiliar domain or unusual constraints, an unchecked competing route for a consequential choice, or an unverified claim that could flip it. Search same-task papers, adjacent fields, top solutions, and open code for functions, mechanisms, and terms; never copy a source's split. Return to step 2 if a missing function appears. Stop when competing routes are compared and no new mechanism emerges, or the search budget runs out; record **Unverified Items**.
5. **Triage and build a card for every decision**:
   - **Agent-decided** vs **Open** follows "Who decides" in `SKILL.md`. Open items go to the decision request.
   - Read [visual-html-guide.md](visual-html-guide.md) to pick each card's visual. Run all options on the **same concrete input** to expose their first behavioral divergence.
   - List all viable options, including subtraction, before recommending. Mutually exclusive layers take single options; combinable layers present complete combinations as file-wide codes (`1-A`, `1-B`). Each option states core benefit, failure condition with its kind, evidence shortcode, and flip condition.
   - Give an **executable failure test**: one runnable assertion, log metric, or benchmark check showing the current choice has failed.
6. **Eliminate and couple**: drop options that violate a hard constraint (cite the constraint's source; no score deduction). Record which other decisions must change if one changes.
7. **Status line, walkthrough, upgrade order**: pick the simplest runnable, measurable starter configuration and trace one representative path; order tests one hypothesis at a time.

## Delivery

1. **Markdown file**: follows File Format below. It is reference and decision log only, with no question list or "awaiting your decision" wording (exception: chat-less async delivery puts the decision request at the top of the file).
2. **HTML view (optional)**: only when the user asks, or static diagrams cannot show time evolution, cross-decision coupling, or threshold sliders. Follow [visual-html-guide.md](visual-html-guide.md).
3. **Decision request in chat, the sole place the user decides**: only if Open items exist; otherwise report the choices and stop. Keep research provenance to one line.
   - **Already decided (3–5 lines)**: agent-decided choices in plain words, changeable.
   - **Questions `Q1–Qk` (`k <= 4`)**: upstream ones first; defer the rest. Each is `<=10` lines: (1) the question in one plain line, decision codes in parentheses; (2) a concrete scene showing the first divergence; (3) the recommended option and when it breaks (on a pure preference tie, list options side by side with no recommendation); (4) the only reason to pick each other option, one line each (2–3 viable options total).
   - **One-line reply cue** referencing the questions (e.g., `要改請回「Q2 改不分步」`). Unanswered questions stay pending.

## File Format

Translate headings and prose into the user's language. Top half = 30-second comprehension (status, unknown, flowchart, cards); bottom half = audit (walkthrough, upgrade order, evidence). Single-component mode goes Status → Constraints → Internal flowchart → Cards → Checklist → Appendix.

### Top: At-a-Glance

- **Current Selection (sole write location)**: **`1-A`** <name> | **`2`** pending `Q1` (recommended `2-B`) | ... *(label "Recommended Config" before anything is locked in)*
- **Biggest Unknown**: `[H1 Unmeasured]` <which unknown could flip which decisions>
- **Evidence tiers**: `[E]` Empirical | `[P]` Principle | `[H]` Hypothesis
- **Concrete Example** *(for beginners or unknown expertise)*: when <constraint> is X, Option A is simplest; when it becomes Y, A shows <failure>, so B is needed.

| Decision | Status | Plain question | Main failure risk |
|---|---|---|---|
| 1 <plain name> | Open → chat `Q1` | <what is being chosen> | <one concrete scene, short> |
| 2 <plain name> | Agent-decided | <what is being chosen> | <one concrete scene, short> |

### A. Goals and Hard Constraints

- **Goal**: <target and metric>; **Preferences**: <negotiable items>
- **`P1`**: <hard constraint> (source)

### B. Components and Data Flow

```mermaid
flowchart LR
  In["Input"] --> D1["Decision 1: Name"]
  D1 --> D2["Decision 2: Name"]
  D2 --> Out["Output"]
  Out -.feedback.-> D1
```

### C. Decision Cards

Open decisions: card expanded, header tagged `[chat Q#]`. Agent-decided: the same full card inside `<details><summary>Decision N (agent-decided: <plain question>)</summary> … </details>`.

#### Decision N | <one-sentence question>

```text
(Visual on the same input: diagram, aligned timeline, or side-by-side diff pseudocode;
 for two orthogonal dimensions use a 2x2 Markdown table instead.)
```

| Option | Core Benefit | Failure Condition (equal prominence) | Flip Condition |
|---|---|---|---|
| **`N-A` <option>** | <gain> `[P/E/H]` | **Certain:** <condition> → <failure> `[P]` | <when to switch> |
| **`N-B` <option>** (Recommended) | <gain> `[P/E/H]` | **Risk:** <condition> → <possible failure> `[H/E]` · check: <measurement> | <when to switch> |

- **Eliminated / Coupling**: <options removed by hard constraint `P*`; required changes elsewhere>
- **Failure Test**: `<executable assertion, log metric, or benchmark check>`

### D. Walkthrough and Upgrade Order

**Walkthrough**: trace the starter configuration along one representative end-to-end path (e.g., cold start, steady state, write-then-read). List each conflict → mitigation.

| Step | Hypothesis | Change (with coupled edits) | Baseline | Measurement | Flip / Stop Condition |
|---|---|---|---|---|---|
| 0 | *(if a top unknown exists)* | Measure only | — | Metric and distribution | — |
| 1 | <hypothesis> | `N-A → N-B`, or remove/disable a mechanism | Starter config | Metric and repeats | <when to revert or stop> |

After the user replies, update the status line, the table's Status column, and affected walkthrough/upgrade steps.

### E. Appendix: Evidence, Search, Unverified Items

| ID | Source | WHY / HOW | WHAT (locator and conditions) | Weaknesses (Author-stated / Reader-inferred) | Reading Depth |
|---|---|---|---|---|---|
| `P1` | Protocol / code | | | | Verbatim |
| `E1` | Paper / repo / run | | Section, table, run, or benchmark version | If abstract only: "Not assessed (abstract only)" | Full / Partial / Secondary |

- **Search Stop**: <why search stopped, or why none was needed>
- **Unverified Items (`H1–Hk`)**: numbered to match the `[H*]` tags above.

## Verification Gate

- [ ] Components and options derive from the user's goals and constraints, not a copied source; subtraction options were weighed.
- [ ] Every decision has a same-input visual card and an executable failure test.
- [ ] Evidence is only `[E]`/`[P]`/`[H]`; every `[E]` was read and has a locator; every number traces to a source or is marked Unmeasured; higher-level verification requirements are met.
- [ ] Every option's failure condition is marked certain or risk; no risk is stated as certain.
- [ ] Each test has a baseline, one hypothesis, and flip and stop conditions.
- [ ] One status line and the biggest unknown sit at the top; decision codes match between file and chat.
- [ ] Prose and questions pass the plain-language and Concrete Scene rules.
- [ ] At most one place asks the user (`k <= 4`); no preference, spend, external, permission, or irreversible choice is hidden among agent-decided ones; nothing unanswered is treated as approved.
- [ ] Any HTML view passes the rules in [visual-html-guide.md](visual-html-guide.md).
