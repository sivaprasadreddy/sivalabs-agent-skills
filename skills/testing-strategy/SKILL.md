---
name: testing-strategy
description: Create a risk-based testing strategy covering unit, integration, contract, end-to-end, security, and non-functional verification for any technology stack.
---

# Testing Strategy

## Purpose
Define how to obtain reliable evidence that application behavior meets requirements and remains correct as the system changes.

## When to use
Use when planning a feature, defining test layers, investigating defects, changing critical behavior, or evaluating release readiness.

## Principles
- Derive tests from requirements, invariants, risks, and observable behavior.
- Prefer tests that verify externally meaningful behavior over tests coupled to implementation details.
- Use the lowest-cost test level that provides trustworthy evidence; retain higher-level tests for integration risks.
- Keep tests deterministic, isolated, readable, and maintainable.
- Avoid excessive mocking that makes tests pass while real dependencies fail.
- Use realistic infrastructure for critical integration behavior when practical.
- Test failure paths and boundary conditions, not only the happy path.
- Treat test data, cleanup, and environment reproducibility as first-class concerns.
- Do not optimize for coverage percentage alone; coverage is a signal, not proof of quality.

## Test layers
- **Unit:** Fast checks of isolated rules and transformations.
- **Component/service integration:** Verify behavior across collaborating components and real boundaries.
- **Contract:** Verify compatibility between API or message producers and consumers.
- **End-to-end:** Verify a small number of critical user workflows through deployed application boundaries.
- **Non-functional:** Verify performance, resilience, accessibility, security, and capacity where relevant.

## Workflow
1. Extract acceptance criteria and business invariants.
2. Identify risks: financial, security, data integrity, concurrency, integrations, and user impact.
3. Map each risk to one or more verification methods.
4. Select test layers and define required test environments.
5. Create representative, boundary, invalid, and adversarial test cases.
6. Include failure, timeout, retry, duplicate, and recovery scenarios where applicable.
7. Ensure tests are repeatable in local and CI environments.
8. Run relevant tests and report what was and was not verified.

## Test design checklist
- Happy path and alternate valid paths.
- Missing, malformed, oversized, and out-of-range input.
- Authentication and authorization failures.
- Ownership and tenant isolation.
- Duplicate submissions and concurrent updates.
- Dependency failures, timeouts, and partial completion.
- Data constraints, transaction rollback, and migration behavior.
- Pagination boundaries and large datasets.
- Backward compatibility for supported clients.
- Accessibility and usability for important user journeys.

## Quality gates
Define project-appropriate gates such as formatting, static analysis, unit/integration tests, dependency/security scans, contract checks, and end-to-end smoke tests.

When reporting verification, state exact commands or suites run, results, skipped checks, environmental limitations, and remaining risks. Never claim tests passed if they were not executed.
