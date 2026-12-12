# Decisions

Newest first. Each entry: what was decided, why, and what would change it.

## 2026-12-12: Free until just before opening
Build and test on the developer's computer with free services (Neon free tier, Cloudflare Free plan and Tunnel, free AI allowance). The paid Cloudflare plan starts with the hosting test at the start of Step 8, about a month before opening.
**Why:** nothing is spent before the system is ready.
**Trade-off:** the hosting test moves from Step 1 to Step 8, so a Cloudflare problem would show up later. The code stays portable so a switch to "Cloudflare in front + server" doesn't require rewriting it.
**Open:** whether the live system also stays free (Cloudflare Free + Brevo + Google Cloud Run with Neon, or an Oracle Always Free server; about ₱56 a month). Railway and Vercel ruled out: no usable free plan for a business C# server instead of Cloudflare Paid. Options compared in [costs.md](costs.md); decide before Step 8.

## 2026-12-12: AI through Cloudflare AI Gateway, own key as fallback
Q&A assistant and AI-drafted emails use Workers AI's free allowance first; when it runs out, AI Gateway switches to the owner's own API key. Template emails (confirmations, reminders, receipts) use no AI. Staff approve AI-drafted emails before they're sent.
**Why:** free to start, with a paid backup so the assistant doesn't stop; human review protects the center's reputation.
**Revisit if:** answer quality from the free models isn't good enough.

## 2026-12-12: Host on Cloudflare with managed PostgreSQL
The React site and a routing Worker run on Cloudflare Workers; the C# API runs in Cloudflare Containers; files go to R2; email through Cloudflare Email Service. PostgreSQL runs on a managed service in Singapore (Neon or Supabase), because Cloudflare doesn't host PostgreSQL.
**Why:** no server to maintain; Cloudflare also gives the domain, security and email in one place.
**Trade-offs:** the container sleeps when idle (first request takes about 1 to 3 seconds), its disk is wiped on restart, and background jobs must be started by Cron Triggers.
**Revisit if:** the Step 1 hosting test shows the container can't reach PostgreSQL reliably. Then use "Cloudflare in front + one server".
Replaces the earlier "Docker Compose on one small server" hosting choice.

## 2026-12-12: GitHub for everything; no Slack or Jira
Code, tasks, rules and deployments live in this repository. Conversations with the center owner stay on Messenger or Viber; any decision made there is copied here.
**Why:** two people do not need a team chat or a separate tracker.

## 2026-12-10: One web app, not separate apps
Public booking pages, staff screens and the parent portal are one app with role-based logins. No native phone apps.
**Why:** all screens share the same data; a website opens from a Messenger link and needs no app store.
**Revisit if:** a feature needs something a phone browser cannot do.

## 2026-12-10: Stack
React + TypeScript, ASP.NET Core (.NET 11), PostgreSQL. (Hosting: see the Cloudflare entry above.)
**Why:** the developer's chosen languages.
**Note:** .NET 11 is supported until November 2028, the same date as .NET 10.

## 2026-12-10: Multi-tenant from day one
Every record belongs to a tenant (franchise owner) and, where relevant, a branch.
**Why:** the system may be sold to other franchise owners; adding separation later is costly and risky.

## 2026-12-10: Statements, not BIR invoices
The app issues statements of account. Official invoices stay on the center's BIR-registered invoices; the app records their numbers and flags gaps.
**Why:** software that issues official invoices may need BIR registration.
**Revisit if:** the accountant advises otherwise or e-invoicing becomes mandatory for the center.

## 2026-12-10: Release order
A: opening day (leads, schedule, attendance, credits, billing) · B: stock, milestones, parent portal, online payments, reminders · C: payroll, expenses, exports, HQ bridge, assets, checklists · D: selling to other franchise owners.
**Why:** the center is not open yet; opening day needs A only.
