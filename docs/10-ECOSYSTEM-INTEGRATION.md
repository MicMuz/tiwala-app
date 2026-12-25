# 10 — Ecosystem Integration (Tiwala × Sipot × Tara)

**Tiwala** is both a **standalone DM escrow & scam-check app** and the **optional payment/escrow engine** for **Tara**.

```mermaid
flowchart LR
    U["User (1 Phone OTP Identity)"] --> T["Tara (Outings + Transport Bidding)"]
    U --> S["Sipot (Reliability / Anti-KJ Score)"]
    U --> W["Tiwala (Escrow + Scam Check)"]
    T -- "Verified check-in / no-show" --> S
    T -- "Seat & charter escrow holds" --> W
    S -- "Optional ID Verified + Show-Up %" --> W
```

## 1. Roles of Each App
| App | Core Responsibility | Money Handled? | Standalone? |
| :--- | :--- | :--- | :--- |
| **[Sipot](https://github.com/MicMuz/sipot-app)** | Zero-money **Reliability / Anti-KJ Score**, optional **`✓ ID Verified`**, QR/GPS check-in | **No** | Yes |
| **[Tara](https://github.com/MicMuz/tara-app)** | Group outings, 3 roles (Joiner/Organizer/Transport), reverse-auction van bidding | **Phase 1: No** · Phase 2: via Tiwala | Yes |
| **[Tiwala](https://github.com/MicMuz/tiwala-app)** | Instant DM Escrow (`tiwala.app/d/:code`), immutable ledger, crowd-verified scam check | **Yes** (licensed partner) | Yes |

## 2. Shared Identity & Signed Partner API
- Linked opt-in via **salted SHA-256 hash of verified `phone_e164`**.
- All partner requests/webhooks verify `X-Partner-App`, `X-Timestamp`, `X-Signature` (HMAC-SHA256), and `Idempotency-Key`.

### Partner Endpoints Exposed by Tiwala
- `POST /v1/partner/deals` — Creates an escrow hold linked to `external_partner_ref` (e.g., Tara booking or transport charter bid).
- `POST /v1/partner/deals/:id/release` — Partner signals verified completion (respects dispute freeze!).
- `POST /v1/partner/deals/:id/refund` — Partner signals min-headcount cancel or weather refund.
- Outbound webhooks: `deal.funded`, `deal.released`, `deal.refunded`, `deal.disputed`.

### Optional Signal Consumed from Sipot
- `GET https://api.sipot.app/v1/partner/users/:phoneHash/trust` — Displays **`✓ ID Verified`** and **`Show-Up %`** on Tiwala Seller Trust Cards (`tiwala.app/@handle`).

## 3. Recommended Solo-Founder Launch Order
1. **Launch Sipot** (zero money, fast MVP) → 2. **Launch Tara Phase 1** (zero money, reuses Sipot) → 3. **Launch Tiwala** (once licensed gateway onboarding completes) → 4. **Connect Tara Phase 2** to Tiwala escrow.
