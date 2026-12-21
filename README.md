# Marketing Growth Stack

A Claude skill for growing any company: e-commerce, B2B and lead gen, SaaS and apps, services and local businesses, and startups raising funding. Every engagement runs through Think, Create, Build, Grow, one step at a time: research first, ask only for what is missing, assume nothing, and link sources. It combines 11 marketing and behavioural frameworks with weekly-updated best practice.

## The process
1. **Think:** where is the company today? (business, customer, market, current performance, diagnosis)
2. **Create:** what will we do about it? (company, business, brand, marketing and conversion decisions)
3. **Build:** make what we decided (platforms, brand assets, content, AI workflows, final checks)
4. **Grow:** launch, measure, improve, repeat (weekly checks, monthly review, scale or stop every 2 weeks)

See `playbooks/think-create-build-grow.md`.

## Frameworks
Theory of Planned Behavior, Brand Resonance Pyramid, Zeigarnik Effect, 4Ps, Pygmalion Effect, Rule of 7, Eisenhower Matrix, STP, Decoy Effect, RACE, Racecar Growth Framework.

## Structure
```
SKILL.md               Entry point: the process, routing and guardrails
frameworks/            One file per framework (examples are e-commerce; ideas apply to all types)
playbooks/             The process, business models, and workflows (launch, growth, conversion, pricing, retention, SEO, social media)
templates/             Output formats
best-practices/        Weekly-updated, dated, sourced notes
```

## Using it
- **Claude Code:** clone into `~/.claude/skills/marketing-growth-stack`
- **Claude app:** zip the folder and upload it as a skill

## Updates
A weekly scheduled task researches changes and opens a PR against `best-practices/current.md`. See `best-practices/UPDATE_PROCESS.md`.

## Credits
Racecar Growth Framework: Lenny Rachitsky and Dan Hockenmaier (Lenny's Newsletter). RACE: Dave Chaffey, Smart Insights. Brand Resonance: Kevin Lane Keller. TPB: Icek Ajzen. Summaries here are original and for internal use.

The SEO and social media playbooks were written in our own words after reviewing these MIT-licensed repositories, then checked against platform and regulator documentation (Google Search Central, Merchant Center, Instagram, Meta, TikTok, Pinterest, YouTube, FTC, CMA, ASA). Claims those sources did not support were left out. No text was copied.
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (Corey Haines)
- [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (agricidaniel)
- [social-media-skills/skills](https://github.com/social-media-skills/skills) (Frank Heijdenrijk)
- [marcobiedermann/search-engine-optimization](https://github.com/marcobiedermann/search-engine-optimization) (Marco Biedermann)
