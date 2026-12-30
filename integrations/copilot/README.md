# GitHub Copilot integration

The role definitions in [`agents/`](../../agents/) are platform-neutral blueprints, not OpenAI-exclusive agents. Keep the canonical roles in that shared directory; create or adapt Copilot-specific files under the locations supported by your Copilot host.

For example, VS Code workspace custom agents use `.agent.md` files in `.github/agents/`. The source definitions here are Markdown role documents; check the custom-agent file reference for supported frontmatter and capabilities before adapting one.

The skills in [`skills/`](../../skills/) follow the open Agent Skills format. The portable UI Design skill is also available as a Copilot-ready project skill in [`.github/skills/ui-design/`](https://github.com/acoss22/bookish-ai-guide/tree/main/.github/skills/ui-design), including its reference files. The portable source remains in [`skills/ui-design/`](../../skills/ui-design/); keep the two copies in sync when changing the shared workflow.

In VS Code, open a fresh Copilot Chat in this repository and invoke `/ui-design`, or let Copilot select it when relevant. You can check the available skills or slash-command menu to confirm discovery; discovery does not guarantee automatic selection for every prompt. Locations and optional features can vary by Copilot host and version, so consult the current documentation.

## Official documentation

- [Custom agents in VS Code](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [Custom agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)
- [Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)
