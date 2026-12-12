# Learning Center Management System: full plan

## Context

Your sister is opening a S.A.M (Singapore Math) franchise in the Philippines and needs one system to run it. All 11 modules on your list are included, plus the gaps we found: family records, class suspensions, roles, audit trail and children's data privacy.

What you decided:
- One web app, with different screens per role
- React, C# API, PostgreSQL
- To be sold to other franchisees later, so each customer's data is separate from day one
- Tuition can be fixed, per class, or term/package
- Runs on Cloudflare, with PostgreSQL on a managed service
- AI answers parents' questions and drafts follow-up emails
- The center is **not open yet**: no old records to import, and opening day is the first real deadline

The whole system is planned here, but built in four releases. Each release is usable by itself.

## Releases

| Release | Contents | Your modules |
|---|---|---|
| **A. Opening day** | Logins, families, leads and assessment booking, schedule, attendance, session log, make-up credits, billing with manual payments | 1, 2, 3, part of 5 |
| **B. Smoother operations** | Worksheet stock and packing list, milestones and certificates, parent portal, online payments, reminders | 3, 4, 5, 8 |
| **C. Back office** | Trainer pay, expenses and P&L, accountant exports, HQ import/export, assets and deposits, checklists and SOPs | 6, 7, 9, 10, 11 |
| **D. Sell it** | Sign-up, subscriptions, operator screens, stronger data separation, security review | New |

Release D starts only after your sister's center has used A to C for real.

## Technology

| Part | Choice | Reason |
|---|---|---|
| API | ASP.NET Core on .NET 11, EF Core 11, Npgsql provider 11.0.0 | SDK 11 is already installed; provider 11.0.0 is published |
| Database | PostgreSQL, the newest version the managed provider offers (18 locally) | No vendor-specific features, so the provider can be changed |
| Frontend | React 19, TypeScript, Vite, React Router, TanStack Query, Mantine | Mantine supplies forms, dates and tables, so we don't build them |
| Login | ASP.NET Core Identity with secure cookies | No tokens kept in the browser. Our own endpoints, because the built-in Identity API exposes open registration |
| Background work | Cloudflare Cron Trigger calls protected API job endpoints; jobs tracked in a database table | The container sleeps when idle, so in-process timers can't be relied on |
| PDFs | Print-styled web pages | No PDF library |
| Files | Private Cloudflare R2 bucket, served only through the API after a permission check | Container disk is wiped on restart; proof-of-payment images contain personal data |
| Hosting | **Cloudflare:** a Worker serves the React build and forwards `/api` to the C# API running in **Cloudflare Containers** (linux/amd64 image). **PostgreSQL** on a managed service in Singapore (Neon or Supabase, chosen at Step 8) | One address, so no CORS; no server to maintain |
| Email | Cloudflare Email Service via its REST API from the API (beta as of December 2026) | Domain is already on Cloudflare DNS |
| AI | Cloudflare AI Gateway: Workers AI free allowance first, then the owner's own API key when it runs out | Free to start; the gateway handles fallback, logging and spend limits |
| Security edge | Cloudflare WAF, rate limiting, Turnstile on public forms | Protects the public booking page from spam and bots |
| Local development | Docker Compose with PostgreSQL; API and web run locally | Same database engine as production |

One API project organized by feature. No microservices, mediator or repository layers.

```
compose.yaml  .env.example        local development only
cloudflare/      Worker (static site + /api forwarding + cron), wrangler config
src/Api/
  Program.cs
  Data/          AppDbContext, migrations, audit and tenant handling
  Features/      Auth, Families, Leads, Schedule, Attendance, Credits, Billing,
                 Inventory, Milestones, Portal, Payroll, Expenses, Exports, Assets, Ops, Platform
  Jobs/          session generation, billing, reminders, AI drafts (run by cron calls)
src/Web/src/
  features/      same names as the API
  app/           routes, layout, API client
tests/Api.Tests/ xUnit against real PostgreSQL in Docker
tests/e2e/       Playwright
```

## Roles

