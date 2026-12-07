# Presentation Designer Skill

A reusable, cross-platform workflow for designing professional presentations. It supports work reports, training, product launches, speeches, teaching, business presentations, product introductions, project reports, fundraising retrospectives, industry research, trend reports, and proposals.

## Files

This repository uses a flat layout: the following files are all in the repository root.

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Core workflow and user-confirmation rules. |
| [scenario-design.md](scenario-design.md) | Narrative patterns and visual-design guidance by scenario. |
| [quality-review.md](quality-review.md) | Content, design, and file-quality review checklist. |
| [platform-adapters.md](platform-adapters.md) | Setup notes for Claude, Codex, WorkBuddy, Doubao, and other agents. |
| [openai.yaml](openai.yaml) | Optional OpenAI/Codex display metadata; see the Codex setup note below. |
| [icon.svg](icon.svg) | Icon referenced by the optional display metadata. |
| [LICENSE](LICENSE) | MIT license. |

## Use

Download or clone the whole repository. Keep `SKILL.md`, `scenario-design.md`, and `quality-review.md` together in the same skill folder so their relative links continue to work.

For platforms that support Agent Skills, import or install that folder using the platform's skill workflow. For platforms that use another custom-agent format, follow [platform-adapters.md](platform-adapters.md).

### Optional Codex display metadata

The repository provides `openai.yaml` at the root as a configuration file. To enable this optional metadata in a Codex installation, create an `agents/` folder inside the installed skill folder and copy `openai.yaml` to `agents/openai.yaml`. Keep `icon.svg` in the skill folder's root; the icon paths in the configuration are relative to that root.

## Capabilities

The skill defines the presentation workflow. It does not bundle a PowerPoint generator, browser, or rendering engine. Editable PowerPoint, HTML, animation, interactive charts, and previews depend on the tools available in the agent environment. The platform notes describe setup approaches, not a claim that every platform has been tested.
