# Marketplace / Two-Sided Platform — Process Deep-Dive

**What this model lives or dies on:** liquidity — matching supply and demand reliably enough that both sides come back. A marketplace is really two businesses (supply and demand) that you must acquire, activate, and retain in balance. Tip too far either way and the flywheel stalls: idle supply gives up, unmet demand leaves. So the process design points at one question: does a typical request find a good match fast — and does that keep both sides loyal to the platform?

## Value chain, specialized

Every stage happens twice — once for **supply** and once for **demand** — and usually one side is much harder to get (the *constrained side*). Design around the constrained side.

- **Acquire:** seed both sides; over-invest in the constrained side (often supply early on).
- **Convert:** activation for both sides is the **first successful transaction/match**. A seller with no first sale, or a buyer with no first match, is already half-gone.
- **Deliver:** match quality, trust & safety, and dispute handling. A bad first experience burns both sides at once.
- **Retain:** liquidity itself is the retention engine — fast, good matches bring both sides back. Repeat rate matters on each side.
- **Run/Finance:** take rate, payments and payouts, GMV tracking, fraud.

## Leaks to hunt (model-specific)

- **Unmatched demand and idle supply** — searches that return nothing, or listings that get no views. Both sides churn from the same failure: no liquidity.
- **Off-platform leakage** — users meeting on your platform, then transacting off it to dodge the fee. The existential marketplace leak; if it's happening, your take rate or your value-add is the real problem.
- **Slow or poor matching** — friction and bad matches erode trust on both sides.
- **Trust failures** — one bad actor or unresolved dispute can cost you both a buyer and a seller.
- **Constrained-side onboarding friction** — if it's hard for a new seller (or the scarce side) to get going and reach a first transaction, the whole market thins.

## Commonly broken processes (Fix-first candidates)

Matching/discovery; onboarding the constrained side to a fast first transaction; trust & safety and dispute resolution; filling the "demand with no supply" (or vice versa) gaps. Automating matching or messaging before the underlying match quality is good just scales frustration on both sides.

## Strong automation candidates (Automate-ready)

Match/availability notifications, supply-and-demand-gap alerts, payout processing, rating/review prompts after a transaction, fraud flags, re-engagement of idle users on either side. Rule-based and high-volume — good wins once matching and trust are sound.

## The KPI stack (the numbers that matter)

- **GMV** — gross merchandise value flowing through the platform.
- **Take rate** — your cut of GMV; must feel fair to both sides or it drives leakage.
- **Liquidity / fill rate / match rate** — the share of demand that finds supply (and vice versa). The core health metric.
- **Time-to-match** — how fast a request gets fulfilled.
- **Buyer and seller retention** — repeat rate on each side separately.
- **Cross-side ratios** — supply-to-demand balance.
- **Off-platform leakage** — a hard-to-measure but vital estimate.
- **Unit economics per transaction** — contribution after payment processing, support, and fraud.

## Sharper probing questions

- Which side is harder to get — buyers or sellers? That's your constrained side, and most of your process should serve it.
- What percentage of searches or requests actually result in a match? What happens to the ones that don't?
- Do users ever meet on your platform and then transact off it to avoid your fee? How would you even know?
- How fast does a brand-new seller (or the scarce side) reach their first transaction?
- When something goes wrong between two users, what's the process — and how long does it take?
