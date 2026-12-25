# 07 — Architecture, Trust & Security

## 1. Recommended Tech Stack
| Layer | Choice | Why |
| :--- | :--- | :--- |
| **Mobile App** | **Expo (React Native) + TypeScript + NativeWind** | iOS & Android from one codebase; biometrics, camera (QR + proof), push alerts. |
| **Public Web Links (`/d/:code`)** | **Next.js (App Router)** | Zero-install SSR checkout & scam check links that render rich previews in Messenger/Viber/WhatsApp. |
| **API + Workers** | **Node.js (Fastify/NestJS) + TypeScript + BullMQ** | Shared Zod types, fast idempotent webhooks, clean scheduled escrow jobs. |
| **Database** | **PostgreSQL 16** | Strict ACID transactions & row locks for zero double-spends. |
| **Cache / Queue** | **Redis** | Rate limiting, OTP throttling, BullMQ queues. |
| **Media Storage** | **Cloudflare R2 / S3 (Private Bucket)** | Signed short-lived URLs for proof videos, receipts, and dispute evidence. |
| **Observability** | **Sentry + PostHog + OpenTelemetry** | Alerting on webhook failures or ledger mismatch. |

## 2. KYC & Escrow Limit Tiers

| Tier | Verification | Active Escrow Limit | Payout Speed |
| :--- | :--- | :--- | :--- |
| **Tier 0** | Phone OTP only | Up to **₱10,000** active | `T+48h` after release |
| **Tier 1** | Gov ID + liveness selfie | Up to **₱150,000** active | `T+15min` (InstaPay/GCash) |
| **Tier 2** | Business Docs / Track Record (20+ clean deals) | Up to **₱1,000,000** active | Instant withdrawal |

## 3. Anti-Fraud & Defamation Safeguards
- **Fake Screenshot Defense:** Big in-app banner warning users to *never* trust payment screenshots—only live state inside `tiwala.app/d/:code`.
- **Release Friction:** Releases ≥ ₱5,000 require **slide-to-release + biometric/PIN check** to prevent accidental taps or coerced/drunk taps.
- **Scam Registry Privacy & Defamation Safety:**
  - Raw phone/bank numbers are **never** stored in public search indexes; stored as salted SHA-256 hashes + masked display (`0917****482`).
  - **No single unverified report** can mark someone RED. Requires screenshot proof + moderator check OR ≥2 independent verified reporters.
  - Built-in **Right to Appeal** with transparent status updates.
- **Evidence Tamper Protection:** Proof uploads store SHA-256 file checksum + server receipt timestamp (never trust client device clock).
- **Daily Ledger Reconciliation:** Automated check alerts on-call if partner cash balance ≠ ledger liabilities by even 1 centavo.
