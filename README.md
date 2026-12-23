<div align="center">
  <h1>method-map</h1>
  <p><strong>See your design options, how they work, when they fail, and why one fits your constraints — before you build.</strong></p>
  <p><a href="#quick-start">Quick start</a> · <a href="SKILL.md">SKILL.md</a> · <a href="references/map-template.md">Full-map workflow</a> · <a href="references/visual-html-guide.md">Visual &amp; HTML guide</a> · <a href="README.zh-TW.md">繁體中文</a></p>
</div>

`method-map` is an agent skill for design choices in a technical project: ML training, agent or system architecture, frontend/backend, or competition solutions. Effort scales with what is at stake: a local comparison gets a short answer, while a consequential decision gets a full method map that compares whole options on one screen, then explains how they work.

Recommendations follow from the goals and constraints you gave. Where a strong public solution exists, running it unmodified comes first: it is the baseline to beat, not the destination. Papers and other implementations add options and evidence; they are not copied by default.

```mermaid
flowchart LR
  Q["A design question"] --> R{"What is at stake?"}
  R -->|"direction already decided"| W["Just do the work"]
  R -->|"narrow, reversible"| L["Short answer<br>in chat"]
  R -->|"consequential, or you ask<br>for a map or visual"| F["Full method map<br>(one Markdown file)"]
  F -. "when static Markdown falls short" .-> H["Single-file<br>HTML view"]
```

The routing and shared rules are in [`SKILL.md`](SKILL.md); the full-map layout and delivery checks are in [`references/map-template.md`](references/map-template.md). First designs, unfamiliar methods and architectural rethinks also use [`references/research-exploration.md`](references/research-exploration.md).

> [!NOTE]
> The skill is written in English, and the agent replies and writes maps, diagrams, and HTML views in **your own language**.

## What one decision looks like

This is an illustration of the format only: no sources were checked for it, so unverified claims are tagged `[H]`. It assumes no public solution exists for this task; if one did, running it would be the first option.

**Decision 1 | Where do the feature extractor weights of an image classifier come from?**

```text
Input Image ──▶ [Backbone Network]          ──▶ [Classifier Head] ──▶ Prediction
  1-A Scratch     [ Random init · full update ]   [ full update ]
  1-B Frozen      [ Pretrained  · 🔒 frozen   ]   [ full update ]
  1-C Fine-tune   [ Pretrained  · 🔓 small LR ]   [ full update ]
```

| Option | Benefit | When it fails | What would change the choice |
|---|---|---|---|
| **`1-A` Train from scratch** | No pretraining bias `[P]` | Risk: few samples with complex textures → validation accuracy plateaus early `[H]` · check: validation curve | Domain far from natural images and data plentiful → `1-A` |
| **`1-B` Freeze pretrained backbone** ★ | Fewest trainable parameters `[P]` | A needed cue is missing from the pretrained features → the backbone cannot learn it, because its weights are frozen `[P]` | Train and validation both underfit → `1-C` |
| **`1-C` Full fine-tuning** | Features adapt to the task `[P]` | Risk: learning rate too high or very little data → pretrained features are lost or the model overfits `[H]` · check: train-validation gap | Still overfits at a low learning rate → `1-B` |

- **Current choice**: `1-B`, as a provisional default.
- **Dependency**: `1-C` also needs a lower learning rate, so a test credits the result to the two changes together.
- **Check that could overturn it**: compare macro-F1 and the train-validation gap of `1-B` and `1-C` on the same validation split.

When a static comparison falls short, or when you ask for it, the agent derives a single-file HTML view from the Markdown file.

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

- **Strongest public solution first**: when public solutions, reference implementations or a leaderboard exist, running the strongest one unmodified is the first option. Your own version is compared with it under the same conditions before refining is recommended; if you choose to refine anyway, that is respected. If it cannot be run, the agent says why and uses the next best.
- **The gap in plain words**: chat and the first screen list what that solution uses, what each part does, and whether your version has it, lacks it or it is unknown.
- **Runs over maps**: when an affordable run would settle the choice, the agent proposes it instead of another map.
- **Effort matched to stakes**: narrow comparisons are answered in chat; consequential decisions get the full map.
- **Three evidence tiers**: `[E]` observed or reported, with a locator; `[P]` derived, with its assumptions; `[H]` unverified. Missing numbers stay unknown, never invented.
- **Simpler is weighed too**: keeping, removing, simplifying or improving the current mechanism are all considered, and added complexity must justify itself against the strongest alternative.
- **Clear decision rights**: the agent settles reversible details; preferences, spend, external effects, permissions, and irreversible steps come to you. Silence is not approval.
- **Pick by label**: every option you could choose has a short label such as `2A`, and the recommended one is marked ★. Replying with the label is enough.
- **Tests that can change the answer**: each states its matched baseline, the predictions under each explanation, and when to stop.
- **Proposals do not get lost**: if a proposal that could change the direction goes unanswered because the topic moved on, it is raised once more.

## Limits

- Literature search takes time. Give a budget (time or number of sources) for large maps.
- Running a public baseline can need money or hardware. The agent asks before spending.
- Not meant for writing a literature review, or for planning and implementing an approach that is already decided.

<details>
<summary>Repository layout</summary>

```text
SKILL.md                            the five steps and shared rules
references/map-template.md          full-map layout, work record, and delivery checks
references/research-exploration.md  finding different mechanisms and designing tests
references/visual-html-guide.md     visual choice, evidence marking, and HTML rules
```

</details>
