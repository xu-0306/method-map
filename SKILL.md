---
name: method-map
description: Build a method map comparing the design options of a technical project (ML training, agent or system architecture, frontend/backend, competition solution). Derive design components from the user's own goals and constraints, survey literature and existing solutions, classify each component's methods into families by mechanism with visual decision cards, locked 3-tier evidence labels, guaranteed failure conditions, and executable failure tests, then propose a minimal configuration and a one-hypothesis-at-a-time upgrade order. Escalate to single-file interactive or controllable animated HTML when static Markdown diagrams have limited expressiveness. Literature serves only as method reference and never sets the direction. Use when the user wants to compare approaches or understand trade-offs before designing, for a whole system or a single component (e.g. which loss function or retrieval method), wants to know why a design choice is made, or how top solutions differ, or says method map, compare design options, trade-offs by component, why choose this approach, 方法地圖, 每個環節有哪些方法, 方法差異, 為什麼這樣設計, 有哪些做法可以選, 文獻歸類, 組件選項, 不想只照抄文獻. Not for writing a literature-review paper, not for routine implementation planning when the approach is already decided, and not for implementing code directly.
---

# Method Map

Goal: Let the user understand — in 30 seconds — for every design component: **what method families exist, how their mechanisms differ, under what conditions each is guaranteed to fail, and why a specific choice fits their constraints**. Produce a **scannable, auditable method map** (one Markdown SSOT file, plus a one-way derived interactive/animated HTML layer when static diagrams fall short), never a wall of prose and never a literature review.

## Output Language & Plain-Language Rule

**Always respond and generate all deliverables in the user's language** (matching the language of the user's prompt) — including Markdown headings, explanations, diagram labels, HTML UI text, and chat summaries. Keep decision codes (`1-A`, `1-B`), evidence tier codes (`[E]`, `[P]`, `[H]`), and code/file identifiers consistent across languages — **strictly as parenthetical index keys, never as sentence subjects**.
- **Human-first prose (even for experienced users)**: Experienced users know general domain vocabulary, not newly coined project labels, raw code variables (`remaining_ms`), unexpanded formulas (`ttl / p80_latency < 2`), or multi-agent debate shorthand (`A2 + B1 (R1)`). For every project-defined concept, metric, or option, **write what it does in plain words first, then put its code/symbol in parentheses**. Covering everything inside parentheses must still leave natural, self-contained prose.

## Hard Rules

1. **Literature is reference only — never direction**: User goals and constraints set the direction. Papers, top competition solutions, and common patterns may add options and supply evidence, but never act as defaults and never dictate how components are decomposed. "SOTA does X" is evidence, not a reason.
2. **Read early, decide late**: When the domain is familiar and constraints are standard, derive components first and search literature second. Otherwise run a coarse scan (Step 2) strictly to collect functions, mechanisms, and terminology — still derive the component split from goals and constraints.
3. **Lock evidence to 3 tiers (no 4th tier or "medium confidence")**:
   - **`Empirical [E]`**: The agent directly read the cited result (partial sections count) and records source, locator (section/table/benchmark version), and reading depth. Prior notes read without re-checking the original are marked `secondary`. When delegated to a subagent, only verbatim-read results count as `[E]`.
   - **`Principle [P]`**: Directly derived from mechanism, math formula, or hard system/protocol rules. If you cannot state the mechanism, downgrade to `[H]`.
   - **`Hypothesis [H]`**: Unverified judgment, unmeasured quantity, or industry convention (tag as `[H·convention]` and first verify whether the problem it originally solved still exists under current constraints).
4. **No source, no chart; no failure condition, no card**:
   - Every rule threshold or number inside a card, diagram, or interactive/animated HTML must come verbatim from Section A (constraints) or Section E (verified sources) with units and conditions. Missing values must be labeled **Unmeasured** and visually suppressed (dashed/hollow). Never invent fake physics, synthetic numbers, or subjectively normalized radar scores.
   - Every method family must include at least one concrete **Guaranteed Failure Condition** (`Condition X -> Guaranteed Problem Y`), displayed with the **same visual prominence** as its core benefit (never shrunk or hidden in footnotes).

## Workflow

Scale to problem size: for a single component, skip Step 3 and run all other steps on that component; **Steps 1 and 9 are mandatory**. For large maps, write the full SSOT to a project file (e.g., `docs/method-map-<topic>.md`) and keep chat output to a concise summary plus pending decision codes (and render the HTML view directly if supported).

