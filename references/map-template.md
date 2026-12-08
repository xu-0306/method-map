# Method Map Output Format (Markdown SSOT Template)

> **Localization & Plain-Language note**: Translate all headings, labels, and prose in this template into the **user's language** when generating a map. Keep decision codes (`1-A`, `1-B`), evidence shortcodes (`[E]`, `[P]`, `[H]`), and code identifiers consistent — **as parenthetical index keys only**. Every project-defined concept, metric formula, or variable must state what it does in plain words first; covering the codes in parentheses must still leave readable prose.

One single `.md` SSOT file serves two reading depths: **Top half (30-second comprehension & decision)** = single status line + biggest unknown + overview flowchart + per-decision visual cards; **Bottom half (audit & evolution)** = walkthrough, upgrade order, and indexed evidence appendix. In single-component mode, omit the full-system component table and go straight from Status Line -> Hard Constraints -> Internal Flowchart -> Decision Cards -> Execution Checklist -> Appendix.

---

## Top: At-a-Glance Overview (Single SSOT Status Line)

- **Current Selection (sole write location)**: **`1-B`** <name> | **`2-B`** <name> | ... *(edit only here when changing decisions, then re-check coupled items; label "Recommended Config" before lock-in)*
- **Biggest Unknown (top flip trigger)**: `[H1 Unmeasured]` <which single unknown could flip which decisions>
- **Evidence Tiers (locked to 3, no middle tier)**: `[E]` Empirical (read verbatim) | `[P]` Principle (rule/formula derived) | `[H]` Hypothesis (unverified / unmeasured / convention)
- **Concrete Example** *(required for beginners or unknown expertise)*: When <key constraint> is X, Option A is simplest; when it becomes Y, A suffers <concrete failure>, so Option B is required.

### A. Goals and Hard Constraints (Numbered for Direct Card Citation)

- **Goal**: <optimization target and metric>; **Preferences**: <negotiable items>
- **`P1`**: <hard constraint 1> (source)
- **`P2`**: <hard constraint 2> (source)

### B. Components and Data Flow (Mermaid <=12 nodes; switch to D2 if >12)

```mermaid
flowchart LR
  In["Input"] --> D1["Decision 1: Name"]
  D1 --> D2["Decision 2: Name"]
  D2 --> Out["Output"]
  Out -.feedback.-> D1
```

---

## C. Decision Cards (Required for EVERY Decision — Never Omit the Visual)

### Decision N | <One-sentence decision question>

> Pick the visual primitive that fits this decision's shape (Mermaid flowchart <=12 nodes / shared aligned timeline / 2x2 orthogonal matrix / <=10-line side-by-side `diff` pseudocode / single-query trace / empirical bar chart with hollow dashed "Unmeasured" bars) so all candidates run on the **same input** and reveal their **first behavioral divergence**.

```text
(Place this decision's visual diagram, aligned timeline, or side-by-side diff pseudocode here;
 for two orthogonal dimensions, replace this block with a 2x2 Markdown table.)
```

| Option | Core Benefit | Guaranteed Failure Condition (Condition -> Problem; equal prominence) | Flip Condition |
|---|---|---|---|
| **`N-A` <option>** | <what you gain> `[P/E/H]` | **<concrete condition>** -> <guaranteed failure> `[P/E/H]` | <when to switch> |
| **`N-B` <option>** (Recommended) | <what you gain> `[P/E/H]` | **<concrete condition>** -> <guaranteed failure> `[P/E/H]` | <when to switch> |

- **Eliminated / Coupling**: <options eliminated by hard constraint `P*`; coupled changes required in other decisions>.
- **Failure Test**: `<one executable assertion, log metric, or benchmark check proving the current choice has failed>`.

> When static Markdown diagrams have limited expressiveness (time evolution, cross-decision coupling, interactive threshold sliders), derive a single-file `docs/method-map-<topic>-visual.html` one-way from this file (with visual cards for **all decisions** and optional controllable animation; see [visual-html-guide.md](visual-html-guide.md)).

---

## D. Execution Checklist: Walkthrough, Upgrade Order, and Pending Decisions

