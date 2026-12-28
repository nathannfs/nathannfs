<img src="assets/header.svg" alt="Nathan Ferreira Santos, Full-Stack Software Engineer" width="100%">

<p align="center">
  Sertãozinho, Brazil (UTC-3)<br><br>
  <a href="https://nathannfs.com"><img src="https://img.shields.io/badge/portfolio-nathannfs.com-0d3440?style=for-the-badge&labelColor=071b21" alt="Portfolio: nathannfs.com"></a>
  <a href="https://www.linkedin.com/in/nathannfs"><img src="https://img.shields.io/badge/LinkedIn-nathannfs-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=071b21" alt="LinkedIn"></a>
  <a href="mailto:nathann.santoss2@gmail.com"><img src="https://img.shields.io/badge/e--mail-write_to_me-0d3440?style=for-the-badge&logo=gmail&logoColor=white&labelColor=071b21" alt="E-mail"></a>
</p>

---

## About

I work on multi-tenant SaaS in production, from the data model down to the container that ships it. Right now I'm on two platforms at OMD do Brasil.

On the first, an agricultural management SaaS, I wrote the backend in NestJS, Prisma and PostgreSQL, with separate domain, use-case and repository layers. I also containerized the application and wrote the deploy pipeline, which is what made moving the platform off Google App Engine possible.

On the second, a fleet telemetry platform, I wrote the initial structure of the project: the Turborepo monorepo, the Drizzle data model, multi-tenant isolation through Row Level Security applied per request, and the geospatial data in PostGIS. The team builds on it today.

Before I wrote software for a living I spent two years in electrical and mechatronics engineering in industry. That's where my interest in telemetry, MQTT and device data comes from.

```mermaid
flowchart LR
    E["⚙️ 2022<br/>Electrical and<br/>mechatronics engineering"] --> I["💡 2024<br/>Innovation Analyst<br/>Next.js, React Native, Fastify"]
    I --> O["🚜 2025<br/>OMD do Brasil<br/>agri SaaS backend"]
    O --> T["🛰️ Now<br/>fleet telemetry platform<br/>+ my own SaaS"]
    style T fill:#0d3440,stroke:#5ccdf9,color:#f1f7f9
```

## Public projects

