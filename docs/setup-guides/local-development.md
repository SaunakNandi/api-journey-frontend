# Local Development Setup

## 1. Overview

This guide explains how to set up and work with the API Journey frontend repository locally.

The repository uses a pnpm workspace managed by Turborepo. It will eventually contain multiple independently runnable frontend applications and shared packages.

## 2. Prerequisites

Install the following tools before proceeding:

- Node.js
- Git
- pnpm

Verify the installations:

```bash
node --version
npm --version
git --version
pnpm --version
```

## 3. Clone the Repository

```bash
git clone <frontend-repository-url>
cd api-journey-frontend
```

## 4. Install Dependencies

Install the dependencies defined in the workspace:

```bash
pnpm install
```

This installs the required dependencies and uses the root `pnpm-lock.yaml` to maintain consistent dependency versions.

## 5. Repository Structure

The repository follows this structure:

```text
api-journey-frontend/
├── apps/
├── packages/
├── docs/
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── turbo.json
├── README.md
└── CONTRIBUTING.md
```

- `apps/`: Independently runnable frontend applications.
- `packages/`: Shared libraries and configurations.
- `docs/`: Architecture documentation, technical decisions, learning notes and setup guides.
- `package.json`: Root workspace configuration.
- `pnpm-workspace.yaml`: Defines workspace package locations.
- `pnpm-lock.yaml`: Locks dependency versions.
- `turbo.json`: Configures Turborepo tasks.

## 6. Available Commands

### Install dependencies

```bash
pnpm install
```

### Add a root development dependency

```bash
pnpm add -D <package-name> --workspace-root
```

### Run a Turborepo task

```bash
pnpm turbo run <task-name>
```

For example, once package build scripts are configured:

```bash
pnpm turbo run build
```

### Check workspace packages

```bash
pnpm -r list --depth -1
```

## 7. Development Workflow

1. Pull the latest changes from the appropriate branch.
2. Create a feature branch from `dev`.
3. Make the required changes.
4. Run the relevant checks.
5. Commit and push your changes.
6. Raise a pull request against `dev`.

## 8. Important Notes

- Keep the root package configuration limited to workspace-level dependencies and tooling.
- Install application-specific dependencies inside the application that requires them.
- Install shared dependencies inside the relevant shared package.
- Commit `pnpm-lock.yaml` whenever dependency changes are introduced.
- Do not manually edit the lockfile.

## 9. Future Application Setup

Frontend applications will be scaffolded incrementally under `apps/`.

Each application will have its own setup instructions, dependencies, development commands and build configuration.

These instructions will be updated as the applications are introduced.
