# Aldiyanto (`aldxynnn`)

**Software Engineer — Web, Mobile & Applied AI** · Serang, Banten, Indonesia

Final-year B.Sc. Informatics Engineering student (GPA 3.86 / 4.00) building end-to-end full-stack web platforms, offline-first mobile applications, and grounded AI systems — backed by PostgreSQL/PostGIS data integrity, row-level security, and **500+ automated CI tests**.

[**Portfolio**](https://aldiyanto-portfolio.vercel.app/) · [**LinkedIn**](https://www.linkedin.com/in/aldxynnn) · [**Email**](mailto:aldiyantooo94@gmail.com)

---

## Applied AI & Autonomous Agents

| Project | Stack | Technical Scope | CI & Links |
| :--- | :--- | :--- | :--- |
| **[VeriRAG](https://github.com/aldxynnn/verirag)** | Python 3.12, FastAPI, Pydantic v2, PostgreSQL + `pgvector`, Gemini API, Next.js 16 | **Grounded Hybrid RAG & Eval Workbench** — `pgvector` HNSW + PostgreSQL FTS (`RRF`), verified `[doc:p.X]` citations, Pydantic v2 extraction, trace inspector, **30-case benchmark**, and **44 CI tests**. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/verirag/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/verirag/actions/workflows/ci.yml)<br />[Workbench](https://verirag-rho.vercel.app) · [Evals](https://verirag-rho.vercel.app/evals) · [`v1.0.2`](https://github.com/aldxynnn/verirag/releases/tag/v1.0.2) |
| **[DroidPilot](https://github.com/aldxynnn/DroidPilot)** | Kotlin, Jetpack Compose, `AccessibilityService`, Room, Cloudflare Workers, React | **Android Cross-App UI Agent** — compressed UI-tree loop, Room self-healing selectors, Set-of-Mark vision fallback, deterministic HITL `SafetyGuard`, Edge AI failover proxy, and loopback debug inspector. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/DroidPilot/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/DroidPilot/actions/workflows/ci.yml)<br />[Web Inspector](https://droidpilot-mission-control.vercel.app) · [APK `v1.1.0`](https://github.com/aldxynnn/DroidPilot/releases/tag/v1.1.0) |

---

## Mobile Engineering

| Project | Stack | Technical Scope | CI & Links |
| :--- | :--- | :--- | :--- |
| **[FLOW](https://github.com/aldxynnn/FLOW)** | Kotlin, Compose, Hilt, Room, WorkManager, Spring Boot, PostGIS, React | **Offline-First Fleet Platform** — Android driver app (per-trip Room FIFO queue, `Idempotency-Key`, WorkManager sync, POD compression), Spring Boot/PostGIS API, live MapLibre console, and **139 CI tests**. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/FLOW/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/FLOW/actions/workflows/ci.yml)<br />[Live Console](https://flow-fleet-operations.vercel.app) · [APK `v2.2.2`](https://github.com/aldxynnn/FLOW/releases/tag/v2.2.2) |
| **[AROMA POS](https://github.com/aldxynnn/kuliner-msme)** | Kotlin, Compose, `StateFlow`, NestJS, Prisma, PostgreSQL, React | **Culinary MSME POS & Table QR** — built for *Ayam Goreng Lengkuas Aroma* (Serang, Banten) with `StateFlow` MVVM cashier POS, A5 QR PDF stand printing, atomic payment locking, and **47 CI tests**. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/kuliner-msme/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/kuliner-msme/actions/workflows/ci.yml)<br />[Customer Web](https://aroma-ayam-goreng-lengkuas.vercel.app/?table=Meja%2001) · [APK `v1.2.1`](https://github.com/aldxynnn/kuliner-msme/releases/tag/v1.2.1) |
| **[Ritma](https://github.com/aldxynnn/Ritma)** | Flutter, Dart, Riverpod, GoRouter, Supabase PostgreSQL RLS | **Multi-Tenant Gym Operations** — 60-second rotating signed QR passes, `SELECT ... FOR UPDATE` class capacity locking, append-only credit ledger, PostgreSQL RLS, and **55+ automated tests**. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/Ritma/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/Ritma/actions/workflows/ci.yml)<br />[Live Demo](https://ritma-pi.vercel.app) · [`v1.0.0`](https://github.com/aldxynnn/Ritma/releases/tag/v1.0.0) |
| **[DropPort](https://github.com/aldxynnn/dropport)** | Swift 6, SwiftUI, `Network.framework`, `ActivityKit`, `SwiftData` | **Zero-Dependency iOS LAN Bridge** — embedded `NWListener` HTTP/1.1 streaming server, Share Extension handoff, Dynamic Island Live Activity, pure-Swift ZIP streaming, and **36 Swift Testing tests**. | [![iOS CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/dropport/ios-ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/dropport/actions/workflows/ios-ci.yml)<br />[iOS `.ipa` `v2.0.1`](https://github.com/aldxynnn/dropport/releases/tag/v2.0.1) |

---

## Full-Stack Web Systems

| Project | Stack | Technical Scope | CI & Links |
| :--- | :--- | :--- | :--- |
| **[ProcureFlow](https://github.com/aldxynnn/ProcureFlow)** | Next.js, TypeScript, NestJS, PostgreSQL, Prisma, Redis, BullMQ | **Multi-Tenant Source-to-Pay SaaS** — PR-to-PO workflow across 5 RBAC roles, `FOR UPDATE` budget locks, deterministic 3-Way Match + Gemini Invoice OCR, BullMQ queues, and **66 CI tests**. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/ProcureFlow/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/ProcureFlow/actions/workflows/ci.yml)<br />[Live Sandbox](https://procureflow-hq.vercel.app) · [`v2.1.0`](https://github.com/aldxynnn/ProcureFlow/releases/tag/v2.1.0) |
| **[PanganRescue](https://github.com/aldxynnn/panganrescue)** | Next.js, TypeScript, Supabase PostGIS, MapLibre GL, Playwright | **Real-Time Food Surplus Rescue PWA** — PostGIS `ST_DWithin` spatial matching, atomic `FOR UPDATE` portion claims, `<= 250m` geofenced handover, `FORCE RLS`, and **136 CI tests** (incl. WCAG 2.1 AA). | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/panganrescue/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/panganrescue/actions/workflows/ci.yml)<br />[Live PWA](https://panganrescue.vercel.app/) · [`v2.0.0`](https://github.com/aldxynnn/panganrescue/releases/tag/v2.0.0) |

---

## Core Tech Stack

- **Mobile:** Kotlin (Jetpack Compose, Hilt, Room, WorkManager, Coroutines/StateFlow, OkHttp/Retrofit), Flutter & Dart (Riverpod, GoRouter), Swift 6 & SwiftUI (`Network.framework`, `ActivityKit`, `SwiftData`)
- **Full-Stack & Backend:** TypeScript, Next.js (App Router), React 19, NestJS, Spring Boot (Kotlin), FastAPI (Python 3.12), Tailwind CSS, TanStack Query, MapLibre GL
- **Applied AI:** Hybrid RAG (`pgvector` HNSW + PostgreSQL GIN FTS RRF), Pydantic v2 Structured Extraction, Google Gemini API, LLM Evaluation & Deterministic Guardrails
- **Data & Infrastructure:** PostgreSQL, PostGIS, `pgvector`, Prisma, SQLAlchemy 2, Flyway, Supabase (Auth, RLS, Realtime), Redis / BullMQ, Cloudflare Workers, Docker, GitHub Actions, Vercel, Railway
- **Testing & Quality:** JUnit, MockK, Testcontainers, Flutter Test, Swift Testing, Pytest, Jest, Supertest, Vitest, Playwright (`@axe-core/playwright`)

---

## Contact

Open to **Software Engineer (Full-Stack, Backend, Mobile, or Applied AI)** internships and junior roles (Indonesia & Remote).  
Reach me at **[aldiyantooo94@gmail.com](mailto:aldiyantooo94@gmail.com)** or **[aldiyanto-portfolio.vercel.app](https://aldiyanto-portfolio.vercel.app/)**.
