<div align="center">
  <h1>method-map</h1>
  <p><strong>See every design option, how it works and why it fits your constraints, before you build.</strong></p>
  <p><a href="#quick-start">Quick start</a> · <a href="SKILL.md">SKILL.md</a> · <a href="references/map-template.md">Output template</a> · <a href="README.zh-TW.md">繁體中文</a></p>
</div>

`method-map` is an agent skill for the planning step of a technical project: ML training, an agent or system architecture, a frontend or backend, a competition solution. Before any code is written, the agent breaks the project into design components, lists the methods for each one grouped by the mechanism they use, and states what each method costs and when it fails.

Papers and top solutions add options and evidence. They never pick the direction: every recommendation has to follow from the goals and constraints the user gave.

```mermaid
flowchart TD
  A["1 · Goals and constraints<br>(asked before any search)"] --> B["2 · Quick scan<br>(skipped only for familiar, common cases)"]
  B --> C["3 · Components<br>derived from required functions"]
  C --> D["4 · Candidate mechanisms<br>per component"]
  D --> E["5 · Literature and existing solutions"]
  E -->|"missed a function"| C
  E --> F["6 · Method families<br>with evidence labels"]
  F --> G["7 · Drop options that break a hard constraint"]
  G --> H["8 · Starter setup and upgrade order"]
  H --> I["9 · Anchoring check before delivery"]
```

> [!NOTE]
> The instructions and the output template are written in Traditional Chinese.

## What a method map looks like

One comparison table per component (or per decision inside a component). The excerpt below is the format example shipped in [`references/map-template.md`](references/map-template.md), translated, with 3 of its 8 columns left out. Its sources are marked as unverified because it only demonstrates the format.

**Component: where the feature extractor of an image classifier comes from**

| Method family | Mechanism | Cost | When it fails | Evidence (per claim) |
|---|---|---|---|---|
| Train a small network from scratch | Weights start random; few parameters | Cannot learn deep features from little data | Underfits on complex images; accuracy plateaus | Mechanism, fast training: principle. Fit conditions, underfitting: speculation |
| Frozen pretrained backbone, train only the head | Reuse features learned on large data; learn only the final mapping | Features are never adapted to this task | Far from the pretraining domain, the accuracy ceiling is low | Fewest parameters: principle. "Fails far from the domain": speculation |
| Fine-tune the whole pretrained backbone | Start from pretrained weights and update every layer | Needs a smaller learning rate and more compute than freezing | Too large a learning rate erases the pretrained features | Mechanism, erasure risk: principle. Size of the gain: speculation, testable on one validation set |

- The three families are mutually exclusive at one decision: how the backbone weights are obtained and updated. Residual connections belong to a different decision (backbone architecture), so they are not in this table.
- Choosing full fine-tuning forces the learning rate in the training setup to change too. The upgrade plan treats both changes as one hypothesis.

## Quick start

Requirements: an agent that loads `SKILL.md` skills, such as Claude Code. Web search and page fetching let the agent check sources; without them, claims stay labelled as speculation.

1. Clone the repository into the skills folder:

   ```bash
   git clone https://github.com/xu-0306/method-map ~/.claude/skills/method-map
   ```

2. Start a new agent session and describe the project with its goal and constraints, for example:

   ```text
   Use method-map on the feature extractor of my image classifier.
   Goal: macro-F1 on a held-out set. Constraints: 3,000 labelled images, one 24 GB GPU, two weeks.
   ```

   The skill also triggers on phrases such as "compare approaches", "why this design" or 方法地圖. Type `/method-map` to call it directly.

3. The agent asks for missing goals first. Small questions are answered in the chat. A whole-system map is written to a file such as `docs/method-map-<topic>.md`, with a summary and the open decisions in the chat.

## What the skill does

- **Components from constraints**: components come from the functions the system must perform, not from the layout of a paper or framework. A layout identical to one source must be justified or redone.
- **Families by mechanism**: options are grouped by how they work, with mechanism, benefit, cost, fit conditions, failure mode, evidence and source for each family.
- **Evidence labels per claim**: each claim is marked as principle, empirical (with the location of the cited result), convention or speculation. A result counts as empirical only if the agent actually read it.
- **Search stopping rules**: searching stops when different routes stop adding new mechanisms or trade-offs, or when the user's budget runs out. Unverified claims are listed either way.
- **Starter setup and upgrade order**: the simplest measurable choice per component, a walk-through along one representative path, then upgrades that each test one hypothesis, with a control, a measurement and a stop condition.
- **Flip conditions**: every key choice states the condition under which another family should replace it.

## Limits

- Literature search takes time. Give a budget (time or number of sources) for large maps; without one, the agent stops and asks when the search runs long.
- Not meant for writing a literature review, planning an approach that is already decided, or writing code.

<details>
<summary>Repository layout</summary>

```text
SKILL.md                    workflow, rules and anchoring checklist
references/map-template.md  output format with the example above
```

</details>
