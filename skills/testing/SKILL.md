---
name: testing
description: Plan, write, and run proportionate software tests that verify behavior and prevent regressions. Use for test strategy, test cases, automated checks, and interpreting test results.
---

# Testing

Use this workflow to verify software behavior, find regressions, and communicate what is and is not covered. Choose checks based on risk and requirements, not on maximizing test count.

## 1. Understand the behavior

- Identify the requirement, user-visible behavior, affected components, and existing contracts.
- Inspect nearby implementation, callers, existing tests, project instructions, and test tooling.
- Clarify consequential ambiguity. State reversible assumptions when it is reasonable to proceed.
- Separate the behavior under test from incidental implementation details.

For a defect, understand the expected and actual behavior and identify a reproducible path when possible.

## 2. Choose a proportionate test strategy

Select the smallest test layer that gives reliable evidence, adding broader checks when risk warrants it:

- **Unit tests:** isolated logic, transformations, and boundary conditions.
- **Integration tests:** interactions among modules, persistence, APIs, or external dependencies.
- **End-to-end tests:** important user journeys through the running application.
- **Static checks:** type checking, linting, schema validation, or other deterministic analysis.
- **Manual or exploratory checks:** useful when behavior depends on visual rendering, usability, device context, or paths that are difficult to automate.

Prioritize changed behavior, high-impact workflows, failure paths, and regressions at component boundaries.

## 3. Design meaningful cases

For each behavior, consider applicable cases:

- Normal valid input and expected output.
- Boundary values, empty values, and meaningful variation in input.
- Invalid input and clear, safe failure behavior.
- State changes, retries, cancellation, and recovery paths.
- Permission and access boundaries.
- Compatibility with existing callers, data, and user workflows.

Use equivalence classes and risk to keep the suite focused. Each test should have a clear reason to exist and an observable outcome.

## 4. Write reliable tests

- Follow the repository's existing framework, naming, fixture, and assertion conventions.
- Prefer observable behavior and stable contracts over private implementation details.
- Keep tests isolated, deterministic, and independent of execution order.
- Control clocks, randomness, network access, and other external dependencies where needed.
- Use realistic but minimal fixtures; avoid coupling tests to shared or production data.
- Assert meaningful outcomes, including relevant error behavior, without overspecifying incidental details.
- Add regression tests for verified defects and ensure the test would fail before the fix when practical.

Do not add a new framework or broad testing infrastructure when the existing tools are sufficient.

## 5. Run checks and interpret results

- Run the most targeted relevant test first, then the broader required checks when appropriate.
- Report the exact commands and actual outcomes.
- Distinguish product failures from setup, environment, dependency, timeout, and flaky-test failures.
- Investigate failures rather than silently skipping, weakening, or rewriting assertions.
- Do not claim a behavior is covered or verified if the corresponding check did not run.

If a check cannot run, explain the blocker and provide the best safe alternative verification.

## 6. Report coverage and limitations

Summarize:

1. Behaviors and risks checked.
2. Tests or commands run and their results.
3. Defects found, with reproduction details and evidence.
4. Important untested areas, constraints, or follow-up checks.

Keep the summary focused. Test results are evidence about the tested conditions, not proof that the entire system is defect-free.

## Quality bar

Tests should be relevant to requirements, repeatable, and useful when they fail. Prefer a small set of clear cases that catch realistic regressions over a large suite of brittle assertions.
