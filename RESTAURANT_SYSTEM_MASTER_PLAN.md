# RestaurantOS (Local-First) — Full Product + Execution Blueprint

> Goal: Build a production-grade, local restaurant management platform where customer ordering, kitchen operations, billing, inventory, CRM, marketing, and daily accounting all run from one system with offline resilience.

---

## 1) Problem Statement & Success Criteria

### Business Problems to Solve
- Order mistakes and delays between waiter, cashier, and kitchen.
- No unified visibility for dine-in, takeaway, and delivery.
- Weak control on inventory, udhaar, and payment reconciliation.
- No structured customer engagement (offers, WhatsApp, city-wise targeting).
- No dependable daily/shift-wise performance and accounting reports.

### Success Criteria (90-day target post-go-live)
- 30–40% faster order-to-serve time.
- 100% digital daily sales and payment statement closure.
- 20%+ reduction in stock variance/wastage leakage.
- 15%+ growth in repeat customers via CRM + campaigns.
- <1% payment mismatch at day-end reconciliation.

---

## 2) Scope (Directly Mapped to Your Requirements)

### Customer Ordering
- QR scan menu (table QR, takeaway QR, delivery campaign QR).
- Order types:
  - Dine-in
  - Takeaway
  - Door-to-door delivery
  - Cash order
  - Online prepaid order
  - Udhaar/credit order
- Add-ons/modifiers/instructions (e.g., less spicy, no onion).
- Offer & discount rules (coupon, happy hour, city campaign, keyword campaign).
- Order status messaging (SMS/WhatsApp) per stage.

### Operations & Kitchen
- KDS (Kitchen Display System) queue by station.
- KOT print fallback.
- Item preparation timers + priority lanes.
- Ready notifications to service/cashier/customer.

### Billing & Payments
- Cash, UPI, cards, wallets, split payment.
- Instant transfer payment confirmation (gateway/webhook).
- Udhaar ledger + reminders + recovery tracking.
- Refund/cancellation with role-based authorization.

### Inventory
- Ingredient-level stock ledger.
- Recipe/BOM based auto-deduction from orders.
- Purchase inward + wastage + variance + stock audit.
- Low-stock and reorder alerts.

### CRM + Communication
- Customer profile with city-wise search.
- Keyword/tag segmentation (family, office, vegan, premium, etc.).
- WhatsApp management, SMS templates, click-to-call queue.
- Per-order and campaign messaging.

### Reporting
- Daily order statement.
- Daily payment statement.
- Per-day, per-shift, per-staff dashboards.
- Tax/GST summary.
- Channel performance (dine-in/takeaway/delivery/online).

### Staff Management
- Roles, permissions, shifts, attendance.
- Activity audit trail (who edited price/order/payment/stock).

### Marketing + SEO + Ads
- SEO-friendly menu/category pages.
- Google Maps integration for outlet + delivery routing.
- Campaign manager with coupon attribution.
- Ad ROI reporting (spend, CAC, conversion, ROAS).

### Maintenance
- Backup/restore plan.
- Monitoring and alerting.
- Patch/update with rollback policy.

---

## 3) Product Modules (Build Order)

1. **Core POS + QR Ordering**
2. **Kitchen + KOT/KDS**
3. **Payments + Reconciliation + Udhaar**
4. **Inventory + Recipes**
5. **CRM + Messaging**
6. **Reports + Statements**
7. **Staff + Access Control + Audit**
8. **Marketing + Ads + SEO + Maps**
9. **Maintenance & Reliability Toolkit**

---

## 4) Local-First Technical Architecture

### Deployment Model
- Primary node: on-prem server in restaurant (all essential operations run locally).
- Edge clients: waiter tablets, cashier desktop, kitchen screen.
- Optional cloud node: nightly sync for owner analytics + backup.

### High-Level Components
- Frontend apps:
  - Customer web menu (mobile responsive)
  - POS/cashier panel
  - KDS panel
  - Admin/backoffice panel
- Backend API service (REST + webhook listeners).
- PostgreSQL (transactional data).
- Redis (queue, temporary lock, idempotency cache).
- Message service integrations (SMS/WhatsApp).
- Payment gateway integration (UPI/cards).
- Print service daemon (KOT/bill printer).

### Offline Resilience Model
- Local write-first for all critical transactions.
- Sync jobs to cloud (event-based + nightly full sync).
- Conflict strategy: server timestamp + sequence + reconciliation queue.
- Retry policy for webhook/message failures.

