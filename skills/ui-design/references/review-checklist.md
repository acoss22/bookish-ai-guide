# UI design review checklist

Inspect only criteria relevant to the task. Mark each checked item as pass, issue, not applicable, or unverified. Do not confuse a proposed improvement with a measured outcome.

| Area | Verify |
| --- | --- |
| Purpose | Primary user task is evident; irrelevant content does not compete with it. |
| Familiarity | Labels and interaction patterns match user expectations and platform conventions. |
| Consistency | Equivalent controls, terminology, spacing, and behavior match across the flow. |
| Recognition | Necessary choices, inputs, and context are visible or easy to retrieve. |
| Feedback | Loading, errors, empty states, outcomes, and progress are understandable. |
| Control | Users can navigate, cancel, recover, or reverse actions when appropriate. |
| Error prevention | Inputs have constraints and helpful validation; consequential actions are explicit. |
| Hierarchy | Reading order and action importance are conveyed through composition and type. |
| Typography | Text and labels are legible, untruncated where needed, and appropriate to the context. |
| Color | Semantically meaningful roles, distinguishable actions, and verified contrast. |
| Accessibility | Keyboard, focus, semantics, names, targets, reflow, status, and applicable criteria. |
| Responsiveness | Content and controls work across relevant viewport sizes and input types. |
| Completeness | Relevant component and flow states are designed and usable. |
| Design system | Components and semantic tokens are reused; deviations are justified. |
| Originality | Visual choices reflect the brief and do not imitate unauthorized designs. |
| Trust | No misleading controls, hidden consequences, manipulative patterns, or unsupported claims. |
| Content | Copy is clear, concise, consistent, and actionable. |
| Validation | Evidence, test coverage, unresolved risks, and limitations are recorded. |

## Finding format

- Location and evidence: screen, component, state, viewport, or source file.
- Impact: which task or user is affected and why.
- Severity: blocker (cannot complete a critical task), high (substantial barrier), medium (friction), low (minor polish).
- Recommendation: a specific change with a rationale.
- Verification: a reproducible check or acceptance condition.

Prioritize by impact and task criticality, not personal aesthetic preference. Mark uncertain findings as hypotheses and identify how to verify them.

Further reading: [Nielsen Norman Group's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) and the [WCAG 2.2 specification](https://www.w3.org/TR/WCAG22/).
