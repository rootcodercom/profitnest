# SEO Strategy

## In scope
- Public marketing landing page (`/`)
- Public authentication pages (`/login`, `/register`) because they are crawlable public URLs
- Shared frontend HTML shell and public crawler-facing assets (`index.html`, `public/robots.txt`, public metadata assets)

## Out of scope
- Authenticated user dashboard routes (`/dashboard`, `/plans`, `/deposit`, `/withdraw`, `/accounts`, `/transactions`, `/investments`, `/referrals`, `/support`, `/reviews/new`, `/profile`, `/change-password`)
- Admin routes (`/website-admin/**`)
- API-only routes under `/api/**` except where they affect public crawlability or site metadata delivery

## Target audience
- Bangladesh-based retail investors evaluating fixed deposit and commission-based investment platforms

## Primary keywords
- fixed deposit investment platform Bangladesh
- digital investment platform Bangladesh
- daily commission investment Bangladesh
- invest online in Bangladesh

## Dismissed categories
- (None yet)

## Notes
- Frontend is a React + Vite SPA using Wouter client-side routing.
- Public routes currently share a single static HTML shell, so non-JavaScript crawlers only see the metadata in `artifacts/profit-nest/index.html`.
