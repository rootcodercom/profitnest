# Profit Nest

Bangladesh's trusted fixed deposit investment platform — earn daily commissions, refer friends, and manage your wealth.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, exposed at `/api`)
- `pnpm --filter @workspace/profit-nest run dev` — run the frontend (Vite dev server, exposed at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — HMAC token signing

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS (Poppins font, shadcn/ui components)
- API: Express 5 (served at `/api`, port 8080)
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec in `lib/api-spec/openapi.yaml`)
- Auth: HMAC-SHA256 tokens (stored in localStorage as `profitnest_token`)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI contract (source of truth for all endpoints)
- `lib/api-client-react/src/generated/` — generated React Query hooks
- `lib/api-zod/src/generated/` — generated Zod schemas
- `lib/db/src/schema/` — Drizzle ORM schema tables
- `artifacts/api-server/src/routes/` — Express route handlers (one file per domain)
- `artifacts/api-server/src/middlewares/auth.ts` — auth/admin middleware + token generation
- `artifacts/profit-nest/src/pages/` — React pages (admin/, user/, public/)
- `artifacts/profit-nest/src/components/layout/` — AdminLayout, UserLayout
- `artifacts/profit-nest/src/lib/auth.tsx` — AuthContext with token management

## Architecture decisions

- Contract-first API: OpenAPI spec → Orval codegen → typed hooks. Always update `openapi.yaml` first, then run codegen.
- HMAC-SHA256 tokens (not JWT) using `SESSION_SECRET`. Token format: `base64(payload).hmac(payload)`.
- API returns arrays directly (not paginated objects). Hooks return `T[]`, not `{ items: T[], total: number }`.
- DB boolean-like fields (`isUsed`, `isDefault` on some tables) are stored as text `"true"/"false"` due to schema choice.
- All admin panel routes are under `/admin*` with `requireAdmin` middleware. User routes use `requireAuth`.

## Product

- **Public landing page** — hero, plans overview, reviews, government certificates, CTA
- **User registration & KYC** — NID upload, referral code support
- **Wallet system** — deposit via bKash/Nagad/Rocket/Crypto, withdrawal with verification codes
- **Fixed deposit plans** — 6 plans ($50–$1000), daily commission, 30-day duration
- **Investments** — purchase plans from wallet balance, track daily earnings
- **Referral system** — unique referral codes, commission on referrals
- **Live support chat** — real-time messaging between users and admin
- **Customer reviews** — submit reviews, admin approves/rejects
- **Government certificates** — display trust badges
- **Admin panel** — full CRUD on users, plans, deposits, withdrawals, reviews, certificates, notices, chat, withdrawal codes, settings

## Demo Credentials

- **Admin**: `admin@profitnest.com` / `Admin@ProfitNest123`
- **User**: `user@profitnest.com` / `User@ProfitNest123`

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Always run `pnpm --filter @workspace/api-spec run codegen` after changing `openapi.yaml`, then restart the API server workflow.
- `pnpm --filter @workspace/db run push` to apply schema changes (dev only).
- The API hooks return arrays directly. Do NOT use `.plans`, `.investments`, etc. — use the data as an array.
- `isUsed`/`isDefault` on withdrawal tables are stored as text `"true"/"false"`, not booleans.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
