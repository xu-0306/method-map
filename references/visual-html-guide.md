# Visual Decision Cards, Interactive HTML, and Controllable Animation Guide

This guide defines how `$method-map` turns abstract design comparisons into at-a-glance visual cards, and how to escalate cleanly to **accurate, zero-drift, verified single-file HTML** when static Markdown diagrams have limited expressiveness.

> **Localization note**: Render all HTML titles, labels, legend text, and status tickers in the **user's language**, keeping decision codes (`1-A`) and evidence codes (`[E]`, `[P]`, `[H]`) consistent.

---

## 1. Visual Primitive Selection by Decision Shape (Required for Every Decision)

Core principle: **Run all candidate options on the same concrete input so the reader sees the first behavioral divergence immediately.**

| Decision Shape | Default Markdown Card Primitive | When to Escalate to Interactive / Animated HTML |
|---|---|---|
| **Flow / branching / routing** | Mermaid `flowchart LR` (<=12 nodes; switch to D2 if >12) | Tracing one input across conditional branches or feedback paths |
| **Timing / waiting / concurrency** | Shared aligned timeline (ms or tick grid) | **High value**: latency/period sliders + **controllable playhead animation** showing blind wait, cut-offs, and event reaction at timestamp `t` |
| **Two orthogonal dimensions** | **2x2 matrix** (never force into a flowchart) | Clickable 2x2 cells updating a synchronized mechanism diagram below |
| **Control-flow divergence** | **`diff`-style side-by-side micro-pseudocode** (<=10 lines, identical I/O and error handling, highlighting only diverging lines) | One-click toggle inside the HTML card (`Diagram | Diff Pseudocode`) |
| **Weights / network layers** | Layer freeze/update mask (`🔒` / `🔓`) | Toggle options to show exact parameter counts or receptive-field formulas |
| **Loss / scoring formulas** | One concrete calculation on the same prediction + label | Slider over prediction error plotting exact formula curves and gradients |
| **Cache / RAG / indexing** | Single-query trace funnel (write-then-read / where items drop) | **High value**: threshold/TTL/top-k sliders + **controllable step animation** through write -> hit -> evict/filter |
| **Multi-metric empirical comparison** | **Native-unit bar chart + hatched hollow "Unmeasured" bars** | **Never use subjective radar charts** (cross-unit normalization silently defines "good" for the user) |

---

## 2. Anti-Spurious-Conclusion Visual Encoding (Locked 3 Tiers)

Grounded in uncertainty-visualization research (`arXiv:2411.10482`, `arXiv:2608.05487`), visual encoding here serves **signal suppression** — making unverified options look visibly lighter rather than polishing every option equally:

| Tier | Shortcode | Visual Weight (HTML / SVG / Cards) |
|---|---|---|
| **`Empirical [E]`** | `● E` | Solid saturated badge, solid border, solid filled bar (highest visual weight) |
| **`Principle [P]`** | `◆ P` | Crisp solid-outlined badge and solid border (rule/formula derived) |
| **`Hypothesis / Unmeasured [H]`** | `◌ H` | **Dashed border, diagonal-hatched hollow bar, muted opacity** (visually recedes) |

- Never add a 4th tier such as "medium confidence" or "weak empirical" (empirical studies show medium confidence behaves like high confidence and adds pure visual noise).
- Display each option's **Guaranteed Failure Condition** at the **same font size and visual weight** as its **Core Benefit**.

---

## 3. Four Iron Rules for Interactive HTML and Controllable Animations

When static Markdown diagrams cannot clearly convey time progression, cross-decision interaction, or threshold-crossing trade-offs, derive a self-contained single-file HTML one-way from the `.md` SSOT (e.g., `docs/method-map-<topic>-visual.html`; render inline when the host supports HTML rendering, otherwise save for browser viewing):

1. **Every Decision Gets a Visual Card — Never Hide Decisions 2–N**:
   - Provide an **"All Cards" (default)** and **"Focus Single Card"** toggle so users immediately see visual cards for every decision without hunting through tabs.
   - Each card contains: (a) its mechanism visual (plus `Diff Pseudocode` switch when applicable), (b) Small Multiples option cards (Core Benefit + Guaranteed Failure Condition), and (c) an executable `Failure Test (ADR Check)` bar.
2. **HTML Animations Must Be Mechanism-Driven and User-Controllable**:
   - Use animation when watching state change over time clarifies the mechanism (e.g., synchronized playhead sweeping 200ms ticks, packet/query advancing through pipeline stages, cache eviction timeline) — paired with live timestamp status tags per option.
   - **Mandatory controls**: `Play / Pause`, `Step (+1 tick/stage)`, `Reset`, and a draggable progress scrubber. **Never use decorative auto-looping animations without pause/step controls.**
   - **Pair motion with static comparison**: Keep static Small Multiples visible alongside the animation so readers never rely on working memory to compare frames.
3. **Three-Stage Pipeline (Anti-Hallucination & Anti-Broken-Binding, from VIS-GEN `arXiv:2609.26208`)**:
   - **Stage 1 (Intent)**: State what question the visual answers, which parameters are interactive, what is deterministically derived, and what remains unverified.
   - **Stage 2 (Declarative `MAP_SPEC` JSON)**: Put every rule threshold, empirical number, failure condition, and failure test into a single `MAP_SPEC` object at the top of `<script>`, tagged with `P/E/H` IDs verbatim from the `.md` SSOT. **Zero ungrounded numbers.**
   - **Stage 3 (Deterministic Renderer + Epistemic Boundary)**: Render strictly from `MAP_SPEC` and exact protocol/formula math; explicitly separate "Deterministically derived from rules/formulas" from "Unverified outcomes requiring real runs/replays".
4. **Mandatory Headless Widget Verification Gate**:
   - Syntactically valid HTML still fails functional binding ~40–60% of the time in LLM generation (widgets exist but fail to update charts).
   - Whenever headless browser automation (Playwright/Puppeteer) or preview tooling is available, **actually click/trigger every slider/preset, mode toggle, animation `Play / Step / Reset`, and matrix cell, asserting that DOM/SVG output visibly changes with zero JS console errors**.
   - If headless verification cannot run in the current environment, state "Not headless-verified" explicitly at the end of the reply. If verification fails and cannot be fixed, degrade to static diagrams and mark `[Interactive verification failed — degraded to static]`.

---

## 4. One-Way Derivation (Zero SSOT Drift)

- The `.md` file is always the sole SSOT; HTML is a read-only presentation layer. Never hand-edit HTML to record decisions.
- When the user replies with a decision code change (e.g., "switch to 2-C"), update the single top status line and affected walkthrough/upgrade steps in `.md`, then regenerate HTML from the updated `.md`.
