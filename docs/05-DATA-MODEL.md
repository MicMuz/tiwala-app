# 05 — Data Model (PostgreSQL)

All money is stored as **integer minor units** (`BIGINT`, e.g. centavos for `PHP`). Never use floats. Primary keys are **UUIDv7**.

## 1. Core Enums
```sql
CREATE TYPE user_kyc_tier AS ENUM ('TIER_0_UNVERIFIED', 'TIER_1_ID_VERIFIED', 'TIER_2_MERCHANT');
CREATE TYPE deal_category AS ENUM ('TICKETS', 'GADGET', 'FASHION', 'FREELANCE', 'DEPOSIT', 'COLLECTIBLE', 'OTHER');
CREATE TYPE delivery_type AS ENUM ('MEETUP_QR', 'COURIER_SHIPPING', 'DIGITAL_TRANSFER', 'MILESTONE_WORK');
CREATE TYPE fee_payer AS ENUM ('BUYER', 'SELLER', 'SPLIT_50_50');
CREATE TYPE deal_status AS ENUM (
  'DRAFT', 'AWAITING_ACCEPTANCE', 'AWAITING_PAYMENT', 'FUNDED_ESCROW',
  'PROOF_UPLOADED', 'INSPECTION_WINDOW', 'COMPLETED_RELEASED',
  'CANCELLED', 'AUTO_REFUNDED', 'DISPUTED', 'RESOLVED_REFUND', 'RESOLVED_SPLIT'
);
CREATE TYPE escrow_entry_type AS ENUM (
  'HOLD_CAPTURE', 'PLATFORM_FEE', 'SELLER_RELEASE', 'REFUND_TO_BUYER',
  'DISPUTE_FREEZE', 'DISPUTE_UNFREEZE', 'PAYOUT_WITHDRAWAL'
);
CREATE TYPE scam_entity_type AS ENUM ('PHONE_E164', 'EWALLET_GCASH', 'EWALLET_MAYA', 'BANK_ACCOUNT', 'SOCIAL_HANDLE', 'URL');
CREATE TYPE risk_verdict AS ENUM ('GREEN_CLEAN', 'AMBER_CAUTION', 'RED_HIGH_RISK');
```

## 2. Schema Definition

