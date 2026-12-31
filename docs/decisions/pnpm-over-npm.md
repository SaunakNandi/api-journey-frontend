# ADR 001: Use pnpm Instead of npm

## Status

Accepted

## Context

API Journey frontend is planned as a monorepo containing multiple independently runnable applications and shared packages.

We need a package manager that supports workspaces and efficient dependency management across multiple applications.

## Options Considered

- npm
- pnpm
- Yarn

## Decision

We selected pnpm as the package manager for the frontend monorepo.

## Reasons

- Native workspace support.
- Efficient disk usage through a shared content-addressable package store.
- Avoids unnecessary duplication of downloaded dependencies.
- Strict dependency resolution helps identify undeclared dependencies.
- Centralized lockfile management for the workspace.

## Consequences

- pnpm will be used for installing and managing dependencies.
- `pnpm-lock.yaml` will be maintained at the repository root.
- Workspace configuration will be maintained in `pnpm-workspace.yaml`.
- Developers should use pnpm commands instead of npm for workspace dependency management.
