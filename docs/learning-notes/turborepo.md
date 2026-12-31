# Learning Notes: Turborepo

## 1. What is Turborepo?

Turborepo is a build system that manages and optimizes tasks across packages in a monorepo.

## 2. Why are we using it?

Our frontend repository contains multiple applications and shared packages.

Turborepo helps coordinate tasks such as building, linting and type-checking across these packages.

## 3. Important Concepts

### Tasks

Tasks are scripts defined in individual package.json files.

Examples:

- build
- dev
- lint
- check-types

### dependsOn

Defines which tasks must complete before another task runs.

### ^build

Builds workspace dependencies before building the current package.

### Cache

Turborepo caches task outputs so unchanged tasks can potentially reuse previous results.

## 4. Practical Commands

Run all builds:

`pnpm turbo run build`

Run a specific application:

`pnpm turbo run build --filter=workflow-studio`

## 5. What I Learned

- pnpm manages workspace dependencies.
- Turborepo coordinates workspace tasks.
- Workspace packages can depend on shared packages.
- Each application can remain independently runnable and deployable.
