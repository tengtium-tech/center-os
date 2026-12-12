# What the system needs and what it costs

For the center owner. Monthly costs of **running** the system for one center; building it is not included.

Prices checked **12 December 2026**, converted at **₱64 = US$1**. "About" means an estimate; check again before going live. Hosting choice is **not decided yet**: compare the options below.

## 1. Every feature and what it needs

Most features are just screens and rules inside the system: once the server and database exist, they cost nothing extra. Only a few features need an outside service.

| Feature | Release | Needs beyond server + database | Extra cost |
|---|---|---|---|
| Logins, roles, staff invitations, password reset | A | **Email** (invites and resets) | Email |
| Families, students, guardians, consent | A | — | ₱0 |
| Leads board | A | — | ₱0 |
| Public inquiry and assessment booking page | A | **Spam protection** | ₱0 (Cloudflare Turnstile is free) |
| Weekly schedule, capacity, closures | A | — | ₱0 |
| Attendance and trainer session log | A | — | ₱0 |
| Make-up credits (issue, expire, typhoon cancel) | A | **Scheduled jobs** (daily expiry) | ₱0 |
| Monthly statements and billing run | A | **Scheduled jobs**, **email** | Email |
| Cash and bank payments, proof-of-payment upload | A | **File storage** | ₱0 within free storage |
| Automatic emails (inquiry, booking, statement, receipt) | A | **Email** | Email |
| Worksheet stock and packing list | B | — | ₱0 |
| Milestones and printable certificates | B | — | ₱0 (printed from the browser) |
| Parent portal | B | — | ₱0 |
| Online payments (GCash, Maya, cards) | B | **PayMongo** | Per payment, see section 4 |
| Reminders before assessments and classes | B | **Email** or **SMS** | Email free; SMS ₱0.56 per text |
| Viber reminders | B | — | ₱0 (staff copy and send) |
| FAQ manager | B | — | ₱0 |
| AI assistant answering parents' questions | B | **AI** | Free allowance, then usage |
| AI-drafted lead emails | B | **AI**, **email** | Free allowance, then usage |
| Trainer pay, expenses and P&L | C | — | ₱0 |
| Accountant and HQ exports and imports | C | — | ₱0 |
| Assets, checklists, SOP library | C | **File storage** (SOP files) | ₱0 within free storage |
| AI progress summaries for parents | C | **AI** | Free allowance, then usage |
| Messenger assistant on Facebook | C | **AI**, Meta Messenger | AI only; Messenger is free |
| Backups | A | **File storage** | ₱0 within free storage |
| Website address (for example `yourcenter.com`) | A | **Domain** | About ₱670 a year |

## 2. Each building block: paid and free options

