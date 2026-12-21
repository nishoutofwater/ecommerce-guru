# Playbook: SEO for Online Stores (organic, Shopping, AI search)

**Use for:** organic traffic drops, new store or replatform, category and product page SEO, faceted navigation, structured data and Merchant Center, visibility in AI Overviews, AI Mode, Copilot and ChatGPT, international stores.
**Frameworks:** STP → 4Ps → TPB → RACE + Racecar → Rule of 7 → Brand Resonance → Eisenhower.

Check `best-practices/current.md` first for core updates, Search Console changes and AI search controls. Google is the primary authority here; treat third-party SEO "rules" (word counts, character limits, scoring weights) as heuristics unless Google documents them.

## Inputs to confirm
- Platform (Shopify, WooCommerce, BigCommerce, custom), catalogue size, number of variants, markets and languages
- Access: Search Console (Performance, Page indexing, generative AI report, Settings), Merchant Center, Bing Webmaster Tools, analytics
- Organic sessions, revenue and conversion by landing page type (home, category, product, content). Ask; do not estimate.
- Recent changes: migration, theme or app installs, URL changes, and core update dates
- Restricted category status (Merchant Center and ad policies)

## Steps

### 1. Demand and structure (STP)
- [ ] Map search intent to segments: category pages serve "type + attribute" demand, product pages serve brand and model queries, guides serve research queries.
- [ ] The category tree mirrors how each segment shops. Menu links to categories, categories to subcategories, subcategories to products.
- [ ] Every product meant to rank is reachable through crawlable `<a href>` links from a category page. Pages reachable only through site search or filters are often missed.
- [ ] Link priority products and categories from the home page and from guides. Internal links signal importance more than URL depth does.
- [ ] Use real keyword data from Search Console or a named tool. Never invent search volumes.

### 2. Crawl and index hygiene (Racecar: lubricants)
- [ ] One URL per product. Variants that deserve their own result get their own URL (path or `?key=value`, never `#`), with a canonical strategy chosen on purpose.
- [ ] Facets: index only the filter combinations that match real demand. Block or canonicalise the rest, return 404 for empty combinations, and keep parameter order consistent.
- [ ] Sort orders and session or tracking parameters stay out of internal links and the index.
- [ ] Pagination: each page has its own URL and a self canonical, with crawlable links to the next page. "Load more" and infinite scroll need paginated URLs behind them. Google no longer uses rel=next/prev.
- [ ] Price, stock, canonical, robots tags and Product JSON-LD are in the server HTML, not injected only by JavaScript.
- [ ] XML sitemap lists only canonical, indexable URLs. The Merchant Center feed is a second discovery route.

### 3. Product lifecycle states
- [ ] Temporarily out of stock: keep the page indexed, mark availability as out of stock in markup and feed, and show a restock date or alternatives.
- [ ] Discontinued with a close replacement: 301 to it. With no replacement: 404 or 410. Do not redirect everything to the home page (Google treats it as a soft 404).
- [ ] Empty category: noindex it while it is temporarily empty; remove it from navigation and return 404 if it is gone.
- [ ] Pre-launch: publish the page as out of stock with the launch date if you want it found early.

### 4. Page content (4Ps: Product; TPB: attitude)
- [ ] Original product copy, not manufacturer text: specs, materials, sizing and usage guidance, comparisons, own photos and video. Google has no preferred word count; write what answers the shopper.
- [ ] Category pages: a short, useful intro and buying guidance; the product grid stays the main content.
- [ ] Unique, descriptive titles per page, with the brand where it helps. Unique meta descriptions (Google often writes its own snippet).
- [ ] Images: sharp, several angles, descriptive alt text, crawlable URLs, placed near relevant text. Product video on the product page with a title and description.
- [ ] Reviews (TPB: norms): genuine, incentives disclosed, negatives published on the same terms. Never mark up ratings collected on other sites as your own.
- [ ] Buying guides and editorial reviews follow Google's review guidance: first-hand testing, evidence, pros and cons, comparisons.
- [ ] Scaled pages (programmatic "best X for Y", city pages, AI-written descriptions) must pass a value test before launch, or they risk scaled content abuse or doorway treatment.

