# API Journey – Frontend Architecture

## 1. Overview

API Journey uses a monorepo architecture with multiple independently runnable frontend applications.

The frontend is built using Next.js, React, TypeScript and Tailwind CSS.

## 2. Applications

| Application | Responsibility |

| Portal | Main entry point and project navigation |
| API Studio | API creation, configuration and testing |
| Workflow Studio | Visual workflow creation and editing |
| Run Console | Workflow execution monitoring and results |

## 3. Shared Packages

| Package | Responsibility |

| UI | Reusable UI components |
| API Client | Centralized API communication |
| Shared Types | Common TypeScript contracts |
| TypeScript Config | Shared TypeScript configurations |

## 4. Architecture Principles

- Applications should remain independently runnable and deployable.
- Common functionality should be maintained in shared packages.
- Applications should not directly depend on another application's internal implementation.
- Each application should have clearly defined responsibilities.
