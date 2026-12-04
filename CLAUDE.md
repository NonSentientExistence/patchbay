# patchbay

A platform that fetches data from external APIs (GitHub first) through pluggable connectors, validates it, stores it and shows it. It's a learning project: prefer the choice that teaches something over the quickest one, and say so when a choice is over-engineered on purpose.

## Conventions

- `const x = () => {}`, never `function x() {}`
- A newline at the end of every file
- `npm run check-types` and `npm run lint` must pass from the root before a task is done
- Comments only for edge cases or non-obvious logic
- `noUncheckedIndexedAccess` on; index access is `T | undefined`, so null-check it
- Frontend: MUI with a theme package; no restyling of MUI controls; text through `Typography` variants
- Git: a branch per task from fresh `main`, `<type>/<name>` with the same type as the commit messages (`feat`, `fix`, `chore`, `docs`), stage files by name, conventional commit messages (`feat:`, `fix:`, `chore:`, `docs:`), and a PR with a description written for a reviewer

## Target architecture

```
packages/
  core/               connector interface, shared Zod schemas and types, connector registry
                      (published to GitHub Packages with semver)
  connector-github/   one connector per external API: fetches, validates responses with Zod,
                      maps them to core's types
  theme/              MUI theme (later)
apps/
  api/                Express + Zod validation middleware + TypeORM + Postgres
  web/                Next.js (app router) + MUI + React Query
```

Tooling: npm workspaces (add Turborepo once there are apps), TypeScript strict with `tsc --build`, ESLint flat config, Vitest, Docker Compose for local Postgres, GitHub Actions running lint, typecheck and tests.

The repo is at an early stage. Build towards this target step by step, one small PR at a time; never scaffold everything at once.

## Deliberate over-engineering

- **`core` is published**, not only a workspace package: semver, publishing, bumping the version in the apps.
- **Zod at every boundary:** request bodies (middleware), **external API responses** (`safeParse`, never trust a third party's shape), and env vars at startup.
- **Two levels of strictness:** a draft schema (save partial settings) and a strict schema (activate them), validated **after** loading from the database.
- **A connector registry in `core`:** `Record<ConnectorId, Connector>`, so adding a connector is compile-checked.
- **Tests:** Vitest unit tests, React Testing Library component tests, MSW to mock the external APIs.
- **Migrations**, never schema sync.
- **CI** that blocks merging on lint, typecheck or test failure.

Not worth over-engineering: hand-rolled auth (use GitHub OAuth through a library), microservices, Kubernetes, and cloud deploys with a cost.
