# SivaLabs Skills for AI Coding Agents

A collection of skills/guidelines for building applications using AI Agents.

## Application Engineering Skills

Technology-agnostic agent skills for designing, building, securing, and operating applications.

| Skill | Scope |
|---|---|
| [`architecture-guidelines`](skills/architecture-guidelines) | Architecture principles, boundaries, modularity |
| [`technical-decision-making`](skills/technical-decision-making) | Trade-off analysis and decision records |
| [`application-security`](skills/application-security) | Secure-by-design and threat modeling |
| [`authentication-authorization`](skills/authentication-authorization) | Identity, sessions, permissions, tenant access |
| [`database-design`](skills/database-design) | Data modeling, integrity, indexes, lifecycle |
| [`data-access-and-migrations`](skills/data-access-and-migrations) | Transactions, concurrency, persistence, schema evolution |
| [`api-design`](skills/api-design) | API contracts, errors, pagination, compatibility |
| [`external-integrations-and-messaging`](skills/external-integrations-and-messaging) | Remote calls, webhooks, events, retries, idempotency |
| [`testing-strategy`](skills/testing-strategy) | Risk-based verification across test layers |
| [`observability`](skills/observability) | Logs, metrics, traces, SLOs, alerting |
| [`reliability-and-performance`](skills/reliability-and-performance) | Capacity, resilience, overload, performance |
| [`configuration-and-secrets`](skills/configuration-and-secrets) | Runtime configuration and secret management |
| [`deployment-and-delivery`](skills/deployment-and-delivery) | CI/CD, releases, rollout, rollback |

## Java Application Development Skills

Opinionated skills for building, verifying, and maintaining Java and Spring Boot applications.

| Skill | Scope |
|---|---|
| [`progen`](skills/progen) | Scaffold new Spring Boot projects (Maven/Gradle, REST API, Web App, Angular full stack) |
| [`spring-boot`](skills/spring-boot) | Spring Boot 4.x best practices, package structure, REST APIs, JPA, Modulith, testing |
| [`spring-modulith-verifier`](skills/spring-modulith-verifier) | Verify Spring Modulith code structure and report violations |
| [`jspecify`](skills/jspecify) | Add JSpecify nullability checks to Maven/Gradle builds |
| [`java-code-review`](skills/java-code-review) | Review Java code for bugs, duplication, maintainability, and missing tests |

## Spec Driven Development Skills

Skills for clarifying requirements, writing specs, and implementing them.

| Skill | Scope |
|---|---|
| [`spec-writer`](skills/spec-writer) | Interview to clarify intent, then write behavioral requirements and acceptance criteria |
| [`spec-impl`](skills/spec-impl) | Implement a user-supplied spec with tests, resolving ambiguities first and tracking status if present |

## Maintenance Skills

Skills for keeping existing projects up to date.

| Skill | Scope |
|---|---|
| [`apply-renovate-prs`](skills/apply-renovate-prs) | Apply and verify Renovate dependency update PRs |

## Usage

```shell
$ npx skills add https://github.com/sivaprasadreddy/sivalabs-agent-skills

# Installing specific skill
$ npx skills add https://github.com/sivaprasadreddy/sivalabs-agent-skills --skill spring-boot
```
