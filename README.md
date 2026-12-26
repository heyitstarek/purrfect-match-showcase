# Purrfect Match: Engineering Showcase

**Live web preview (seeded data):** [purrfecteg.com](https://purrfecteg.com)

Purrfect Match is an in-development pet-adoption and responsible-rehoming platform for Egypt, anchored around Cairo and Giza. The application is built with Expo, React Native, TypeScript, and Supabase, with English and Egyptian Arabic (RTL) support and light/dark themes.

> **Current status:** Personal project in active development. The public preview at `purrfecteg.com` uses seeded data. It has no live production users and has not been released on Google Play. The main application repository remains private to protect operational configuration and history.

![Purrfect Match web preview landing screen](assets/purrfect_home_desktop.png)

![Purrfect Match pet discovery grid with filters and private saves](assets/purrfect_explore_desktop.png)

## Product workflow and role boundaries

The core workflow enforces review and privacy before exposing contact details:

```text
Lister submits pet -> Admin reviews and approves -> Adopter discovers pet -> Adopter requests protected contact
```

- **Adopters:** Discover, Explore, private Saved list, Contact Requests, and Profile.
- **Listers:** Listing submission and management, Contact Requests review, and Profile.
- **Admins:** Listing review queue, safety reports, moderation, and settings. Admin signup is never public.
- **Trust and privacy flows:** Private saves, protected contact handoff, user reports/blocks, and deletion-request foundations.

## System architecture

```mermaid
flowchart LR
    Client["Expo Router Client (Web / iOS / Android)\nReact Native, TypeScript, NativeWind"]
    State["Client State\nTanStack Query + Zustand"]
    Edge["Supabase Edge Functions (Deno)\nFrozen per-function lockfiles"]
    Auth["Supabase Auth"]
    DB["PostgreSQL + Row Level Security\n115 versioned migrations"]
    Storage["Supabase Storage\nPet media & access policies"]
    Web["Cloudflare Web Hosting\nCustom domain & redirect rules"]

    Client --> State
    State --> Auth
    State --> DB
    State --> Storage
    State --> Edge
    Edge --> DB
    Client -. static web export .-> Web
```

## Key engineering decisions

1. **Database-enforced Row Level Security instead of client-only guards:** Access boundaries for adopters, listers, and admins live in PostgreSQL RLS policies across 115 versioned migrations, verified directly with pgTAP suites rather than trusting client routing alone.
2. **Protected contact handoff instead of public contact numbers:** Saves stay private and contact details are gated behind deliberate requests and moderation rules, reducing spam and unsafe rehoming behavior.
3. **Bilingual English and Egyptian Arabic (RTL) built into core layouts:** Navigation, typography, and light/dark tokens are structured for bidirectional UI across 66 routes instead of retrofitting Arabic afterward.
4. **Reproducible isolated verification:** Repository CI checks pin exact Node, npm, and Deno versions, freeze Edge Function `deno.lock` files per function, and replay migrations against an isolated PostgreSQL stack for pgTAP verification.

## Automated verification (recorded October 2026)

Verification recorded on clean Linux CI in October 2026 covered:

| Gate | Recorded coverage |
|---|---|
| Application tests | 218 suites / 1,830 automated tests |
| Database verification | 115 SQL migrations, 22 pgTAP files / 1,545 database assertions |
| Edge Functions | 79 Deno Edge Function tests and checks |
| Repository scripts | 293 repository-script tests (289 Linux pass + 4 Windows-only; 293 Windows pass) |
| Build & static checks | Strict TypeScript check and 66-route static web export |

*Note: These checks verify code, schema, and isolated local contracts at that revision. Native device qualification, live provider activation, and store release remain separate gates.*

## Ownership and workflow

Tarek Mohamed SafaaEldin Mahmoud owns the product requirements, database schema, Row Level Security boundaries, QA, and release decisions. Coding agents support implementation speed, and changes are reviewed against the architecture and automated CI gates.

## Links

- Live web preview: [purrfecteg.com](https://purrfecteg.com)
- GitHub profile: [github.com/heyitstarek](https://github.com/heyitstarek)
- LinkedIn: [linkedin.com/in/tarekmohamedmahmoud](https://www.linkedin.com/in/tarekmohamedmahmoud/)
