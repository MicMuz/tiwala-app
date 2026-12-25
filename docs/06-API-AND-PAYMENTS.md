# 06 — API Contract & Payments / Escrow Engine

Base URL: `https://api.tiwala.app/v1` (JSON REST over HTTPS + WebSocket/SSE for live deal status).

## 1. Key Legal / Regulatory Rule (BSP-Safe Custody)
**Tiwala does NOT park user money in a founder's personal bank or GCash account.**
- **Philippines (Launch):** Funds are captured and held via a **BSP-licensed payment gateway / EMI / escrow-capable banking partner** (e.g., **PayMongo**, **Xendit**, or a partner trust bank). Tiwala sends API instructions (*capture → hold → release/refund*) and maintains the authoritative double-entry `escrow_ledger`.
- **Global:** **Stripe Connect** (destination charges / separate charges & transfers with delayed payout).

## 2. API Endpoints

### Auth & Profile
- `POST /auth/otp/request` / `POST /auth/otp/verify`
- `GET /me` / `PATCH /me`
- `POST /me/kyc` — Launch ID + liveness verification.
- `GET /u/:handle` — Public Seller Trust Card (`tiwala.app/@handle`).

### Deals (5-Second Link & Deal Room)
- `POST /deals` — Create deal → returns `{ id, code, share_url }`.
- `GET /deals/:code` — Public SSR preview (safe fields only; hides private tracking/contacts until party joins).
- `POST /deals/:code/accept` — Counterparty joins as buyer or seller.
- `POST /deals/:code/fund` — Header: `Idempotency-Key`. Body: `{ method: 'GCASH' | 'MAYA' | 'QRPH' | 'CARD' | 'WALLET', return_url }`.
- `POST /deals/:code/proof` — Seller uploads delivery/tracking/transfer proof → starts `inspection_window_hours` countdown.
- `POST /deals/:code/meetup-confirm` — Seller submits scanned `meetup_qr_token` → instant escrow release.
- `POST /deals/:code/release` — Buyer explicitly releases funds (requires PIN/biometric header token for amounts ≥ ₱5,000).
- `POST /deals/:code/cancel` — Cancels unfunded deal, or auto-refunds funded deal past `delivery_due_at`.
- `GET /deals/me` — Filter by `role` (`buyer` / `seller`) and `status`.

### Disputes
- `POST /deals/:code/disputes` — Opens dispute → immediately writes `DISPUTE_FREEZE` ledger entry.
- `POST /disputes/:id/respond` — Counter-evidence within 48h.
- `POST /admin/disputes/:id/resolve` — Moderator resolves (`REFUND`, `SPLIT`, `RELEASE`).

### Scam Check & Reports
- `POST /check` — Body: `{ query: string, entity_type?: string }` → returns normalized masked identifier, `risk_verdict`, verified report count, tactics, and matching Tiwala KYC badge if any.
- `POST /scam-reports` — Submit report with evidence (rate-limited, requires phone-verified account).
- `POST /scam-reports/:id/appeal` — Right-to-appeal for accused parties with counter-proof.

### Wallet & Webhooks
- `GET /wallet/summary` — `{ held_minor, pending_minor, available_minor, currency }`.
- `GET /wallet/ledger` — Paginated immutable transactions.
- `POST /wallet/payouts` — Withdraw to GCash, Maya, InstaPay/PESONet, or Stripe Connect.
- `POST /webhooks/payments/:provider` — HMAC-verified, idempotent webhook consumer.

## 3. Fee Schedule (Transparent & Configurable)

| Deal Amount | Protection Fee | Max Cap | Notes |
| :--- | :--- | :--- | :--- |
| Up to ₱1,000 | ₱25 flat | ₱25 | Accessible for small DM buys |
| ₱1,001 – ₱10,000 | 2.5% | ₱250 | Sweet spot for tickets & gadgets |
| ₱10,001 – ₱50,000 | 1.8% | ₱750 | Lower % for high-ticket phones/laptops |
| Above ₱50,000 | 1.2% | ₱1,500 | High-value safe deals |

Who pays? Configurable per deal: **`Buyer`**, **`Seller`**, or **`Split 50/50`**.

## 4. Background Workers (BullMQ / Cron)
1. `auto_release_expired_inspections` (every 5 min) — Releases `INSPECTION_WINDOW` deals with no dispute once `inspection_ends_at < now()` (and `event_hold_until` has passed).
2. `notify_expiring_inspections` (every 15 min) — Push/SMS reminders at 12h, 3h, and 1h before auto-release.
3. `flag_overdue_deliveries` (every 15 min) — Alerts buyer when `delivery_due_at` passes with no proof, unlocking 1-tap `Cancel & Refund 100%`.
4. `expire_unfunded_deals` (hourly) — Archives abandoned `AWAITING_PAYMENT` links after 72h.
5. `reconcile_escrow_balances` (daily 02:00 UTC) — Verifies partner settled funds match `SUM(ESCROW_HELD + USER_AVAILABLE + DISPUTE_FROZEN)`.
