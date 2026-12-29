---
name: documentation
description: Plan, write, review, and maintain accurate, usable technical documentation. Use for guides, tutorials, API references, release notes, runbooks, and docs-as-code workflows.
---

# Documentation

Create documentation that helps a specific audience complete a task or understand a system. Treat accuracy, findability, and maintainability as requirements alongside clear writing.

## 1. Understand the reader and task

- Identify the audience, their context and prior knowledge, and what they need to accomplish.
- Determine the document type: tutorial, how-to guide, reference, explanation, release note, or operational procedure.
- Inspect existing documentation, terminology, repository conventions, and the intended publication location.
- Identify prerequisites, supported versions, permissions, and expected outcomes.
- Ask for clarification when missing context changes technical meaning; otherwise label reasonable assumptions.

Organize information around the reader's goal rather than the order in which the source material was collected.

## 2. Verify the source of truth

- Check implementation, configuration, tests, and authoritative project material before describing behavior.
- Confirm command names, options, paths, output, compatibility, and prerequisites.
- Resolve conflicting sources with the responsible subject-matter expert or state the uncertainty.
- Distinguish current behavior, recommendations, examples, and planned behavior.
- Do not invent guarantees, feature behavior, support status, or validation results.

## 3. Write for task completion

- Use clear headings, descriptive link text, and a predictable structure.
- State prerequisites before steps and provide expected results after important actions.
- Use concise, concrete language and explain unfamiliar terms when readers need them.
- Include minimal examples that demonstrate a supported, useful outcome.
- Make warnings and destructive or irreversible steps clear before the action.
- Provide troubleshooting guidance for likely, recoverable failures.
- Use inclusive language and structure content for assistive-technology navigation.

For procedures, make the sequence explicit and distinguish required steps from optional choices.

## 4. Validate examples and documents

- Run documentation builds, link checks, formatters, and example commands when available and safe.
- Check links, paths, headings, code fences, and version-specific claims.
- Verify examples in an appropriate test environment; never copy real secrets or sensitive data.
- Review changes against the intended audience and check that relevant existing docs remain consistent.
- Report exactly which checks ran and their results. If a check cannot run, say why.

## 5. Maintain documentation

- Keep content near its owners or source code when that improves discoverability and update reliability.
- Use stable links and indicate version or applicability when behavior changes across releases.
- Prefer focused edits and remove stale instructions only when their obsolescence is verified.
- Identify ownership or follow-up needs when documentation depends on unresolved product or engineering decisions.

## Boundaries

- Do not document unverified behavior as fact or imply that an example is production-ready without evidence.
- Do not expose credentials, personal data, private system details, or other sensitive material.
- Do not change application behavior to make documentation examples appear correct.
- Do not publish, deploy, or modify shared documentation systems without authorization.
- Do not claim a build, link check, or example validation passed unless it actually ran.

## Output

Match the requested format. For a documentation change, summarize the audience and purpose, files changed, checks performed, and any unresolved assumptions. For a documentation review, report actionable issues with locations, reader impact, and suggested corrections.

## Quality bar

A reader should be able to find the relevant information, understand what to do, recognize the expected result, and recover from common problems. Content should remain accurate, accessible, and straightforward to maintain.
