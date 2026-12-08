# Presentation Designer · PowerPoint / HTML / Scenario-aware design

![GitHub stars](https://img.shields.io/github/stars/VictoriaZ0508/presentation-designer-skill?style=flat-square)
![License](https://img.shields.io/github/license/VictoriaZ0508/presentation-designer-skill?style=flat-square)
![Agent Skill](https://img.shields.io/badge/Skill-Agent-172B4D?style=flat-square)
![PowerPoint Workflow](https://img.shields.io/badge/PPTX-Workflow-D95B30?style=flat-square)
![HTML Workflow](https://img.shields.io/badge/HTML-Workflow-2563EB?style=flat-square)

> 🌏 **中文：[README.md](./README.md)**

A reusable presentation-design workflow for agents. Turn ideas, documents, data and existing slides into an audience-appropriate story and visual proposal, then use the host's available tools to produce editable PowerPoint, HTML or both.

**Clarify the brief. Confirm the proposal. Report issues before making corrections.**

Maintained by [Victoria](https://github.com/VictoriaZ0508). [SKILL.md](./SKILL.md) is the source of truth for behavior. This README introduces the project; it does not change the skill's rules.

> The current published repository contains workflow instructions, scenario guidance, quality checks and platform notes. It does not yet bundle an independent generator or template library. File generation, animation, interaction and previews depend on the host's tools. Badges describe workflow targets, not completed testing on every platform.

## Visual directions

These original layout illustrations contain fictitious content and data. They show possible design directions, not bundled templates or a promise of one-click reproduction. User-defined styling always takes priority.

### A · Clear business

Light backgrounds, structured hierarchy and prominent metrics for work reports, project updates and business proposals.

![Business layout illustration](./readme-business.svg)

### B · Ink editorial

Warm paper, restrained accent color and expressive typography for speeches, product introductions and launches.

![Editorial layout illustration](./readme-editorial.svg)

### C · Calm classroom

Soft green, clear steps and practical exercises for training and teaching.

![Classroom layout illustration](./readme-classroom.svg)

## Quick start

Download the complete repository using **Code → Download ZIP**, or clone it:

```bash
git clone https://github.com/VictoriaZ0508/presentation-designer-skill.git
```

Keep the relative file paths intact. Import the folder using a supported custom-skill workflow, or follow [platform-adapters.md](./platform-adapters.md). Cloning alone does not install it into every platform.

Then ask your agent:

```text
Use Presentation Designer to turn these materials into a 10-slide project report
for our management team. I need editable PowerPoint and HTML.
Show me the slide outline and visual direction first, and wait for my confirmation.
```

## Scenarios

| Scenario | Emphasis |
| --- | --- |
| Work reports / project updates | Outcomes, status, risks, ownership and next steps |
| Training / teaching | Learning goals, explanations, demonstrations, practice and recap |
| Product launches / introductions | Audience needs, value, experience, proof and next action |
| Speeches | Opening, central idea, stories and memorable close |
| Business presentations / proposals | Problem, recommendation, value, trade-offs and decisions |
| Fundraising retrospectives | Goals, execution, results, lessons and outlook |
| Industry research / trend reports | Evidence, sources, patterns, implications and uncertainty |

See [scenario-design.md](./scenario-design.md) for adaptable narrative and design guidance.

## Workflow

1. Clarify purpose, audience, slide count, materials, language, constraints and formats.
2. Review evidence. Ask before research; surface source conflicts for the user to resolve.
3. Develop the narrative and slide-by-slide outline.
4. Propose titles, typography, colors, images and charts, honoring user branding.
5. Obtain approval before generation, unless explicitly waived for the task.
6. Build the requested formats with available tools and inspect the results.
7. List quality issues and recommended changes; wait for approval before correcting them.

## Collaboration rules

- The user determines the audience. Ask for slide count when missing; obtain acceptance when recommending a count.
- Ask for missing information that affects the story, claims, audience, scope or deliverable.
- Confirm the outline and design before generation unless the user explicitly waives that gate.
- Ask before online research. Surface conflicting sources; never fabricate facts, data or citations.
- Honor custom style, title treatment, branding and constraints. Adapt unspecified choices to the scenario.
- Generate speaker notes only when requested.
- Confirm the scope before editing an existing presentation.
- Report problems and wait for confirmation before any correction, including obvious errors.
- Explain tool limitations. Preserve source files unless overwriting is explicitly authorized.

Read [SKILL.md](./SKILL.md) for the complete authoritative rules and [quality-review.md](./quality-review.md) for the review checklist.

## Output formats

| Format | Intended use | Requirement |
| --- | --- | --- |
| Editable `.pptx` | Further editing and conventional presentation | Keep text, shapes and charts editable where practical; verify the result |
| HTML | Browser presentation, animation and interaction | Implement and check navigation, responsive behavior and requested interactions |
| Both | Reuse across delivery settings | Keep the story and visual system consistent; explain differences |

HTML interactions and animations do not automatically convert to equivalent PowerPoint behavior.

## Platform adaptation

| Platform | Approach |
| --- | --- |
| Claude / Claude Code | Import the folder where custom Agent Skills are supported |
| Codex | Install/import through the available skill workflow |
| WorkBuddy | Use the current skill or custom-agent workflow, subject to enterprise settings |
| Doubao / other agents | Use native skills if supported; otherwise use custom instructions and knowledge files only where those features exist |

These are setup approaches, not claims of completed testing on every platform. Check file access, generation, preview and output permissions before promising a deliverable. Preserve all collaboration rules. See [platform-adapters.md](./platform-adapters.md).

<details>
<summary><strong>Optional Codex display metadata</strong></summary>

The repository provides `openai.yaml` at the root. If needed, create an `agents/` folder inside the installed skill folder and copy the file to `agents/openai.yaml`. Keep `icon.svg` in the skill folder's root; the configuration uses `./icon.svg` relative to that root. Other platforms can ignore this optional metadata.

</details>

## Files

The repository currently uses a flat layout.

| File | Purpose |
| --- | --- |
| [SKILL.md](./SKILL.md) | Core workflow and confirmation rules |
| [scenario-design.md](./scenario-design.md) | Narrative and visual guidance by scenario |
| [quality-review.md](./quality-review.md) | Content, design, file and rendering checks |
| [platform-adapters.md](./platform-adapters.md) | Platform setup approaches |
| [openai.yaml](./openai.yaml) / [icon.svg](./icon.svg) | Optional display metadata and icon |
| [README.md](./README.md) / [README.en.md](./README.en.md) | Chinese and English project introductions |
| [readme-business.svg](./readme-business.svg) / [readme-editorial.svg](./readme-editorial.svg) / [readme-classroom.svg](./readme-classroom.svg) | README illustrations, not runtime templates |
| [LICENSE](./LICENSE) | MIT license |

## Reference and license

The README's information structure takes inspiration from [Guizang PPT Skill](https://github.com/op7418/guizang-ppt-skill). This project uses its own text, workflow rules and layout illustrations; no reference-project templates, code or behavioral rules were imported.

Licensed under [MIT](./LICENSE).