### Users & KYC
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  phone_e164 TEXT UNIQUE,
  email TEXT UNIQUE,
  handle TEXT UNIQUE, -- e.g. tiwala.app/@juanstore
  display_name TEXT NOT NULL,
  avatar_url TEXT,
  kyc_tier user_kyc_tier NOT NULL DEFAULT 'TIER_0_UNVERIFIED',
  completed_deals_count INT NOT NULL DEFAULT 0,
  dispute_free_pct NUMERIC(5,2) NOT NULL DEFAULT 100.00,
  avg_rating NUMERIC(3,2),
  pin_hash TEXT, -- extra gate for release/withdrawal
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE kyc_verifications (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  doc_type TEXT NOT NULL, -- 'PHILSYS' | 'DRIVERS_LICENSE' | 'PASSPORT' | 'UMID' | 'DTI_BIR'
  status TEXT NOT NULL DEFAULT 'PENDING', -- 'PENDING' | 'APPROVED' | 'REJECTED'
  provider TEXT,
  provider_ref TEXT,
  masked_metadata JSONB DEFAULT '{}',
  reviewed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Deals, Milestones & Proofs
```sql
CREATE TABLE deals (
  id UUID PRIMARY KEY,
  code TEXT UNIQUE NOT NULL, -- short slug for tiwala.app/d/:code
  creator_id UUID NOT NULL REFERENCES users(id),
  buyer_id UUID REFERENCES users(id),
  seller_id UUID REFERENCES users(id),
  external_partner_ref TEXT, -- e.g. Tara outing_id/booking_id when embedded via API
  category deal_category NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  delivery_type delivery_type NOT NULL,
  status deal_status NOT NULL DEFAULT 'AWAITING_ACCEPTANCE',
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  item_amount_minor BIGINT NOT NULL CHECK (item_amount_minor > 0),
  platform_fee_minor BIGINT NOT NULL DEFAULT 0,
  fee_payer fee_payer NOT NULL DEFAULT 'SPLIT_50_50',
  buyer_total_minor BIGINT NOT NULL,
  seller_net_minor BIGINT NOT NULL,
  proof_requirements TEXT[] DEFAULT '{}', -- e.g. ['IMEI video', 'Official receipt']
  delivery_deadline_hours INT NOT NULL DEFAULT 72,
  inspection_window_hours INT NOT NULL DEFAULT 24,
  event_hold_until TIMESTAMPTZ, -- for concert tickets / deposits
  inspection_ends_at TIMESTAMPTZ,
  delivery_due_at TIMESTAMPTZ,
  meetup_qr_token TEXT UNIQUE, -- HMAC-signed 1-time handoff QR
  payment_provider TEXT, -- 'PAYMONGO' | 'XENDIT' | 'STRIPE'
  payment_intent_id TEXT UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_deals_buyer ON deals (buyer_id, created_at DESC);
CREATE INDEX idx_deals_seller ON deals (seller_id, created_at DESC);
CREATE INDEX idx_deals_timers ON deals (status, inspection_ends_at, delivery_due_at);

CREATE TABLE deal_milestones (
  id UUID PRIMARY KEY,
  deal_id UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
  sort_order INT NOT NULL,
  title TEXT NOT NULL, -- e.g. 'Draft Concepts', 'Final Source Files'
  amount_minor BIGINT NOT NULL,
  status TEXT NOT NULL DEFAULT 'LOCKED', -- 'LOCKED' | 'PROOF_UPLOADED' | 'RELEASED' | 'DISPUTED'
  released_at TIMESTAMPTZ
);

CREATE TABLE deal_proofs (
  id UUID PRIMARY KEY,
  deal_id UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
  uploaded_by UUID NOT NULL REFERENCES users(id),
  proof_type TEXT NOT NULL, -- 'WAYBILL' | 'UNBOXING_VIDEO' | 'TICKET_TRANSFER' | 'MEETUP_PHOTO' | 'DIGITAL_FILE'
  media_url TEXT NOT NULL,
  tracking_courier TEXT,
  tracking_number TEXT,
  notes TEXT,
  captured_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE deal_messages (
  id UUID PRIMARY KEY,
  deal_id UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
  sender_id UUID REFERENCES users(id), -- NULL = system audit event
  is_system_event BOOLEAN NOT NULL DEFAULT false,
  body TEXT NOT NULL,
  media_url TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Immutable Double-Entry Escrow Ledger & Payouts
```sql
CREATE TABLE escrow_ledger (
  id UUID PRIMARY KEY,
  deal_id UUID REFERENCES deals(id),
  account_owner_id UUID, -- NULL = Tiwala Platform Escrow / Fee account
  account_bucket TEXT NOT NULL, -- 'ESCROW_HELD' | 'USER_AVAILABLE' | 'DISPUTE_FROZEN' | 'PLATFORM_FEE' | 'EXTERNAL_RAIL'
  entry_type escrow_entry_type NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  signed_amount_minor BIGINT NOT NULL,
  idempotency_key TEXT UNIQUE NOT NULL,
  note TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE payouts (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  currency CHAR(3) NOT NULL DEFAULT 'PHP',
  amount_minor BIGINT NOT NULL,
  destination_type TEXT NOT NULL, -- 'GCASH' | 'MAYA' | 'BANK_INSTAPAY' | 'BANK_PESONET' | 'STRIPE_CONNECT'
  destination_ref_masked TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'PENDING',
  provider_payout_id TEXT UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at TIMESTAMPTZ
);
```

### Disputes & Crowd-Verified Scam Registry
```sql
CREATE TABLE disputes (
  id UUID PRIMARY KEY,
  deal_id UUID UNIQUE NOT NULL REFERENCES deals(id),
  opened_by UUID NOT NULL REFERENCES users(id),
  reason TEXT NOT NULL,
  description TEXT NOT NULL,
  evidence_urls TEXT[] DEFAULT '{}',
  seller_response TEXT,
  seller_evidence_urls TEXT[] DEFAULT '{}',
  status TEXT NOT NULL DEFAULT 'OPEN', -- 'OPEN' | 'AWAITING_SELLER' | 'UNDER_REVIEW' | 'RESOLVED_REFUND' | 'RESOLVED_SPLIT' | 'RESOLVED_RELEASE'
  refund_amount_minor BIGINT,
  resolution_note TEXT,
  resolved_by UUID REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  resolved_at TIMESTAMPTZ
);

CREATE TABLE scam_entities (
  id UUID PRIMARY KEY,
  entity_type scam_entity_type NOT NULL,
  identifier_hash TEXT NOT NULL, -- SHA-256 of normalized identifier + server pepper
  display_masked TEXT NOT NULL, -- e.g. '0917****482' (privacy-safe)
  verdict risk_verdict NOT NULL DEFAULT 'GREEN_CLEAN',
  verified_reports_count INT NOT NULL DEFAULT 0,
  unverified_reports_count INT NOT NULL DEFAULT 0,
  common_tactics TEXT[] DEFAULT '{}',
  last_reported_at TIMESTAMPTZ,
  UNIQUE (entity_type, identifier_hash)
);

CREATE TABLE scam_reports (
  id UUID PRIMARY KEY,
  entity_id UUID NOT NULL REFERENCES scam_entities(id),
  reporter_id UUID NOT NULL REFERENCES users(id),
  incident_amount_minor BIGINT,
  incident_date DATE,
  tactic TEXT NOT NULL,
  description TEXT NOT NULL,
  evidence_urls TEXT[] DEFAULT '{}', -- private bucket; redacted before display
  status TEXT NOT NULL DEFAULT 'PENDING', -- 'PENDING' | 'VERIFIED' | 'REJECTED' | 'APPEALED'
  reviewed_by UUID REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## 3. Core Accounting Invariants
1. Every ledger transaction sharing an `idempotency_key` MUST sum to **0** (`SUM(signed_amount_minor) == 0`).
2. `escrow_ledger` is **append-only** (DB trigger rejects `UPDATE` / `DELETE`).
3. No deal may move to `FUNDED_ESCROW` without a verified payment webhook and matching `HOLD_CAPTURE` ledger entry.
