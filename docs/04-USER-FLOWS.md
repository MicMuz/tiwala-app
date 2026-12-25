# 04 — User Flows & Edge Cases

## 1. End-to-End DM Escrow Deal Flow

```mermaid
flowchart TD
    A["Buyer or Seller in Messenger/Viber/IG DM"] --> B["Creates 5-Sec Link (B1-B4)"]
    B --> C["Sends tiwala.app/d/code in DM"]
    C --> D["Counterparty opens SSR link (C1) — sees terms & Risk Check"]
    D --> E{"Both accept terms?"}
    E -- "Decline / Edit" --> F["Counter-offer terms or Cancel"]
    E -- "Accept" --> G["Buyer funds Escrow: GCash / Maya / QR Ph / Card (C3)"]
    G --> H["Double-entry Ledger: HOLD_CAPTURE (ESCROW_HELD)"]
    H --> I["Seller notified: 'Safe to ship / meet / start work'"]
    I --> J["Seller delivers + uploads proof (C4) OR Meetup QR (C5)"]
    J --> K["Inspection Window starts (24h / 48h / 72h)"]
    K --> L{"Buyer action before timer ends?"}
    L -- "Slide to Release" --> M["Ledger: RELEASE -> Seller Available Balance"]
    L -- "Open Dispute" --> N["Ledger: DISPUTE_FREEZE -> Support Review (48h reply)"]
    L -- "Timer expires silently" --> M
    N --> O["Resolution: Full Refund / Partial Split / Release"]
```

## 2. Crowd-Verified Scam Check & Reporting Flow

```mermaid
flowchart TD
    A["User pastes Phone / GCash / Bank / Handle / URL (D1)"] --> B["Normalize & SHA-256 Hash Identifier"]
    B --> C["Lookup scam_entities + Tiwala Verified Users"]
    C --> D{"Match Status?"}
    D -- "Verified Scam Reports >= 2" --> E["RED: High Risk — Do NOT pay directly!"]
    D -- "1 Report / Pending Review" --> F["AMBER: Caution — Use Escrow Only"]
    D -- "No Reports Found" --> G["GREEN: No reports yet (Still recommend Escrow)"]
    G --> H["1-Tap 'Create Escrow Link for This Deal'"]
    F --> H
    E --> I["Warning + Shareable Alert Card"]
```

## 3. Edge Cases & Required Safeguards

| Edge Case | Required System Behavior |
| :--- | :--- |
| **Buyer never taps "Release" after receiving item** | After seller uploads valid proof, inspection countdown (`24h/48h/72h`) runs. If buyer takes no action and opens no dispute, escrow **auto-releases** to seller (reminders sent at 12h, 3h, and 1h remaining). |
| **Seller accepts deal but never ships/delivers** | Delivery deadline passes (default `72h`) with no proof → Buyer can tap **`Cancel & Auto-Refund 100%`** with zero fee. |
| **Fake courier receipt or fake screenshot proof** | Require **tracking number lookup** (where supported) + buyer confirmation window before auto-release begins; buyer can freeze with 1 tap if tracking shows invalid/wrong city. |
| **Malicious / false scam report (defamation / competitor attack)** | Single anonymous report **never** turns an identifier RED. Requires evidence screenshot + moderation review OR corroboration from ≥2 independent accounts with verified phone numbers. Right-to-appeal workflow built in (`D3`). |
| **Meetup QR handoff** | Buyer inspects phone/item physically, **then** reveals QR code. Seller scans → both screens confirm → instant release (zero waiting period). |
| **Concert ticket verification** | Ticket deals support an optional **`Event-Day Hold`**: funds stay locked until `event_start + 2h` so buyers are protected if a barcode is duplicated/denied at the gate. |
| **Two users try to release & dispute at the same second** | Atomic PostgreSQL row lock on `deals` row; only the first state transition commits. |
| **Off-platform payment scammer sends fake "Tiwala Paid" screenshot** | Every real funded deal is verified **only inside `tiwala.app/d/:code`** or via push notification — never trust screenshots. Educate sellers prominently on screen `C1`. |