Every repository runs on your own machine, uses only made-up data, and explains in plain words what problem it solves before any code.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/travel-hub"><img src="https://raw.githubusercontent.com/nathannfs/travel-hub/main/docs/itinerary.png" alt="travel-hub itinerary"></a>
<h3><a href="https://github.com/nathannfs/travel-hub">travel-hub</a></h3>
<sub>Go · SQLite · htmx</sub><br>
Group trips: itinerary with time zones, expenses in any currency and who pays whom. Each visitor of the demo gets <b>a private database that expires</b>. <a href="https://travel-demo.nathannfs.com">Live demo</a>.
</td>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/inventory-predictor"><img src="https://raw.githubusercontent.com/nathannfs/inventory-predictor/main/docs/product-desktop.png" alt="inventory-predictor product page"></a>
<h3><a href="https://github.com/nathannfs/inventory-predictor">inventory-predictor</a></h3>
<sub>Next.js · PostgreSQL · Drizzle · Shopify webhooks</sub><br>
Tells a small shop what to buy, how much and how long it can wait, with <b>the arithmetic on screen</b>. <a href="https://inventory.nathannfs.com">Live demo</a>.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/qrwise"><img src="https://raw.githubusercontent.com/nathannfs/qrwise/main/docs/scans-desktop.png" alt="qrwise scan charts"></a>
<h3><a href="https://github.com/nathannfs/qrwise">qrwise</a></h3>
<sub>Next.js · PostgreSQL · Drizzle</sub><br>
QR codes that can point somewhere else after printing. Scans are counted <b>without storing the visitor's IP</b>. <a href="https://qr.nathannfs.com">Live demo</a>.
</td>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/board"><img src="https://raw.githubusercontent.com/nathannfs/board/main/docs/board.png" alt="board roadmap"></a>
<h3><a href="https://github.com/nathannfs/board">board</a></h3>
<sub>Next.js 16 · Hono · OpenAPI · Better Auth</sub><br>
A public roadmap with votes and comments. Pages, API and API documentation come from <b>one app and one set of types</b>. <a href="https://board.nathannfs.com">Live demo</a>.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/fast-clinic-landing"><img src="https://raw.githubusercontent.com/nathannfs/fast-clinic-landing/main/docs/preview.gif" alt="fast-clinic-landing preview"></a>
<h3><a href="https://github.com/nathannfs/fast-clinic-landing">fast-clinic-landing</a></h3>
<sub>Astro · TypeScript · CSS scroll-driven animations</sub><br>
An animated clinic landing page that still scores <b>100 on Lighthouse</b>. The form works without JavaScript and ad tags wait for cookie consent.
</td>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/clinic-whatsapp-assistant"><img src="https://raw.githubusercontent.com/nathannfs/clinic-whatsapp-assistant/main/docs/simulator.png" alt="clinic-whatsapp-assistant simulator"></a>
<h3><a href="https://github.com/nathannfs/clinic-whatsapp-assistant">clinic-whatsapp-assistant</a></h3>
<sub>TypeScript · WhatsApp Cloud API · Claude tool use · Hono</sub><br>
A WhatsApp receptionist that offers only free times, books the one the patient picks and <b>hands the chat to a person</b> when it should.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/pix-digital-store"><img src="https://raw.githubusercontent.com/nathannfs/pix-digital-store/main/docs/store-desktop.png" alt="pix-digital-store"></a>
<h3><a href="https://github.com/nathannfs/pix-digital-store">pix-digital-store</a></h3>
<sub>TypeScript · Hono · SQLite · Pix BR Code</sub><br>
Sells digital files paid by Pix. The Pix code is built by hand, the bank's notice counts <b>only once</b>, and an outbox never loses or doubles a delivery.
</td>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/net-salary-api"><img src="https://raw.githubusercontent.com/nathannfs/net-salary-api/main/docs/compare-desktop.png" alt="net-salary-api"></a>
<h3><a href="https://github.com/nathannfs/net-salary-api">net-salary-api</a></h3>
<sub>Go · standard library only</sub><br>
Net salary in Portugal, Spain and Brazil with the 2026 rules. Every rule cites its article and the tests use the <b>tax offices' own examples</b>.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/offline-field-sync"><img src="assets/offline-field-sync.png" alt="offline-field-sync"></a>
<h3><a href="https://github.com/nathannfs/offline-field-sync">offline-field-sync</a></h3>
<sub>React · IndexedDB · Hono · Vitest</sub><br>
A phone app for farm pickups with no signal. Data is saved on the phone and sent when the signal returns, and a retry <b>never creates a duplicate</b>.
</td>
<td width="50%" valign="top">
<a href="https://github.com/nathannfs/tenant-booking-api"><img src="assets/tenants.svg" alt="Animated diagram: each business only reaches its own rows"></a>
<h3><a href="https://github.com/nathannfs/tenant-booking-api">tenant-booking-api</a></h3>
<sub>NestJS · PostgreSQL · Zod · Vitest</sub><br>
Bookings for many businesses at once. The database itself keeps each clinic's data apart and <b>blocks double booking</b>, tested with simultaneous requests.
</td>
</tr>
</table>

