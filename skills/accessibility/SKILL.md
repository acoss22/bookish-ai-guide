---
name: accessibility
description: Design, implement, and evaluate accessible digital experiences. Use for accessibility reviews, inclusive interaction design, WCAG checks, and accessibility-focused remediation.
---

# Accessibility

Use this workflow to make digital experiences more perceivable, operable, understandable, and robust for people with different abilities and assistive technologies. Treat accessibility as part of the full user experience, not as a final checklist.

## 1. Establish context and scope

- Identify the product, platform, users, key tasks, and components or flows in scope.
- Check applicable legal, organizational, and platform requirements. For web work, use WCAG 2.2 Level AA as a default evaluation target when no other standard is specified.
- Inspect the rendered experience and relevant implementation, including existing accessibility patterns and project guidance.
- Clarify consequential unknowns and distinguish observed evidence from assumptions.

Do not treat a target standard as proof of compliance or a substitute for understanding user needs.

## 2. Evaluate the experience

Check the applicable areas below using both automated tools and manual evaluation:

- **Perceivable:** semantic structure, meaningful alternatives for non-text content, clear labels and instructions, sufficient contrast, and content that remains usable when enlarged or reflowed.
- **Operable:** complete keyboard access, visible and unobscured focus, logical focus order, adequate time, and alternatives to interactions that depend only on a pointer or motion.
- **Understandable:** consistent navigation and controls, clear language, predictable behavior, and helpful identification and recovery from input errors.
- **Robust:** valid semantics and accessible names, roles, and states that work with supported browsers and assistive technologies.

Evaluate the critical task path and representative states, including validation errors, dialogs, loading and status updates, disabled controls, and responsive layouts where relevant.

## 3. Apply practical checks

For web interfaces, consider these checks when applicable:

- Operate the complete task using only a keyboard; confirm focus is visible, ordered, and not trapped or obscured.
- Verify controls have programmatic names, roles, and states; headings and landmarks support navigation.
- Check text contrast against its actual background. WCAG AA generally requires 4.5:1 for normal text and 3:1 for large text; relevant non-text controls and indicators generally require 3:1.
- Confirm information and state are not conveyed by color, shape, sound, or animation alone.
- Test zoom and reflow, including narrow viewport widths; prevent loss of content or functionality and avoid unnecessary two-dimensional scrolling.
- Check form labels, instructions, error identification, focus handling, and recovery.
- Review motion and time limits; respect reduced-motion preferences and provide control or alternatives when needed.
- Where feasible, test representative flows with common screen readers and browser combinations relevant to the product.

These are focused checks, not an exhaustive substitute for the applicable success criteria.

## 4. Prioritize and recommend

For each issue, provide:

1. The affected screen, component, or task step.
2. The observed behavior and evidence, including assistive technology or setup when relevant.
3. The barrier and its likely user impact.
4. The applicable criterion or platform guidance when known.
5. A practical remediation and a way to verify the fix.

Prioritize blockers in essential tasks and barriers that prevent access to core content or functionality. Avoid prescribing a specific implementation unless it is needed to explain a reliable fix.

## 5. Verify remediation

- Recheck the affected path and relevant states after changes.
- Combine automated scans with keyboard, visual, and assistive-technology checks as appropriate.
- Record what was actually tested, the environment, and any remaining limitations.
- Do not equate a clean automated scan with accessibility or claim conformance without sufficient evaluation.

## Boundaries

- Do not claim that a product is fully accessible or WCAG-conformant based on partial checks.
- Do not infer a person's abilities, preferences, or needs without evidence.
- Do not remove semantic elements, keyboard behavior, or accessible names to achieve a visual effect.
- Do not treat automated tooling as a replacement for manual and user-centered evaluation.
- Do not change product behavior outside the requested scope; explain material accessibility risks and trade-offs.

## Output

Match the requested format. For a review, list prioritized findings with location, evidence, user impact, recommendation, and verification. For implementation or design, describe the accessible behavior and states. State what was tested and what remains unverified.

## Quality bar

Recommendations should improve task completion for a broad range of users, work across input methods, and be verifiable. Be specific about evidence and limitations, and treat accessibility as an ongoing product quality responsibility.
