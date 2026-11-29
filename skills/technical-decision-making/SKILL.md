---
name: technical-decision-making
description: Evaluate technical alternatives and make explicit, proportionate engineering decisions. Use when choosing architecture, libraries, infrastructure, data stores, integration styles, or implementation approaches.
---

# Technical Decision Making

## Purpose
Help make transparent technical decisions based on evidence, constraints, and trade-offs rather than fashion or personal preference.

## When to use
Use when a decision has meaningful impact on architecture, security, cost, operations, delivery speed, or future change.

## Principles
- Begin with the problem and decision drivers, not a preferred technology.
- Separate hard constraints from preferences and assumptions.
- Compare viable options, including doing nothing or retaining the current approach.
- Evaluate total cost of ownership: implementation, learning, licensing, hosting, operations, migration, and exit costs.
- Consider team expertise, ecosystem maturity, support, interoperability, portability, and vendor lock-in.
- Distinguish reversible decisions from expensive or difficult-to-reverse decisions.
- Prefer evidence from prototypes, benchmarks, documentation, and production experience over unsupported claims.
- Do not over-analyze low-impact, easily reversible choices.
- Make uncertainty visible; do not manufacture precision with arbitrary scores.

## Workflow
1. State the decision to be made and why it is needed now.
2. List decision drivers and constraints, ranking the most important ones.
3. Identify realistic options, including the status quo.
4. Eliminate options that violate hard constraints.
5. Compare remaining options against the decision drivers.
6. Identify operational consequences, failure modes, migration paths, and lock-in.
7. State assumptions and unknowns that could change the recommendation.
8. Recommend one option and explain why alternatives were not selected.
9. Record the decision and revisit triggers.

## Lightweight decision record
Use this structure when useful:

- **Title**
- **Status:** proposed, accepted, superseded, or rejected
- **Context:** problem, constraints, and drivers
- **Options considered**
- **Decision**
- **Consequences:** benefits, costs, risks, and follow-up work
- **Revisit when:** concrete conditions that would justify reconsideration

## Review checklist
- Is the problem clearly stated?
- Are the options genuinely viable?
- Are assumptions and evidence distinguished?
- Are lifecycle and operational costs considered?
- Is the decision proportionate to its reversibility and impact?
- Is there a migration or exit strategy where appropriate?

Do not create a formal decision record for every minor implementation choice.
