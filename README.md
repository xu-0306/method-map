<div align="center">
  <h1>method-map</h1>
  <p><strong>See every design option, how it works, when it is guaranteed to fail, and why it fits your constraints — before you build.</strong></p>
  <p><a href="#quick-start">Quick start</a> · <a href="SKILL.md">SKILL.md</a> · <a href="references/map-template.md">Output template</a> · <a href="references/visual-html-guide.md">Visual &amp; HTML guide</a> · <a href="README.zh-TW.md">繁體中文</a></p>
</div>

`method-map` is an agent skill for the planning stage of a technical project: ML training, agent or system architecture, frontend/backend, or competition solutions. Before any code is written, the agent decomposes the project from your constraints, surveys literature and existing solutions, and builds a **visual decision card for every decision** — showing how methods diverge on the same input, what each costs, under what condition each is guaranteed to fail, and how to test whether your current choice has failed.

Papers and top solutions add options and evidence. They never pick the direction: every recommendation must follow from the goals and constraints you gave.

```mermaid
flowchart LR
  A["Goals and<br>constraints"] --> B["Components from<br>required functions"]
  B --> C["Literature and<br>existing solutions"]
  C -->|"missed a function"| B
  C --> D["Visual decision cards<br>+ 3-tier evidence"]
  D --> E["SSOT starter config<br>+ upgrade order"]
  D -. "when static MD falls short" .-> F["Interactive / animated<br>single-file HTML"]
```

The full nine-step workflow, including the coarse scan, hard-constraint elimination, and the anti-anchoring & visual-clarity gate, is in [`SKILL.md`](SKILL.md).

> [!NOTE]
> The skill instructions and templates are written in English, and the agent automatically replies and generates all maps, diagrams, and HTML views in **the user's own language**.

## What a method map looks like

One scannable visual card per decision (inside a single `.md` SSOT file, with detailed citations indexed in an end-of-file appendix). The excerpt below is the format example shipped in [`references/map-template.md`](references/map-template.md). Its sources are marked `[H]` because it only demonstrates the format.

**Decision 1 | Where do the feature extractor weights of an image classifier come from?**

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

- **Eliminated / Coupling**: Choosing `1-C` requires lowering the learning rate in the Training Setup component (bundled as one upgrade hypothesis). Residual connections belong to the Backbone Architecture layer and combine orthogonally.
- **Failure Test**: `Compare Macro-F1 and train-val gap between 1-B and 1-C on the same validation split`; if `1-B` underfits on both train and val, upgrade to `1-C`.

When static Markdown diagrams cannot clearly show time progression, cross-decision coupling, or threshold sliders, the agent derives a self-contained single-file HTML view one-way from the `.md` SSOT — with visual cards for **all decisions**, optional user-controllable HTML/SVG animations (`Play / Pause / Step / Reset`), and headless widget verification.

## Quick start

Requirements: an agent that loads `SKILL.md` skills (such as Claude Code or compatible coding agents). Web search and page fetching let the agent verify sources; without them, external claims stay tagged `[H]`.

1. Clone the repository into your skills folder:

   ```bash
   git clone https://github.com/xu-0306/method-map ~/.claude/skills/method-map
   ```

2. Start a new agent session and describe the project with its goal and constraints (in any language):

   ```text
   Use method-map on the feature extractor of my image classifier.
   Goal: macro-F1 on a held-out set. Constraints: 3,000 labelled images, one 24 GB GPU, two weeks.
   ```

   The skill also triggers on phrases such as "compare design options", "trade-offs by component", "why choose this approach", or 方法地圖. Type `/method-map` to call it directly.

3. The agent asks for missing goals first. Small single-component questions are answered directly; larger maps are written to a single `.md` SSOT file (e.g., `docs/method-map-<topic>.md`) with a summary, optional HTML preview, and one-line decision codes in chat.

## What the skill does

- **Components from constraints**: Derived from the functions the system must perform — never copied blindly from one paper or framework.
- **A visual card for every decision**: Picks the visual primitive that fits each decision shape (Mermaid `<=12` nodes, aligned timeline, 2x2 orthogonal matrix, `<=10`-line side-by-side `diff` pseudocode, layer mask, formula check, or single-query trace).
- **Locked 3-tier evidence + provenance gate**: Every claim uses `[E]` Empirical (read verbatim with locator), `[P]` Principle (derived from mechanism/rules), or `[H]` Hypothesis (unverified/unmeasured/convention). No source, no chart; missing numbers are marked "Unmeasured" and visually suppressed.
- **Guaranteed failure conditions + executable failure tests**: Every option shows its failure condition at equal prominence to its benefit, and every card ends with an actionable check proving whether the current choice has failed.
- **Single-file SSOT + one-way interactive/animated HTML**: Top-of-file status line holds the sole record of current selections; HTML is derived one-way via a declarative `MAP_SPEC` JSON and verified headlessly so widgets and playback controls never break silently.
- **Starter config, walkthrough, and upgrade order**: Starts minimal, walks one representative path for conflicts, then upgrades one hypothesis at a time with explicit flip and stop conditions.

## Limits

- Literature search takes time. Give a budget (time or number of sources) for large maps; without one, the agent stops and asks when the search runs long.
- Not meant for writing a literature review, planning an approach that is already decided, or implementing production code directly.

<details>
<summary>Repository layout</summary>

```text
SKILL.md                       workflow, hard rules, language rule, and final gate
references/map-template.md     single-file Markdown SSOT template and CNN example
references/visual-html-guide.md visual primitives, 3-tier encoding, controllable HTML animation, and verification gate
```

</details>
