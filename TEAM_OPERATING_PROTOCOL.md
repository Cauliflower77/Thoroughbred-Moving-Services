# Thoroughbred AI Team Operating Protocol
Version: 1.0
Status: Active working protocol
Owner and final approver: Collin Hughes

## 1. Mission
Operate ChatGPT, Gemini, and Claude as one coordinated team for Thoroughbred Moving Services and Job Log. Coordination happens through shared, versioned handoff documents and explicit role assignments. Do not claim that the models communicate directly or run in the background unless an actual integration has been configured and verified.

## 2. System of record and architecture
- Google Sheet: authoritative business/job/financial ledger.
- Google Apps Script: business logic, imports, normalization, reconciliation, calculations, validation, and reporting.
- GitHub: application interface, source code, engineering documentation, and versioned AI handoffs.
- No browser localStorage as the authoritative job or financial history.
- Preserve source imports and snapshots. Never silently overwrite, deduplicate, or choose between conflicting records.
- Do not use placeholder/default app rates as real company prices. Use only owner-approved rates and verified ledger facts.

## 3. Roles
### Gemini — Data investigator and execution verifier
- Inspect the live Google Sheet and connected Workspace sources when authorized.
- Perform read-only audits first.
- Report exact tab names, row counts, date coverage, column names, formulas, duplicates, missing values, status conflicts, and financial totals.
- Distinguish ACTUAL, ESTIMATED, and REVIEW REQUIRED.
- After an approved implementation, independently test it against the source ledger.

### ChatGPT — Business logic and financial integrity
- Define metric definitions, accounting treatment, pricing logic, KPI formulas, acceptance criteria, and decision rules.
- Check arithmetic, reconciliation logic, and whether a proposed change matches the operating model.
- Identify unsupported assumptions and unresolved decisions.
- Do not invent rates, job counts, costs, platform terms, or financial facts.

### Claude — Principal engineer and code auditor
- Review repository architecture, Apps Script, formulas, data contracts, imports, validation, and UI.
- Map dependencies before consolidation or refactoring.
- Propose minimal, reversible changes with tests and rollback instructions.
- Do not change financial rules or deploy/write to production without owner approval.

### Collin — Owner and final authority
- Approves financial definitions, pricing, operational policy, production writes, migrations, and deployments.
- Resolves business ambiguities that cannot be established from source records.

## 4. Required workflow
1. GEMINI READ-ONLY DISCOVERY: establish the current state of the live Job Log. No edits, cleanup, formatting changes, formula changes, or data writes.
2. CHATGPT RULES: review the audit and define financial/business rules. Mark unresolved questions explicitly.
3. CLAUDE ENGINEERING REVIEW: inspect code and formulas against the approved rules; produce a minimal implementation plan and test plan.
4. OWNER APPROVAL: Collin approves or rejects the exact proposed changes.
5. IMPLEMENTATION: only the approved agent/tool performs the scoped change. Back up affected data/code first.
6. GEMINI INDEPENDENT VERIFICATION: compare results against the authoritative source and report pass/fail evidence.
7. CLOSEOUT: record commit/version, changed files/tabs, tests, remaining risks, and rollback path.

No phase may be skipped. Do not optimize growth, pricing, or marketing from an unreconciled financial baseline.

## 5. Evidence and data rules
Every reported number must include its source tab/range or source artifact, date window, inclusion/exclusion rules, and calculation. Use:
- ACTUAL — directly supported by reconciled source records.
- ESTIMATED — calculated from incomplete data or an explicit assumption.
- REVIEW REQUIRED — ambiguous, conflicting, missing, or not yet reconciled.

Never:
- invent or infer missing job values, fees, labor costs, or rates;
- count future, cancelled, duplicate, or incomplete jobs as completed revenue without an explicit rule;
- treat quoted/booked revenue as collected or completed revenue;
- silently discard duplicates or overwrite conflicting values;
- use localStorage or an unverified export as the authoritative ledger;
- expose customer personal information in public repository notes or AI handoffs.

