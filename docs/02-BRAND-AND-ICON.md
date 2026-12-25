# 02 — Brand, Icon & Design System

## 1. Brand Identity
- **Name:** `Tiwala` (lowercase wordmark in UI: **`tiwala`** or title case **`Tiwala`**)
- **Tagline:** *"Verify before you pay."*
- **Personality:** Calm, trustworthy, transparent, zero-jargon. Feels like a modern bank-grade safety net built for everyday chats—never intimidating or robotic.
- **Voice:** Short, reassuring, factual. Always state **where the money is**, **what unlocks it**, and **exact deadlines** (e.g., *"₱9,000 is locked in Tiwala Escrow. Auto-releases in 23h 14m unless you open a dispute."*).

## 2. App Icon Specification

![Tiwala App Icon](../assets/brand/tiwala-app-icon.jpg)

- **Source Asset:** `assets/brand/tiwala-app-icon.jpg` (1024×1024 master)
- **Metaphor:** Rounded security shield + padlock + checkmark + handshake rendered in a single bold white mark. Immediately communicates *"neutral middleman + verified trust + safe money."*
- **Color Treatment:** Rich Emerald (`#0D9F6E`) to Deep Teal (`#0F766E`) diagonal gradient; pure white (`#FFFFFF`) emblem.
- **Platform Export Rules:**
  - **iOS:** 1024×1024 PNG, **no transparency**, **no pre-applied rounded corners**.
  - **Android Adaptive:** White emblem inside **66dp safe circle** of 108dp canvas; gradient background `#0D9F6E → #0F766E`; monochrome white silhouette for themed icons.
  - **Web / PWA:** `favicon.ico`, `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png`, `maskable-512.png`.

## 3. Color Tokens

### Brand & Semantic
| Token | Light | Dark | Usage |
| :--- | :--- | :--- | :--- |
| `--color-brand` | `#0D9F6E` | `#1CC68C` | Primary CTAs, Escrow Locked badge, active tab |
| `--color-brand-deep` | `#0F766E` | `#0D9488` | Gradients, headers, secondary accents |
| `--color-brand-soft` | `#ECFDF5` | `#0B2B22` | Escrow protection banners, verified pills |
| `--color-slate` | `#0F172A` | `#F8FAFC` | Primary headings, high-trust contrast |
| `--color-warning` | `#D97706` | `#FBBF24` | Unverified seller, inspection countdown, caution |
| `--color-warning-soft` | `#FFFBEB` | `#33250B` | Caution callouts |
| `--color-danger` | `#DC2626` | `#F87171` | High-risk scam alert, frozen dispute, cancel |
| `--color-danger-soft` | `#FEF2F2` | `#361313` | Scam warning banners |

### Neutrals
| Token | Light | Dark | Usage |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#F4F6F5` | `#0B0F0E` | App background |
| `--bg-surface` | `#FFFFFF` | `#131A18` | Cards, sheets, bottom nav |
| `--border-subtle` | `#E2E8E5` | `#232E2B` | Dividers, borders |
| `--text-primary` | `#0F172A` | `#F1F5F9` | Titles, amounts |
| `--text-secondary` | `#475569` | `#94A3B8` | Descriptions, metadata |
| `--text-muted` | `#64748B` | `#64748B` | Timestamps, placeholders |

## 4. Typography
- **Font Family:** `Plus Jakarta Sans` (wordmark, headings, hero amounts) + `Inter` (body, tables, ledger entries).
- **Tabular Numerals:** Mandatory (`font-variant-numeric: tabular-nums`) on all currency amounts (`₱38,000.00`), countdown timers (`23:14:09`), phone numbers, and reference IDs.

## 5. Layout, Spacing & Elevation
- **Grid:** 4px base unit; screen horizontal padding `16px`.
- **Radius:** Cards `20px`, Buttons `14px`, Inputs `12px`, Status Pills `999px`, Bottom Sheets `28px` top.
- **Touch Targets:** Minimum `44×44px`.

## 6. Core UI Components
1. **`DealLinkCard`** — Deal title, category icon, amount (`₱`), counterparty badge (`ID Verified` / `Unverified`), live status pill (`AWAITING PAYMENT`, `ESCROW LOCKED`, `PROOF UPLOADED`, `RELEASED`, `DISPUTED`), countdown timer.
2. **`EscrowProgressStepper`** — 4-step visual tracker: `1. Funded` → `2. Delivered` → `3. Inspect` → `4. Released`.
3. **`RiskCheckResultCard`** — Traffic-light verdict for Scam Check: **Green** (*No reports found · Remember: still use escrow!*), **Amber** (*1–2 unverified reports · Caution*), **Red** (*Confirmed scam pattern · Do NOT pay directly!*).
4. **`ReleaseConfirmControl`** — Deliberate hold/slide-to-release control (prevents accidental 1-tap release before inspecting the item).
5. **`FeeBreakdownRow`** — Transparent split showing Item Price, Protection Fee, Who Pays Fee (`Buyer`, `Seller`, or `50/50 Split`), Total Due, and Net Payout.
