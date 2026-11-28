# SCENARIO | سيناريو

Arabic-first bilingual restaurant menu, reservations, and owner dashboard for SCENARIO.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/scenario-menu run dev` — run the public web app
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required secret: `SCENARIO_ADMIN_PASSWORD` — the supervisor password for `/admin` (also needs `SESSION_SECRET` for signing session tokens)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- Public site and admin dashboard: `artifacts/scenario-menu`
- API routes and password-based admin authorization: `artifacts/api-server/src`
- Scenario tables: `lib/db/src/schema/scenario.ts`
- API source of truth: `lib/api-spec/openapi.yaml`

## Architecture decisions

- Admin login is password-only: the server compares against the `SCENARIO_ADMIN_PASSWORD` secret and issues an HMAC-signed 12h bearer token (kept in sessionStorage). Guest reviews/photos are moderated (pending → approved) before public display.
- Uploaded image bytes live in App Storage; database records store only their image URLs.
- No placeholder food products or prices are seeded. The requested menu categories are seeded for the owner to populate.

## Product

Guests can browse the menu in Arabic or English and submit reservations. The owner can manage products, categories, restaurant settings, reservations, and menu QR downloads.

## User preferences

- Arabic-first, fully RTL, with dark brown, beige, olive, and cream colors.
- Do not present fictional product names or prices as real menu content.

## Gotchas

- Keep `@google-cloud/storage` on v7: v9 fails with the Replit storage sidecar ("Unable to detect a Project Id").
- After editing the API spec, rerun codegen before using changed generated types.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
