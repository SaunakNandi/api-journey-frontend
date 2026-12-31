# ADR 002: Use Turborepo for Monorepo Task Management

## Status

Accepted

## Context

The frontend repository will contain multiple applications and shared packages.

As the repository grows, we need a way to coordinate tasks such as building, linting and type-checking across workspace packages.

## Options Considered

- Running scripts manually using pnpm.
- Using pnpm recursive commands.
- Using Turborepo.

## Decision

We selected Turborepo to coordinate and optimize tasks across the frontend monorepo.

## Reasons

- Task orchestration across multiple workspace packages.
- Dependency-aware task execution.
- Parallel execution of independent tasks.
- Local task caching to avoid unnecessary repeated work.
- Support for remote caching when required in the future.

## Consequences

- Task configuration will be maintained in the root `turbo.json`.
- Individual applications and shared packages will define their own scripts.
- Turborepo will coordinate tasks based on the configured dependency graph.
- Applications will remain independently runnable and deployable.

## Important Distinction

pnpm manages workspace dependencies, while Turborepo manages task execution and caching.