### 5. Structured data and Merchant Center (4Ps: Price, Place; TPB: perceived control)
- [ ] Product markup with an `Offer` (price, currency, availability) on every buyable page. Use `ProductGroup` with `hasVariant` and `variesBy` for variants.
- [ ] Add GTIN, MPN, brand and SKU where they exist.
- [ ] Sale prices carry a real end date (`priceValidUntil` or equivalent). No fake reference prices (see the guardrails in `SKILL.md`).
- [ ] Shipping and returns: set once at account or organisation level (Merchant Center, Search Console or Organization markup); use product-level markup only for exceptions. Values must match checkout.
- [ ] BreadcrumbList, Organization (logo, contact, return policy), LocalBusiness for physical stores, VideoObject where video exists.
- [ ] Do not sell FAQPage markup as a search feature; keep on-page FAQs only where shoppers use them.
- [ ] Merchant Center: free listings on, feed values match the page, required attributes complete, custom integrations moved to the Merchant API.
- [ ] Validate with the Rich Results Test and URL Inspection; watch Merchant Center diagnostics.

### 6. Page experience (TPB: perceived control)
- [ ] Core Web Vitals on product and category templates, mobile and desktop separately, at the 75th percentile. Google's "good" thresholds: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less. The product hero image is often the LCP element.
- [ ] No intrusive interstitials and no back-button hijacking from popup, exit-intent, recommendation or ad scripts. Audit third-party apps.

### 7. AI search and shopping agents (Racecar: new engine; 4Ps: Place)
- [ ] Search Console's generative AI setting is a deliberate choice on every property.
- [ ] For Google, the fundamentals are the AI work: indexable, snippet-eligible pages, original content, clean duplicates, complete Merchant Center feed and Business Profile. No llms.txt, content chunking or "AI rewrite" projects aimed at Google.
- [ ] For other agents and AI search (ChatGPT, Perplexity, Copilot): robots.txt and bot protection allow the search and user-triggered crawlers you want, and price, stock, shipping and returns are readable without JavaScript. See the agentic commerce entries in `best-practices/current.md`.
- [ ] CDN, WAF and bot-detection rules let verified Google-Agent and signed ChatGPT agent requests through by deliberate choice, and that rule runs before generic bot challenges.
- [ ] Facts match everywhere: price, stock, returns and shipping agree across site, feed, marketplaces and Business Profile (Brand Resonance: salience and credibility).
- [ ] Check visibility by asking the main AI tools category questions your segment would ask, and record what they cite.

### 8. Authority and reach (Rule of 7, Brand Resonance)
- [ ] Earn links and mentions through PR, original data, creators, collaborations and suppliers. Buying links and mass guest posting are a risk, not a plan.
- [ ] Coupon or affiliate content hosted on partner sites must be curated and useful; site reputation abuse rules apply.
- [ ] Plan search touches as one sequence: organic, Shopping, Images, video, AI Mode, Bing and Copilot, plus social search (see `playbooks/social-media.md`).

### 9. International (STP by market)
- [ ] hreflang through one method (HTML, header or sitemap), reciprocal, self-referencing, with full URLs. Use language codes with optional region (`en-GB`, not `en-UK`) and `x-default` for selectors.
- [ ] Localise price, currency, shipping and returns per market. Language and country are separate decisions.

### 10. Migrations and replatforms
- [ ] Map every old URL to its new equivalent, including images and products with no sales.
- [ ] Server-side 301 or 308 redirects, no chains, kept for at least a year.
- [ ] Use Search Console Change of Address only for domain moves. Submit the new sitemap and update internal links.
- [ ] Expect movement for weeks. Do not launch in peak season.

### 11. Measure (RACE)
- [ ] Search Console: Performance by page type, Page indexing, and the generative AI report. For dashboards, pull the API's `generativeAi` scope by page (data from 18 May 2026).
- [ ] Keep spam update dates and core update dates separate in annotations; diagnose a spam update drop against the spam policies.
- [ ] Bing Webmaster Tools AI Performance for Copilot citations.
- [ ] Organic revenue and conversion by landing page type from back-end orders. Annotate core updates and site changes.
- [ ] Follow the Google Search Status Dashboard (RSS) for preannounced and live updates, but do not rely on it alone: the December 2026 core update started on 2 December and was only announced on 16 December. Keep weekly rank checks on key category pages and back-date annotations when Google confirms a start. Updates can overlap (the December 2026 spam update ran inside the core update window). After a core update, wait at least one full week past completion before comparing traffic. If a loss looks wrong, send feedback through Search Console's Submit Feedback with affected queries and URLs; it informs Google in aggregate and does not change individual rankings.

### 12. Eisenhower
- **Do now:** indexing blockers, wrong price or stock in markup or feed, accidental AI opt-out, broken redirects, back-button hijacking.
- **Schedule:** facet strategy, category content, Core Web Vitals, review programme, international setup.
- **Delegate:** feed hygiene, alt text, image and video production.
- **Drop:** llms.txt for Google, FAQ markup for rich results, word-count and keyword-density targets.

Pair each fix with a metric and a baseline.

## Output
`templates/audit-report.md` for an SEO audit, `templates/growth-plan.md` for an SEO plan.