Also: my portfolio at **[nathannfs.com](https://nathannfs.com)** (Next.js 15, projects edited through an admin area, sitemap and `llms.txt` generated from the database).

### How each one works

<details>
<summary><b>travel-hub</b>: a private copy for each visitor</summary>

```mermaid
flowchart LR
    A["Visitor presses<br/>the button"] --> B{"Room for<br/>one more?"}
    B -- no --> X["Asks to<br/>try later"]
    B -- yes --> C["New SQLite file<br/>with sample trips"]
    C --> D["Only this visitor's<br/>cookie opens it"]
    D -- "30 minutes idle" --> E["File deleted"]
    style C fill:#0d3440,stroke:#5ccdf9,color:#f1f7f9
```
</details>

<details>
<summary><b>inventory-predictor</b>: from past sales to the next order</summary>

```mermaid
flowchart LR
    A["Eight weeks<br/>of sales"] --> B["Leave out days<br/>with an empty shelf"]
    B --> C["Sales per day"]
    C --> D{"On hand + ordered<br/>at the reorder point?"}
    D -- no --> E["How long<br/>it can wait"]
    D -- yes --> F["How much to buy,<br/>in whole boxes"]
    style F fill:#0d3440,stroke:#7ee0b5,color:#f1f7f9
```
</details>

<details>
<summary><b>qrwise</b>: the redirect never waits for the counter</summary>

```mermaid
flowchart LR
    A["Phone reads<br/>the code"] --> B{"Code exists and the<br/>address is http(s)?"}
    B -- no --> X["404"]
    B -- yes --> C["Redirect<br/>right away"]
    C --> D["Record the scan<br/>after the response"]
    style C fill:#0d3440,stroke:#5ccdf9,color:#f1f7f9
```
</details>

<details>
<summary><b>clinic-whatsapp-assistant</b>: from a WhatsApp message to a booked time</summary>

```mermaid
flowchart LR
    A["💬 Patient writes<br/>on WhatsApp"] --> B{"Meta signature<br/>valid?"}
    B -- no --> X["401, nothing runs"]
    B -- yes --> C{"Message seen<br/>before?"}
    C -- yes --> Y["Skip: Meta retried"]
    C -- no --> D["Claude reads the chat"]
    D --> E["🗓️ list free slots"]
    D --> F["✅ book the slot"]
    D --> G["🙋 hand off to a person"]
    E & F --> D
    style F fill:#0d3440,stroke:#7ee0b5,color:#f1f7f9
```
</details>

<details>
<summary><b>pix-digital-store</b>: paid exactly once, delivered exactly once</summary>

```mermaid
flowchart LR
    A["🛒 Buyer picks<br/>a file"] --> B["Pix QR code<br/>for the exact price"]
    B --> C["🏦 Bank sends<br/>a payment notice"]
    C --> D{"Signed, new,<br/>right amount?"}
    D -- no --> X["Ignored or kept<br/>for review"]
    D -- yes --> E["One transaction:<br/>paid + e-mail queued"]
    E --> F["📧 Worker sends,<br/>retries if it fails"]
    F --> G["⬇️ Signed download<br/>link, 5 uses"]
    style E fill:#0d3440,stroke:#5ccdf9,color:#f1f7f9
```
</details>

<details>
<summary><b>tenant-booking-api</b>: the database decides who sees what</summary>

```mermaid
flowchart LR
    R["Request"] --> K{"Which door?"}
    K -- "API key" --> T["tenant id"]
    K -- "public page slug" --> T
    T --> S["BEGIN<br/>SET LOCAL app.tenant_id"]
    S --> Q["Queries with no<br/>tenant filter in code"]
    Q --> P[("Postgres adds the filter<br/>Row Level Security, forced")]
    P --> X["EXCLUDE constraint:<br/>no two bookings overlap"]
    style P fill:#0d3440,stroke:#5ccdf9,color:#f1f7f9
```
</details>

<details>
<summary><b>offline-field-sync</b>: works with no signal, never duplicates</summary>

```mermaid
flowchart LR
    A["🚜 Driver at the farm<br/>no signal"] --> B["Saved on the phone<br/>id born on the phone"]
    B -->|"signal returns"| C["Sent automatically"]
    C --> D{"Server already<br/>has this id?"}
    D -- yes --> E["Answer ok, save nothing"]
    D -- no --> F["Save it"]
    F --> G["📊 Office downloads Excel"]
```
</details>

<details>
<summary><b>net-salary-api</b>: three countries, one answer</summary>

```mermaid
flowchart LR
    A["💶 Yearly gross"] --> B{"Country"}
    B -- PT --> P["Social security 11%<br/>IRS art. 68 formula"]
    B -- ES --> E["Social security 6.5%<br/>State + Madrid scales"]
    B -- BR --> R["INSS by bands<br/>IRRF + Law 15.270"]
    P & E & R --> N["Net per year<br/>and per payment"]
```
</details>

<details>
<summary><b>fast-clinic-landing</b>: from an ad click to a lead</summary>

```mermaid
flowchart LR
    A["📱 Click on an ad"] --> B["⚡ Page opens<br/>in under 1 s"]
    B --> C["Reads services,<br/>how it works, FAQ"]
    C --> D["Short form<br/>works without JS"]
    D --> E["Clinic gets the lead"]
    D --> F["Ad platform learns<br/>after consent"]
```
</details>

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
    style PG fill:#0d3440,stroke:#5ccdf9,color:#f1f7f9
```

The panel calls the domain directly instead of looping back through its own API over HTTP. The widget and the assistant go through the API because they are genuinely external clients and need a versioned contract. One implementation of the rule, three consumers.

**If the database can guarantee an invariant, the database guarantees it.** Overbooking, for example, is an exclusion constraint in Postgres, not an `if` in application code.

**Business rules don't know what HTTP is.** That's what lets the same function serve the route and the Server Component without duplicating anything.

**Test what breaks expensively:** business rules, access policies, availability math. I don't chase coverage.

**Migrations are versioned files**, never clicks in a dashboard. That's what turned a whole platform migration into portability instead of a rewrite.

**I document the decision, not the code.** The function name says what it does. Why I deliberately picked the worse path goes in the spec.

**When a server calls on someone's behalf, its IP stops identifying who asked.** I learned that one the hard way: a per-IP rate limit meant every tenant shared a single bucket, and one person hammering one business could stall bookings for all the others.

## What I'm working on now

- Running my own scheduling SaaS in production. It came off a backend-as-a-service and onto a VPS this year, keeping Row Level Security by moving the tenant into a session variable set per transaction instead of an authenticated user.
- Shipped a deposit flow: the customer holds a slot with a Pix payment, and the hold expires on its own if nobody pays.
- Replaced magic-link sign-in with a six-digit code, because a home-screen web app on iOS keeps its own cookie jar, so the link opened in Safari and the app kept asking for login.
- Reading up on query plans, indexes and lock behaviour in Postgres, using that platform's own queries as the lab.

## Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS">
  <img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white" alt="Fastify">
  <img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white" alt="Hono">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular">
  <img src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro">
  <img src="https://img.shields.io/badge/Tailwind-0F766E?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/PostGIS-2F5D8A?style=flat-square" alt="PostGIS">
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma">
  <img src="https://img.shields.io/badge/Drizzle-4D6B00?style=flat-square&logo=drizzle&logoColor=white" alt="Drizzle">
  <img src="https://img.shields.io/badge/Redis-D82C20?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT">
  <img src="https://img.shields.io/badge/Docker-1D63ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">
</p>

| | |
|---|---|
| **Architecture** | multi-tenancy, Row Level Security, DDD, SOLID, RBAC, monorepo (Nx, Turborepo) |
| **Infra** | Docker Compose, Nginx, Traefik, Coolify, DigitalOcean, Google Cloud |
| **Integrations** | WhatsApp Cloud API, Claude tool use, Pix, Stripe |

## Private products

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

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nathannfs/nathannfs/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/nathannfs/nathannfs/output/snake.svg" alt="Animation of a snake eating my GitHub contribution graph">
</picture>
