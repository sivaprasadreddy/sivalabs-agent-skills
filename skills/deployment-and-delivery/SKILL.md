---
name: deployment-and-delivery
description: Plan safe build, release, deployment, rollback, and environment-promotion practices for applications across hosting platforms and technology stacks.
---

# Deployment and Delivery

## Purpose
Make software delivery repeatable, traceable, secure, and recoverable.

## When to use
Use when defining CI/CD, preparing a release, changing deployment topology, introducing infrastructure, or planning a production rollout.

## Principles
- Make builds reproducible and automate repeatable verification.
- Promote the same immutable artifact between environments where practical.
- Separate build-time and runtime configuration.
- Keep deployment credentials scoped and short-lived where supported.
- Make deployment steps observable and auditable.
- Prefer small, frequent, reversible releases.
- Define compatibility between application versions and data schemas.
- Plan rollback or roll-forward before deployment.
- Treat infrastructure and deployment configuration as reviewed code.
- Avoid unnecessary platform complexity; choose deployment topology based on operational needs.

## Delivery workflow
1. Define environments and promotion rules.
2. Build an immutable, identifiable artifact.
3. Run automated quality, security, and compatibility checks.
4. Produce release metadata and traceability to source revision.
5. Deploy to a suitable pre-production environment when warranted.
6. Verify health and critical smoke tests.
7. Roll out progressively when risk or traffic justifies it.
8. Monitor user-impact signals during and after deployment.
9. Roll back or roll forward using a rehearsed procedure if acceptance criteria fail.
10. Record release outcomes and follow-up actions.

## Deployment safety
- Use health/readiness checks and graceful startup/shutdown.
- Ensure old and new application versions can coexist during rolling deployments.
- Coordinate schema migrations using backward-compatible expand-and-contract techniques.
- Avoid destructive data migrations in the critical deployment path when they can be separated.
- Define handling for background jobs, scheduled tasks, and message consumers during rollout.
- Use canary, blue/green, or staged rollout only when the risk reduction justifies the added complexity.
- Keep rollback artifacts and procedures available for the required recovery window.

## Review checklist
- Is the artifact reproducible and traceable?
- Are quality and security gates appropriate?
- Are secrets and permissions scoped?
- Are configuration and schema changes compatible?
- Are health checks meaningful?
- Is rollback/recovery feasible and tested?
- Are post-deployment signals and ownership clear?

Do not state that a deployment is safe merely because the pipeline is green; verify runtime behavior and data compatibility.
