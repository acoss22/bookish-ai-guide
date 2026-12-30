# Hi, welcome to this AI guide!

**Author** · Ana Sequeira | **Version** · 1.0.0

I used AI to help write this guide and code the app in this repository.

This AI guide walks you through reusable AI agents, skills, workflows, model guidance, and reference templates for building specialized, reliable AI assistants.

This project includes UX Specialist, UI Designer, Full-Stack Software Engineer, Cybersecurity Engineer, QA Engineer, DevOps Engineer, Site Reliability Engineer, Technical Writer, and Prompt Engineer agents, plus reusable UI Design, Code Review, Testing, Accessibility, Security Review, Documentation, Operational Reliability, Prompting, and Atomic UI Components skills. The design content is intentionally independent of any framework, product, or visual style.

<details>
<summary>Table of contents</summary>

1. [What an agent and a skill do](#what-an-agent-and-a-skill-do)
2. [AI main concepts](#ai-main-concepts)
3. [Included blueprints for AI Agents](#included-blueprints-for-ai-agents)
4. [Prompting](#prompting)
5. [Repository layout](#repository-layout)
6. [Build a custom skill](#build-a-custom-skill)
7. [Workflows](#workflows)
8. [AI companies](#ai-companies)
   - 8.1 [Full AI Company Directory](#full-ai-company-directory)
   - 8.2 [North America](#north-america)
     - 8.2.1 [OpenAI](#openai)
     - 8.2.2 [Anthropic](#anthropic)
     - 8.2.3 [Cohere](#cohere)
     - 8.2.4 [Google Gemini](#google-gemini)
     - 8.2.5 [Microsoft Copilot](#microsoft-copilot)
     - 8.2.6 [Perplexity](#perplexity)
     - 8.2.7 [Grok](#grok)
   - 8.3 [Europe](#europe)
     - 8.3.1 [Mistral AI](#mistral-ai)
     - 8.3.2 [Proton Lumo](#proton-lumo)
     - 8.3.3 [Euria](#euria)
     - 8.3.4 [GreenPT](#greenpt)
     - 8.3.5 [Aleph Alpha (Luminous & Pharia)](#aleph-alpha-luminous-pharia)
   - 8.4 [Asia](#asia)
     - 8.4.1 [DeepSeek](#deepseek)
     - 8.4.2 [Moonshot AI (Kimi)](#moonshot-ai-kimi)
     - 8.4.3 [Qwen / Alibaba](#qwen-alibaba)
     - 8.4.4 [AI21 Labs (Israel)](#ai21-labs-israel)
     - 8.4.5 [Moreh (South Korea)](#moreh-south-korea)
     - 8.4.6 [Key Chinese AI Models](#key-chinese-ai-models)
9. [Cloud AI companies](#cloud-ai-companies)
10. [AI Personal Assistants](#ai-personal-assistants)
11. [Other AI providers](#other-ai-providers)
12. [Working with agents and skills](#working-with-agents-and-skills)
13. [Other tools or manual use](#other-tools-or-manual-use)
14. [Design philosophy](#design-philosophy)
15. [Sources and inspiration](#sources-and-inspiration)
16. [Project status](#project-status)
17. [Glossary](#glossary)

</details>

## What an agent and a skill do

| Artifact | Responsibility | Use when |
| --- | --- | --- |
| [Agent](agentic-ai.html) | Defines a specialist's role, responsibilities, boundaries, and expected deliverables. | A dedicated specialist should own or independently review a task. |
| [Skill](skills.html) | Defines a reusable method, standards, decision criteria, and supporting resources. | Any agent needs that capability, including an agent with a different role. |
| Project instructions | Provide local conventions, project constraints, and preferred ways of working. | All relevant work must respect project-specific rules. |

An agent is not merely a long skill, and a skill does not need its own agent. Agents can use several skills, and one skill can be applied by several agents. The host decides whether to load instructions into the current agent or delegate to another agent.

## AI main concepts

**Artificial intelligence (AI)** is the broad field of building computer systems that perform tasks such as recognizing patterns, understanding language, making predictions, or generating content. **Machine learning (ML)** is one approach within AI: a system learns patterns from examples rather than relying only on rules written by a programmer. **Deep learning** is a kind of ML that uses neural networks with many layers.

### Neural networks and the brain

An artificial neural network is made of connected mathematical units arranged in layers. Each unit combines input values using adjustable weights, then passes a result to the next layer. During training, the system adjusts those weights to improve its outputs on examples.

The name and basic inspiration come from the way biological neurons connect and pass signals, but the similarity is limited: artificial units are simple calculations, not realistic brain cells. A neural network is not a digital brain, and using one does not by itself imply human-like understanding or consciousness.

### How a neural network processes an image

Imagine a neural network that reads a handwritten digit. Here’s how it turns a picture into a prediction.

#### The Input Layer

The input layer holds the numbers that describe the example. For a 28 × 28 grayscale image, that’s 784 numbers, one for each pixel. Each number tells the network how light or dark that pixel is.

#### The Hidden Layers

Each hidden layer combines values from the previous layer using **weights** learned during training. An **activation function** then transforms each result before passing it on. Early layers might detect short strokes and curves. Later layers might combine them to recognize a loop, a useful clue when telling a 3 from an 8.

#### The Output Layer

The output layer produces the prediction. For digit recognition, it can give a probability for each digit from 0 to 9. If the network assigns 80% to 8, 15% to 3 and 5% to the other digits combined, it predicts 8.

#### How the Network Learns

During **training**, the network compares its prediction with the correct digit. A **loss function** measures the error. **Backpropagation** calculates how changing each weight would affect the loss, and an **optimizer** uses that information to update the weights. Using the trained network to predict a digit in a new image is called **inference**.


### How neural networks relate to AI

Neural networks are one family of AI models, not a synonym for AI. Many current systems—including image recognition and large language models—use deep neural networks; other AI methods do not. In a neural network layer, many calculations can also run at the same time on hardware such as GPUs. This computational parallelism helps process large models and datasets, and is distinct from the loose analogy to biological brains.

## Included blueprints for AI Agents

See the [Agentic AI page](agentic-ai.html) for all agent profiles and their complete role definitions.
See the [Skills page](skills.html) for the full reusable skill guides and their UI Design references.

- [DevOps Engineer agent](agents/devops-engineer.md): improves CI/CD, infrastructure automation, deployment workflows, and developer platforms.
- [Site Reliability Engineer agent](agents/site-reliability-engineer.md): focuses on production reliability, observability, service objectives, and incident readiness.
- [Technical Writer agent](agents/technical-writer.md): creates and maintains accurate, audience-focused technical documentation.
- [Prompt Engineer agent](agents/prompt-engineer.md): designs, reviews, and refines clear, reusable prompts and evaluation criteria.
- [UX Specialist agent](agents/ux-specialist.md): focuses on user needs, journeys, information architecture, and usability evaluation.
- [UI Designer agent](agents/ui-designer.md): owns the design assignment, selects the mode, respects scope, and returns a usable deliverable.
- [Full-Stack Software Engineer agent](agents/fullstack-software-engineer.md): implements, debugs, reviews, and extends web applications across the stack.
- [Cybersecurity Engineer agent](agents/cybersecurity-engineer.md): provides defensive security review, threat modeling, and remediation within authorized scope.
- [QA Engineer agent](agents/qa-engineer.md): plans and validates tests, improves regression coverage, and reports evidence-based defects.
- [UI Design skill](skills/ui-design/SKILL.md): supplies the repeatable workflow for usability, visual design, interaction, responsive behavior, accessibility, design systems, and review. GitHub Copilot's project-ready copy is in [`.github/skills/ui-design/`](https://github.com/acoss22/bookish-ai-guide/tree/main/.github/skills/ui-design).
- [Code Review skill](skills/code-review/SKILL.md): provides an evidence-based workflow for reviewing code changes for correctness, regressions, and maintainability.
- [Testing skill](skills/testing/SKILL.md): provides risk-based guidance for test strategy, meaningful test cases, reliable automation, and reporting results.
- [Accessibility skill](skills/accessibility/SKILL.md): provides practical guidance for inclusive design, WCAG evaluation, and accessible remediation.
- [Security Review skill](skills/security-review/SKILL.md): provides defensive, evidence-based guidance for authorized security reviews and safe remediation.
- [Documentation skill](skills/documentation/SKILL.md): guides accurate, task-oriented documentation and docs-as-code validation.
- [Operational Reliability skill](skills/operational-reliability/SKILL.md): guides service objectives, observability, resilience, recovery, and safe incident readiness.
- [Prompting skill](skills/prompting/SKILL.md): guides prompts that clearly state goal, context, output, and boundaries.
- [Atomic UI Components skill](skills/atomic-ui-components/SKILL.md): guides reusable component composition with Atomic Design where it fits the project's architecture.
- [OpenAI model guide](models/openai.md): explains when to choose GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra, or GPT-6 Luna.
- [Accessibility reference](skills/ui-design/references/accessibility.md): provides focused WCAG 2.2 AA checks and evidence guidance for UI work.
- [Review checklist](skills/ui-design/references/review-checklist.md): criteria, severity, findings, and verification.
- [Example project instructions](examples/AGENTS.md): optional project-specific routing example; adapt rather than overwrite existing instructions.
- [Example prompts and evaluation rubric](examples/ui-design-workflow.md): agent-plus-skill, skill-only, review, and negative-trigger scenarios.

## Prompting

Start with the result you need. For larger tasks, include the parts that matter:

- **Goal:** What should ChatGPT do?
- **Context:** What information or sources will help?
- **Output:** What format, length, or level of detail do you need?
- **Boundaries:** What must stay unchanged? What should ChatGPT avoid or check with you before it acts?

Use only the parts that are useful; a short prompt is often enough. Review the response and refine it with a specific follow-up. For the full workflow, see the [Prompting skill](skills/prompting/SKILL.md) and [OpenAI's prompting guide](https://learn.chatgpt.com/docs/prompting).

## Repository layout

```text
agent-skill-blueprints/
├── README.md
├── README.html
├── agentic-ai.html
├── skills.html
├── ai-companies.html
├── ai-company-directory.html
├── openai.html
├── anthropic.html
├── cohere.html
├── deepseek.html
├── google-gemini.html
├── microsoft-copilot.html
├── perplexity.html
├── moonshot-ai.html
├── kimi.html (legacy redirect)
├── mistral-ai.html
├── grok.html
├── lumo.html
├── euria.html
├── greenpt.html
├── qwen.html
├── ai21-labs.html
├── moreh.html
├── site.css
├── .github/
│   ├── skills/
│   │   └── ui-design/
│   │       ├── SKILL.md
│   │       └── references/
│   │           ├── accessibility.md
│   │           └── review-checklist.md
│   └── workflows/
│       └── pages.yml
├── agents/
│   ├── cybersecurity-engineer.md
│   ├── devops-engineer.md
│   ├── fullstack-software-engineer.md
│   ├── qa-engineer.md
│   ├── site-reliability-engineer.md
│   ├── technical-writer.md
│   ├── prompt-engineer.md
│   ├── ux-specialist.md
│   └── ui-designer.md
├── skills/
│   ├── ui-design/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── accessibility.md
│   │       └── review-checklist.md
│   ├── code-review/
│   │   └── SKILL.md
│   ├── accessibility/
│   │   └── SKILL.md
│   ├── security-review/
│   │   └── SKILL.md
│   ├── documentation/
│   │   └── SKILL.md
│   ├── operational-reliability/
│   │   └── SKILL.md
│   ├── prompting/
│   │   └── SKILL.md
│   ├── atomic-ui-components/
│   │   └── SKILL.md
│   └── testing/
│       └── SKILL.md
├── models/
│   └── openai.md
├── integrations/
│   ├── copilot/
│   │   └── README.md
│   └── codex/
│       └── ui-designer.toml
└── examples/
    ├── AGENTS.md
    └── ui-design-workflow.md
```

The `agents/` directory contains canonical, platform-neutral role definitions, not OpenAI-exclusive agents. Keep shared role documents there and put host-specific setup guidance or adapters under `integrations/`. The `skills/` folders follow the open Agent Skills specification. Agents can be adapted to compatible hosts, though platform-specific configuration may be required.

## Build a custom skill

A skill is a reusable workflow for a capability that may be needed by more than one agent. Start with a repeatable task and clear activation conditions; keep role, persona, and broad ownership in an agent definition instead.

1. Create a folder such as `skills/my-skill/` with a `SKILL.md` file.
2. Add frontmatter with a unique, lowercase, hyphenated `name` and a `description` that says what the skill does and when to use it.
3. Write concise, actionable instructions: the workflow, decision criteria, important boundaries, and expected output.
4. Put substantial supporting material in nearby `references/`, `scripts/`, or `assets/` directories and link to it from `SKILL.md`. Keep the main instructions focused.
5. Test the skill with representative requests that should activate it and nearby requests that should not. Check whether the instructions produce the intended result, then refine the description and workflow.
6. Add the skill to the README and available-skills catalog, and update relevant agents to point to it.

Minimal starting point:

```markdown
---
name: my-skill
description: Help with [capability]. Use when [specific task or trigger].
---

# My Skill

## Workflow

1. Establish the task and relevant context.
2. Apply the method and check the result.
3. Report the outcome, evidence, and limitations.
```

See the [Agent Skills specification](https://agentskills.io/specification) for the portable skill format.

## Workflows

A workflow describes how to move from a goal to a reviewed outcome. It can coordinate several agents and skills in sequence; it does not have to be an automated pipeline. An agent defines a role, and a skill defines a reusable method. A workflow defines which roles and methods to apply, in what order, and what condition allows each phase to continue.

A useful workflow specifies:

- **Goal and start conditions:** What request starts it, what information is required, and what “done” means.
- **Phases and ownership:** Which agent or person handles each step, which skills apply, and what artifact or decision is handed off.
- **Boundaries and approvals:** What may happen automatically, what requires human review, and what must not change.
- **Validation:** How to check the output against the goal and report evidence, failures, and unknowns.
- **Recovery:** What can be rolled back, who can do it, and what to do if a phase fails or cannot be safely reversed.

For example, a feature workflow might have the Full-Stack Engineer inspect the request and propose a plan, wait for a human to approve it, implement the approved scope using relevant skills, and hand the change to QA for validation. A human then reviews the result before merge or deployment. The workflow should define the acceptance checks and a recovery path before any consequential change.

Where a platform supports plugins, these blueprints can also be extended with tool or service integrations. Keep plugin permissions scoped and make consequential external actions explicit.

## AI companies

Browse provider-specific notes using the tabs on the [AI Companies page](ai-companies.html).

### Full AI Company Directory

Browse the larger [country-by-country AI company directory](ai-company-directory.html), which consolidates repeated entries from the supplied source list.

### North America

#### OpenAI

**Country of origin:** United States (USA). **Continent:** North America.

Explore the dedicated [OpenAI guide](openai.html) for ChatGPT, Codex, model guidance, permissions, and pricing, with links to official documentation.

#### Anthropic

**Country of origin:** United States (USA). **Continent:** North America.

Explore the dedicated [Anthropic / Claude guide](anthropic.html) for Claude Code, model choices, API pricing, and official documentation.

#### Cohere

**Country of origin:** Canada. **Continent:** North America.

Cohere builds foundational models and enterprise AI solutions; it says it was founded in Toronto in 2019. See the [Cohere guide](cohere.html), [official site](https://cohere.com/), [about page](https://cohere.com/about), or [developer documentation](https://docs.cohere.com/).

#### Google Gemini

**Country of origin:** United States (USA) — Google. **Continent:** North America.

The [Google Gemini page](google-gemini.html) is a placeholder; product, model, pricing, and integration details will be added later.

#### Microsoft Copilot

**Country of origin:** United States (USA) — Microsoft. **Continent:** North America.

The [Microsoft Copilot page](microsoft-copilot.html) is a placeholder; product, model, pricing, and integration details will be added later.

#### Perplexity

**Country of origin:** United States (USA) — Perplexity AI. **Continent:** North America.

The [Perplexity page](perplexity.html) is a placeholder; product, model, pricing, and integration details will be added later.

#### Grok

**Organization:** xAI. **Country of origin:** United States. **Continent:** North America.

Grok is an AI assistant and model family from xAI. See the [Grok guide](grok.html), [xAI](https://x.ai/), and [Grok](https://grok.com/).

### Europe

#### Mistral AI

**Country of origin:** France. **Continent:** Europe.

Mistral AI develops AI models, developer services, and assistant products including [Le Chat](https://chat.mistral.ai/). Visit the [Mistral AI guide](mistral-ai.html), [official site](https://mistral.ai/), or [documentation](https://docs.mistral.ai/).

#### Proton Lumo

**Organization:** Proton. **Country of origin:** Switzerland. **Continent:** Europe.

Lumo is Proton's confidential AI chat assistant. See the [Lumo guide](lumo.html) or [official Lumo page](https://proton.me/lumo).

#### Euria

**Organization:** Infomaniak. **Country of origin:** Switzerland. **Continent:** Europe.

Euria is Infomaniak's sovereign AI assistant. Infomaniak highlights privacy and says Euria's energy is used to heat homes. See the [Euria guide](euria.html) or [official Euria page](https://euria.infomaniak.com/).

#### GreenPT

**Organization:** GreenPT BV. **Country of origin:** Netherlands. **Continent:** Europe.

GreenPT is a European AI platform offering chat, meetings, and developer APIs. Its site emphasizes EU-based data processing and reporting energy use and CO₂ per response. See the [GreenPT guide](greenpt.html), [official site](https://greenpt.ai/), [about page](https://greenpt.com/about), or [developer documentation](https://docs.greenpt.ai/).

#### Aleph Alpha (Luminous & Pharia)

**Country of origin:** Germany. **Continent:** Europe.

Aleph Alpha's earlier offerings include the Luminous model family and Pharia products. Its current model pages highlight Bienenelfe 1.1, described as fluent in German and English. Aleph Alpha also announced that its business combination with Cohere completed on December 23, 2026. See the [official model overview](https://aleph-alpha.com/models-overview/), [Bienenelfe 1.1](https://aleph-alpha.com/bienenelfe/), and [combination announcement](https://aleph-alpha.com/en/blog/cohere-and-aleph-alpha-complete-business-combination/).

### Asia

#### DeepSeek

**Country of origin:** China. **Continent:** Asia.

The [DeepSeek page](deepseek.html) is reserved for provider information; product, model, pricing, and integration details will be added later.

#### Moonshot AI (Kimi)

**Country of origin:** China. **Continent:** Asia.

Moonshot AI develops the Kimi assistant and model family; Kimi is a product, not a separate company. Visit [Moonshot AI](https://www.moonshot.ai/), [Kimi](https://www.kimi.ai/), or the [Kimi API platform](https://platform.kimi.ai/). The former [Kimi guide URL](kimi.html) redirects to the combined profile.

#### Qwen / Alibaba

**Organization:** Alibaba Cloud / Alibaba Group. **Country of origin:** China. **Continent:** Asia.

Qwen is Alibaba Cloud's family of large language and multimodal models, and Alibaba's Qwen app provides an AI assistant. See the [Qwen guide](qwen.html), [Qwen chat](https://qwen.ai/), [Alibaba Cloud Qwen page](https://www.alibabacloud.com/en/solutions/generative-ai/qwen), or [Alibaba Group](https://www.alibabagroup.com/en-US/about-alibaba).

#### AI21 Labs (Israel)

**Country of origin:** Israel. **Continent:** Asia.

AI21 Labs develops enterprise AI systems, including the Jamba family of open models and AI21 Maestro. See the [AI21 Labs guide](ai21-labs.html), [official site](https://www.ai21.com/), or [developer documentation](https://docs.ai21.com/).

#### Moreh (South Korea)

**Country of origin:** South Korea. **Continent:** Asia.

Moreh develops software for AI inference across heterogeneous accelerators. Its official history notes that the company incorporated its headquarters in the United States in 2021. See the [Moreh guide](moreh.html) or [official site](https://moreh.io/).

#### Key Chinese AI Models

- **ERNIE (Baidu):** Baidu's model family; see the [ERNIE assistant](https://chat.baidu.com/).
- **Qwen (Alibaba):** Alibaba Cloud's large language and multimodal model family; see the [Qwen guide](qwen.html).
- **Hunyuan (Tencent):** Tencent's generative AI model family; see [Tencent Hunyuan](https://hunyuan.tencent.com/).
- **GLM (Zhipu AI / Z.ai):** Zhipu AI's GLM model family; Z.ai's assistant currently identifies GLM-5.3-Flash as its underlying model. See [Z.ai](https://z.ai/).
- **Kimi (Moonshot AI):** Moonshot AI's model and assistant family; see the [Moonshot AI guide](moonshot-ai.html).

## Cloud AI companies

Cloud platforms that provide hosted AI models and services:

- [AWS Bedrock (Amazon Bedrock)](https://aws.amazon.com/bedrock/) — United States, North America

## AI Personal Assistants

This section lists personal-assistant products separately from the provider guides:

- Muse
- [Grok bot (xAI)](grok.html)
- [ChatGPT Dot](openai.html#chatgpt-dots)
- [Lumo (Proton)](lumo.html)
- [Euria (Infomaniak)](euria.html)
- [GreenPT Chat](greenpt.html)
- [Qwen Chat (Alibaba)](qwen.html)
- [CamoCopy](https://www.camocopy.com/)
- [xPrivo](https://www.xprivo.com/)
- [Siri AI (Apple)](https://www.apple.com/apple-intelligence/)

## Other AI providers

Add a subsection here for each additional AI provider, adapting the topics to its products and tools.

### Provider name

- **Products and models:** Add relevant product or model guidance.
- **Tools and integrations:** Add setup or usage instructions.
- **Official references:** Add links to the provider's documentation.

## Working with agents and skills

A human sets the goal, scope, and approval boundaries. The agent can investigate, plan, and do the authorized work; the human reviews important decisions and the final result. Skills provide repeatable methods, while the agent applies them to the task.

For complex, multi-step, or consequential work:

1. **Set direction:** State the goal, relevant context and sources, success criteria, and boundaries. Clarify what must remain unchanged.
2. **Plan first:** Ask the agent to inspect the available information and propose a plan, including dependencies, risks, checks, and recovery. Do not treat “then” as implicit permission: define the condition that allows the next phase to begin.
3. **Review and approve:** Check that the plan meets the goal and that the agent has the information and access it needs. Approve the plan and scope before delegating execution. If information or authority is missing, have the agent ask rather than guess or proceed.
4. **Execute within scope:** The agent should report blockers and unexpected risks. Require human approval before actions that publish, deploy, affect shared or production systems, or are difficult to reverse.
5. **Verify and review:** Ask for the changed files or artifacts, checks actually performed, results, remaining risks, and a concise explanation of how the outcome meets the success criteria. Review the result before relying on or sharing it.
6. **Recover if needed:** Before work that changes state, ask the agent to explain what can be rolled back, how, by whom, and under what conditions. Confirm that a backup, checkpoint, or other recovery path is available. If the agent cannot safely roll back, it should stop before acting and propose a recovery plan for human approval.

For small, reversible tasks, a clear direct request may be enough; use the full plan-and-approval cycle when risk or uncertainty warrants it.

Example prompt:

> Use the ui-designer agent with the ui-design and accessibility skills. First propose a plan to redesign a language-learning dashboard for mobile and desktop. Prioritize lesson continuation, reuse existing tokens, and include accessible interaction states. Define the success criteria, information needed, validation, and rollback approach. Wait for my approval before making changes.

For routine work without delegation:

> Use the ui-design skill to improve this component's hierarchy, responsive layout, and accessible states. Preserve existing behavior.

## Other tools or manual use

The source layout in this repository is a distribution layout, not automatically a host's discovery directory. Copy the full skill folder, including its references. Do not overwrite existing project configuration or same-named skills without reviewing them. Run the platform-specific shell commands above from the root of this blueprint checkout and replace `TARGET` with the absolute path of your target project's root.

Use the full Markdown role instructions as the specialist's instructions and load the skill folder through the host's supported skill mechanism. Where no skills mechanism exists, include SKILL.md in the task context and provide the relevant reference files when requested. Map agent definitions to the tool's documented format rather than assuming this YAML activates delegation everywhere.

No additional tool permissions or connectors are declared. Rendering, browsing, testing, editing, and delegation depend on the host's actual capabilities and authorization.

For GitHub Copilot-specific setup guidance and official documentation links, see the [Copilot integration guide](integrations/copilot/README.md): [custom agents in VS Code](https://code.visualstudio.com/docs/agent-customization/custom-agents) and [Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills).

## Design philosophy

Make interfaces easy to understand before making them impressive. Favor familiar, consistent behavior, clear action hierarchy, accessible contrast, visible feedback, error prevention, and meaningful originality. Use the existing design system unless a justified change is within scope. Treat validation as evidence, not a formality.

When implementing UI components, prefer Atomic Design (atoms, molecules, organisms, templates, and pages) as an organization guideline. Follow the project's existing component architecture and avoid adding layers where they create unnecessary indirection.

## Sources and inspiration

The instructions in this repository are independently written. They are informed by:

- [Agent Skills specification](https://agentskills.io/specification)
- [Anthropic's official skills repository](https://github.com/anthropics/skills)
- [Anthropic frontend-design example](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [OpenAI Codex skills](https://developers.openai.com/codex/skills)
- [OpenAI Codex subagents](https://developers.openai.com/codex/subagents)
- [OpenAI Codex project instructions](https://developers.openai.com/codex/guides/agents-md)
- [Nielsen Norman Group usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)

## Project status

Version 1.0.0 is the first release of the Bookish AI Guide.

The example prompts are provided for evaluation, not as evidence of tested model behavior. Test in your intended platforms and projects before relying on output in production. Review changes in actual rendered interfaces and user flows.

Before publishing, choose a license for the repository (MIT or Apache-2.0 are common options for reusable templates), add a LICENSE file, and confirm any included third-party resources are permitted for redistribution. No third-party assets or copied skill text are included.

## Glossary

| Term | Definition |
| --- | --- |
| **Agent** | An AI assistant configured with a role, responsibilities, boundaries, and deliverables that uses task context and available tools to do work. |
| **`AGENTS.md`** | A Markdown file containing persistent project or user instructions for a coding agent. It provides context and conventions; it is not itself an agent or a workflow. |
| **Skill** | A reusable set of instructions for a specific capability, such as testing or accessibility, that an agent can apply when relevant. |
| **Workflow** | An ordered process that coordinates people, agents, and skills, with defined inputs, handoffs, approval points, and completion checks. |
| **Prompt** | A request that tells an AI what result is wanted, with relevant context, output expectations, and boundaries as needed. |
| **Plugin** | A platform-specific integration that can connect an assistant to tools or external services, subject to its permissions. |
| **Model** | The AI system selected to interpret context and generate a response or perform a task; available capabilities and settings vary. |
| **Sandbox** | A constrained execution environment that limits which local files, commands, or network resources an agent can access. |
| **Permission mode** | A setting that combines or selects access boundaries and approval behavior for agent actions. |
| **Dot** | ChatGPT's always-on agent feature for ongoing work; distinct from the portable agent definitions in this repository. |

For platform-specific terminology, see [OpenAI's Codex glossary](https://learn.chatgpt.com/docs/glossary).