### 1. Capture Goals and Constraints
Before reading any external material, list:
- **Goal**: What to optimize and which metric scores it.
- **Hard constraints**: Data size/type, compute, time, latency, deployment environment, rules (violations cause immediate elimination).
- **Preferences**: Negotiable trade-offs.

The user supplies the goal; never invent it. Ask first if the 1–2 most critical constraints are missing; mark remaining unknowns as `Hypothesis [H]` and pin the **single biggest unknown** (the one that could flip multiple decisions) at the top of the map.

### 2. Coarse Scan (skip only if familiar and constraints are standard)
Whenever constraints are unusual (tiny data, strict latency, special rules), do a fast cross-source scan: surveys, 2–3 competing approaches, and top solution summaries. Record only functions, mechanisms, and key terms — never copy any source's architecture decomposition.

### 3. Derive Components from Constraints (Functional Decomposition)
Ask "what functions must the system perform?", not "what layers did Paper X use?". Split into 3–8 components and draw the data flow, branches, and feedback loops using **Mermaid `flowchart LR` (<=12 nodes; switch to D2 above 12 nodes)**. If your split matches one paper or framework verbatim, justify why or re-derive.

### 4. Draft Mechanism Candidates First
Before deep search, state what each component must achieve and list candidate mechanisms. If one component governs multiple independent choices, split it into separate decision cards — one question per card.

### 5. Survey Literature and Existing Solutions
- Search broadly: same-task papers, adjacent fields, top competition solutions, and open-source implementations. Add newly discovered mechanisms to Step 4 and verify whether they hold under current constraints; return to Step 3 if a missing function appears.
- Record `WHY / HOW / WHAT / Weaknesses / Reading Depth` for every source in the end-of-file Appendix (see [references/map-template.md](references/map-template.md)).
- **Stop condition**: Stop once competing routes have been compared, pending trade-offs checked, and no new mechanisms emerge — or when the user's search budget (time/sources, not project schedule) runs out. If searching drags on without a budget, pause and ask. Always list **Unverified Items**.

### 6. Classify by Mechanism -> Build a Visual Decision Card for EVERY Decision
Replace wide prose tables and repeated option lists. **Every decision must get its own visual card** (never visualize Decision 1 and fall back to text walls for Decisions 2–N):

1. **Same-Input Divergence Visual** (run all candidates on the same concrete input to expose the **first behavioral divergence**):
   - Pick the visual primitive by decision shape (see [references/visual-html-guide.md](references/visual-html-guide.md)):
     - Flow / branching / routing -> Mermaid `flowchart` (<=12 nodes)
     - Timing / waiting / concurrency -> Shared aligned timeline
     - Two orthogonal dimensions -> **2x2 matrix** (clearer than a flowchart)
     - Control-flow differences -> **`diff`-style side-by-side micro-pseudocode** (<=10 lines, identical inputs/outputs/error handling, highlighting only diverging lines; never a full copy-paste solution)
     - Weight updates / network structure -> Layer freeze/update mask; Formulas / losses -> One concrete calculation on the same input; Cache / RAG -> Single-query trace funnel
2. **Compact Option Cards (Small Multiples)**:
   - List all valid options before giving a recommendation (anti-anchoring). Mutually exclusive layers take single options; combinable layers present complete combinations as distinct numbered options (`1-A`, `1-B`, unique file-wide).
   - Each option states only: **Core Benefit**, **Guaranteed Failure Condition** (equal prominence), and inline 3-tier shortcode (`[E1]`, `[P1]`, `[H1]`) pointing to the end-of-file Appendix. Visually suppress `[H]` options relative to `[E]`/`[P]`.
3. **Recommendation, Flip Conditions, and Executable Failure Test (ADR Check)**:
   - Tie the recommendation to a specific constraint and state exact flip conditions.
   - Include one required **`Failure Test`** line: a concrete runnable assertion, log metric, or benchmark check that confirms whether the current choice has failed.

### 7. Eliminations and Cross-Component Coupling
Eliminate any option violating a hard constraint outright (cite the exact `P` constraint; never score-deduct). Document cross-decision coupling (which other choice must change if Decision A changes).

