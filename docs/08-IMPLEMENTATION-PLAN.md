# 08 — Implementation Plan & Agent Tickets

Ordered milestones so an autonomous implementation agent can build **Tiwala** start-to-end.

## 1. Monorepo Layout
```text
tiwala/
├── apps/
│   ├── mobile/          # Expo React Native app (iOS / Android)
│   ├── web/             # Next.js App Router (SSR /d/:code, /@handle, /check)
│   └── api/             # Fastify/NestJS API + BullMQ workers
├── packages/
│   ├── db/              # Drizzle/Prisma schema, migrations, append-only ledger trigger
│   ├── shared/          # Zod schemas, fee calculator, phone/handle normalizers
│   └── ui/              # Design tokens from docs/02-BRAND-AND-ICON.md
├── assets/brand/        # Tiwala app icon master & adaptive exports
├── docs/                # This specification
└── prototype/           # Standalone clickable HTML prototype
```

## 2. Milestones & Acceptance Criteria

### Milestone 1 — Foundation, Tokens & DB
- [ ] Scaffold pnpm/Turborepo monorepo.
- [ ] Export iOS, Android adaptive, and PWA icons from `assets/brand/tiwala-app-icon.jpg`.
- [ ] Create PostgreSQL schema (`docs/05-DATA-MODEL.md`) including the append-only trigger blocking `UPDATE`/`DELETE` on `escrow_ledger`.
- [ ] Seed demo deals (iPhone 15 Pro meetup, VIP Concert Tickets, Freelance Logo Kit) and demo hashed scam entries.

### Milestone 2 — Auth, Deal Creation & Zero-Install SSR Links
- [ ] Implement OTP auth + JWT refresh + optional PIN setup.
- [ ] Build `POST /deals`, `GET /deals/:code`, `POST /deals/:code/accept`.
- [ ] Build **Create 5-Second Link (`B1–B4`)** and **SSR Public Deal Page (`C1` `/d/:code`)** with rich OpenGraph previews for Messenger/Viber/WhatsApp.
- [ ] **Acceptance:** Sharing `/d/:code` renders item title, price, fee split, and seller verification badge; recipient can accept without installing the app.

### Milestone 3 — Escrow Checkout, Double-Entry Ledger & Payouts
- [ ] Implement `PaymentAdapter` interface + `MockAdapter` (CI/dev) + `PayMongo`/`Xendit` adapter (GCash, Maya, QR Ph, Card).
- [ ] Implement signed, idempotent webhook handler writing balanced `HOLD_CAPTURE` ledger entries.
- [ ] Build Checkout (`C3`), **Escrow Wallet (`F1`)**, and **Transaction Ledger (`F2`)**.
- [ ] **Acceptance:** Duplicate webhook replay creates zero duplicate ledger rows; `SUM(signed_amount_minor) == 0` holds for every transaction group.

### Milestone 4 — Proof-of-Handoff, Meetup QR & Auto-Release
- [ ] Implement `POST /deals/:code/proof` (signed private R2/S3 uploads + SHA-256 checksum).
- [ ] Implement HMAC-signed `meetup_qr_token` handshake (`C5`).
- [ ] Build deliberate **`Slide to Release` (`C6`)** with biometric/PIN gate for deals ≥ ₱5,000.
- [ ] Add BullMQ workers: `auto_release_expired_inspections`, `notify_expiring_inspections`, `flag_overdue_deliveries`.
- [ ] **Acceptance:** Expired undisputed inspection timer auto-releases funds to seller's available balance accurately.

### Milestone 5 — Crowd-Verified Scam Check & Disputes
- [ ] Implement identifier normalizer + salted SHA-256 hasher + `POST /check` + `POST /scam-reports` + appeal endpoint.
- [ ] Build **Scam Check Tab (`D1–D3`)** with Green/Amber/Red risk cards.
- [ ] Build **Dispute Flow (`E1–E3`)** writing immediate `DISPUTE_FREEZE` ledger entries and admin resolution console.
- [ ] **Acceptance:** A single unverified report never produces `RED_HIGH_RISK`; opening a dispute immediately blocks auto-release worker.

### Milestone 6 — KYC, Trust Cards & Hardening
- [ ] Implement KYC verification (`F3`) & public Seller Trust Card (`F4` `/@handle`).
- [ ] Add daily reconciliation cron, Sentry, PostHog analytics, and E2E test suite covering full happy path + dispute refund + auto-release.
- [ ] Optional: expose signed partner API endpoint so **Tara** can delegate outing escrow directly to Tiwala.
