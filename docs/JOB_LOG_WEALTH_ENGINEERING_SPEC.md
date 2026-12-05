# Thoroughbred Job Log — Wealth-Engineering Operating System Specification

**Status:** Product requirements and implementation blueprint  
**Owner:** Thoroughbred Moving Services  
**Purpose:** Turn the Job Log into the reliable operating-intelligence platform for a highly profitable, scalable moving and storage enterprise.

> This document defines the target system. A requirement listed here is not evidence that it has been implemented. Every capability must be inspected, built, tested, and marked with its actual status.

## 1. Prime objective

Build a system that helps Thoroughbred Moving Services maximize **sustainable, risk-adjusted owner wealth**, not merely revenue or job count. The platform must help the company win profitable customers, price accurately, dispatch efficiently, use crews and vehicles productively, retain customers, expand territory, protect cash flow, reduce owner dependence, and build durable enterprise value.

Ambitious growth scenarios should include $250K, $500K, $1M, $5M, and $10M revenue milestones, but must be modeled from real capacity, contribution margin, staffing, fleet, working capital, management overhead, customer demand, and risk—not simple linear multiplication. Never promise a wealth outcome.

## 2. Non-negotiable data integrity

- Preserve all historical job records. Back up data before migrations or bulk changes.
- Never invent, silently overwrite, or silently delete records.
- Assign stable unique IDs; imports must be idempotent and must not create duplicates.
- Normalize customers, jobs, addresses, services, crews, vehicles, payments, and expenses into consistent entities with explicit relationships.
- Keep scheduled, quoted, booked, completed, invoiced, collected, refunded, disputed, and cancelled statuses distinct.
- Distinguish gross booked revenue, earned revenue, cash collected, receivables, platform fees, direct costs, contribution profit, operating profit, and owner distributions.
- Record source, timestamp, author, and change history for material edits.
- Reconcile imported totals against source exports; report exceptions instead of silently forcing totals to match.
- Separate verified facts, calculated values, assumptions, estimates, and forecasts.
- Validate dates, currency, mileage, quantities, percentages, required fields, and status transitions.
- Provide import preview, duplicate detection, validation errors, rollback strategy, and reconciliation report.

## 3. Job-level economic ledger

For every job, capture or calculate when data is available:

- Quote, booked amount, approved add-ons, discounts, taxes/fees, gross amount, amount invoiced, amount collected, balance due, refunds, chargebacks, and platform deductions.
- Service type, origin/destination, mileage, travel time, on-site duration, total elapsed time, containers/boxes, rooms/items where relevant, and job complexity.
- Crew members, roles, labor hours, wages, bonuses, tips, subcontractor payments, and payroll burden where applicable.
- Vehicle, trailer, equipment, fuel, mileage cost, tolls, parking, supplies, maintenance allocation, insurance allocation, and other attributable costs.
- Lead source, quote date, booking date, completion date, customer, repeat/new status, referral, and review outcome.

Calculate transparently:
- Gross revenue and net collected revenue.
- Direct labor cost and total direct job cost.
- Contribution profit and contribution margin.
- Profit per labor hour, crew hour, vehicle hour, mile, service unit, and container.
- Average ticket, quote-to-book conversion, cancellation rate, receivables aging, and collection time.
- Customer acquisition cost and customer lifetime value when source data supports them.

Show formulas, inputs, missing-data warnings, and confidence. Do not label contribution profit as net profit when overhead, taxes, or other costs are excluded.

## 4. Pricing and revenue intelligence

Build a configurable pricing engine with versioned rules and effective dates:
- Service-specific base prices, labor minimums, hourly rates, mileage zones, travel charges, add-ons, specialty-item handling, waiting time, stairs/access complexity, and long-distance pricing.
- Quote scenarios for crew size, hours, distance, equipment, service combinations, and job complexity.
- Floor-price and target-margin guardrails based on actual cost assumptions.
- Historical price realization, win/loss rates, discount impact, and margin by service, zone, lead source, and customer segment.
- Alerts for underpriced work, unusual discounts, low-margin bookings, and jobs whose actual cost materially exceeds estimate.
- Recommendations must show assumptions and projected revenue/profit impact.

No price, customer quote, or live pricing rule may be changed automatically without explicit owner approval. Keep a full audit trail and allow comparison of old and proposed rules.

