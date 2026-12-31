# ADR 003: Use a Frontend Monorepo Structure

## Status

Accepted

## Context

API Journey requires multiple frontend applications with different responsibilities.

Examples include the main portal, API Studio, Workflow Studio and Run Console.

These applications should be independently runnable and deployable while allowing common functionality to be shared.

## Options Considered

- Separate Git repositories for every frontend application.
- A single repository containing all frontend applications and shared packages.

## Decision

We selected a monorepo structure using pnpm workspaces and Turborepo.

## Reasons

- Centralized dependency and tooling management.
- Shared UI components and common TypeScript contracts.
- Consistent development conventions.
- Easier coordination of changes across applications.
- Independent application builds and deployments remain possible.

## Notes

- Applications will reside under the `apps/` directory.
- Shared libraries and configurations will reside under `packages/`.
- Each application will maintain its own package.json and application-specific dependencies.
- Shared functionality should be extracted into packages when appropriate.
- Application boundaries must be maintained to avoid unnecessary coupling.