---

## 5) Hardware & Network Blueprint

### Minimum Production Setup
- 1 Mini server (16 GB RAM, 512 GB NVMe SSD, i5/Ryzen class, UPS).
- 1 Cashier terminal + receipt printer.
- 1–2 kitchen displays (or tablet + KOT printer fallback).
- 2–6 waiter tablets (based on seating volume).
- Dual internet (fiber + 4G/5G backup) and managed router.

### Recommended SOP
- Static local IPs for server/printers.
- Dedicated VLAN/SSID for business devices.
- Daily UPS health check and weekly restart window.

---

## 6) Database Domain Model (Implementation-Level)

### Master Tables
- `outlets`, `tables`, `table_qr_codes`
- `menu_categories`, `menu_items`, `menu_item_variants`, `menu_modifiers`
- `ingredients`, `recipes`, `vendors`, `purchase_orders`
- `staff`, `roles`, `permissions`, `shifts`
- `customers`, `customer_addresses`, `customer_tags`, `cities`
- `campaigns`, `coupons`, `message_templates`

### Transaction Tables
- `orders`, `order_items`, `order_item_modifiers`, `order_status_history`
- `kitchen_tickets`, `kitchen_stations`
- `payments`, `payment_attempts`, `refunds`, `cash_register_closures`
- `credit_ledgers` (udhaar), `credit_recoveries`
- `inventory_ledger`, `wastage_entries`, `stock_audits`
- `notifications`, `call_logs`
- `audit_logs`

### Core Data Rules
- Idempotency key mandatory for order create and payment callback.
- Soft delete for business entities; hard delete restricted to super-admin utilities.
- Immutable finalized invoices (reversal via credit note only).

---

## 7) API Surface (MVP)

### Customer APIs
- `GET /menu?outlet=:id&table=:id`
- `POST /orders`
- `GET /orders/:id/status`

### POS/Kitchen APIs
- `GET /kds/tickets?station=:id`
- `PATCH /kds/tickets/:id/status`
- `POST /orders/:id/print-kot`

### Payment APIs
- `POST /payments/initiate`
- `POST /payments/webhook`
- `POST /orders/:id/mark-cash`
- `POST /credit/:customerId/settle`

### Inventory APIs
- `POST /inventory/inward`
- `POST /inventory/wastage`
- `GET /inventory/stock-levels`

### Reporting APIs
- `GET /reports/orders/daily`
- `GET /reports/payments/daily`
- `GET /reports/staff/performance`

---

## 8) End-to-End Workflows (Operational)

### A) Dine-in QR
1. Customer scans table QR.
2. Menu opens with table context.
3. Cart placement creates order in `PLACED`.
4. KOT dispatched to kitchen station queues.
5. Kitchen marks item ready.
6. Service confirms delivered.
7. Bill settlement through selected payment method.
8. Invoice + feedback message auto-sent.

### B) Delivery
1. Order source: website/call/WhatsApp.
2. Address selected + maps pin verification.
3. ETA committed and kitchen scheduled.
4. Rider assignment + route dispatch.
5. Status messages sent (prepared/out-for-delivery/delivered).
6. Payment closure and delivery proof capture.

### C) Udhaar
1. Bill marked `CREDIT`.
2. Due date + reminder cadence stored.
3. Auto reminders via WhatsApp/SMS.
4. Recovery entries update ledger and aging report.

---

## 9) Edge Cases & Controls

- Duplicate taps / repeated API call → idempotency key enforcement.
- Item out-of-stock after cart stage → real-time stock validation at checkout.
- Internet failure → local queue + deferred sync.
- Payment webhook delay → pending state with reconciliation worker.
- Printer failure → failover to KDS and manual reprint queue.
- Staff misuse (void/refund abuse) → threshold alerts + mandatory manager PIN.
- Delivery delay disputes → timestamped status audit and rider events.
- Shift cash mismatch → forced closure checklist + exception sign-off.

---

## 10) Security, Compliance & Audit

- RBAC for every module/action.
- 2FA for owner/admin accounts.
- Session timeout + PIN lock for billing screens.
- Encrypted backups at rest and in transit.
- PII masking for non-privileged views.
- Daily immutable audit log snapshot.
- Tax/GST finalization windows + correction path.

---

## 11) Implementation Plan (14 Weeks)

