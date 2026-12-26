# Purrfect Match: Engineering Showcase

**Live web preview:** [purrfecteg.com](https://purrfecteg.com)

Purrfect Match is a cross-platform bilingual (English and Egyptian Arabic RTL) mobile and web pet-adoption platform built across 66 screens in TypeScript, React Native (Expo), and Supabase. It supports light and dark themes along with adopter, lister, and admin moderation workflows.

> **Project status:** Active development. The live site at `purrfecteg.com` is a public web preview backed by sample data ahead of mobile store launch. The main application repository stays private to protect operational configuration.

![Purrfect Match web preview landing screen](assets/purrfect_home_desktop.png)

![Purrfect Match pet discovery grid with filters and saved listings](assets/purrfect_explore_desktop.png)

## Product workflow and role boundaries

The platform enforces listing review and contact privacy before exposing personal contact details:

```text
Lister submits pet -> Admin reviews and approves -> Adopter discovers pet -> Adopter requests protected contact
```

- **Adopters:** Discover, Explore, private saved listings, contact requests, and profile management.
- **Listers:** Listing submission and management, incoming contact request review, and profile controls.
- **Admins:** Listing review queue, safety reports, moderation controls, and settings (admin signup is disabled publicly).
- **Trust and safety flows:** Private saves, role-gated contact handoff, user reporting and blocking, and account-deletion workflows.

## System architecture

```mermaid
flowchart LR
    Client["Expo Router Client (Web / iOS / Android)\nReact Native, TypeScript, NativeWind"]
    State["Client State\nTanStack Query + Zustand"]
    Edge["Supabase Edge Functions (Deno)\nPinned per-function lockfiles"]
    Auth["Supabase Auth"]
    DB["PostgreSQL + Row Level Security\n115 versioned migrations"]
    Storage["Supabase Storage\nPet media & access policies"]
    Web["Cloudflare Pages\nCustom domain & redirect rules"]

    Client --> State
    State --> Auth
    State --> DB
    State --> Storage
    State --> Edge
    Edge --> DB
    Client -. static web export .-> Web
```

## Architecture highlights

1. **Database-enforced Row Level Security:** Access rules for adopters, listers, and admins are enforced in PostgreSQL RLS policies across 115 versioned migrations and verified directly with pgTAP suites rather than relying on client route checks alone.
2. **Role-gated contact handoff:** Saved listings remain private, and lister contact details stay hidden until an explicit contact request passes moderation rules.
3. **Native English and Egyptian Arabic (RTL) support:** Navigation, typography, and theme tokens support bidirectional layouts across all 66 screens.
4. **Reproducible CI verification:** GitHub Actions pipelines pin Node, npm, and Deno versions, lock Edge Function dependencies per function, and replay migrations against an isolated PostgreSQL stack.

## Automated CI coverage

| Gate | Coverage |
|---|---|
| Application tests | 1,830 automated app tests |
| Database verification | 115 SQL migrations, 1,545 PostgreSQL pgTAP policy assertions |
| Edge Functions | 79 Deno Edge Function checks |
| Build and static checks | Strict TypeScript check and 66-route static web export |

## Author

Architected and built by Tarek Mohamed SafaaEldin Mahmoud, combining direct system design, PostgreSQL security engineering, automated CI verification, and Cloudflare Pages deployment.

## Links

- Live web preview: [purrfecteg.com](https://purrfecteg.com)
- GitHub profile: [github.com/heyitstarek](https://github.com/heyitstarek)
- LinkedIn: [linkedin.com/in/tarekmohamedmahmoud](https://www.linkedin.com/in/tarekmohamedmahmoud/)
