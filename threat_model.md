# Threat Model

## Project Overview

Satset/HematKu is a price-comparison application with an Expo mobile/web client, a public Express API server, a PostgreSQL cache accessed through Drizzle, and a standalone cron job that reads price alerts from Supabase and sends Expo push notifications. Production scope for this scan is `artifacts/api-server/`, `artifacts/satset/`, `backend/`, and shared libraries they import. `artifacts/mockup-sandbox/` is development-only and out of scope unless production reachability is shown.

## Assets

- **User sessions and identities** — Clerk sessions on the client and any user identifiers associated with saved alerts. Compromise would allow impersonation or unauthorized access to user-specific features.
- **Price alert records** — product URLs, product names, target prices, last-known prices, and Expo push tokens stored in Supabase. These rows can be used to notify users and therefore can be abused for spam, scraping, or disclosure of user interests.
- **Application secrets** — `DATABASE_URL`, `APIFY_API_TOKEN`, Supabase credentials, and especially `SUPABASE_SERVICE_ROLE_KEY`. Compromise of privileged backend credentials would allow broad data access or unauthorized writes.
- **Search cache and marketplace results** — cached results returned by the API and scraped marketplace data coming from Apify. Untrusted upstream data must not become an injection vector or unsafe outbound action.

## Trust Boundaries

- **Client → API** — `/api/search` is public and accepts user-controlled queries. The server must validate input, rate limit abuse, and avoid turning the query into injection or expensive fan-out.
- **API → Database** — the API server writes and reads cached search results in PostgreSQL. Query construction must remain parameterized and cache contents must be treated as untrusted data.
- **Client → Supabase** — the mobile app can talk directly to Supabase using a public anon key. Any table exposed this way must rely on server-enforced authorization and Row Level Security rather than client behavior.
- **Cron → Supabase / Expo Push** — the cron job runs with a Supabase service-role key and can read every alert row, then trigger outbound push notifications. Low-trust data entering `price_alerts` can therefore influence privileged backend actions.
- **Server / Cron → External services** — API and cron code call Apify and Expo Push. Outbound requests must be constrained so attacker-controlled data cannot redirect privileged services to arbitrary targets.

## Scan Anchors

- Production entry points: `artifacts/api-server/src/index.ts`, `artifacts/satset/app/_layout.tsx`, `backend/priceCron.ts`
- Highest-risk areas: `artifacts/api-server/src/routes/search.ts`, `artifacts/api-server/src/services/apify.ts`, `artifacts/satset/app/product/[id].tsx`, `artifacts/satset/lib/supabase.ts`, `backend/migrations/001_price_alerts.sql`, `backend/priceCron.ts`
- Public surface: `/api/healthz`, `/api/search`, mobile search flow, product detail actions
- Authenticated surface: Clerk-backed sign-in/sign-up UI; any future user-specific alert management must be enforced server-side
- Dev-only areas usually ignored: `artifacts/mockup-sandbox/`, `artifacts/satset/scripts/`, generated `dist/` files unless needed for runtime confirmation

## Threat Categories

### Spoofing

Clerk handles end-user authentication in the client, but any production feature that stores or retrieves user-specific data must bind requests to a verified user identity on the server or in Supabase RLS policies. Client-side route grouping or hidden UI is not a security boundary.

### Tampering

Users can submit search terms, product selections, and alert configuration from an untrusted client. The system must treat all client-supplied fields and all scraper output as untrusted, and privileged jobs must not perform sensitive actions based solely on attacker-controlled database rows without validation.

### Information Disclosure

The application handles price-alert metadata and Expo push tokens, which can reveal user interests and enable targeted notification abuse. Tables reachable through the public Supabase client must prevent anonymous or cross-user reads, and API/logging paths must avoid exposing secrets, cookies, or bearer tokens.

### Denial of Service

The public search endpoint fans out to external scraping work and can consume third-party quotas. It must keep request validation, caching, and rate limiting in place, and any direct-write path into backend-processed tables must prevent attackers from enqueueing unbounded work or spam notifications.

### Elevation of Privilege

The largest privilege jump in this project is from low-trust client input to the cron job running with `SUPABASE_SERVICE_ROLE_KEY`. No anonymous or low-privilege actor should be able to create or modify records that the privileged cron later trusts to send notifications or access data belonging to other users. Database access through Supabase must rely on server-enforced policy, not optional comments or client conventions.
