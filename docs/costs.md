# What the system needs and what it costs

For the center owner. Monthly costs of **running** the system for one center; building it is not included.

Prices checked **12 December 2026**, converted at **₱64 = US$1**. "About" means an estimate; check again before going live. 

## Our setup (decided 12 December 2026)

| Part | Service | Cost |
|---|---|---|
| Server (the C# system) | Google Cloud Run, Singapore | ₱0 (free allowance) |
| Database | Neon free tier, Singapore | ₱0 |
| Website, file storage, AI, spam protection | Cloudflare Free | ₱0 |
| Email | Brevo free (300 a day) | ₱0 |
| Reminders | Email and Viber copy (no SMS) | ₱0 |
| Domain | Cloudflare Registrar | about ₱670 a year |
| **Total** | | **about ₱56 a month** |

Plus PayMongo fees only when parents pay online (section 4). The sections below show how we chose.

### Separate systems (not built in this project)

| Separate system | Cost |
|---|---|
| Marketing website (if needed; check first whether S.A.M provides one) | ₱0 on Cloudflare Free, same domain |
| Facebook page | ₱0; ads come from the owner's marketing budget |
| S.A.M HQ portal | Covered by the franchise agreement |
| BIR invoices, bookkeeping, tax filing | The accountant's fee |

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
| **Server** (runs the C# system) | Everything | Cloudflare Containers, needs Cloudflare Paid: ₱320/month plan + about ₱200 to ₱650 usage | **Google Cloud Run** or **Oracle Cloud Always Free** (compared below) | Cloud Run: sleeps when idle, card required. Oracle: may reclaim idle servers, we maintain it |
| **Database** (PostgreSQL) | Everything | Neon paid: about ₱650 to ₱1,300/month | **Neon free tier**, or **PostgreSQL on the Oracle server** | Neon free: small storage. On Oracle: we handle backups |
| **Website hosting and address protection** | All screens | — | **Cloudflare Free** (already set up) | — |
| **Link between website and server** | Sends the website's requests to the server under one address | — | **Cloudflare Worker** (free, 100,000 requests a day) | — |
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

### Free places to run the C# server

| Host | Free allowance | Sleeps when idle? | Singapore? | Fit for the center |
|---|---|---|---|---|
| **Google Cloud Run** | Each month: 2 million requests and 180,000 CPU-seconds (far more than one center uses) | Yes; first visit after idle takes a few seconds | Yes (free allowance priced at US rates; check) | **Good.** Runs our container as is. Needs a card on file; set a budget alert at ₱0 |
| **Oracle Cloud Always Free** | A whole server, about 2 CPUs and 12 GB memory | No, always on | Yes, if chosen as home region at sign-up | **Good**, but we maintain the server; Oracle may reclaim idle servers |
| **Render** | 750 hours a month | Yes, after 15 minutes; waking takes about 1 minute | Yes | **Weak.** Parents would wait a minute; free database expires after 30 days |
| **Koyeb** | 1 small instance (0.1 CPU, 512 MB) | Yes, after 1 hour | Not confirmed | **Weak.** Too small for the C# server |
| **Azure App Service F1** | 60 CPU minutes a day | Yes | Yes | **No.** Stops when the daily limit is hit; no custom domain; not for production |
| **Railway** | Free plan: US$1 of usage a month | Yes | Not confirmed | **No.** Too little; the real plan is Hobby at about ₱320/month |
| **Vercel** | Hobby plan | Yes, after 5 minutes | — | **No.** Hobby is for non-commercial use only; C# only through a container option still in beta |

### Free email services

| Service | Free allowance | Catch |
|---|---|---|
| **Brevo** | 300 emails a day | "Sent with Brevo" logo; removing it is about ₱580/month |
| **Resend** | 3,000 emails a month, at most 100 a day | 100 a day can run out on statement day for a larger center |
| Cloudflare Email Sending | Only on the Paid plan | — |

One center sends roughly 20 to 50 emails on a normal day and up to about 150 on statement day, so **Brevo free** fits; Resend fits if statements are sent over two days.

**Cheapest setups that keep C# and PostgreSQL:**
- ✅ **Chosen: Google Cloud Run** (server) + **Neon free** (database) + Cloudflare Free (website, file storage, AI, spam protection) + Brevo free (email). No server to maintain; sleeps when idle.
- Alternative: **Oracle free server** (server and database) + Cloudflare Free + Brevo free. Always on; we maintain it.

Either way: **about ₱56 a month** (the domain), plus PayMongo fees only when parents pay online.

Reminders go by email and Viber instead of SMS to stay free. Moving later from any free setup to a paid one needs no rewrite: the system is one standard container with plain PostgreSQL.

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

**₱0.** The developer builds on their own computer; a free test version on Cloud Run and Neon lets the owner try it from her phone at any time.
- **Made-up students only** in the test version.
- Email during testing goes only to our own test inboxes.
- Nothing can take real payments yet.

## 6. What exists today

Checked in the Cloudflare account on 12 December 2026:

| Item | Status |
|---|---|
| Cloudflare account | Exists, **Free** plan |
| Domain | None yet |
| File storage (R2) | Not turned on |
| Databases, Google Cloud or Oracle account, Brevo account | None yet |

## Sources

- Cloudflare: Workers plans page in the dashboard (12 December 2026), [Containers pricing](https://developers.cloudflare.com/containers/pricing/), [Email Service pricing](https://developers.cloudflare.com/email-service/platform/pricing/), [Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)
- Oracle Always Free: [2026 limits guide](https://www.epifive.com/blog/oracle-cloud-always-free-tier-what-you-get), [allowance cut](https://unixgaming.org/oracle-cloud-free-tier-vs-aws-gcp-game-servers-2026/), [idle reclaim rules](https://leanopstech.com/blog/oracle-cloud-always-free-limits/)
- Google Cloud Run: [pricing](https://cloud.google.com/run/pricing), [free tier summary](https://www.usage.ai/blogs/gcp/cloud-run-pricing/)
- Render: [free tier](https://render.com/articles/platforms-with-a-real-free-tier-for-developers-in-2026), [sleep and wake time](https://gregale.dev/articles/does-render-free-tier-sleep)
- Koyeb: [free tier](https://www.srvrlss.io/provider/koyeb/) · Azure: [App Service pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/windows/)
- Railway: [plans](https://docs.railway.com/pricing/plans) · Vercel: [ASP.NET Core with Docker](https://vercel.com/kb/guide/dot-net-asp-net-on-vercel-with-docker)
- Neon: [pricing summary](https://www.jetadmin.io/blog/neon-pricing/), [pricing guide](https://selfhost.dev/blog/neon-pricing-cost-of-serverless-postgres/)
- Brevo: [free plan limits](https://www.fastlancer.org/en/fastlancer-blog/brevo-review/), [Brevo vs Resend](https://aisend.app/compare/resend-vs-brevo)
- Semaphore SMS: [FAQ](https://semaphore.co/faq)
- PayMongo: [GCash guide with rates](https://www.paymongo.com/blog/how-to-accept-gcash-payments)
- Domain: [Cloudflare Registrar .com](https://www.cloudflare.com/application-services/products/registrar/buy-com-domains), [third-party listing](https://www.whtop.com/plans/cloudflare.com/135912)
- Exchange rate: [PEXX USD/PHP](https://pexx.com/currency-converter/usd-to-php)
