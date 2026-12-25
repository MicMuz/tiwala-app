# Tiwala

> **"Verify before you pay."** — Instant DM Escrow, Proof-of-Handoff, and Crowd-Verified Scam Protection for everyday buying, selling, and hiring in DMs.

![Tiwala App Icon](assets/brand/tiwala-app-icon.jpg)

Billions in everyday commerce happens inside **Facebook Messenger, Viber, WhatsApp, Instagram, and TikTok DMs**—concert tickets, secondhand iPhones, sneakers, freelance work, rental deposits, and group-trip slots. **Tiwala** (Filipino for *"Trust"*) replaces risky direct e-wallet transfers with a **5-second escrow link** and a **crowd-verified scammer registry**.

---

## Why Tiwala Exists

Phone AI agents can read a screenshot and guess if a chat looks suspicious, **but they cannot:**
- Hold funds neutrally between two strangers until handoff is confirmed
- Verify a seller's real identity (ID + liveness)
- Freeze funds and adjudicate a dispute with tamper-evident proof
- Maintain a **cross-platform, crowd-verified blacklist** of scammer numbers, e-wallet handles, and social accounts

Tiwala pairs **licensed payment rails** (holding funds legally without parking user cash in a personal account) with a **frictionless link** you drop straight into any DM.

---

## Key Product Decisions

| Decision | Choice |
| :--- | :--- |
| **Brand Name** | **Tiwala** (Filipino for *"Trust"*) — unique on iOS & Android · *global working alias (aka): **Suredo*** |
| **Core Loop** | Create 5-second deal link → Drop in DM → Buyer funds escrow → Seller delivers proof → Buyer inspects → Release or Dispute |
| **Who can use?** | Any buyer, seller, freelancer, ticket reseller, or organizer (links open instantly in browser without forcing app install first) |
| **Scam Protection** | Built-in **Check / Verify** lookup (phone, e-wallet, bank acct, handle) + crowd-verified reporting with evidence |
| **Payment Architecture** | Licensed escrow-capable payment partner (PayMongo / Xendit for PH; Stripe Connect globally) + immutable double-entry ledger |
| **Launch Wedge** | Philippines (Messenger/Viber DM commerce) — high-anxiety niches: concert tickets, secondhand gadgets/iPhones, freelance deposits |

---

## Specification Map (Start to End)

Read in order when implementing:

1. **[01 — Product Vision & Scope](docs/01-PRODUCT-VISION.md)** — Market thesis (2026 GASA/Mastercard scam data), niches, personas, AI-agent-proof moat, metrics.
2. **[02 — Brand, Icon & Design System](docs/02-BRAND-AND-ICON.md)** — Icon spec, safe zones, color tokens (light/dark), typography, components, motion.
3. **[03 — Information Architecture & Screens](docs/03-INFORMATION-ARCHITECTURE.md)** — 5-tab nav + full screen inventory (`A1`–`H5`).
4. **[04 — User Flows & Edge Cases](docs/04-USER-FLOWS.md)** — Mermaid flowcharts for buyer/seller links, proof & auto-release timer, disputes, scam lookup/report, edge cases.
5. **[05 — Data Model (PostgreSQL)](docs/05-DATA-MODEL.md)** — Schema for users, KYC, deals, proofs, immutable double-entry `escrow_ledger`, payouts, disputes, hashed `scam_entities` & reports.
6. **[06 — API Contract & Payments/Escrow](docs/06-API-AND-PAYMENTS.md)** — REST/webhook endpoints, `PaymentAdapter` interface (PayMongo/Xendit + Stripe), BSP-safe custody model, fees, background workers.
7. **[07 — Architecture, Trust & Security](docs/07-ARCHITECTURE-AND-SECURITY.md)** — Stack, KYC tiers, anti-fraud controls, privacy/defamation safeguards for scam reports, daily reconciliation.
8. **[08 — Implementation Plan & Agent Tickets](docs/08-IMPLEMENTATION-PLAN.md)** — Monorepo layout and 6 ordered build milestones with acceptance criteria.
9. **[09 — Legal, Compliance & Solo-Founder Dispute Playbook](docs/09-LEGAL-AND-DISPUTE-PLAYBOOK.md)** — PH checklist (BSP, cyberlibel/defamation safeguards, RA 10173, DTI/SEC/BIR), objective dispute matrix, and no-team solo-founder operating guide.
10. **[10 — Ecosystem Integration (Tiwala × Sipot × Tara)](docs/10-ECOSYSTEM-INTEGRATION.md)** — Signed partner APIs & webhooks so Tiwala powers Tara Phase 2 escrow and displays optional Sipot trust badges.

---

## Interactive Prototype

Open [`prototype/index.html`](prototype/index.html) in any browser to test the clickable mobile flow:
- View active DM Escrow Deals (**iPhone 15 Pro**, **Concert Tickets**, **Freelance Logo Design**)
- Inspect proof of handoff and test **Release Funds** (with instant balance update) or **Open Dispute**
- Create a **5-Second Escrow Link** (Buyer or Seller mode) ready to paste into Messenger/Viber
- Use the **Scam Check** tab to look up a phone/e-wallet/handle and see risk status
- Check the **Escrow Wallet** (`Held`, `Available`, payout rails)
