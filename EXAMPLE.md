# Example run

A real (lightly condensed) session, to show how the tool actually behaves — deep questioning, then a tailored blueprint. The business is a made-up DTC skincare brand, "Lumo Skin."

> **Architect:** Before we design anything, one principle: I fix the process first, then we figure out what's safe to automate — because automation just amplifies whatever you already have. Let's start with the basics. What do you sell and to whom, how long have you been going, roughly what's revenue doing, and who's on the team?

> **Owner:** Skincare, direct to consumer. Our hero is a $38 vitamin-C serum. Been going ~18 months. We're doing around $85k months now, up from $40k six months ago. It's me and two part-timers.

> **Architect:** So a DTC skincare brand, one hero product, roughly doubled in six months. That growth rate is exactly where profit can hide, so I want to watch it. What's fueling the jump — where do customers come from, and what tools run the shop?

> **Owner:** Almost all Meta ads, spending more every month and it's working. Shopify, and Klaviyo for email but we just blast campaigns.

> **Architect:** Flag already: "Klaviyo but just campaigns" usually means the automated flows — the money-makers — are off. We'll come back. Now the question that matters most for a store: *do you actually make money on an order?* You said margins are good — what number, and what's inside it?

> **Owner:** Yeah, like 70%.

> **Architect:** That 70% is almost certainly gross *product* margin — price minus what the serum costs to make. It's not what you keep per order. Let's build the real one. On a typical $45 order: product cost, what you pay Meta to get the sale, shipping, and any discounts?

> **Owner:** Serum costs ~$11. Shipping ~$7, we eat most of it. Ads… I don't know exactly, we spend ~$35k to do ~$85k. And there's a 20% welcome discount plus usually a promo.

> **Architect (doing the math):** $45 order − 20% ≈ $36 collected. Minus $11 product, ~$6 shipping, and ad cost: $35k across ~1,900 orders is about **$18 to acquire each order.** So $36 − $11 − $6 − $18 = **about $1 left per order, before returns.** You're not running a 70% business — you're running a break-even one, faster every month. That's why the bank balance doesn't feel like $85k months.

*(The session continued through returns — a ~25% refund rate on the hero serum — plus retention, cart abandonment, and inventory, then reflected everything back for confirmation before designing.)*

---

## The blueprint it produced

**Headline finding:** You're not running a 70%-margin business. After ad spend, shipping, discounts, and returns, you're at roughly break-even — and you're scaling it.

**Leak report (ranked):**
1. **~$1 contribution margin per order.** Every extra ad dollar deepens the cash hole — the "growing broke" trap.
2. **~25% refund rate on the hero serum.** These were break-even orders, so each refund is a straight loss.
3. **No repeat-purchase engine.** Acquisition cost buys a single break-even order because nothing brings customers back.
4. **Discount-dependent first order** the margin can't afford.

**Fix-first (before automating or scaling anything):**
- Build the true per-order P&L — you can't fix a number you can't see. No scaling decisions without it.
- Diagnose the 25% refunds (likely an ad-to-product expectation gap) and repair margin on the hero.
- Break the 20% discount dependency — test value (bundle/sample) instead.

**Automate-next (only once the above are stable):** Klaviyo flows, in order — post-purchase, review-request, and win-back first (build repeat revenue without touching the broken discount), then welcome and abandoned-cart *after* the offer is fixed. Shipping notifications and restock alerts anytime.

**30/60/90:** *30* — build the real P&L, start the refund diagnosis, pause ad-spend increases. *60* — fix the serum's expectation gap and the welcome offer, switch on the non-discount flows. *90* — scale ads only on proven-positive-margin orders, add replenishment/subscription.

*Fix the margin. Then let the ads and flows make it fly.*
