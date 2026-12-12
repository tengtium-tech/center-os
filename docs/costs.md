# How much the system costs to run

For the center owner. These are the monthly bills for **running** the system for one center. Building it is not included.

Prices checked on **12 December 2026**. Converted at **₱64 = US$1**; the real charge depends on your card's exchange rate and fees. Estimates are marked "about"; check them again before going live.

## Summary

| | Per month |
|---|---|
| **When starting (free database tier)** | about **₱800** |
| **Normal running, one center** | about **₱1,250 to ₱2,500** |
| Not included | Online payment fees (paid per payment, see below) and AI beyond the free allowance |

## Monthly bills

| What | Why it's needed | Price | Per month (₱) |
|---|---|---|---|
| **Cloudflare Workers Paid plan** | Runs the website and the system; includes some server time, 3,000 emails a month, file storage and AI | US$5 / month | **₱320** |
| **Extra server time** | The system's server sleeps when nobody uses it; you pay only while it's awake. Estimate: awake 12 hours a day | Usage-based | about **₱200 to ₱650** |
| **Database** (Neon, Singapore) | Stores all student, class and payment records | Free tier to start; paid plan for live use, about US$10 to 20 | **₱0** at first, then about **₱650 to ₱1,300** |
| **Domain name** (for example `yourcenter.com`) | Website address and the email sender address | About US$10.50 / year (₱670 a year) | about **₱56** |
| **File storage** (Cloudflare R2) | Proof-of-payment photos, receipts | First 10 GB free | **₱0** |
| **Email** | Confirmations, statements, receipts | First 3,000 a month included, then US$0.35 per 1,000 | **₱0** for one center |
| **SMS** (Semaphore) | Text reminders before assessments and classes | ₱0.56 per text | about **₱25 to ₱150** |
| **AI** (answers parents' questions, drafts emails) | Cloudflare's free daily AI allowance first, then the owner's own AI account as backup | Free allowance, then usage | **₱0** at first; a monthly limit will be set, for example ₱500 |

## Online payment fees (PayMongo)

Paid **per payment**, deducted from what the center receives. No monthly fee. Rates before 12% VAT, as published September 2026:

| Payment method | Fee | On a ₱4,000 tuition payment (with VAT) |
|---|---|---|
| QR Ph | 1.34% | about ₱60 |
| Maya | 1.79% | about ₱80 |
| GCash | 2.23% | about ₱100 |
| Card (local) | 3.125% + ₱13.39 | about ₱155 |
| Cash or bank transfer recorded by staff | no system fee | ₱0 |

Getting the money to the center's bank: ₱10 per payout.

## What already exists

Checked in the Cloudflare account on 12 December 2026:

| Item | Status | Needed before |
|---|---|---|
| Cloudflare account | Exists, on the **Free** plan | — |
| Workers Paid plan (₱320/month) | **Not yet**: needed for the server and email | Hosting test (issue #27) |
| Domain name | **None yet** | Go live (issue #12) |
| File storage (R2) | Not turned on (free, but asks for a payment method) | Go live (issue #12) |
| Database | None yet; free tier is enough for testing | Hosting test (issue #27) |

## Notes

- **Nothing needs paying yet.** Building starts on the developer's computer. The first bill is the ₱320 Cloudflare plan, when the hosting test starts.
- **Costs grow slowly with more students.** The biggest jumps are the database plan and SMS volume.
- **If the system is sold to other centers**, these costs are shared, and each center's AI and SMS use is tracked separately.
- Cloudflare's file storage price changes on 1 January 2027 (still free for the first 10 GB).

## Sources

- Cloudflare Workers plans page in the dashboard (12 December 2026) and Cloudflare docs: [Containers pricing](https://developers.cloudflare.com/containers/pricing/), [Email Service pricing](https://developers.cloudflare.com/email-service/platform/pricing/)
- Neon: [pricing summary](https://www.jetadmin.io/blog/neon-pricing/), [Neon pricing guide](https://selfhost.dev/blog/neon-pricing-cost-of-serverless-postgres/)
- Supabase (alternative, about ₱1,600/month for Pro): [pricing summary](https://fastero.com/blog/supabase-pricing)
- Semaphore SMS: [FAQ](https://semaphore.co/faq)
- PayMongo: [GCash guide with rates](https://www.paymongo.com/blog/how-to-accept-gcash-payments)
- Domain: [Cloudflare Registrar .com](https://www.cloudflare.com/application-services/products/registrar/buy-com-domains), [third-party listing](https://www.whtop.com/plans/cloudflare.com/135912)
- Exchange rate: [PEXX USD/PHP](https://pexx.com/currency-converter/usd-to-php)
