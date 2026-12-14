<div align="center">
  <h1>method-map</h1>
  <p><strong>See your design options, how they work, when they fail, and why one fits your constraints — before you build.</strong></p>
  <p><a href="#quick-start">Quick start</a> · <a href="SKILL.md">SKILL.md</a> · <a href="references/map-template.md">Full-map workflow</a> · <a href="references/visual-html-guide.md">Visual &amp; HTML guide</a> · <a href="README.zh-TW.md">繁體中文</a></p>
</div>

`method-map` is an agent skill for design choices in a technical project: ML training, agent or system architecture, frontend/backend, or competition solutions. Effort scales with what is at stake: a local comparison gets a short answer, while a major or hard-to-reverse decision gets a full method map with a visual card for every decision.

Papers and top solutions add options and evidence. They never pick the direction: every recommendation must follow from the goals and constraints you gave.

```mermaid
flowchart LR
  Q["A design question"] --> R{"What is at stake?"}
  R -->|"direction already decided"| W["Just do the work"]
  R -->|"local, reversible,<br>evidence on hand"| L["Short answer<br>in chat"]
  R -->|"major, hard to reverse,<br>high risk, or you ask"| F["Full method map<br>(one Markdown file)"]
  F -. "when static Markdown falls short" .-> H["Single-file<br>HTML view"]
```

The routing and shared rules are in [`SKILL.md`](SKILL.md); the full-map workflow and verification gate are in [`references/map-template.md`](references/map-template.md).

> [!NOTE]
> The skill is written in English, and the agent replies and writes maps, diagrams, and HTML views in **your own language**.

## What a decision card looks like

One card per decision in a full map. This is an illustration of the format only: no sources were checked for it, so unverified claims are tagged `[H]`.

**Decision 1 | Where do the feature extractor weights of an image classifier come from?**

```text
Input Image ──▶ [Backbone Network]          ──▶ [Classifier Head] ──▶ Prediction
  1-A Scratch     [ Random init · full update ]   [ full update ]
  1-B Frozen      [ Pretrained  · 🔒 frozen   ]   [ full update ]
  1-C Fine-tune   [ Pretrained  · 🔓 small LR ]   [ full update ]
```

| Option | Core Benefit | Failure Condition | Flip Condition |
|---|---|---|---|
| **`1-A` Train from scratch** | No pretraining bias `[P]` | **Risk:** few samples with complex textures → validation accuracy plateaus early `[H]` · check: validation curve | Domain far from natural images and data plentiful → `1-A` |
| **`1-B` Freeze pretrained backbone** (Recommended start) | Fewest trainable parameters `[P]` | **Certain:** a needed cue is missing from the pretrained features → the backbone cannot learn it, because its weights are frozen `[P]` | Train and validation both underfit → `1-C` |
| **`1-C` Full fine-tuning** | Features adapt to the task `[P]` | **Risk:** learning rate too high or very little data → pretrained features are lost or the model overfits `[H]` · check: train-validation gap | Still overfits at a low learning rate → `1-B` |

- **Coupling**: choosing `1-C` also lowers the learning rate (tested as one hypothesis).
- **Failure Test**: `compare Macro-F1 and the train-validation gap of 1-B and 1-C on the same validation split`.

When static Markdown cannot show time progression, cross-decision coupling, or threshold sliders, or when you ask for it, the agent derives a single-file HTML view from the Markdown file.

## Quick start

Requirements: an agent that loads `SKILL.md` skills. Web search and page fetching let the agent verify sources; without them, unverified claims stay tagged `[H]`.

1. Clone the repository into your skills folder (Claude Code shown):

   ```bash
   git clone https://github.com/xu-0306/method-map ~/.claude/skills/method-map
   ```

2. Start a new agent session and describe the project with its goal and constraints (in any language):

   ```text
   Use method-map on the feature extractor of my image classifier.
   Goal: macro-F1 on a held-out set. Constraints: 3,000 labelled images, one 24 GB GPU, two weeks.
   ```

   The skill also triggers when you compare approaches or trade-offs, ask whether a mechanism can be removed or simplified, or say 方法地圖. Type `/method-map` to call it directly. Ask for a full map if you want one.

## What the skill does

- **Effort matched to stakes**: routine work skips the skill; local comparisons are answered in chat; consequential decisions get the full map.
- **Three evidence tiers**: `[E]` read from a source or recorded measurement with a locator, `[P]` derived from a mechanism or rule, `[H]` unverified. Missing numbers are written as "Unmeasured", never invented.
- **Two kinds of failure condition**: *Certain* (the mechanism forces it) and *Risk* (needs a measurement, with the check named).
- **Subtraction is an option**: keeping things as they are, not adding, removing, disabling, or simplifying a mechanism are weighed before adding one.
- **Clear decision rights**: the agent settles reversible choices; preferences, spend, external effects, permissions, and irreversible steps come to you. Silence is not approval.
- **One hypothesis at a time**: each test states its baseline, measurement, flip condition, and stop condition.
- **Full maps**: components derived from required functions, a same-input visual card and an executable failure test for every decision, a single status line, and a verification gate.

## Limits

- Literature search takes time. Give a budget (time or number of sources) for large maps.
- Not meant for writing a literature review, or for planning and implementing an approach that is already decided.

<details>
<summary>Repository layout</summary>

```text
SKILL.md                        routing, shared rules, and the lean path
references/map-template.md      full-map workflow, delivery, file format, and verification gate
references/visual-html-guide.md visual primitives, evidence encoding, and HTML rules for full maps
```

</details>
