## Portal Application

The Portal is the first frontend application in the API Journey monorepo.

### Technology Stack

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- ESLint

### Run Locally

From the repository root:

Install dependencies:

    pnpm install

Start the Portal development server:

    pnpm --filter portal dev

Open:

    http://localhost:3000

### Build

Build all configured frontend applications:

    pnpm build

- pnpm build executes the root build script.
- That script executes turbo run build.
- Turborepo finds the workspace packages and runs their configured build tasks according to turbo.json.

### Lint

Run linting across configured frontend applications:

    pnpm lint
