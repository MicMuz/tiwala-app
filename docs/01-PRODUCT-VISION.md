# 01 — Product Vision & Scope

## 1. One-Liner
**Tiwala** is a 5-second escrow link and scam-check tool for buying, selling, and hiring inside DMs—so strangers never have to "trust blindly" before paying.

## 2. The Problem (2026 Market Evidence)
Direct-message commerce is massive—and trust is broken:
- Per the **State of Scams Philippines 2026** report (GASA / Mastercard / Gogolook), **84% of Filipino adults** encountered scam attempts in the past year (averaging **151 attempts each**), with estimated annual losses of **₱121.8B**.
- **Digital wallet abuse surged from 34% to 73%**, while **88%** of scam attempts occur on platforms with direct messaging features.
- **Scam calls jumped 483%** in 2026 (Whoscall / InsiderPH).
- **7 in 10 victims** only realized they were scammed *on their own*—with no pre-payment warning from banks or telcos.

Today, buyers and sellers in Messenger/Viber/IG DMs are stuck choosing between:
- *"Pay first"* (buyer carries 100% of scam risk)
- *"Ship first"* (seller carries 100% of scam risk)
- *"Do a sketchy meetup"* (slow, geographically limited, still vulnerable to fake transfer screenshots)

## 3. Target Use Cases (Wedge First, Universal Engine)

| Use Case | Example Deal | Key Escrow Rules |
| :--- | :--- | :--- |
| **Concert & Event Tickets** *(Wedge)* | 2× VIP Arena Tickets — ₱9,000 | Proof of ticket transfer + hold until event entry / verification |
| **Secondhand Gadgets** *(Wedge)* | iPhone 15 Pro 256GB — ₱38,000 | Meetup QR handoff OR courier tracking + 24h inspection window |
| **Freelance / Digital Work** *(Wedge)* | Logo & Brand Kit — ₱4,500 | Optional milestone split (50% draft / 50% final files) |
| **Sneakers / Collectibles** | Limited Edition Shoes — ₱12,000 | Video proof of condition + box + waybill |
| **Deposits & Bookings** | Vacation rental / car downpayment | Release upon check-in confirmation |
| **Partner Apps (API)** | **Tara** outing seats / group buys | Embedded escrow engine via `Tiwala` API |

## 4. Personas
1. **The Cautious Buyer** — Found a great deal on Facebook Marketplace/X/IG, doesn't want to lose ₱5,000 to a fake GCash account.
2. **The Legit Seller** — Tired of buyers ghosting or asking for COD/meetups; wants to **prove they're real** with a *"Pay via Tiwala Escrow"* badge to close sales faster.
3. **The Freelancer / Creator** — Tired of clients disappearing after receiving final files; locks payment upfront before starting work.

## 5. Viral Growth Loop
Every single deal generates an **external link** (`tiwala.app/d/abc123`) pasted into Messenger, Viber, IG DM, or WhatsApp:
- Buyer creates link → sends to Seller (pulls Seller in).
- Seller adds *"Tiwala Verified · Escrow Accepted"* to their bio/post → pulls dozens of Buyers in.
- Every scam-check share (*"Heads up, this number has 4 verified reports"*) spreads organically inside community groups.

## 6. Success Metrics
- **North Star:** *Completed Escrow Volume (GMV) & Completed Deals / Week*.
- **Conversion:** % of opened `/d/:code` links that get funded within 24h (target > 35%).
- **Safety:** Confirmed fraud loss rate < 0.2% of GMV; Dispute rate < 2.0%.
- **Speed:** Median time from deal creation to link sent < 45 seconds.