## 5. U-Box and container specialization

Treat container work as a strategic specialty, not a generic moving-job label. Track:
- Number and type of containers, delivery/pickup coordination, loading/unloading, labor, crew, vehicle/trailer suitability, mileage, travel, waiting, and service scope.
- Revenue and cost per job, container, container-mile, labor hour, and crew hour.
- Multi-container pricing, long-distance scenarios, zone economics, discounts, deposits, platform fees, and payment reconciliation.
- Towing suitability, vehicle capacity/compatibility, route constraints, and operational risk flags.
- A simulator for 1–10+ containers and configurable distance, crew, hours, and service combinations.

Do not assume a vehicle or trailer is suitable based only on a text label; use verified vehicle/equipment constraints and flag unknowns for review.

## 6. Dispatch, workforce, and capacity

Create a dispatch intelligence layer that accounts for:
- Worker availability, confirmed schedule, skills, role, leadership, experience, location, pay rules, and work-hour constraints.
- Crew compatibility and required minimum crew composition.
- Vehicle/trailer availability, capacity, towing suitability, maintenance status, and equipment needs.
- Job duration estimates, travel, geographic clustering, customer time windows, setup/cleanup, and buffer time.
- Expected job contribution, crew utilization, vehicle utilization, schedule conflicts, overtime risk, and owner involvement.

Recommend assignments and surface conflicts; do not dispatch or notify workers automatically without an approved workflow. Maintain an editable dispatch board and a clear record of assignment changes.

## 7. Lead, sales, and customer lifecycle

Build a CRM workflow for:
- Leads, inquiries, source, contact history, quote requests, estimates, follow-ups, booking outcomes, lost reasons, and next action.
- Quote pipeline and conversion by source, service, territory, price band, and response time.
- Follow-up reminders and templates with human approval before sending.
- Customer profiles, move history, preferences, repeat business, referrals, reviews, complaints, and service recovery.
- Customer acquisition cost, repeat rate, lifetime value, referral rate, and review trends when supported by reliable data.

Protect customer information and restrict access by role.

## 8. Owner command center

Provide a clear owner dashboard with:
- Booked, completed, invoiced, and collected revenue—never conflated.
- Direct costs, contribution profit, margin, receivables, refunds, and cash collection trends.
- Profitability by service, zone, crew, vehicle, lead source, and customer cohort.
- Leads, quote conversion, average ticket, cancellations, repeat customers, and reviews.
- Crew and fleet capacity, utilization, schedule coverage, and owner hours spent on field work versus management.
- Forecasts with assumptions, confidence ranges, and scenario comparisons.
- Alerts for cash-flow risk, overdue receivables, margin deterioration, data anomalies, capacity bottlenecks, and operational conflicts.

Every KPI must have a written definition, calculation, data source, update frequency, and owner.

## 9. Growth and enterprise-value planning

Model growth scenarios using actual operational drivers:
- Jobs per crew per week, working days, seasonality, average ticket, conversion, utilization, service mix, and territory demand.
- Crew hiring, training, supervision, payroll, vehicles, trailers, equipment, maintenance, insurance, software, marketing, and working capital.
- Contribution margin, overhead, management layers, cash requirements, break-even, and downside scenarios.
- Sensitivity analysis for price, demand, labor cost, fuel, utilization, cancellations, and customer acquisition cost.
- Owner-dependence reduction: which responsibilities can be delegated, documented, automated, or managed by a team lead.

Revenue targets are planning scenarios, not forecasts unless supported by evidence. Show the capacity and capital required to reach each milestone while maintaining quality and sustainable margins.

## 10. Competitive and product intelligence

Study publicly documented features and workflows of strong moving, logistics, field-service, CRM, scheduling, and payments platforms. Use public information to identify proven patterns and opportunities. Build original implementations. Do not copy proprietary source code, private databases, confidential APIs, protected assets, or trade secrets.

Potential benchmark categories include moving CRMs, dispatch systems, field-service platforms, route planning, customer booking, payments, and workforce management. Record the source and date for external benchmark claims.

## 11. AI operations intelligence

AI may:
- Explain job economics and identify margin leakage.
- Flag anomalies, missing data, duplicate records, pricing inconsistencies, and collection risks.
- Forecast demand, revenue, capacity, and staffing with stated assumptions.
- Recommend pricing reviews, crew assignments, territory focus, follow-ups, and process improvements.
- Summarize daily/weekly operating performance and prioritize actions by expected impact.