| Building block | Used for | Paid option | Free option | Free limit or risk |
|---|---|---|---|---|
| **Server** (runs the C# system) | Everything | Cloudflare Containers, needs Cloudflare Paid: ₱320/month plan + about ₱200 to ₱650 usage | **Oracle Cloud Always Free** server | Oracle may reclaim a server it considers idle; no capacity guarantee; we maintain it ourselves |
| **Database** (PostgreSQL) | Everything | Neon paid: about ₱650 to ₱1,300/month | **Neon free tier**, or **PostgreSQL on the Oracle server** | Neon free: small storage. On Oracle: we handle backups |
| **Website hosting and address protection** | All screens | — | **Cloudflare Free** (already set up) | — |
| **Secure link to the server** | Connects the website to the server without exposing it | — | **Cloudflare Tunnel** (free) | Needs a domain on Cloudflare |
| **Email** | Invites, password resets, statements, reminders | Cloudflare Email Sending (needs Paid plan; 3,000/month included) | **Brevo free**: 300 emails a day | "Sent with Brevo" logo in emails; removing it is about ₱580/month |
| **File storage** | Payment proofs, backups, SOPs | — | **Cloudflare R2**: first 10 GB free | Asks for a payment method to turn on |
| **Scheduled jobs** | Billing run, credit expiry, reminders | Cloudflare Cron with Containers | **Built into the server** on Oracle (always on) | — |
| **AI** | Assistant, drafts, summaries | Own AI account as backup | **Cloudflare Workers AI**: 10,000 units a day, free plan included | Pauses for the day when used up |
| **Spam protection** | Public booking page | — | **Cloudflare Turnstile** (free) | — |
| **SMS** | Text reminders | Semaphore: ₱0.56 per text | **Use email and Viber copy instead** | Parents may miss emails |
| **Domain** | Website and email address | About ₱670 a year | None suitable: free addresses can't send email reliably | Unavoidable |

## 3. Hosting options side by side

| | **Cloudflare Free only** | **Cloudflare Free + Oracle free server** | **Cloudflare Paid + Neon** |
|---|---|---|---|
| Runs the C# system? | **No.** Only possible by rewriting the server in TypeScript with Cloudflare's own database, under a 10 ms limit per request | Yes, on the Oracle server | Yes, in Cloudflare Containers |
| Database | Cloudflare D1 (SQLite), not PostgreSQL | PostgreSQL on the Oracle server, or Neon free | Neon, Singapore |
| Email to parents | **No** (Email Sending not on Free) → use Brevo free | Brevo free | Cloudflare Email Sending |
| Server size | — | About 2 CPUs and 12 GB memory (Oracle cut this in 2026; check at sign-up) | Small, pay for time awake |
| Always on | Yes | Yes | Sleeps when idle; first visit after that takes 1 to 3 seconds |
| Who maintains the server | Cloudflare | **We do**: updates, security, backups | Cloudflare (and Neon for the database) |
| Main risk | Large rewrite; tight limits | Oracle may reclaim idle servers; free capacity not guaranteed | Monthly bill |
| Region | Global | Oracle home region, chosen once at sign-up (pick Singapore) | Singapore database |
| **Monthly cost** | **about ₱56** (domain) | **about ₱56** (domain) | **about ₱1,250 to ₱2,500** |

**Cheapest setup that keeps C# and PostgreSQL:** Cloudflare Free (website, tunnel, file storage, AI, spam protection) + Oracle Always Free server (C# system, PostgreSQL, scheduled jobs) + Brevo free email + reminders by email and Viber instead of SMS + a domain.
**Total: about ₱670 a year (₱56 a month)**, plus PayMongo fees only when parents pay online.

Moving later from the free setup to Cloudflare Paid needs no rewrite: the system uses plain PostgreSQL and standard building blocks.

## 4. Online payment fees (PayMongo)

Charged per payment and deducted from what the center receives. No monthly fee. Optional: cash and bank transfers recorded by staff cost nothing. Rates before 12% VAT, as published September 2026:

| Payment method | Fee | On a ₱4,000 tuition payment (with VAT) |
|---|---|---|
| QR Ph | 1.34% | about ₱60 |
| Maya | 1.79% | about ₱80 |
| GCash | 2.23% | about ₱100 |
| Card (local) | 3.125% + ₱13.39 | about ₱155 |
| Cash or bank transfer recorded by staff | — | ₱0 |

Sending the money to the center's bank: ₱10 per payout.

## 5. While building (now until opening)

**₱0.** The system runs on the developer's computer; the owner tries it through a free Cloudflare Tunnel link while that computer is on.
- **Made-up students only** while it runs on a personal computer.
- Email during testing goes only to our own test inboxes.
- Nothing can take real payments yet.

## 6. What exists today

Checked in the Cloudflare account on 12 December 2026:

| Item | Status |
|---|---|
| Cloudflare account | Exists, **Free** plan |
| Domain | None yet |
| File storage (R2) | Not turned on |
| Databases, Oracle account, Brevo account | None yet |

## Sources

- Cloudflare: Workers plans page in the dashboard (12 December 2026), [Containers pricing](https://developers.cloudflare.com/containers/pricing/), [Email Service pricing](https://developers.cloudflare.com/email-service/platform/pricing/), [Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)
- Oracle Always Free: [2026 limits guide](https://www.epifive.com/blog/oracle-cloud-always-free-tier-what-you-get), [allowance cut](https://unixgaming.org/oracle-cloud-free-tier-vs-aws-gcp-game-servers-2026/), [idle reclaim rules](https://leanopstech.com/blog/oracle-cloud-always-free-limits/)
- Neon: [pricing summary](https://www.jetadmin.io/blog/neon-pricing/), [pricing guide](https://selfhost.dev/blog/neon-pricing-cost-of-serverless-postgres/)
- Brevo: [free plan limits](https://www.fastlancer.org/en/fastlancer-blog/brevo-review/), [Brevo vs Resend](https://aisend.app/compare/resend-vs-brevo)
- Semaphore SMS: [FAQ](https://semaphore.co/faq)
- PayMongo: [GCash guide with rates](https://www.paymongo.com/blog/how-to-accept-gcash-payments)
- Domain: [Cloudflare Registrar .com](https://www.cloudflare.com/application-services/products/registrar/buy-com-domains), [third-party listing](https://www.whtop.com/plans/cloudflare.com/135912)
- Exchange rate: [PEXX USD/PHP](https://pexx.com/currency-converter/usd-to-php)
