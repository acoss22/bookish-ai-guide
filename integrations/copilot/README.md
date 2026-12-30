# GitHub Copilot integration

The role definitions in [`agents/`](../../agents/) are platform-neutral blueprints, not OpenAI-exclusive agents. Keep the canonical roles in that shared directory; create or adapt Copilot-specific files under the locations supported by your Copilot host.

For example, VS Code workspace custom agents use `.agent.md` files in `.github/agents/`. The source definitions here are Markdown role documents; check the custom-agent file reference for supported frontmatter and capabilities before adapting one.

The skills in [`skills/`](../../skills/) follow the open Agent Skills format. Copilot supports Agent Skills in supported experiences, but discovery locations and optional features can vary by host. Check the current documentation before installing a skill.

## Official documentation

- [Custom agents in VS Code](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [Custom agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)
- [Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)