| Role | Access |
|---|---|
| Platform operator (you) | Customer accounts and subscriptions. No student data by default |
| Owner | Everything in their franchise |
| Front desk | Families, schedule, payments. No P&L or payroll |
| Trainer | Own classes, those students' learning records, own sessions. No finances |
| Parent | Own children only |
| Public | Inquiry and assessment booking only |

A login can belong to more than one franchise (a trainer at two centers, for example). The server checks membership on every request.

## Data separation

- **Tenant** = one franchise owner. **Branch** = one center under that owner.
- Every business table has `TenantId`. Branch-specific tables also have `BranchId`.
- EF Core query filters limit every read to the current tenant. A save check blocks writes to another tenant.
- The public form, payment webhooks and background jobs have no logged-in user, so each must set the tenant explicitly. With no tenant set, queries return nothing.
- Tests loop over **every** table and endpoint and prove that tenant A can't reach tenant B.
- Release D adds PostgreSQL row-level security as a second barrier before any outside customer joins.

## Main data

- **People:** Tenant, Branch, User, Membership, Family, Guardian, Student (HQ student code, level, authorized pickup), Consent
- **Leads:** Lead, status history, assessment result (score, recommended level)
- **Schedule:** Room, Trainer, Certification, ClassSlot (weekly pattern), SlotEnrollment, ClassSession (one dated class), Booking (a student or lead in a session), Closure
- **Learning:** SessionLog, Level, Topic, StudentProgress, Milestone
- **Credits:** MakeupCredit (source absence, expiry, booking used)
- **Money:** TuitionPlan, StudentPlan, Statement, StatementLine, Payment, PaymentAllocation, Adjustment, Deposit, InvoiceReference
- **Stock:** WorksheetSku, StockMovement, PackList, PackItem, Asset, AssetCheckout
- **Back office:** PayRate, PayRun, Expense, HqImport, Checklist, ChecklistRun, SopDocument
- **System:** AuditEntry, Job, Message, StoredFile, Subscription

Money is `numeric(12,2)` and `decimal`. Timestamps are stored in UTC; class dates and month boundaries use Asia/Manila.

## Business rules (your sister to confirm)

### Schedule and capacity
- Classes are 1 hour weekly. Capacity is the smaller of **room capacity** and **trainers × ratio**. The default ratio is 1:6, set per branch.
- Dated classes are generated 8 weeks ahead from the weekly pattern, skipping closures.
- Regular students, make-ups and assessments all use one booking function. It locks the class row, counts seats, then books, so two people can't take the last seat.
- An excused absence frees that seat for a make-up. Assigning a trainer not certified for the level shows a warning; it doesn't block.

### Make-up credits
- One credit per excused absence, valid for 30 days. Notice cutoff is a setting, default 24 hours.
- Unexcused absences earn nothing. Missing a booked make-up uses the credit.
- If the center cancels a class, everyone booked is handled in one action: move to another session, or issue credits that ignore the notice cutoff.
- Credits are never deleted. Owners can extend or void one with a reason.

### Tuition

| Plan | When billed | Excused absence | Unexcused absence |
|---|---|---|---|
| **Period** (monthly or term) | Before the period starts | Make-up credit | No credit |
| **Per class** | End of month, for classes held | Not charged, **so no credit** | Charged |
| **Package** (for example 12 classes) | Upfront | Class stays in the package, **so no credit** | Uses one class |

This table prevents double compensation, where a family isn't charged and also gets a free make-up.

- Joining mid-period: fee × remaining classes ÷ total classes in that period, rounded to the centavo.
- Example: ₱4,000 a month with 4 classes, joining before the third = ₱2,000.
- One statement per family, one line per child. Also covers registration fees, material deposits, and manual or sibling discounts.
- Issued statements can't be edited. Corrections are separate adjustments with a reason.
- Payments can be partial and go to the oldest balance first. Overpayment stays as family credit.
- A proof-of-payment upload is only "pending" until staff verify it.
- The database allows one charge per student plan per period, so running billing twice is safe.

