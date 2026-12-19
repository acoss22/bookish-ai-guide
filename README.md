# Bookish AI Guide

**Reusable templates for agentic AI systems, agent definitions, skills, workflows, and reference patterns.**

Bookish AI Guide helps teams design specialized, reliable AI assistants with clear responsibilities, reusable capabilities, and consistent quality standards.

## Repository purpose

This repository is a growing collection of:

- **Agent blueprints** for defining roles, goals, boundaries, and deliverables
- **Skill templates** for reusable expertise, methods, rules, and quality criteria
- **Workflow patterns** for coordinating agents and skills across complex tasks
- **Reference examples** for applying the templates to real-world use cases

## Agents vs. skills

An **agent** defines *who* performs the work. A **skill** defines *how* the work should be performed.

| | Agent | Skill |
| --- | --- | --- |
| **Purpose** | Defines a role and responsibilities | Provides a specialized capability |
| **Answers** | “Who should handle this?” | “How should this be done?” |
| **Contains** | Goals, boundaries, decision-making, deliverables | Methods, rules, standards, references |
| **Reuse** | Reused across assignments | Reused across different agents |

For example, a frontend developer agent can use the same UI design skill that an independent UI designer agent uses. The skill provides consistent expertise without conflating it with the agent’s overall role.

## Example structure

```text
bookish-ai-guide/
├── README.md
├── agent-skill-blueprints/
│   ├── agents/
│   │   └── ui-designer.md
│   └── skills/
│       ├── ui-design.md
│       └── accessibility.md
└── workflows/
```

> **Note:** The example structure represents the repository’s intended organization. Templates are added incrementally as the collection grows.

## Core components

### Agent blueprint

An agent blueprint should describe:

- Its purpose and primary responsibility
- The problems it is designed to solve
- Decision-making approach and boundaries
- Required inputs and expected deliverables
- Skills or tools it can use
- Success criteria and quality expectations

### Skill blueprint

A skill blueprint should describe:

- The capability or discipline it provides
- Relevant principles and methodology
- Rules, constraints, and quality standards
- Accessibility or security considerations
- References and examples
- A clear set of checks or validation steps

## Suggested workflow

1. Define the task and desired outcome.
2. Create or select an appropriate agent blueprint.
3. Attach focused skills for specialized capabilities.
4. Define the workflow, inputs, and handoffs.
5. Test outputs against explicit quality criteria.
6. Refine the templates as use cases evolve.

## Contributing

Contributions are welcome. Add a new template when it:

- Solves a repeatable problem
- Clearly separates agent responsibilities from reusable skills
- Includes practical guidance rather than generic advice
- Defines boundaries, inputs, outputs, or quality checks
- Uses consistent structure and terminology

Keep new additions focused, readable, and easy to adapt to different projects.
