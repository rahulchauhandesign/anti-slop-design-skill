# Anti-slop design skill

Make AI-made design look human-made.

A free skill for Claude (Claude Code, Claude.ai) and any AI assistant that accepts custom instructions (ChatGPT, Gemini, Cursor). It stops your AI from producing the generic "AI look" (purple gradients, glowing blobs, emoji feature cards, "Unlock your potential" copy) and rebuilds ads, landing pages and UI the way a senior designer would.

**See the before and after:** https://rahulworks.com/skills/anti-slop-design/

## What it does

Every time the AI designs or reviews something, the skill runs five steps:

1. **Gets the brief**: product, audience, one action, the strongest *real* proof, brand colours, placement. It asks for proof instead of inventing reviews or numbers.
2. **Audits for slop**: checks 30+ AI tells across colour, layout, copy, imagery and type. Three or more means rebuild.
3. **Picks one idea**: "The viewer should feel ___ because they see ___", plus one hook (offer, proof, before/after, problem callout, demonstration, authority, curiosity).
4. **Rebuilds with decisions**: one focal point, specific copy, real imagery, brand-tied colour, tuned type and one human touch, each explained as "changed X to Y because Z".
5. **Checks placement**: safe zones for Meta Reels/Stories/Feed, TikTok, YouTube Shorts and Google Display, plus a thumbnail and squint test.

## What's inside

```
skills/anti-slop-design/
├── SKILL.md                      workflow, rules, safe zones, output format
└── references/
    ├── slop-tells.md             the catalogue of AI tells and the fix for each
    ├── ad-patterns.md            8 static ad structures and when to use them
    └── type-and-colour.md        palettes with jobs, type by brand voice, size scales
```

## Install

**Claude Code** (all projects):
```bash
git clone https://github.com/rahulchauhandesign/anti-slop-design-skill.git
cp -r anti-slop-design-skill/skills/anti-slop-design ~/.claude/skills/
```
Or with the skills CLI:
```bash
npx skills add rahulchauhandesign/anti-slop-design-skill
```

**Claude.ai / Claude desktop:** download the zip from https://rahulworks.com/skills/anti-slop-design/ and upload it in Settings → Capabilities → Skills.

**ChatGPT, Gemini, Cursor:** paste `SKILL.md` into custom instructions, a Project, a Gem or a `.cursor/rules` file, and attach the three reference files.

## Use

Ask as usual:
- "Design a 4:5 Meta ad for our toddler carrier, here are our reviews…"
- "Review this landing page, it looks AI-generated."
- "Build a hero section for a regulated immigration consultant."

You get a slop audit (before/after), the idea and hook, the list of decisions, the design, and any placeholders that need real data.

## More free tools

- [Ad Safe Zone Checker](https://rahulworks.com/tools/ad-safe-zone-checker/): see what Meta, TikTok, YouTube and Google cover on your ad
- [Website Cost Estimator](https://rahulworks.com/tools/website-cost-estimator/)
- [Automation Cost Calculator](https://rahulworks.com/tools/automation-cost-calculator/): n8n vs Zapier vs Make
- [All free AI skills](https://rahulworks.com/skills/)

## Author

Made by **Rahul Chauhan**, designer of performance ads, websites and AI automations: [rahulworks.com](https://rahulworks.com/). Want it designed by a human? [Start a project](https://rahulworks.com/contact/).

## License

MIT for the skill files in this repository. Please keep the credit line.
