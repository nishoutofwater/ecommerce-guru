# Weekly Update Process

Run every week by a scheduled Claude task. Output is a pull request; nothing merges without review.

## Steps
1. Read `best-practices/current.md` to see what is already logged.
2. Search for changes in the last 7 to 10 days across:
   - Google Search (core and spam updates, AI Mode, Merchant Center, Shopping) and SEO documentation (Search Central updates page, structured data, Search Console, Bing Webmaster Tools)
   - Organic social and creators (Instagram, TikTok, Pinterest, YouTube, Facebook: ranking and originality rules, social commerce, partnership and Spark Ads, influencer disclosure rules from the FTC, CMA and ASA)
   - AI shopping and agentic commerce (ChatGPT, Google, Perplexity, protocols)
   - Meta, Google Ads and TikTok ad platform changes and policy updates
   - Email and SMS sender rules, deliverability, consent law
   - Consumer protection (FTC, CMA, EU), reviews, pricing, subscriptions, dark patterns
   - Accessibility and privacy law affecting stores
   - Platforms: Shopify, WooCommerce, BigCommerce, payments and checkout
   - Conversion and retention research with real data
   - B2B and lead gen: LinkedIn and Microsoft Ads changes, B2B email and cold outreach rules, CRM and lead-form platforms
   - SaaS and apps: app store policy and fees (Apple App Store, Google Play), subscription and auto-renewal rules, trial-to-paid practices
   - Services and local: Google Business Profile and local search, review platform policies, booking and local ads
   - Startups and funding: rules on advertising fundraises and investor communications (for example SEC, FCA), only where they touch marketing
   The file covers e-commerce, B2B and lead gen, SaaS and apps, services and local businesses, and startups. Put each entry under the section that fits and say which business types it affects.
3. Prefer primary sources (platform docs and blogs, regulators, courts). Mark vendor sources `[vendor]`.
4. If a change affects any playbook (including `playbooks/think-create-build-grow.md` and `playbooks/business-models.md`), edit that file too.
5. For each real change: add a dated entry under the right section with source link, an **Action** line, and a **Framework link**.
6. Update an existing entry if it changed; do not duplicate.
7. Move entries older than 6 months that are no longer current to `archive.md`.
8. Add a changelog row. Update "Last updated".
9. If nothing material changed, add a changelog row saying so. Do not pad.
10. Write in our own words. Max one short quote per source. No em dashes.
11. Open a PR titled `Weekly best-practices update YYYY-MM-DD` with a 3 to 6 bullet summary.
