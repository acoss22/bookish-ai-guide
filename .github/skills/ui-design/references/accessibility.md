# Accessibility reference

Use these checks for web UI work targeting WCAG 2.2 AA. This is a practical subset, not a complete conformance assessment. Check the applicable success criteria for the actual product and user flow.

## Color and visual perception

- Normal text: at least 4.5:1 contrast against its background; large text: at least 3:1. Applicable exceptions exist (1.4.3).
- Required visual information for identifying active UI controls, their relevant states, and meaningful graphics: at least 3:1 against adjacent colors, subject to exceptions (1.4.11).
- Communicate status and meaning using text, shapes, patterns, placement, or other cues in addition to color (1.4.1).
- Verify actual rendered colors, including opacity, overlays, gradients, theme variants, and interaction states. Do not assume a token or brand color is accessible everywhere.
- Prefer a clearly visible focus treatment. Check that the focused element is not entirely concealed by author-created content (2.4.7, 2.4.11).

## Interaction and semantics

- Make functionality operable by keyboard, without trapping focus (2.1.1, 2.1.2).
- Ensure focus order supports task completion and meaning (2.4.3).
- Use semantic elements and programmatically determinable names, roles, and values. Prefer native controls where possible (1.3.1, 4.1.2).
- Give inputs persistent, understandable labels and instructions. Identify errors and provide correction suggestions where applicable (3.3.1–3.3.3).
- Provide programmatically determinable status messages without unnecessarily moving focus (4.1.3).
- For modal dialogs, manage initial focus, focus containment, dismissal, and return of focus in accordance with the interaction pattern.
- Provide accessible alternatives to non-text content and alternatives to dragging when required (1.1.1, 2.5.7).
- Pointer targets should meet the WCAG 2.2 AA target-size minimum of 24 by 24 CSS pixels or satisfy an applicable exception, including sufficient spacing (2.5.8). Aim for larger targets when practical, especially for touch.

## Adaptive content

- Ensure text can be magnified to 200% without losing content or functionality where required (1.4.4).
- Verify reflow at the equivalent of 320 CSS pixels wide for vertically scrolling content, except where a two-dimensional layout is essential (1.4.10).
- Check user-applied text spacing without loss of content or functionality (1.4.12).
- Support reduced motion as a design best practice; provide required controls for qualifying moving or auto-updating content and avoid unsafe flashing (2.2.2, 2.3.1).

## Evidence and tools

Manually test representative flows using the keyboard. Inspect accessible names and roles in the browser accessibility tree when available. Run automated checks and examine their findings; they are not proof of complete accessibility.

Report the applicable criterion, observed evidence, impact, recommended remedy, and what was actually tested. Do not claim conformance solely from a static image, code inspection, or a passing automated scan.

Primary source: [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

Interaction patterns: [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/).
