# 03 — Information Architecture & Screen Inventory

## 1. Primary Navigation Structure
5-item bottom tab bar (mobile-first; responsive desktop web app for shared `/d/:code` links):

1. **Deals** (`/` — shield icon): Active, pending, completed, and disputed escrow deals.
2. **Check** (`/check` — search/radar icon): **Verify-Before-You-Pay** lookup for phone numbers, e-wallet numbers, bank accounts, and social handles + scam reporting.
3. **New Link (`+`)** (`/new` — centered elevated Emerald button): Create a 5-second escrow link to drop into any DM.
4. **Alerts** (`/alerts` — bell icon): Payment funded, proof uploaded, countdown expiring, dispute updates, scam watch alerts.
5. **Wallet** (`/wallet` — wallet icon): Escrow balances (`Held`, `Pending Release`, `Available`), Transaction Ledger, KYC Status, Payout Accounts, Settings.

## 2. Complete Screen-by-Screen Inventory

### A. Onboarding & Auth
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `A1` | **Splash** | Tiwala shield icon + deep link check (`/d/:code`). |
| `A2` | **Welcome (3 slides)** | 1) *Drop a link in any DM*, 2) *Money stays locked until handoff*, 3) *Check anyone before you pay*. |
| `A3` | **Phone / Email OTP Auth** | `+63` default + global selector, Apple/Google SSO. Note: Web viewers can inspect `/d/:code` **without** logging in. |
| `A4` | **Basic Profile & KYC Prompt** | Display name, optional seller handle, optional *"Verify ID in 60s for higher limits & Verified Badge"*. |

### B. Deal Creation (5-Second Link Flow)
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `B1` | **Who Are You?** | Toggle: `I'm Buying` / `I'm Selling` / `I'm Freelancing`. |
| `B2` | **Deal Details** | Item/service title, category (`Tickets`, `Gadget`, `Fashion`, `Freelance`, `Deposit`, `Other`), price (`₱`), delivery type (`In-Person Meetup`, `Courier Shipping`, `Digital Transfer / Work`), inspection window (`On Meetup`, `24h`, `48h`, `72h`). |
| `B3` | **Fee Split & Terms** | Choose who pays the Tiwala fee (`Buyer`, `Seller`, or `Split 50/50`), optional proof checklist (e.g., *"IMEI video + receipt"*), optional milestone split for freelance deals. |
| `B4` | **Link Ready & Share Sheet** | Copyable `https://tiwala.app/d/xxxxxx`, 1-tap share to Messenger/Viber/WhatsApp/IG, QR code for in-person meetups, pre-written polite DM message template. |

### C. Deal Room & Public Link (`/d/:code`)
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `C1` | **Public Deal Landing (SSR Web + App)** | Fast preview showing title, amount, counterparty KYC tier, live scam-check status, exact escrow rules, and `Accept & Fund Escrow` / `Accept Deal` CTA. |
| `C2` | **Active Deal Room** | **`EscrowProgressStepper`**, countdown timer, pinned amount card, Proof Gallery (shipping waybill, unboxing/IMEI video, ticket transfer proof, meetup QR), lightweight audit chat thread (every message timestamped for dispute evidence). |
| `C3` | **Checkout / Fund Escrow** | Payment method picker: **GCash**, **Maya**, **QR Ph**, **Debit/Credit Card**, **Tiwala Wallet**. Clear fee breakdown before paying. |
| `C4` | **Upload Proof of Handoff Sheet** | Seller uploads courier receipt/waybill, ticket transfer screenshot, tracking link, or live camera photo (tagged with timestamp + optional GPS). |
| `C5` | **In-Person Meetup QR Handshake** | Seller scans Buyer's 1-time QR code (or both tap *"Confirm Handoff"*) right after inspecting the item physically → instant escrow release. |
| `C6` | **Inspect & Release Control** | Buyer uses deliberate **`Slide to Release ₱X`** control — or taps **`Report Issue / Freeze Funds`**. |

### D. Scam Check & Crowd-Verified Registry
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `D1` | **Scam Check Search** | Single smart input: accepts phone (`0917...`), GCash/Maya number, bank account, Facebook/IG/X handle, or paste a suspicious URL. Runs instant hashed lookup + shows counterparty Tiwala history if registered. |
| `D2` | **Risk Result Sheet** | Traffic-light verdict (`Green / Amber / Red`), count of **verified reports** vs. **unverified tips**, last reported date, common tactic tags (*Fake ticket, Payment-first ghosting, Fake receipt*), ***"Even green results should use Tiwala Escrow"*** reminder. |
| `D3` | **Submit Scam Report** | Select entity type, enter identifier, incident amount, date, description, upload screenshot evidence (redacts reporter's personal info publicly). Flagged reports go through moderation/corroboration before turning Red. |

### E. Disputes & Resolution
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `E1` | **Open Dispute Sheet** | Reason (`Item never sent`, `Fake/damaged item`, `Wrong item`, `Ticket denied`, `Incomplete freelance work`), narrative, photo/video evidence upload. Immediately **freezes escrow release**. |
| `E2` | **Dispute Thread & Counter-Response** | Gives Seller 48h to submit counter-evidence; structured timeline visible to both parties + Tiwala Trust & Safety moderator. |
| `E3` | **Resolution Outcome** | Full Refund, Partial Refund (agreed split), or Release to Seller — with immutable audit note. |

### F. Wallet, Verification & Profile
| ID | Screen | Purpose & Key Elements |
| :--- | :--- | :--- |
| `F1` | **Escrow Wallet** | 3 clear buckets: `Held in Escrow`, `Pending Payout`, `Available to Withdraw`. Link GCash / Maya / Bank account (InstaPay/PESONet). |
| `F2` | **Transaction Ledger** | Immutable chronological log with downloadable PDF receipts. |
| `F3` | **ID Verification (KYC)** | Gov ID + liveness selfie (PhilSys, Driver's License, Passport, UMID) → unlocks higher escrow limits & Verified Badge. |
| `F4` | **Public Seller Trust Card** | Shareable link (`tiwala.app/@handle`) showing Verified badge, completed deals count, dispute-free %, and escrow-accepted button for IG/FB bios. |
| `F5` | **Settings & Security** | PIN/Biometric lock for releases & withdrawals, 2FA, notifications, privacy, support. |
