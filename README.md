# center-os

Management system for a learning center franchise in the Philippines: leads, class scheduling, attendance, make-up credits, billing, and later stock, payroll and reports. Built first for one center, designed so other franchise owners can use it later with their data kept separate.

**Status:** planning. No application code yet.

## Scope

### Built in this project
One web app with three parts, sharing one server and one database:

| Part | Who uses it | Features |
|---|---|---|
| Public pages | Parents finding the center | Inquiry form, free assessment booking, AI Q&A assistant |
| Staff system | Owner, front desk, trainers | Leads, families and students, schedule, attendance, session log, make-up credits, billing and payments, stock, payroll, expenses, reports |
| Parent portal | Enrolled families | Progress, credits, statements, proof-of-payment upload |

Full feature list: [docs/costs.md](docs/costs.md) section 1. Build order: the GitHub issues and [docs/plan.md](docs/plan.md).

### Not built in this project
These are separate. The system links to them or uses them, but we don't build them. Their costs are already in [docs/costs.md](docs/costs.md).

| Separate system | What it is | How this project connects | Cost |
|---|---|---|---|
| Marketing website | Home page, program, photos, FAQ | Links to our booking page. Check first whether S.A.M provides one | ₱0 if built on Cloudflare Free, or S.A.M's page |
| Facebook page and ads | Where parents find the center | Posts and ads link to our booking page | Page free; ads are the owner's marketing budget |
| S.A.M HQ portal | Franchisor's official student system | CSV import and export (Release C) | Part of the franchise agreement |
| BIR invoices and bookkeeping | Registered invoices; the accountant's books and tax filing | We record invoice numbers and export CSV for the accountant | Accountant's fee, outside this project |
| Hosting and outside services | Google Cloud Run, Neon, Cloudflare, Brevo, PayMongo, Semaphore | The system runs on them or calls them | About ₱56 a month plus PayMongo fees per payment |

## Documents

| File | What it is | Who reads it |
|---|---|---|
| [docs/rules.md](docs/rules.md) | How the center works: classes, credits, tuition | Center owner confirms; code follows it |
| [docs/costs.md](docs/costs.md) | Monthly running costs in pesos | Center owner |
| [docs/decisions.md](docs/decisions.md) | Decisions made and why | Everyone |
| [docs/plan.md](docs/plan.md) | Full system plan and build order | Developer |

## Stack

React + TypeScript (Vite, Mantine) · ASP.NET Core on .NET 11 · PostgreSQL · Hosting: Google Cloud Run (API), Neon (PostgreSQL), Cloudflare Free (website, R2 files, Workers AI), Brevo (email)

## How work happens

1. Every task is a GitHub issue, grouped into milestones **Release A to D**.
2. Issues labelled `needs-decision` wait on an answer from the owner, accountant or franchisor.
3. One branch and pull request per issue. Tests must pass before merging to `main`.
4. Every merge to `main` updates the test version (staging). Tagged releases go to production after a database backup.

## Rules

- Never test on live data.
- No passwords, keys or real student data in this repository.
- Rule changes go into `docs/rules.md` in the same pull request as the code that implements them.
