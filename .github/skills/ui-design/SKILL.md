---
name: ui-design
description: Design and evaluate usable, accessible, visually intentional interfaces. Use whenever a user asks GitHub Copilot to create, redesign, refine, or review a screen, component, responsive layout, navigation, interaction, visual system, or design handoff, even if they do not call it UI design.
---

# UI Design

Apply this workflow to a new design, redesign, component, or review. Scale the depth to the task. This skill is framework-independent and can be used by designers, frontend engineers, reviewers, and general-purpose agents.

## GitHub Copilot usage

- This copy lives in `.github/skills/ui-design/` for project-level skill discovery in GitHub Copilot for VS Code. The portable source is [`skills/ui-design/SKILL.md`](../../../skills/ui-design/SKILL.md); keep this copy and its bundled references in sync with that source.
- Invoke it with `/ui-design` in Copilot Chat, or let Copilot select it from the description when relevant. Skill discovery and automatic selection can vary by Copilot host and version.
- To verify discovery, open a fresh chat in this repository and check the available skills or slash-command menu. Seeing the skill there confirms discovery, not that it will be selected automatically for every prompt.

## Available skills

| Skill | File | Purpose |
| --- | --- | --- |
| `ui-design` | [skills/ui-design/SKILL.md](../../../skills/ui-design/SKILL.md) | Usability, visual design, interaction, responsive behavior, accessibility, design systems, and design review. |
| `code-review` | [skills/code-review/SKILL.md](../../../skills/code-review/SKILL.md) | Evidence-based review of code changes for correctness, regressions, and maintainability. |
| `testing` | [skills/testing/SKILL.md](../../../skills/testing/SKILL.md) | Risk-based test planning, reliable test cases, regression checks, and evidence-based results. |
| `accessibility` | [skills/accessibility/SKILL.md](../../../skills/accessibility/SKILL.md) | Inclusive interaction and content, practical accessibility evaluation, and remediation guidance. |
| `security-review` | [skills/security-review/SKILL.md](../../../skills/security-review/SKILL.md) | Defensive, evidence-based review of software changes and architecture. |
| `documentation` | [skills/documentation/SKILL.md](../../../skills/documentation/SKILL.md) | Accurate, task-oriented technical docs and docs-as-code validation. |
| `operational-reliability` | [skills/operational-reliability/SKILL.md](../../../skills/operational-reliability/SKILL.md) | SLOs, observability, resilience, recovery, and safe incident readiness. |
| `prompting` | [skills/prompting/SKILL.md](../../../skills/prompting/SKILL.md) | Clear, proportionate prompts that define goal, context, output, and boundaries. |
| `atomic-ui-components` | [skills/atomic-ui-components/SKILL.md](../../../skills/atomic-ui-components/SKILL.md) | Reusable UI component composition using Atomic Design where it fits the project. |

Each additional skill should be maintained in a separate `SKILL.md` file with a unique `name` in its YAML frontmatter. Keep supporting materials such as references, scripts, and assets alongside that skill.

## 1. Understand the problem

- Identify the intended users, context, platform, primary task, and success criteria.
- Inspect existing interfaces, components, design tokens, visual guidelines, and relevant project constraints when available.
- Clarify consequential unknowns; label assumptions for minor or reversible decisions.
- Identify the main action and the information a user needs before taking it. Do not let a visual concept obscure the task.

For a review, obtain the actual screen, relevant code, or a faithful description; identify what can and cannot be evaluated.

## 2. Establish the interaction structure

Map the essential user path and its alternate paths. Organize content by task importance and group related items. Make navigation and interactive elements discoverable.

- Use familiar terminology and recognizable platform conventions.
- Reuse the same label, component, behavior, and visual treatment for equivalent actions.
- Show relevant options and information when they are needed instead of relying on users to remember them.
- Make the system's current state and the result of actions clear.
- Keep users in control: support back, cancel, undo, recovery, or confirmation where appropriate.
- Prefer preventing errors to explaining them afterward. Preserve valid input when a submission fails.
- Reveal complexity progressively without concealing essential information or blocking expert workflows.

