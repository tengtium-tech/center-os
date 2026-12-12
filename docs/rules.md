# How the center works

This is the source of truth for the business rules. **The center owner checks every line marked _confirm_.** The code follows this file; when a rule changes, this file changes in the same pull request.

Status: **draft, not yet confirmed.**

## 1. Classes and capacity

| Rule | Draft value | Status |
|---|---|---|
| Class length | 1 hour | _confirm_ |
| Classes per student | 1 per week, same day and time each week | _confirm_ |
| Trainer-to-student ratio | 1:6 (setting per branch) | _confirm_ |
| Seats in a class | Smaller of room capacity and trainers × ratio | _confirm_ |
| Classes generated ahead | 8 weeks | |
| Trainer not certified for a level | Warning only, not blocked | _confirm_ |
| Free assessment length | _?_ minutes | _confirm_ |
| Assessments at the same time | 1 per trainer | _confirm_ |

## 2. Absences and make-up credits

| Rule | Draft value | Status |
|---|---|---|
| Who gets a make-up credit | Excused absence on a monthly or term plan only (see section 3) | _confirm_ |
| Notice needed for "excused" | At least 24 hours before class | _confirm_ |
| Credit valid for | 30 days from the missed class | _confirm_ |
| Unexcused absence | No credit | _confirm_ |
| Booked make-up missed | Credit is used up | _confirm_ |
| Maximum credits held at once | No limit | _confirm_ |
| Center cancels a class (typhoon, holiday, trainer sick) | Everyone booked gets moved or gets a credit, ignoring the notice rule | _confirm_ |
| Owner can extend or cancel a credit | Yes, with a reason | |

## 3. Tuition plans

| Plan | When billed | Excused absence | Unexcused absence |
|---|---|---|---|
| **Monthly or term** | Before the period starts | Make-up credit | No credit, no refund |
| **Per class** | End of month, for classes held | Not charged, so no credit | Charged |
| **Package** (e.g. 12 classes) | Upfront | Class stays in the package, so no credit | Uses one class |

_Confirm:_ which plans the center will actually offer, and the prices.

| Rule | Draft value | Status |
|---|---|---|
| Joining mid-month (monthly plan) | Fee × classes left ÷ classes in the month | _confirm_ |
| Example | ₱4,000/month, 4 classes, joins before the 3rd → ₱2,000 | |
| 5-class months (monthly plan) | Same fee | _confirm_ |
| Package expiry | _?_ months after purchase | _confirm_ |
| Unused package classes at expiry | Lost | _confirm_ |
| Registration fee | ₱ _?_ , once per student | _confirm_ |
| Materials deposit | ₱ _?_ , refundable on withdrawal if kit returned | _confirm_ |
| Sibling discount | None by default; owner can add one by hand | _confirm_ |
| Payment due | _?_ days after statement | _confirm_ |
| Late payment | Reminder only, no penalty | _confirm_ |
| Withdrawal notice | _?_ days | _confirm_ |
| Pausing (freeze) | _?_ | _confirm_ |

## 4. Payments

- One statement per family, one line per child.
- Accepted: cash, bank transfer (BPI/BDO), GCash, Maya. Online payment links come later.
- An uploaded proof of payment counts only after staff check it.
- Part payments go to the oldest unpaid amount first. Extra money stays as family credit.
- Statements are marked **"not an official invoice"**. Staff issue the BIR-registered invoice and type its number into the payment.

## 5. Questions for other people

| Question | Ask |
|---|---|
| Does the franchise agreement allow a separate system? Can it store student data? | S.A.M Philippines |
| Royalty formula and what the monthly report must contain | S.A.M Philippines |
| Can the HQ portal export students as CSV? (sample file needed) | S.A.M Philippines |
| List of levels, topics and booklet codes | S.A.M Philippines |
| Invoice process, VAT or percentage tax, whether e-invoicing (RR 26-2025) applies | Accountant |
| Privacy registration and consent form wording for children's data | Lawyer or privacy adviser |