### BIR
- The app produces **statements of account, marked "not an official invoice"**. It doesn't issue tax invoices.
- Staff continue using BIR-registered invoices and enter the invoice number against the payment. The app flags gaps, duplicates and voids.
- Since RR 7-2024 the invoice, not the Official Receipt, is the main document, so screens say "Invoice". Any old Official Receipt is just a reference type.

## Build steps

### Release A: opening day
1. **Foundation:** project, Docker, database, logins, invitations, password reset, roles, tenant separation, audit trail, sample data
2. **Families and students:** guardians, siblings, pickup, consent, branch settings, levels
3. **Schedule:** rooms, trainers, weekly grid, dated classes, capacity, closures
4. **Leads:** pipeline board, public inquiry and assessment booking (spam protection, rate limits), convert a lead to a student without retyping
5. **Attendance and session log:** phone screen built to finish in 30 seconds: attendance, booklet, homework score, mastery, note
6. **Make-up credits:** issue, book, expire, suspend a day
7. **Billing:** all three plans, statements, cash and bank payments, proof upload, unpaid balances, CSV export
8. **Go live:** Cloudflare account (Workers Paid), domain, Worker and container deploy from GitHub Actions, managed PostgreSQL in Singapore, R2 bucket, email domain setup, staging and production, backups, restore test, staff walkthrough

**Free stage (Steps 1 to 7):** everything runs on the developer's computer with the Neon free database; the owner tries it through a free Cloudflare Tunnel link. Made-up students only. No Cloudflare bill until the hosting test. See [costs.md](costs.md).

**Hosting test (start of Step 8, about a month before opening):** upgrade to Workers Paid, deploy a minimal .NET container to Cloudflare Containers and prove it reaches the managed PostgreSQL over TCP, wakes from sleep in an acceptable time, and runs a cron-triggered job. Cloudflare's docs don't confirm database TCP connections from containers, so if this fails we switch to "Cloudflare in front + server". The code is written so that switch doesn't change it: plain PostgreSQL, files and jobs behind small adapters, no Cloudflare-only APIs inside the C# API.

**23. Automatic emails (Release A):** template emails triggered by events: inquiry received, assessment booked, statement ready, payment received. Unsubscribe link on anything that isn't a transaction

### Release B: smoother operations
9. **Worksheet stock:** SKUs by level and topic, stock movements, reorder alerts. The weekly packing list comes from the schedule and each student's next booklet; marking it packed deducts stock
10. **Milestones:** final booklet flags completion, printable certificate, parent review task
11. **Parent portal:** progress, shared notes, credits, statements, proof upload, absence reports. Trainer notes are private unless marked as shared
12. **Online payments:** PayMongo first. Each franchisee connects **their own** account, so tuition never passes through you. Webhooks are signature-checked and safe to receive twice
13. **Reminders:** email and SMS 24 hours before assessments. Viber starts as a "copy message" button; automatic Viber needs an approved business account

### Release C: back office
14. **Trainer pay:** sessions and assessments × rate, then review, lock and export. No tax or government contribution calculations
15. **Expenses and P&L:** categories, petty cash, receipts, monthly profit. Deposits count as money owed back, not income
16. **Accountant exports:** cash receipts journal, invoice sequence report, monthly CSV
17. **HQ bridge:** CSV import with column matching and preview, headcount and revenue export, royalty rule as a setting
18. **Assets:** kits, starter bags, checkout, return, deposit refund
19. **Operations:** opening and closing checklists, certification expiry, SOP library

### Release D: sell it
20. **Customers:** sign-up, guided setup, subscription plans and payment, read-only mode when unpaid, full data export on leaving
21. **Hardening:** row-level security, required two-step login for owners and operator, per-customer restore, load test, outside security review
22. **Branding:** neutral product name and each customer's own logo. No S.A.M trademark or worksheet content in the product

### Automation and AI
Every AI feature goes through AI Gateway: Workers AI first, the owner's own key as fallback. A monthly AI budget per franchisee; when it's reached, AI features pause and template emails keep working. AI never sees student records unless the feature needs them, and parents consent to it.

