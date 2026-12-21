# E-commerce Guru

A Claude skill that combines 11 marketing and behavioural frameworks with weekly-updated e-commerce best practice.

## Frameworks
Theory of Planned Behavior, Brand Resonance Pyramid, Zeigarnik Effect, 4Ps, Pygmalion Effect, Rule of 7, Eisenhower Matrix, STP, Decoy Effect, RACE, Racecar Growth Framework.

## Structure
```
SKILL.md               Router: when to use which framework
frameworks/            One file per framework, e-com applied
playbooks/             Combined workflows (Think, Create, Build, Grow engagements; launch, growth, conversion, pricing, retention, SEO, social media)
templates/             Output formats
best-practices/        Weekly-updated, dated, sourced notes
```

## Using it
- **Claude Code:** clone into `~/.claude/skills/ecommerce-guru`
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
