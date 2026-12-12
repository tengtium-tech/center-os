# Decisions

Newest first. Each entry: what was decided, why, and what would change it.

## 2026-12-12: GitHub for everything; no Slack or Jira
Code, tasks, rules and deployments live in this repository. Conversations with the center owner stay on Messenger or Viber; any decision made there is copied here.
**Why:** two people do not need a team chat or a separate tracker.

## 2026-12-10: One web app, not separate apps
Public booking pages, staff screens and the parent portal are one app with role-based logins. No native phone apps.
**Why:** all screens share the same data; a website opens from a Messenger link and needs no app store.
**Revisit if:** a feature needs something a phone browser cannot do.

## 2026-12-10: Stack
React + TypeScript, ASP.NET Core (.NET 11), PostgreSQL 18, Docker Compose on one small cloud server.
**Why:** the developer's chosen languages; one server keeps cost and upkeep low.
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
