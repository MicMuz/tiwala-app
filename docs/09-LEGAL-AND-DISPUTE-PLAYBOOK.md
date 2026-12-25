# 09 — Legal, Compliance & Solo-Founder Dispute Playbook

> **Disclaimer:** Practical product/operations checklist, not formal legal advice. Have a Philippine lawyer review final Terms of Service, Privacy Policy, and scam-reporting policies before accepting live user funds.

---

## 1. Philippine Legal & Regulatory Checklist (Before Live Money)

| Area | Risk | Practical Mitigation |
| :--- | :--- | :--- |
| **BSP (Money Custody / OPS / EMI)** | Parking user funds directly in a personal bank/GCash account triggers Bangko Sentral regulation. | Use a **BSP-licensed payment gateway / partner** (PayMongo, Xendit, or partner bank) so Tiwala only *instructs* capture, hold, release, and refund—never holds cash personally. |
| **Cyberlibel / Defamation (Scam Registry)** | Publicly naming someone a "scammer" without proof invites legal complaints. | Store **salted SHA-256 hashes** of identifiers, display **masked** values (`0917****482`), **never** show `RED` from 1 unverified report, require evidence + moderation/corroboration (≥2 verified reporters), use factual neutral wording (*"4 verified reports filed"*), and keep a **Right to Appeal**. |
| **Data Privacy Act (RA 10173)** | Collecting Gov IDs, phone numbers, and chat screenshots containing personal data. | Publish Privacy Policy, encrypt sensitive docs in private buckets, redact reporter identity & bystander info in evidence, complete NPC registration once thresholds apply. |
| **Business & Tax (DTI / SEC / BIR)** | Collecting escrow protection fees legally. | Register entity before enabling live fees. Separate platform fee revenue from held escrow liabilities. |

---

## 2. Who Decides Money Release? (Objective Rules First)

A buyer **cannot** receive an item and refuse to release the money forever:

1. **Delivered + Proof + Silence → Auto-Release**
   - Once seller uploads valid proof (waybill/tracking/digital delivery) or completes the **Meetup QR Handshake**, the inspection window (`24h/48h/72h`) runs.
   - If buyer takes no action and opens no dispute, funds **auto-release** to the seller.
2. **Valid Dispute → Temporary Freeze**
   - Buyer must select a structured reason + attach evidence. Auto-release pauses (`DISPUTE_FROZEN`).
3. **Final Decision Matrix (Used by Founder / Trust & Safety)**

| Claim | Objective Evidence Checked | Default Outcome |
| :--- | :--- | :--- |
| **Seller never shipped / ghosted** | Past `delivery_due_at` with zero valid tracking/proof | **100% Auto-Refund** (zero human needed) |
| **Buyer received item, refuses to release** | Courier shows *Delivered* (or Meetup QR scanned) + inspection timer expired with no valid defect proof | **100% Release** to Seller |
| **Fake / damaged / wrong item** | Unboxing video, IMEI/serial mismatch, official verification proof | **Full Refund** (return required if courier) |
| **Concert ticket denied at gate** | `event_hold_until` active + venue denial notice / duplicate barcode proof | **100% Refund** to Buyer |
| **Incomplete freelance work** | Agreed deal scope/checklist vs. delivered files | **Partial Split** or revision window |

---

## 3. Solo-Founder / "No Team Yet" Operating Playbook

You do **not** need a full team to launch safely:

1. **Keep early limits tight:**
   - Cap **Tier 0** deals at **₱10,000 active** while you validate. Only unlock higher limits for **ID-Verified (Tier 1)** users.
2. **Automate 90%+ of decisions:**
   - Meetup QR handshakes release instantaneously.
   - Unanswered deliveries auto-refund at deadline.
   - Undisputed inspections auto-release at timer expiry.
3. **Structured, async disputes (no burnout):**
   - Force structured inputs (reason code + ≤300 words + proof).
   - Give counterparty **48h to respond**, then batch-review disputes once per day (15–30 min/day) with a published **3–5 business day SLA**.
4. **AI-assisted triage, human final call:**
   - Have AI summarize both sides' evidence + timeline into 5 bullets so **you** can decide accurately in 2 minutes—never let AI blindly confiscate user funds.
5. **When to hire your first part-time T&S / Ops helper:**
   - Trigger: **> 10 open disputes/week** OR **> ₱1,000,000 monthly escrowed GMV**.

---

## 4. Required Pre-Payment / Pre-Report Checkboxes
- [ ] Checkout: *"I agree to the **Terms of Service** and **Auto-Release Rules** (funds release automatically once the inspection timer ends unless a valid dispute is filed)."*
- [ ] Scam Report: *"I declare this report is truthful and based on a real transaction to the best of my knowledge; false reports may result in account suspension."*