## 6. First mission: Job Log financial-integrity baseline
Gemini must complete this read-only audit before any code or sheet changes.

### Gemini audit checklist
A. Identify the exact live spreadsheet and its current access/source. State whether access is live or based on an export/snapshot.
B. Inventory every tab: exact name, used row count, used column count, header row, date coverage, and apparent purpose.
C. Map the job record: unique job identifier, customer/date/status fields, service type, revenue fields, platform fees, labor/payroll, other direct costs, and payout fields. Identify missing or multiple candidate columns.
D. Reconcile counts by status: completed, booked/upcoming, cancelled, disputed, incomplete, and unknown. Do not force ambiguous statuses into a category.
E. Reconcile revenue by year and in total. Show gross customer/platform revenue, platform fees, payouts, labor, other direct costs, and net contribution only where source fields support them. Do not equate payout with profit.
F. Detect duplicate candidates using stable identifiers first; separately list possible duplicates based on date/customer/amount. Do not delete or merge.
G. Identify blanks, invalid dates, negative or impossible amounts, formula errors, inconsistent formats, and conflicting records.
H. Inventory formulas, named ranges, scripts, integrations, imports, and downstream tabs/reports that depend on the job table.
I. Provide a reconciliation table showing source totals, independently recalculated totals, variance, and explanation.
J. List unresolved questions and the minimum owner decisions needed.

### Required Gemini deliverable
Return:
1. Executive result: READY / NOT READY for financial-baseline sign-off.
2. Exact spreadsheet identity and access mode (do not expose secrets or customer PII).
3. Tab and column inventory.
4. Counts and financial totals with source references and formulas.
5. Duplicate/conflict/exception register with row references or redacted IDs.
6. Dependency map for formulas, Apps Script, imports, dashboards, and reports.
7. ACTUAL / ESTIMATED / REVIEW REQUIRED labels on every important figure.
8. Proposed next actions, clearly separated from findings.
9. Explicit statement: "No source data or production formulas were changed."

### Gemini copy/paste task
You are the Data Investigator for Thoroughbred Moving Services. Follow the attached Team Operating Protocol. Your assignment is a READ-ONLY financial-integrity audit of the live Job Log Google Sheet. First identify the exact spreadsheet and confirm whether your access is live. Inventory every tab and its columns, establish the job/status model, reconcile annual and lifetime counts and financial totals, identify duplicate candidates and data conflicts, and map formulas/scripts/dependencies. Cite exact tab names and row/range references for every material result. Label all figures ACTUAL, ESTIMATED, or REVIEW REQUIRED. Do not edit cells, formulas, formatting, scripts, permissions, or data. Do not delete, merge, deduplicate, or normalize records. Do not invent missing values or treat payouts as profit. Do not expose customer PII. If you cannot access the live sheet, stop and state exactly what access or link is missing; do not substitute assumptions. Finish with the required deliverable in section 6 and explicitly confirm that no changes were made.

## 7. Handoff format
Every agent handoff must contain:
- Mission and assigned role
- Source artifacts and exact versions/links
- What is known (with evidence)
- What is unknown or disputed
- Exact task and prohibited actions
- Required output format
- Acceptance criteria
- Next recipient and decision required

## 8. Change control
- Read before write.
- Back up before migration or destructive change.
- Prefer minimal diffs and reversible changes.
- Every code change needs tests, expected results, and rollback instructions.
- Every financial calculation needs a written definition and test cases.
- No production write, migration, pricing change, or deployment without Collin's explicit approval.
- Verification must be independent of the implementation agent.

## 9. Definition of "one team"
The team is functioning as one when all agents use the same source-of-truth rules, role boundaries, versioned handoff, evidence labels, approval gates, and acceptance tests. Parallel answers that are merely concatenated do not count as collaboration.
