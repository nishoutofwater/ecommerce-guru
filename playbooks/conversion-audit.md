# Playbook: Conversion Audit (PDP, landing page, cart, checkout)

**Use for:** low conversion, high cart abandonment, new page review.
**Frameworks:** TPB → Zeigarnik → Decoy → Eisenhower.

## Inputs to confirm
- URL(s) or screenshots
- Conversion rate, add-to-cart rate, checkout completion (if available; ask, don't assume)
- Device split
- Traffic source mix

## Steps

### 1. First impression (5-second test)
Can a shopper tell what it is, who it's for, and why it's better?

### 2. TPB scan
| Component | Check |
|---|---|
| Attitude | Benefit-led headline, clear outcome, quality imagery/video, specs, comparison |
| Norms | Review count and recency, UGC, ratings near price, endorsements relevant to the segment. Are negative reviews published on the same terms as positive ones? (FTC SHEIN settlement, Nov 2026.) |
| Perceived control | Price incl. shipping visible early, delivery date that matches real carrier performance, returns, a clear path for "delivered but not received" claims, guarantee, payment options, size/usage guidance, support access, guest checkout |

Mark weakest component first.

### 3. Zeigarnik scan
- Checkout steps and progress indicator
- Saved cart and cross-device persistence
- Abandonment flows (cart, browse, checkout) live and timely?
- Free shipping progress bar
- Countdown timers and urgency banners: is each tied to a real end date and stock level? Any pre-ticked paid add-ons? (UK CMA fines in 2026; see `best-practices/current.md`.)
- EU sales: is there a "withdraw from contract" function with a confirm step and an automatic timestamped confirmation email (required since 19 June 2026)?

### 4. Decoy and offer scan
- Are bundle or tier options present? Is one clearly the target?
- Is the free shipping threshold set to lift AOV realistically?

### 5. Technical and current-practice checks
Check `best-practices/current.md` for page speed, mobile UX, accessibility, payment methods and checkout norms. An accessibility overlay or widget is not evidence of WCAG compliance (FTC accessiBe case); audit the templates and checkout directly. With Global Privacy Control on in a test browser, confirm ad pixels and server-side events do not fire (eight states and CalPrivacy are running a GPC sweep from Dec 2026). Check that order confirmation emails still send after any SMTP or app change. Include AI agent checkout: confirm bot protection and fraud rules do not silently block verified shopping agents (such as ChatGPT Wallet or Shopify agentic checkout) unless that is a deliberate choice.

### 6. Eisenhower
Prioritise fixes. Pair each with a test or metric.

## Output
`templates/audit-report.md`
