---
name: operational-reliability
description: Improve service reliability through measurable objectives, actionable observability, resilience, and safe operational practices. Use for SLOs, alerting, readiness, capacity, and incident follow-up.
---

# Operational Reliability

Use this workflow to improve the reliability of a service as experienced by its users. Base decisions on service behavior and operational evidence; balance reliability with delivery speed, complexity, and cost.

## 1. Understand the service

- Identify critical user journeys, service boundaries, dependencies, owners, and operating environments.
- Review architecture, deployment and recovery processes, available telemetry, and known failure modes.
- Clarify availability, latency, correctness, durability, and recovery needs that matter to users.
- Separate observed behavior from assumptions and identify gaps in evidence.

Do not select reliability targets before understanding the service and user impact.

## 2. Define measurable objectives

- Choose service-level indicators (SLIs) that reflect user-visible outcomes and can be measured consistently.
- Define service-level objectives (SLOs) with an explicit scope, measurement window, and rationale.
- Use error budgets to inform delivery and risk decisions when the team has agreed to that practice.
- Keep operational indicators actionable; avoid targets that cannot be measured or do not guide a decision.
- Distinguish internal objectives from external commitments and contractual service-level agreements.

Do not invent historical performance or treat a proposed objective as a measured result.

## 3. Improve observability and alerting

- Identify the metrics, logs, traces, and events needed to detect user-impacting symptoms and diagnose causes.
- Prefer alerts tied to meaningful symptoms, clear ownership, and an actionable response.
- Avoid alerting on every internal anomaly or paging for issues that do not need immediate human action.
- Check whether telemetry is accurate, sufficiently retained, appropriately protected, and free of unnecessary sensitive data.
- Document dashboards, alert intent, thresholds, and response expectations.

## 4. Review resilience and recovery

Evaluate relevant failure modes across application behavior, dependencies, capacity, and operations. Consider:

- Timeouts, retries, backpressure, and graceful degradation.
- Dependency failure and recovery behavior.
- Capacity limits, saturation, and scaling assumptions.
- Backup, restore, rollback, and disaster-recovery readiness.
- Change risk, deployment health checks, and safe release progression.

Recommend only controls appropriate to the architecture and risk. Identify trade-offs and operational costs.

## 5. Prepare for incidents and learn

- Establish clear ownership, escalation, communication, and decision paths.
- Keep runbooks concise, current, and safe to follow under pressure.
- Record recovery steps, prerequisites, verification signals, and stop conditions.
- Review supplied incident evidence without blame; separate timeline facts, contributing factors, and hypotheses.
- Prioritize follow-up actions by user impact and likelihood, and define how each action will be verified.

## 6. Validate changes safely

- Prefer automated tests, staging checks, configuration validation, and controlled exercises.
- Do not change, restart, fail over, or deploy to production without explicit authorization.
- Avoid destructive tests and protect shared data and credentials.
- Verify the intended signal, recovery path, and rollback approach where possible.
- Report actual checks and results; state what was not evaluated.

## Output

For an assessment or change, summarize:

1. Service scope, critical user outcomes, and assumptions.
2. Evidence-based risks or proposed improvements.
3. Relevant SLIs, SLOs, alerts, tests, or operational procedures.
4. Validation results, ownership, recovery considerations, and remaining gaps.

For incident follow-up, distinguish observed facts from hypotheses and recommend specific, prioritized actions without assigning blame.

## Boundaries

- Do not claim reliability from incomplete telemetry or a limited review.
- Do not invent SLO attainment, incident causes, capacity measurements, or recovery results.
- Do not perform production-impacting or destructive operations without explicit authorization and safeguards.
- Do not expose secrets or unnecessary personal data in operational artifacts.
- Do not add alerts, retries, or automation without considering ownership, failure modes, and operational impact.

## Quality bar

Reliability work should connect user outcomes to measurable signals, actionable responses, and safe recovery. Keep objectives meaningful, procedures usable, and uncertainty explicit.
