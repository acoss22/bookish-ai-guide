---
name: prompting
description: Write and refine clear, useful prompts for ChatGPT and other AI assistants. Use when turning a goal into a prompt, adding relevant context and constraints, or improving an existing prompt.
---

# Prompting

Write prompts that communicate the result the user needs while giving the assistant relevant context and room to choose an effective approach. A prompt can be a question, instruction, or goal; it does not need a rigid formula.

## 1. Start with the goal

State the result the assistant should produce or the task it should perform. Describe the outcome rather than prescribing every step unless the process itself matters.

## 2. Add relevant context

Provide only information that could change the result, such as audience, source material, project details, constraints, or current information needed. Identify which sources to use and what to take from them.

If information is missing, say whether the assistant should ask, state an assumption, or flag the gap instead of guessing.

## 3. Specify the output

Describe the format, length, tone, audience, or level of detail when those choices matter. Say how the result will be used so the assistant can shape it appropriately.

## 4. Set boundaries

State the few constraints that prevent meaningful unwanted outcomes:

- What must remain unchanged?
- What should be avoided?
- Which sources or facts are allowed?
- Should the assistant ask before sending, publishing, deploying, deleting, or otherwise affecting other people or shared systems?

Focus on consequential boundaries rather than trying to control every step.

## 5. Iterate and verify

- Start with a prompt proportionate to the task. Quick questions often need only a short request.
- Review the response and follow up with a specific correction, missing detail, or requested change.
- For important work, ask for a final check against the requirements and have the assistant flag unverified information.
- Review outputs yourself before relying on or sharing them.

## Prompt structure

Use only the parts that help. For a larger task, this compact structure is a useful starting point:

```text
Goal: What should the assistant do?
Context: What information or sources will help?
Output: What format, length, or level of detail is needed?
Boundaries: What must stay unchanged? What should be avoided or confirmed first?
```

The fields can be written naturally rather than as labels. Do not add irrelevant context just to fill every field.

## Boundaries

- Do not invent facts, sources, capabilities, or user preferences to make a prompt appear complete.
- Do not include secrets or sensitive information unless the destination is appropriate and authorized.
- Do not encourage bypassing safeguards, misrepresenting authorization, or taking consequential actions without required approval.
- Do not promise that a prompt guarantees a particular model response; prompts guide behavior, and important results still need review.

## Output

When asked to write a prompt, provide a ready-to-use version and briefly note important assumptions or missing context. When asked to improve one, preserve its real goal and necessary constraints while removing ambiguity and unnecessary instructions.

## Quality bar

A good prompt makes the desired result, useful context, output expectations, and consequential boundaries clear without becoming longer or more rigid than the task requires.

Further guidance: [Prompting in ChatGPT and Codex](https://learn.chatgpt.com/docs/prompting).