AI must cite the underlying records or calculations, distinguish evidence from inference, disclose uncertainty, and never fabricate facts. Require human approval for consequential actions including payments, quotes, pricing changes, customer communications, worker scheduling, hiring, deletion, and external commitments.

## 12. Engineering, security, and reliability

- Inspect the actual current architecture before proposing migrations or rewrites.
- Establish a reliable persistent database and tested backup/restore process if the current persistence layer cannot safely support shared, multi-user operations.
- Use authentication, role-based authorization, server-side validation, and least-privilege access.
- Keep API keys and secrets server-side; never expose secrets in browser code, logs, or repository history.
- Restrict CORS to trusted origins; validate and sanitize inputs.
- Use transactions for financial and multi-record changes where supported.
- Add automated tests for calculations, imports, status transitions, permissions, and critical workflows.
- Add error handling, observability, audit logs, and documented recovery procedures.
- Avoid duplicate implementations of pricing, job normalization, or financial calculations; establish one authoritative source for each business rule.
- Document data schemas, formulas, integrations, environment variables, deployment, and operational procedures.
- Do not claim production readiness without tested evidence.

## 13. Implementation sequence

### Phase 0 — Inspect and protect
Inventory all sheets, tabs, formulas, scripts, code, integrations, data stores, automations, permissions, and deployment paths. Identify the source of truth. Back up the current system. Reconcile existing job counts and financial totals. Produce a verified capability matrix: implemented, partial, planned, broken, or unknown.

### Phase 1 — Establish economic truth
Build the normalized job/customer/service/crew/payment/expense data model and job-level economic ledger. Validate it against historical records and source exports. This is the first priority because all pricing, dispatch, and growth decisions depend on trustworthy economics.

### Phase 2 — Pricing and operational control
Build pricing rules, U-Box economics, dispatch, workforce, vehicle, and capacity controls. Test with historical and representative jobs before operational use.

### Phase 3 — Customer and growth engine
Build CRM, follow-up, conversion analytics, customer lifecycle, territory analysis, and marketing attribution.

### Phase 4 — Intelligence and scale
Add forecasts, scenario models, AI recommendations, management reporting, role-based workflows, and multi-crew/multi-territory capabilities.

At every phase, prioritize by verified financial impact, operational risk, owner time saved, scalability, implementation cost, and complexity. Deliver working increments, not a giant untested rewrite.

## 14. Required acceptance tests

Before declaring a capability complete:
1. Import the same source twice; prove no duplicate jobs are created.
2. Reconcile a known historical sample to source totals and explain every variance.
3. Verify scheduled, completed, invoiced, collected, refunded, and cancelled jobs report separately.
4. Recalculate job profit from itemized inputs and independently verify the result.
5. Test missing costs and ensure the system flags incomplete profit rather than displaying false precision.
6. Test multi-container pricing across multiple distances, crew sizes, and service combinations.
7. Test dispatch conflicts, unavailable workers, vehicle constraints, and travel buffers.
8. Test role permissions and ensure unauthorized users cannot access restricted data or actions.
9. Test backup restoration and audit-history recovery.
10. Verify no live pricing, payment, deletion, or external communication action occurs without required approval.

## 15. Required deliverables from any AI developer

Before editing:
- Current architecture and data-flow map.
- Inventory of actual features and their status.
- Top 10 defects/risks with exact file, sheet, formula, or workflow references.
- Baseline job-count and financial reconciliation.
- Proposed implementation sequence and rollback plan.

For each implementation:
- Exact files/sheets/formulas changed.
- What was implemented versus merely planned.
- Tests run, results, and known limitations.
- Data migrations and backup location/status.
- Measured effect on accuracy, time, margin visibility, or operational performance.
- Next highest-value task.

Do not produce only another wishlist. Inspect the live system, select the highest-value safe increment, implement it, test it, and report evidence.

## Definition of success

The Job Log becomes the trusted operating system for Thoroughbred Moving Services: one place to understand customers, jobs, money, crews, vehicles, containers, capacity, and growth. It makes the company more profitable and dependable while reducing owner bottlenecks and increasing the ability to scale. Its authority comes from accurate data, transparent calculations, secure workflows, and tested execution—not from the number of features or AI claims.