### 8. Single Status Line, Walkthrough, and Upgrade Order
- **Top-of-file SSOT Status Line**: Pin the current selection (or recommended starter config) and **Biggest Unknown** in one line at the very top. Do not repeat "selected" state across multiple tables; changing a decision edits only this line plus affected walkthrough/upgrade steps.
- **Starter Config + Walkthrough**: Pick the simplest runnable, measurable combination. Trace one representative path end-to-end (e.g., cold start, steady state, write-then-immediate-read) and list every conflict and mitigation.
- **Upgrade Order**: Test one hypothesis at a time (bundling coupled edits), specifying control baseline, measurement method, and stop condition. Update status line, walkthrough, and affected cards whenever constraints or measurements change.

### 9. Anti-Anchoring & Visual Clarity Gate (Verify Every Item Before Delivery)
- [ ] Components and options derive from user goals/constraints, not a copied paper or coarse-scan architecture.
- [ ] **Every decision** has its own visual card example (not just Decision 1).
- [ ] Evidence is strictly locked to 3 tiers (`[E]` / `[P]` / `[H]`); all `[E]` results were actually read with locators; abstract-only sources are never primary evidence.
- [ ] Every number and threshold in cards, diagrams, and HTML traces verbatim to Section A or Section E; missing values say "Unmeasured" and are visually suppressed.
- [ ] Every option states a concrete Guaranteed Failure Condition (equal visual weight to benefits), and every card has an executable Failure Test.
- [ ] Top of file has the single SSOT status line and Biggest Unknown; every decision has numbered codes and a one-line code sign-off.
- [ ] **Human-Readability Gate (not agent shorthand)**: Covering every parenthetical code, raw variable name, and formula in the chat reply and decision summaries still leaves clear prose that a reader who has not opened the project docs or agent debates can understand and decide from.
- [ ] If interactive/animated HTML is produced, it follows the 3-stage pipeline (Intent -> `MAP_SPEC` JSON -> Renderer) and passes headless widget verification (all inputs and playback controls verified with zero JS errors).

## Delivery & HTML Visual/Animation Escalation

1. **Default SSOT (`.md`)**: Start with a one-sentence "constraint flips the choice" concrete example (required for beginners or unknown audience level), the single SSOT status line, Biggest Unknown, overview flowchart, per-decision visual cards, execution checklist, and end-of-file evidence appendix.
2. **Escalate to Self-Contained Single-File HTML When Static Cards Fall Short**:
   - Trigger when static Markdown diagrams have limited expressiveness (multi-state evolution over time, cross-decision coupling, parameter sliders crossing flip thresholds, or when the user prefers graphical presentation).
   - **All decisions must have visual cards**: Show all decision cards visibly by default (provide an "All Cards / Focus Single Card" toggle — never bury Decisions 2–N behind hidden tabs or downgrade them to plain text tables).
   - **Controllable HTML Animations**: When dynamic transitions (timeline progression, query filtering through a RAG pipeline, cache hits/evictions, gradient/mask updates) make mechanisms clearer, add HTML/SVG animation — strictly with **user controls (`Play / Pause / Step / Reset` + scrubber)**, paired with static Small Multiples, driven purely by deterministic rules/formulas/real traces, and gated by headless functional verification.
   - **One-way derivation (zero drift)**: `.md` stays the sole SSOT. HTML embeds a declarative `MAP_SPEC` JSON bound verbatim to `.md` and is preview-only. Users commit changes by replying with decision codes (e.g., "switch to 2-C"); update `.md` first, then regenerate HTML.
3. **Chat Summary & Plain-Language Decision Sign-Off**: Never dump bare code lists, raw variable names, or multi-agent debate shorthand into chat. For each open trade-off the user must decide, write a concise **plain-language decision block**: (a) what is being decided in one sentence without codes, (b) what each option actually does and how they differ (plain behavior first, code in parentheses), (c) one concrete scenario (explicitly mark synthetic/illustrative examples), (d) what you gain and when each option fits, and (e) recommendation with reason. Only after those blocks, end with a single line of decision codes in the user's language (e.g., `Recommended: 1-B, 2-B, 3-B, 4-A — reply with codes to change, e.g., "2-C"`).

Templates and cross-domain examples: [references/map-template.md](references/map-template.md). Visual primitive selection, controllable animation rules, and verification gate: [references/visual-html-guide.md](references/visual-html-guide.md).
