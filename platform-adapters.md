# Platform adapter notes

The portable source of truth is the root `SKILL.md` and the two documents under `references/`. Platform-specific metadata is optional and should not change the user's workflow requirements.

## Claude

For a Claude surface that supports custom Agent Skills, import the skill directory with its `SKILL.md` and referenced resources using that surface's current skill upload flow. Claude surfaces and configurations differ; check the available tools before promising editable PowerPoint, HTML, browsing, or rendering.

## Codex

Install or import the skill folder through the available Codex skill workflow. Keep `agents/openai.yaml` for OpenAI-specific display metadata. Other platforms can ignore it and use `SKILL.md` as the core instructions.

## WorkBuddy

Import the folder through WorkBuddy's current skill or marketplace workflow, preserving `SKILL.md` and its relative `references/` paths. Enterprise configurations may restrict skill creation or available tools.

## Doubao and other agents

Do not assume the agent accepts Agent Skills folders natively. If it accepts custom skill instructions, import the core instructions and references. Otherwise paste `SKILL.md` into its custom agent/system instruction field and attach both reference documents as knowledge files. Preserve all approval gates.

## Tool differences

A shared instruction folder does not make platform tools identical. Before promising output, check whether the active agent can read source files, create editable PowerPoint, generate HTML, render previews, browse sources, and attach downloadable files. Explain missing capabilities and offer a practical fallback. Keep intake, approval, evidence, and review rules consistent across adapters.