### Walkthrough Check
Trace the starter config along one representative end-to-end path (e.g., cold start, steady state, or write-then-immediate-read). List each **Conflict** -> **Mitigation**.

### Upgrade Order (One Hypothesis at a Time)

| Step | Hypothesis Tested | Change (including coupled edits) | Control | Measurement | Stop Condition |
|---|---|---|---|---|---|
| 0 | *(If a top unknown exists, measure first)* | Measure only, no change | — | Metric & distribution | — |
| 1 | <hypothesis> | `N-A -> N-B` (+ coupled edits) | Starter config | Metric & repeats | <when not worth continuing> |

### Decisions Needed from User (include only when open decisions exist)
In the `.md` file, decisions already shown in Section C may list a short plain-language label plus their code and recommendation; for out-of-table decisions (e.g., measurement strategy), assign sequential numbers with explicit options and a recommendation. When presenting open trade-offs in **chat** for the user to decide, never dump a bare code-only list — use the plain-language decision block format from `SKILL.md` ("交付給使用者" #3).

---

## E. Appendix: Evidence Index, Sources, and Unverified Items

| ID | Source | WHY / HOW | WHAT (with locator & conditions) | Weaknesses (tag Author-stated / Reader-inferred) | Reading Depth |
|---|---|---|---|---|---|
| `P1–Pn` | Protocol / code | | | | Verbatim |
| `E1` | Paper / repo / bench | | Cite section, table, or benchmark version | If abstract-only, write "Not assessed (abstract only)" | Full / Partial / Secondary (note name) |

- **Search Stop**: <why search stopped>.
- **Unverified Items (`H1–Hk`)**: Numbered list matching `[H*]` tags in the cards above.

---

## Cross-Domain Example (Image Classification CNN — "Decision 1: Where Do Backbone Weights Come From?")

> Format demonstration only; sources are not fetched here so claims are tagged `[H]`. Replace with verified sources in real use.

```text
Input Image ──▶ [Backbone Network]          ──▶ [Classifier Head] ──▶ Prediction
  1-A Scratch     [ Random init · full update ]   [ full update ]   ← Needs large data for low-level features
  1-B Frozen      [ Pretrained  · 🔒 frozen   ]   [ full update ]   ← Fewest params; features never adapt
  1-C Fine-tune   [ Pretrained  · 🔓 small LR ]   [ full update ]   ← Adapts features; high LR destroys them
```

| Option | Core Benefit | Guaranteed Failure Condition (Condition -> Problem) | Flip Condition |
|---|---|---|---|
| **`1-A` Train small net from scratch** | Free of pretraining bias; fast training `[P]` | **Small dataset + complex textures** -> fails to learn deep features; validation accuracy plateaus early `[H]` | Domain far from natural images and data plentiful -> pick `1-A` |
| **`1-B` Freeze pretrained backbone** | Fewest trainable params; converges on tiny datasets `[P]` | **Large domain shift from pretraining data** -> frozen features cannot separate classes; accuracy ceiling locked `[H]` | Validation classes remain inseparable -> upgrade to `1-C` |
| **`1-C` Full fine-tuning** | Combines general features with task adaptation `[P]` | **LR too high or tiny data without regularization** -> wipes pretrained features or severely overfits `[P, H]` | Overfits even at low LR -> fall back to `1-B` |
| **`1-D` Start `1-B`, upgrade to `1-C` if needed** (Recommended) | Low-cost measurable baseline before paying fine-tuning cost `[P]` | **Target domain known unrelated to pretraining** -> wastes one baseline run `[H]` | — |

- **Eliminated / Coupling**: Choosing `1-C` requires lowering the learning rate in the "Training Setup" component (bundled as one upgrade hypothesis). "Residual connections" belong to the Backbone Architecture layer and combine orthogonally with all options above.
- **Failure Test**: `Compare Macro-F1 and train-val gap between 1-B and 1-C on the same validation split`; if `1-B` underfits on both train and val, trigger upgrade to `1-C`; if `1-C` drops val F1 below `1-B`, inspect learning rate decay.
