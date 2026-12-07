# Presentation Designer Skill

A reusable, cross-platform workflow for designing professional presentations. It supports work reports, training, product launches, speeches, teaching, business presentations, product introductions, project reports, fundraising retrospectives, industry research, trend reports, and proposals.

## Files

- `SKILL.md`: portable core workflow and user-confirmation rules.
- `references/`: scenario patterns and a quality-review checklist.
- `adapters/`: platform-specific setup notes.
- `agents/openai.yaml`: optional OpenAI/Codex display metadata.

Import the skill folder when a platform supports the Agent Skills `SKILL.md` format. For platforms with a different custom-agent format, use `SKILL.md` as the source of truth and follow the relevant adapter note. Tool availability differs by platform; the skill does not itself provide PowerPoint, browsing, rendering, or HTML-generation tools.