## 3. Define a purposeful visual direction

Identify a visual concept appropriate to the product, audience, brand, and content. For broad or ambiguous work, compare a small number of plausible concepts before selecting one. For routine work, use the existing visual system.

- **Hierarchy:** Use relative size, contrast, weight, position, and spacing to communicate importance.
- **Layout:** Establish alignment and rhythm; use grids and grouping to support reading order. Give important content enough space.
- **Typography:** Select legible type styles, a deliberate role-based scale, comfortable line length, and appropriate line spacing.
- **Color:** Use semantic roles for surfaces, text, borders, actions, focus, and status. Check foreground/background combinations instead of selecting colors in isolation.
- **Calls to action:** Make the primary next action recognizable through visual emphasis and a specific label. Distinguish secondary and destructive actions without relying on hue alone. Do not force a prominent CTA onto every screen.
- **Imagery:** Choose relevant, original or authorized assets that improve comprehension or reinforce the product identity. Avoid gratuitous decoration.
- **Motion:** Use motion to communicate relationships or feedback, not merely to add spectacle. Respect reduced-motion preferences.
- **Originality:** Avoid default template decisions that are unrelated to the brief. Derive a recognizable identity from brand, content, audience, and purpose; retain familiar interaction affordances.

Use existing design tokens and components where possible. When implementing UI components, prefer Atomic Design (atoms, molecules, organisms, templates, and pages) as an organization guideline when it fits the project's architecture. Do not force extra layers or abstractions where they add unnecessary indirection. If creating a system, establish named roles for color, typography, spacing, radius, elevation, and motion; document their use rather than scattering values across components.

## 4. Specify interactions, states, and content

Define the behavior of controls, validation, navigation, and feedback.

For each relevant component or flow, consider default, hover, keyboard focus, active/pressed, selected, disabled, loading, empty, error, and success states. Include only applicable states, including permission-denied and offline states when relevant.

Use concise, user-facing language. Label controls with actions or destinations; avoid internal jargon. Explain errors clearly and give recovery steps. Make destructive actions explicit and proportionate to their consequences.

## 5. Design for accessibility and adaptation

For web interfaces, use WCAG 2.2 Level AA as the default target unless the project requires another standard. Use the [Accessibility skill](../../../skills/accessibility/SKILL.md) for detailed checks and limitations.

- Check rendered color contrast and avoid color-only meaning.
- Ensure keyboard access, visible focus, logical focus order, and accessible names.
- Preserve semantic structure and reading order across layouts.
- Support zoom, reflow, touch interaction, text expansion, and reduced motion.
- Use responsive layouts chosen for the content and context. Avoid assumptions about a fixed screen width.
- If localization is relevant, support longer strings, appropriate text direction, and locale-sensitive formatting.

For native platforms, follow their relevant accessibility and interaction guidance in addition to the general principles.

## 6. Review or implement

In design-only work, provide a concrete specification, wireframe, or annotated proposal. For implementation tasks, use the existing stack and component library, preserve application behavior, and avoid unrequested changes.

Before delivery, work through [review-checklist.md](references/review-checklist.md). If a browser or rendering environment is available, inspect the actual design at relevant viewport sizes and test the primary path, keyboard interactions, and representative states. Use accessibility tooling if available, complemented by manual checks.

Fix issues within scope and recheck affected states. If validation cannot be performed, state what remains unverified. For review-only tasks, leave source files unchanged and give prioritized, actionable findings.

## Output

Match the requested format. Include the important decisions, rationale, and actionable next steps. For a substantial design, record assumptions, structure, tokens/components, responsive and state behavior, accessibility requirements, and validation status. For a review, report location, evidence, impact, severity, remedy, and verification.