### Phase 0 — Discovery & Design (Week 1)
- Process workshops, menu modeling, tax/payment rules.
- Finalize wireframes + SOP baseline.

### Phase 1 — MVP Core (Weeks 2–5)
- QR menu, cart, order create, POS billing.
- KDS/KOT integration.
- Cash + online payment basics.

### Phase 2 — Finance & Inventory (Weeks 6–8)
- Udhaar ledger and reminders.
- Recipe-based stock deduction.
- Daily order/payment reports.

### Phase 3 — CRM & Communications (Weeks 9–10)
- Customer segmentation by city/tags.
- WhatsApp/SMS flows and templates.
- Campaign/coupon engine basics.

### Phase 4 — Staff, Audit, Reliability (Weeks 11–12)
- Roles/permissions/attendance.
- Audit logs + backups + monitoring.

### Phase 5 — SEO, Ads, Go-Live (Weeks 13–14)
- SEO menu pages + maps.
- Ads attribution dashboard.
- UAT, training, pilot and go-live.

---

## 12) Test Strategy (Full Proof)

### Functional
- Order lifecycle tests (all order types).
- Payment lifecycle tests (success/fail/timeout/refund).
- Inventory deduction correctness by recipe.
- Udhaar and settlement flows.

### Non-Functional
- Load test (peak orders/hour target).
- Backup restore drill.
- Network outage simulation.
- Printer/kitchen failover simulation.

### Acceptance Gates
- P0 defects = 0 before go-live.
- Day-end reconciliation variance <1% in pilot week.
- 95th percentile order API response <800 ms local network.

---

## 13) Operational Reports (Must-Have)

### Daily
- Orders summary (count, AOV, top items).
- Payment summary (cash/online/credit split).
- Cancel/refund exceptions.
- Kitchen prep SLA report.

### Weekly
- City-wise customer growth.
- Campaign and coupon performance.
- Stock variance and wastage trends.
- Staff productivity.

### Monthly
- P&L style summary by channel.
- Repeat customer ratio.
- Delivery SLA and complaint trends.

---

## 14) Marketing & Advertising Engine

- Segment builder (city, order history, tags, basket value).
- Broadcast workflows (WhatsApp/SMS).
- Offer automation rules (inactive 30-day customer, birthday, festival).
- Coupon attribution by source (Meta, Google, leaflet QR, influencer).
- Dashboard metrics: spend, leads, conversions, CAC, ROAS, retention.

---

## 15) Maintenance & Support Model

### Daily Runbook
- Verify backup success.
- Check payment reconciliation.
- Review failed messages/webhooks.

### Weekly Runbook
- Reconcile stock anomalies.
- Validate printer/KDS device health.
- Patch low-risk updates.

### Monthly Runbook
- Security patch cycle.
- UPS and storage health audit.
- Restore drill from encrypted backup.

### Incident Severity Matrix
- Sev-1: Ordering/payments down (response <15 min).
- Sev-2: One module degraded (response <1 hour).
- Sev-3: Minor UI/report issue (response <1 business day).

---

## 16) Budgetary Estimate (Indicative)

> Exact numbers depend on city, scale, and provider contracts.

- Hardware setup: medium one-time cost.
- Core build + rollout: medium-high project cost.
- Monthly recurring: SMS/WhatsApp, payment gateway, cloud backup, support.
- Break-even lever: improved table turnover, reduced leakage, better repeat sales.

---

## 17) Final Go-Live Checklist

- [ ] Menu, pricing, taxes, modifiers approved.
- [ ] QR codes generated and physically placed.
- [ ] Kitchen stations and printers mapped.
- [ ] Payment methods live-tested (cash + online).
- [ ] Udhaar policy and reminder cadence configured.
- [ ] Inventory opening stock and recipes verified.
- [ ] Staff roles/PINs created and trained.
- [ ] Daily statement format signed-off by owner.
- [ ] Backup + restore drill completed.
- [ ] Pilot shift completed without P0 defect.

---

## 18) Immediate Next Step (Action Plan for This Week)

1. Conduct 1-day business process workshop.
2. Freeze MVP scope (Phase 1 deliverables only).
3. Collect menu/recipe/tax master data in templates.
4. Approve hardware procurement list.
5. Start UI wireframe + API contract sprint.

If you want, next I can generate:
- detailed PRD,
- database schema (SQL),
- API specs (OpenAPI),
- and sprint-wise Jira backlog.
