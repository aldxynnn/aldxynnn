# Hi, I'm Aldiyanto

Informatics student · Software Engineer (Full-Stack Web & Android) · Open to **Software Engineering internships** (Indonesia / Remote)

I build end-to-end web and mobile applications focused on clean architecture, transactional data integrity, and practical user workflows — primarily with **TypeScript, PostgreSQL, and Kotlin (Android)**.

[Portfolio](https://aldiyanto-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/aldxynnn) · [Email](mailto:aldiyantooo94@gmail.com)

---

## Featured Projects

### [AROMA POS](https://github.com/aldxynnn/kuliner-msme) — QR Self-Ordering & Android Cashier System
Built for **Ayam Goreng Lengkuas Aroma**, a local culinary MSME (university project with a real client). Customers scan a table QR code to order from their seat without queuing, cashiers manage walk-in/online orders and receipts on an Android POS app, and the owner tracks daily expenses and sales surplus.
`NestJS` · `PostgreSQL` · `Prisma` · `React` · `Kotlin` · `Jetpack Compose`
[Live Customer Web](https://aroma-ayam-goreng-lengkuas.vercel.app/) · [Android POS APK](https://github.com/aldxynnn/kuliner-msme/releases/latest)

### [PanganRescue](https://github.com/aldxynnn/panganrescue) — Food Surplus Rescue & Dispatch Platform
Connects restaurants and bakeries with social organizations and volunteer couriers to redistribute edible surplus food before expiry. Uses PostgreSQL `SELECT ... FOR UPDATE` row locking to prevent duplicate claims, PostGIS for nearby matching and `<= 250 m` delivery verification, and Supabase Row Level Security.
`Next.js` · `TypeScript` · `Supabase` · `PostGIS` · `MapLibre GL`
[Live Demo](https://panganrescue.vercel.app/)

### [ProcureFlow](https://github.com/aldxynnn/ProcureFlow) — Multi-Tenant Procurement & 3-Way Match Platform
End-to-end corporate purchasing workflow (Request → Approval → RFQ → PO → Goods Receipt → Invoice) with row-locked department budgets, 5-role RBAC, and deterministic 3-way matching across PO, goods receipt, and invoice. Uses BullMQ/Redis for async audit jobs and Gemini API for optional invoice OCR.
`Next.js` · `NestJS` · `PostgreSQL` · `Prisma` · `Redis` · `BullMQ`
[Live Sandbox](https://procureflow-hq.vercel.app)

### [FLOW](https://github.com/aldxynnn/FLOW) — Real-Time Fleet Tracking & Dispatch
Web operations console for dispatchers paired with an offline-first Android driver app. Streams live vehicle positions over WebSocket with short-lived single-use tickets, coalesces GPS updates into 3-second PostgreSQL batch flushes, and syncs offline driver telemetry via Room and WorkManager.
`Kotlin` · `Spring Boot` · `React` · `PostgreSQL/PostGIS` · `WebSocket` · `Jetpack Compose`
[Live Console](https://flow-fleet-operations.vercel.app) · [Android Driver APK](https://github.com/aldxynnn/FLOW/releases/latest)

### [RITMA](https://github.com/aldxynnn/Ritma) — Multi-Tenant Gym & Studio Management
Operations and member platform for gyms and boutique studios featuring rotating 60-second signed QR check-in passes, capacity-locked class bookings with FIFO waitlists, an append-only credit ledger, and per-organization PostgreSQL Row Level Security.
`Flutter` · `Dart` · `Riverpod` · `Supabase`
[Live Web App](https://ritma-pi.vercel.app)

### [DropPort](https://github.com/aldxynnn/dropport) — Offline iPhone-to-Browser LAN File Transfer
Native iOS app that embeds a local HTTP/1.1 streaming server using Apple's `Network.framework` to transfer photos, 4K videos, files, and clipboard text between an iPhone and any computer browser over Wi-Fi — completely offline, with no third-party dependencies.
`Swift 6` · `SwiftUI` · `Network.framework` · `CryptoKit`
[iOS Release](https://github.com/aldxynnn/dropport/releases/latest)

---

## Experiments

Exploratory side projects researching desktop and mobile AI agents:
- **[DroidPilot](https://github.com/aldxynnn/DroidPilot)** — Experimental Android UI automation agent using `AccessibilityService`, local skill replay, and LLM planning.
- **[GhostOS](https://github.com/aldxynnn/ghost-os)** — Experimental local-first Windows UI Automation agent with a FastAPI backend, Electron HUD, and local Ollama support.

---

## Tech Stack

- **Primary:** TypeScript, Next.js, NestJS, React, PostgreSQL (PostGIS, Prisma, RLS), Kotlin (Android / Jetpack Compose)
- **Backend & Systems:** Spring Boot, FastAPI, Supabase, Redis / BullMQ, WebSockets, Docker
- **Other Platforms:** Flutter / Dart, Swift / SwiftUI, Electron
- **Testing & Delivery:** Vitest, Jest, JUnit, Playwright, Pytest, `k6`, GitHub Actions CI, Vercel, Railway
