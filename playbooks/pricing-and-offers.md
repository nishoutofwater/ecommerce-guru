# Playbook: Pricing and Offers

**Use for:** price architecture, bundles, subscriptions, AOV, promotions.
**Frameworks:** 4Ps (Price) → Decoy → TPB → Zeigarnik → Eisenhower.

## Inputs to confirm
- Unit costs and margin (ask; never assume)
- Current prices, AOV, top SKUs
- Competitor price points (research if needed and cite)
- Goal: AOV, margin, subscription share, conversion

## Steps

### 1. Reference price
What does the segment compare against? Competitors, per-unit cost, alternatives.

### 2. Architecture
- Entry, core and premium options
- Bundles (1, 2, 3 pack or kits)
- Subscription vs one-off
- Identify the **target option** for each set

### 3. Decoy design
Add or adjust an option that is dominated by the target. Keep prices and savings real.

### 4. TPB check
- Attitude: is value obvious (per-unit price, savings shown)?
- Control: is cancellation of subscriptions easy and stated? (Required in many markets.) Count the taps to cancel on mobile against the taps to sign up, show billing terms before payment fields, and leave every paid add-on unticked.
- Control: is the price shown the total the shopper must pay? Mandatory fees, and in the UK mandatory delivery charges, belong in the displayed price at every stage (see `best-practices/current.md`, CMA and FTC entries).

### 5. Zeigarnik
Free shipping threshold bar, "add X to unlock".

### 6. Promotion policy
Discount frequency and depth. Avoid training customers to wait. Check local rules on reference pricing. For every "was" price, keep a record of how long it ran, units sold at it and why it was a realistic selling price; UK courts judge this on all the circumstances, not a fixed ratio (Emma Sleep, July 2026). Savings claims ("save $X a year") need data behind them that reflects typical customers (FTC Rocket Money, Dec 2026). Urgency and scarcity claims must be true; the EU Digital Fairness Act proposal targets false "nearly sold out" claims and trial-to-paid traps, and the UK CMA has fined retailers for fake countdown deadlines and pre-ticked paid extras. Keep dates out of Merchant Center promotion titles; use the date fields. Merchant Center titles that state only a ceiling ("up to 50% off") are generally not allowed; state the minimum discount, add a code to standalone free-shipping promotions, and state the threshold on cashback (Dec 2026). Guarantee and protection claims ("free returns on everything", "price match", "purchase protection") need their main exclusions shown next to the claim, not only in a linked policy (FTC Klarna, Dec 2026).
Price accuracy: the price in ads, feeds, product pages, app, cart, checkout and (for stores with locations) the till must match. A "prices may vary" disclaimer does not cure a mismatch; FTC price-accuracy cases treat website and app prices as advertising. Write a price-adjustment policy and check after every price rule or promotion change.

### 7. Test plan and Eisenhower
Define tests (metric: conversion, AOV and margin together).

## Output
`templates/offer-brief.md`
