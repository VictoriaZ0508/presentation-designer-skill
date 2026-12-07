# Platform adapter notes

The portable source of truth is [SKILL.md](SKILL.md), [scenario-design.md](scenario-design.md), and [quality-review.md](quality-review.md). All three files are in the repository root. Keep them together in the same installed skill folder so the relative links in SKILL.md continue to work. Platform-specific metadata is optional and should not change the user's workflow requirements.

## Claude

For a Claude surface that supports custom Agent Skills, import the skill directory with its SKILL.md and both companion Markdown guides using that surface's current skill upload flow. Claude surfaces and configurations differ; check the available tools before promising editable PowerPoint, HTML, browsing, or rendering.

## Codex

Install or import the skill folder through the available Codex skill workflow. The optional [openai.yaml](openai.yaml) is supplied at the repository root. To enable Codex display metadata, create an agents/ folder inside the installed skill folder and copy openai.yaml to agents/openai.yaml. Keep [icon.svg](icon.svg) in the skill folder's root; the configuration uses ./icon.svg relative to that root. Other platforms can ignore this optional metadata and use SKILL.md as the core instructions.

## WorkBuddy

Import the folder through WorkBuddy's current skill or marketplace workflow. Keep SKILL.md, scenario-design.md, and quality-review.md together and preserve the links between them. Enterprise configurations may restrict skill creation or available tools.

## Doubao and other agents

Do not assume the agent accepts Agent Skills folders natively. If it accepts custom skill instructions, import the core instructions and companion guides. Otherwise paste SKILL.md into its custom agent/system instruction field and attach scenario-design.md and quality-review.md as knowledge files, provided that the agent supports those features. Preserve all approval gates.

## Tool differences

A shared instruction folder does not make platform tools identical. Before promising output, check whether the active agent can read source files, create editable PowerPoint, generate HTML, render previews, browse sources, and attach downloadable files. Explain missing capabilities and offer a practical fallback. Keep intake, approval, evidence, and review rules consistent across adapters. These notes describe setup approaches; they do not claim that the skill has been tested on every platform.
