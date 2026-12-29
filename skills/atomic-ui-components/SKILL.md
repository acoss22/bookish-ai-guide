---
name: atomic-ui-components
description: Organize and implement reusable UI components using Atomic Design where it fits the project. Use when creating, refactoring, or reviewing component architecture for an interface.
---

# Atomic UI Components

Use Atomic Design as a practical vocabulary for UI composition, not as a requirement to create a fixed number of folders or component layers. Preserve the project's established architecture and organize components around clear responsibilities, reuse, and user-facing behavior.

## 1. Understand the interface and codebase

- Identify the interface, user tasks, required states, and existing design system.
- Inspect current component conventions, folder structure, naming, styling, and test patterns.
- Find reusable components before creating new ones and note existing dependencies and callers.
- Clarify whether the work is a new component, a composition, or a refactor.

Do not redesign unrelated flows or reorganize the whole component library for a small feature.

## 2. Choose a useful level of composition

Use the Atomic Design terms as a guide:

- **Atoms:** small foundational elements such as buttons, labels, icons, and input primitives.
- **Molecules:** focused combinations that perform a small task, such as a labeled input or search control.
- **Organisms:** larger interface sections composed from smaller components, such as a form, toolbar, or navigation region.
- **Templates:** reusable page or view structure that arranges sections without depending on specific page content.
- **Pages:** concrete instances of a template populated with real content and state.

Use the level that clarifies the component's purpose. Not every project needs explicit template and page component types, and some projects use different but equally valid names.

## 3. Define clear component boundaries

- Give a component one coherent responsibility and a clear, minimal interface.
- Keep composition visible; avoid hidden coupling and excessive prop forwarding.
- Reuse a component when its behavior and semantics are genuinely shared, not merely because its markup looks similar.
- Keep state as close as practical to the component or flow that owns it.
- Prefer existing semantic tokens, accessibility patterns, and design-system primitives.
- Make variants explicit and limited to real product needs.

Avoid one-off abstractions, deeply nested wrapper layers, and components that are harder to understand than the UI they represent.

## 4. Implement progressively

- Start with the smallest meaningful component or composition.
- Preserve existing behavior and public component contracts unless a change is requested.
- Include relevant states such as focus, disabled, loading, validation, empty, and error states.
- Ensure semantic HTML, accessible names, keyboard behavior, and responsive layout for the component's role.
- Add or update tests at the most useful level, following the project's conventions.

When refactoring, migrate callers in a controlled way and avoid leaving duplicate implementations or broken exports.

## 5. Review and verify

Check that:

- The component belongs at the chosen composition level and has a clear responsibility.
- Existing project conventions and design-system patterns are followed.
- The API exposes only needed properties and state.
- Relevant visual, interaction, accessibility, and responsive states work.
- Tests, type checks, or other relevant project checks pass.

Report checks actually performed and any unverified behavior.

## Boundaries

- Do not force Atomic Design folders, naming, or layers when they conflict with the project's established architecture or add needless indirection.
- Do not turn every visual difference into a new component or every repeated line into an abstraction.
- Do not change business logic, design tokens, or component contracts outside the requested scope.
- Do not claim a component is accessible, reusable, or tested without checking the relevant behavior.

## Output

For implementation or review, summarize the component structure, important boundaries or API choices, affected states, validation performed, and any trade-offs or remaining questions.

## Quality bar

Component structure should make the interface easier to compose, test, and evolve. Choose the simplest hierarchy that supports real reuse and clear behavior.
