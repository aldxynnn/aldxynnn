# Aldiyanto (`aldxynnn`)

**Software Engineer â€” Applied AI (Python, FastAPI, RAG, pgvector), Mobile (Android Kotlin Â· Flutter Â· iOS Swift) & Full-Stack Web (TypeScript, Next.js, NestJS, PostgreSQL)**

7th-semester Informatics Engineering student building grounded AI systems, native/cross-platform mobile apps, and transactional full-stack web applications â€” engineered around empirical evaluation, offline-first synchronization, database concurrency controls, row-level security, and automated CI verification.

[**Portfolio**](https://aldiyanto-portfolio.vercel.app/) Â· [**LinkedIn**](https://www.linkedin.com/in/aldxynnn) Â· [**Email**](mailto:aldiyantooo94@gmail.com)

---

## Applied AI Engineering

| Project | Stack | Technical Scope | CI & Links |
| :--- | :--- | :--- | :--- |
| **[VeriRAG](https://github.com/aldxynnn/verirag)** | Python 3.12, FastAPI, Pydantic v2, PostgreSQL 18 + `pgvector`, Gemini 3.x / `gemini-embedding-2`, Next.js 16 | **Grounded Hybrid RAG, Structured Extraction & LLM Evaluation Workbench** combining `pgvector` HNSW + PostgreSQL GIN `tsvector` RRF retrieval, inline `[doc:p.X]` citation verification, abstention & prompt-injection guardrails, Pydantic v2 bounded-retry JSON extraction, per-request trace observability, a **30-case empirical `vector_only` vs `hybrid_rrf` evaluation suite** (`docs/EVALUATION.md`), and **44 CI tests** (31 Backend + live `pgvector:pg17` integration + 13 Web Vitest & Playwright CSP). | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/verirag/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/verirag/actions/workflows/ci.yml)<br />[Live Workbench](https://verirag-rho.vercel.app) Â· [Eval Report](https://verirag-rho.vercel.app/evals) Â· [Release `v1.0.2`](https://github.com/aldxynnn/verirag/releases/tag/v1.0.2) |

---

## Mobile Engineering

| Project | Stack | Technical Scope | CI & Links |
| :--- | :--- | :--- | :--- |
| **[FLOW](https://github.com/aldxynnn/FLOW)** | Kotlin, Jetpack Compose, Hilt, Room, WorkManager, Spring Boot, PostGIS, React | **Offline-first Android Driver App** (foreground GPS service, per-trip Room mutation queue with idempotency keys, WorkManager sync, OkHttp `TokenAuthenticator`, POD image compression, safety scoring) paired with a Spring Boot dispatch API, MapLibre console, and **139 tests** (37 Android + 68 Backend + 34 Web). | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/FLOW/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/FLOW/actions/workflows/ci.yml)<br />[Live Console](https://flow-fleet-operations.vercel.app) Â· [APK `v2.2.2`](https://github.com/aldxynnn/FLOW/releases/tag/v2.2.2) |
| **[AROMA POS (`kuliner-msme`)](https://github.com/aldxynnn/kuliner-msme)** | Kotlin, Jetpack Compose, `StateFlow` ViewModels, Retrofit, NestJS, Prisma, PostgreSQL, React | **Android Cashier POS + Customer QR Self-Order** built with `StateFlow` ViewModels in `admin-android` and a transactional NestJS + Prisma + PostgreSQL backend featuring atomic payment confirmation, live kitchen queue transitions, A5 QR PDF generation, and **47 tests** (26 NestJS Jest + 16 Android JUnit + 5 Customer Web Vitest). | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/kuliner-msme/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/kuliner-msme/actions/workflows/ci.yml)<br />[Customer Web](https://aroma-ayam-goreng-lengkuas.vercel.app/?table=Meja%2001) Â· [APK `v1.2.1`](https://github.com/aldxynnn/kuliner-msme/releases/tag/v1.2.1) |
| **[Ritma](https://github.com/aldxynnn/Ritma)** | Flutter, Dart, Riverpod, GoRouter, Supabase PostgreSQL RLS | **Multi-tenant Gym & Studio Operations App** (Android, iOS, Web) featuring 60-second rotating signed QR member passes, PostgreSQL `FOR UPDATE` class capacity locking, append-only credit ledgers, and **55 Flutter unit/widget tests** (+1 opt-in live Supabase test) + **5 PostgreSQL SQL test scripts**. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/Ritma/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/Ritma/actions/workflows/ci.yml)<br />[Live Web Demo](https://ritma-pi.vercel.app) Â· [Release `v1.0.0`](https://github.com/aldxynnn/Ritma/releases/tag/v1.0.0) |
| **[DropPort](https://github.com/aldxynnn/dropport)** | Swift 6, SwiftUI, `Network.framework`, `ActivityKit`, `SwiftData` | **Zero-dependency Offline iOS LAN File Bridge** embedding a custom `NWListener` HTTP/1.1 streaming server with Share Extension handoff, Dynamic Island Live Activity, pure-Swift ZIP streaming, and **36 Swift Testing tests** across 9 suites (including loopback `LocalHTTPServer` integration). | [![iOS CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/dropport/ios-ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/dropport/actions/workflows/ios-ci.yml)<br />[iOS `.ipa` `v2.0.1`](https://github.com/aldxynnn/dropport/releases/tag/v2.0.1) |

---

## Full-Stack Web Systems

| Project | Stack | Technical Scope | CI & Links |
| :--- | :--- | :--- | :--- |
| **[ProcureFlow](https://github.com/aldxynnn/ProcureFlow)** | Next.js 16, NestJS 11, TypeScript, PostgreSQL, Prisma, BullMQ / Redis | **Multi-tenant Source-to-Pay & 3-Way Match Platform** (`PR â†’ RFQ â†’ PO â†’ GRN â†’ Invoice`) with row-locked budget commitments, deterministic 7-category invoice matching, rotating `HttpOnly` HMAC refresh tokens, BullMQ async batch jobs (with in-process fallback), 5-role RBAC sandbox, and **66 CI tests** (57 API unit + 3 API E2E + 6 Web unit) + **2 Playwright E2E specs**. | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/ProcureFlow/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/ProcureFlow/actions/workflows/ci.yml)<br />[Live Sandbox](https://procureflow-hq.vercel.app) Â· [Release `v2.1.0`](https://github.com/aldxynnn/ProcureFlow/releases/tag/v2.1.0) |
| **[PanganRescue](https://github.com/aldxynnn/panganrescue)** | Next.js 15, TypeScript, Supabase PostGIS, MapLibre GL, Playwright | **Real-time Food Surplus Rescue PWA** using PostGIS `ST_DWithin` geospatial matching, atomic `SELECT ... FOR UPDATE` claim RPCs, `<= 250m` geofenced POD, strict CSP + jitless Zod v4, `FORCE RLS` audit triggers, and **136 CI tests** (108 Vitest + 28 Playwright E2E & WCAG 2.1 AA). | [![CI](https://img.shields.io/github/actions/workflow/status/aldxynnn/panganrescue/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/aldxynnn/panganrescue/actions/workflows/ci.yml)<br />[Live App](https://panganrescue.vercel.app/) Â· [Concurrency Probe](https://panganrescue.vercel.app/engineering) Â· [Release `v2.0.0`](https://github.com/aldxynnn/panganrescue/releases/tag/v2.0.0) |

---

## Core Tech Stack

- **Applied AI:** Python 3.12, FastAPI, Pydantic v2, Hybrid RAG (Reciprocal Rank Fusion), PostgreSQL `pgvector` (HNSW) + GIN Full-Text Search, Google Gemini API (`gemini-3.8-flash`, `gemini-3.5-flash-lite`, `gemini-embedding-2`), LLM Evaluation & Guardrails
- **Mobile:** Kotlin (Jetpack Compose, Hilt, Room, WorkManager, Coroutines/StateFlow, OkHttp/Retrofit), Flutter & Dart (Riverpod, GoRouter), Swift 6 & SwiftUI (`Network.framework`, `ActivityKit`, `SwiftData`)
- **Full-Stack Web:** TypeScript, Next.js (App Router), React 19, NestJS, Spring Boot (Kotlin), Tailwind CSS, TanStack Query, MapLibre GL
- **Data & Infrastructure:** PostgreSQL, `pgvector`, PostGIS, SQLAlchemy 2 (`asyncpg`), Alembic, Prisma, Flyway, Supabase (Auth, RLS, Storage, Realtime), Redis / BullMQ, Docker, GitHub Actions, Vercel, Railway
- **Testing & Quality:** Pytest (`pytest-asyncio`), Ruff, Mypy, JUnit 4, MockWebServer, Testcontainers, Flutter Test, Swift Testing, Vitest, Jest, Supertest, Playwright (`@axe-core/playwright`)

---

## Contact

Open to **Applied AI Engineer**, **Mobile Developer (Android / Flutter / iOS)**, and **Full-Stack Software Engineer** internships and junior roles (Indonesia & Remote).  
Reach me at **[aldiyantooo94@gmail.com](mailto:aldiyantooo94@gmail.com)** or **[aldiyanto-portfolio.vercel.app](https://aldiyanto-portfolio.vercel.app/)**.
