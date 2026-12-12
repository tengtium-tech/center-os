# center-os

Management system for a learning center franchise in the Philippines: leads, class scheduling, attendance, make-up credits, billing, and later stock, payroll and reports. Built first for one center, designed so other franchise owners can use it later with their data kept separate.

**Status:** planning. No application code yet.

## Documents

| File | What it is | Who reads it |
|---|---|---|
| [docs/rules.md](docs/rules.md) | How the center works: classes, credits, tuition | Center owner confirms; code follows it |
| [docs/costs.md](docs/costs.md) | Monthly running costs in pesos | Center owner |
| [docs/decisions.md](docs/decisions.md) | Decisions made and why | Everyone |
| [docs/plan.md](docs/plan.md) | Full system plan and build order | Developer |

## Stack

React + TypeScript (Vite, Mantine) · ASP.NET Core on .NET 11 · PostgreSQL · Hosted on Cloudflare (Workers, Containers, R2, Email Service, AI Gateway) with managed PostgreSQL in Singapore

## How work happens

1. Every task is a GitHub issue, grouped into milestones **Release A to D**.
2. Issues labelled `needs-decision` wait on an answer from the owner, accountant or franchisor.
3. One branch and pull request per issue. Tests must pass before merging to `main`.
4. Every merge to `main` updates the test version (staging). Tagged releases go to production on Cloudflare after a database backup.

## Rules

- Never test on live data.
- No passwords, keys or real student data in this repository.
- Rule changes go into `docs/rules.md` in the same pull request as the code that implements them.
