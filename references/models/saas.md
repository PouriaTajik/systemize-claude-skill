# SaaS / Subscription — Process Deep-Dive

**What this model lives or dies on:** retention. Because revenue recurs, a SaaS business is a leaky bucket — you can pour new customers in the top and still shrink if churn is draining the bottom. The cheapest growth isn't new customers; it's keeping and expanding the ones you have. So the whole process design points at one question: does a customer reach value fast, stay, and grow?

## Value chain, specialized

- **Acquire:** content/SEO, paid, product-led signups (free trial or freemium), outbound/demos. Track cost per signup *and* per activated user, not just per signup.
- **Convert:** the real conversion isn't "signed up" — it's **activation** (they reached the "aha moment," the action that predicts they'll stick). Trial-to-paid or freemium-to-paid hinges on this, not on the sales call.
- **Deliver:** onboarding and time-to-value. Every day between signup and first real value is churn risk.
- **Retain:** usage health, support, renewals, and expansion (upsell/cross-sell). This is where the money actually is.
- **Run/Finance:** billing, **dunning** (recovering failed card payments), MRR/ARR tracking, cohort analysis.

## Leaks to hunt (model-specific)

- **Signups that never activate** — they'll churn; often nobody notices until they're gone.
- **Involuntary churn from failed payments** — a silent, pure-profit leak most owners underestimate; a failed card with no retry sequence is money left on the floor.
- **Slow, manual, inconsistent onboarding** — stretches time-to-value and quietly raises churn.
- **No early-warning signal** — usage dropping is the leading indicator of churn, but most businesses only see the lagging one (the cancellation).
- **No expansion motion** — leaving upsell/cross-sell revenue on the table with existing, already-trusting customers.

## Commonly broken processes (Fix-first candidates)

Onboarding (usually ad hoc); churn-warning / customer-health scoring (usually nonexistent); the renewal process (usually reactive); lead-to-trial qualification (letting in users who were never a fit). Automating any of these before fixing them just scales the churn.

## Strong automation candidates (Automate-ready)

Onboarding email/in-app sequences, dunning (failed-payment retries + reminder emails), usage-drop alerts, trial-to-paid nurture, renewal reminders, invoicing/billing. These are rule-based, high-frequency, and low-judgment — ideal once the underlying process is sound.

## The KPI stack (the numbers that matter)

- **MRR / ARR** — recurring revenue, the heartbeat.
- **Churn** — customer churn and revenue churn; gross vs. net.
- **NRR / NDR** — net revenue retention; above 100% means you grow from existing customers even with zero new ones. The single best health number for SaaS.
- **Activation rate** — % of signups reaching the aha moment.
- **CAC payback period** — months to earn back the cost of acquiring a customer (cash-flow reality of growth).
- **LTV:CAC** — value of a customer vs. cost to get one.
- **Rule of 40** — growth rate % + profit margin % should clear 40.

## Sharper probing questions

- What's your monthly churn — and do you actually know *why* people leave?
- What's your "aha moment" — the one action that predicts a customer sticks around? What share of signups ever reach it?
- Walk me through onboarding a new customer. Is it the same every time, or does it depend on who's handling it?
- What happens when a customer's card fails? Is there a retry-and-remind sequence, or does that revenue just vanish?
- Do you have any motion to upgrade or expand existing customers, or is all your energy on new logos?
