<img src="assets/banner.png" alt="Nathan Ferreira Santos, Full-Stack Software Engineer" width="100%">

Sertãozinho, Brazil (UTC-3) · open to remote · [nathannfs.com](https://nathannfs.com) · [LinkedIn](https://www.linkedin.com/in/nathannfs) · nathann.santoss2@gmail.com

---

## About

I work on multi-tenant SaaS in production, from the data model down to the container that ships it. Right now I'm on two platforms at OMD do Brasil.

On the first, an agricultural management SaaS, I wrote the backend in NestJS, Prisma and PostgreSQL, with separate domain, use-case and repository layers. I also containerized the application and wrote the deploy pipeline, which is what made moving the platform off Google App Engine possible.

On the second, a fleet telemetry platform, I wrote the initial structure of the project: the Turborepo monorepo, the Drizzle data model, multi-tenant isolation through Row Level Security applied per request, and the geospatial data in PostGIS. The team builds on it today.

Before I wrote software for a living I spent two years in electrical and mechatronics engineering in industry. That's where my interest in telemetry, MQTT and device data comes from.

## What I'm working on now

- Running my own scheduling SaaS in production. It came off a backend-as-a-service and onto a VPS this year, keeping Row Level Security by moving the tenant into a session variable set per transaction instead of an authenticated user.
- Shipped a deposit flow: the customer holds a slot with a Pix payment, and the hold expires on its own if nobody pays.
- Replaced magic-link sign-in with a six-digit code, because a home-screen web app on iOS keeps its own cookie jar, so the link opened in Safari and the app kept asking for login.
- Reading up on query plans, indexes and lock behaviour in Postgres, using that platform's own queries as the lab.

## How I work

A few things I argue for in code review, so you know what you're getting into.

**Access control belongs in the database.** Row Level Security instead of trusting that every query in the application remembered its `where tenant_id`. One door, and it fails loudly when nobody declared the tenant:

```mermaid
flowchart LR
    W["Widget on the<br/>client's website"] --> API["HTTP API"]
    A["WhatsApp<br/>assistant"] --> API
    API --> D["Domain layer"]
    P["Admin panel<br/>Server Components"] --> D
    D --> T["withTenant()<br/>SET LOCAL app.current_tenant"]
    T --> PG[("PostgreSQL<br/>Row Level Security")]
```

The panel calls the domain directly instead of looping back through its own API over HTTP. The widget and the assistant go through the API because they are genuinely external clients and need a versioned contract. One implementation of the rule, three consumers.

**If the database can guarantee an invariant, the database guarantees it.** Overbooking, for example, is an exclusion constraint in Postgres, not an `if` in application code.

**Business rules don't know what HTTP is.** That's what lets the same function serve the route and the Server Component without duplicating anything.

**Test what breaks expensively:** business rules, access policies, availability math. I don't chase coverage.

**Migrations are versioned files**, never clicks in a dashboard. That's what turned a whole platform migration into portability instead of a rewrite.

**I document the decision, not the code.** The function name says what it does. Why I deliberately picked the worse path goes in the spec.

**When a server calls on someone's behalf, its IP stops identifying who asked.** I learned that one the hard way: a per-IP rate limit meant every tenant shared a single bucket, and one person hammering one business could stall bookings for all the others.

## Stack

| | |
|---|---|
| **Languages** | TypeScript, JavaScript, SQL |
| **Backend** | Node.js, NestJS, Fastify, Express, REST APIs, Prisma, Drizzle |
| **Frontend** | React, Next.js, Angular, TailwindCSS, React Query, React Hook Form, Zod |
| **Data** | PostgreSQL, PostGIS, Row Level Security, Redis, MQTT |
| **Infra** | Docker, Docker Compose, Nginx, Traefik, Coolify, GitHub Actions, DigitalOcean, Google Cloud |
| **Testing** | Vitest, Playwright |
| **Architecture** | multi-tenancy, DDD, SOLID, RBAC, monorepo (Nx, Turborepo) |

## Projects

### Public

**[portfolio-dev](https://github.com/nathannfs/portfolio-dev)** · Next.js 15, React 19, TypeScript, Tailwind

My portfolio, live at **[nathannfs.com](https://nathannfs.com)**. Not a static page: the projects live in Postgres and are edited through an admin area with NextAuth, the pt-BR and English translations sit in an additive column (adding a language doesn't migrate data), and `sitemap`, `robots` and `llms.txt` are generated from the database.

**[offline-field-sync](https://github.com/nathannfs/offline-field-sync)** · React, IndexedDB, Hono, Vitest

A phone app for drivers who record farm pickups where there is no signal. Pickups are saved on the phone and sent on their own when the signal returns, and a retry never creates a duplicate: the id is born on the phone and the server ignores a copy it already has. The tests simulate the connection dropping right after the server saved.

**[fast-clinic-landing](https://github.com/nathannfs/fast-clinic-landing)** · Astro, TypeScript, CSS scroll-driven animations

A dark, animated landing page for a physiotherapy clinic that still scores 100 on Lighthouse. Real photos, an editorial typeface and many animations, all in CSS and one 5 KB script. The lead form works even without JavaScript, the ad tags only load after cookie consent, and each scrolling frame costs under 4 ms.

**[tenant-booking-api](https://github.com/nathannfs/tenant-booking-api)** · NestJS, PostgreSQL, Zod, Vitest

A booking API for many businesses at once where the database makes the two promises: a clinic never sees another clinic's data (forced Row Level Security, no tenant filter anywhere in the code), and two customers never get the same slot (an exclusion constraint, tested with simultaneous requests). Retries are safe through idempotency keys stored in the same transaction.

**[clinic-whatsapp-assistant](https://github.com/nathannfs/clinic-whatsapp-assistant)** · TypeScript, WhatsApp Cloud API, Claude (tool use), Hono, SQLite

A WhatsApp receptionist for a clinic: it checks the calendar, offers only times that are really free, books the one the patient picks, and hands the chat to a person for pain, cancellations or complaints. The webhook checks Meta's signature, answers each message once even when Meta retries, and the model can only book for the patient it is talking to. A mock mode runs the whole flow with no keys.

**[pix-digital-store](https://github.com/nathannfs/pix-digital-store)** · TypeScript, Hono, SQLite, Pix BR Code

A store that sells digital files paid by Pix. It builds the Pix code by hand (EMV fields and CRC16), accepts the bank's payment notice only with a valid signature and only once, and sends the download email through an outbox with retries, so a crash never loses or doubles a delivery. A built-in bank simulator runs the whole flow with no account.

**[net-salary-api](https://github.com/nathannfs/net-salary-api)** · Go, standard library

How much of a gross salary is left in Portugal, Spain (Madrid) and Brazil with the 2026 rules. Each rule cites the article it comes from, and the tests use worked examples, including the Brazilian tax office's own published ones.

**[board](https://github.com/nathannfs/board)** · Next.js 16, Hono, Zod OpenAPI, Drizzle, Better Auth

A public product roadmap, live at **[board.nathannfs.com](https://board.nathannfs.com)**. The API and the app ship in the same deployment, and the API documents itself through OpenAPI.

### Private

These are products I sell, so the code is closed. If you want to look at any of them, message me and I'll grant you access.

**Multi-tenant scheduling platform** · Next.js, Drizzle, PostgreSQL, Docker

About 27,000 lines. Tenant isolation through Row Level Security: scope policies on 9 tables, forced so the rules apply to the table owner as well, with the tenant set per transaction through a session variable. It has an admin panel, an embeddable booking widget for third-party sites and its own API. Overbooking is blocked by an exclusion constraint in Postgres. It runs on a VPS with Docker Compose, a reverse proxy and daily backups. 299 tests in Vitest and Playwright cover the business rules and the access policies.

**AI WhatsApp assistant** · Node.js, TypeScript, WhatsApp Cloud API

Multi-tenant integration with Meta's official API, approved through Meta's app review. It reads the customer's message, looks up services and availability through the API and books the appointment during the conversation. The model gets exactly three tools and nothing else, so there is no delete, no cancel and no arbitrary query to talk it into: what it cannot reach is a guarantee, while a prompt is only a suggestion. Webhook signatures are verified before anything is processed.

**Résumé generator** · Next.js, PostgreSQL, Stripe

SaaS with billing in three currencies, routing between Stripe and Pix depending on the country, and internationalization with next-intl.

## Experience

| Period | Where | What |
|---|---|---|
| 2025 to now | OMD do Brasil | Full-stack developer on two SaaS platforms |
| 2024 to 2025 | Drivetech | Innovation Analyst: web in Next.js, mobile in React Native, APIs in Fastify |
| 2022 to 2024 | Drivetech | Electrical and mechatronics engineering, from intern to mid-level designer |

**Education:** Postgraduate Certificate in Software Engineering (Descomplica, 2025) and a Technologist Degree in Industrial Mechatronics (Fatec Sertãozinho, 2023).

**Languages:** Portuguese native. English advanced in technical reading and writing, intermediate conversation.