24. **FAQ manager (Release B):** the owner writes and edits the questions and answers the assistant may use: ages, levels, prices, schedule, location
25. **Q&A assistant (Release B):** chat on the public booking page. Answers only from the FAQ, shows open assessment times and books one through the normal booking function, hands over to staff when unsure, saves the chat on the lead. No access to student records
26. **AI-drafted lead emails (Release B):** after an assessment, and for lost leads after a set time. Staff review and press Send
27. **Progress summaries (Release C):** a month of session logs turned into a short parent update. Trainer approves before sending
28. **Messenger assistant (Release C):** the same assistant on the center's Facebook page. Needs Meta app review

## Security and privacy
- Collect only needed child data. Record guardian consent and its date. Staff can export or erase a child's record, except financial records that must be kept.
- Two-step login is available to owners from Release A and required in D.
- Login lockout, form request-forgery protection, upload type and size limits, encrypted payment keys, no personal data in logs.
- The managed database's own backups, plus a nightly encrypted database export to R2, kept 30 days. Up to one day of data could be lost if both fail; adjust if that's too much.
- Secrets (database password, AI keys, payment keys) live in Cloudflare and GitHub secret storage, never in the repository.

## Running cost
Cloudflare Workers Paid is US$5 a month and includes some container, email and storage usage; the managed PostgreSQL plan, domain, SMS and AI beyond the free allowance are extra. Check current prices at Step 8, since the bill depends on how long the container stays awake. Peso breakdown for the owner: [costs.md](costs.md).

**Under review (12 December 2026):** a near-free live setup, about ₱56 a month: Cloudflare Free + Brevo free email + either Google Cloud Run with Neon free, or an Oracle Always Free server. Compared in [costs.md](costs.md) section 3. Decide before Step 8; nothing in Steps 1 to 7 depends on it. PayMongo's published fees are percentage-based with no monthly fee (about 1.34% QR Ph, 1.79% Maya, 2.23% GCash, before VAT, as of September 2026).

## Needed from other people

| Question | Who | Needed before |
|---|---|---|
| Does the franchise agreement allow a separate system? | S.A.M Philippines | Step 8 |
| Class ratio, make-up policy, tuition and discount rules | Your sister | Steps 3, 6, 7 |
| Invoice process, VAT or percentage tax, whether RR 26-2025 e-invoicing applies | Accountant | Step 8 |
| Privacy registration and consent wording | Lawyer or privacy adviser | Step 8 |
| Level, topic and booklet code list | Your sister or S.A.M | Step 9 |
| Sample HQ export file and royalty formula | S.A.M Philippines | Step 17 |
| May this be sold to other franchisees? Customer contract and data agreement | S.A.M and a lawyer | Release D |

I found no public source for the Philippine ratio, royalty or portal export, so all three stay as settings. Step 17 can't be finished without a real sample file.

## Verification

Each step is done only when its tests pass and the screen has been used in a browser at phone and laptop size.

**Automated tests on real PostgreSQL**
- Two people booking the last seat at once: exactly one succeeds
- Tenant, branch, trainer and parent access limits on every endpoint
- Credits: cutoff, day 30 and day 31, reuse, missed make-up, suspended class
- Billing: every cell of the tuition table, mid-period start, 5-class month, partial payment, overpayment, billing run twice
- Manila month boundary: a class at 7 a.m. on the 1st belongs to the new month
- Payment webhook: bad signature rejected, duplicate ignored

**Full walkthrough in Playwright**
Inquiry → assessment → enroll → weekly class → excused absence → make-up → statement → payment → zero balance

**Before opening day**
- Restore a backup to a clean machine and compare record counts and balances
- Your sister and one trainer run a pretend week with made-up students
- Check one month of sample bills by hand against the app

## First action after approval
Pick a permanent project folder, create the Git repository and build **Step 1 only**. Then stop for you to review the working login and roles before Step 2.

## Left out on purpose
Native phone apps, official BIR invoice issuing, statutory payroll, automatic Viber at first, and live HQ connection. Each can be added later without restructuring.
