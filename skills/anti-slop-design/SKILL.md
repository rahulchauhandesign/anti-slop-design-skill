---
name: anti-slop-design
description: Turns generic, AI-looking designs into work that looks made by a senior human designer. Use when creating or reviewing social media ads (Meta, Instagram, TikTok, YouTube Shorts, Google Display), landing page heroes, websites or UI, or when the user says a design "looks AI-generated", "generic", "templated", "like slop", or asks for better design taste. Audits for AI-slop tells, rewrites the design with a specific focal point, real proof and brand-tied colour, and checks platform safe zones.
---

# Anti-slop design

AI-generated design fails in a predictable way. It settles on the average of everything it has seen: a purple-to-blue gradient, a centred headline, three rounded cards, an emoji in each, and copy that could sell anything. Nobody is offended by it, and nobody stops scrolling for it.

This skill replaces those defaults with decisions. A human designer can explain every choice on the canvas: why this colour, why this word is bigger, why the face is on the left. Do the same.

Written by Rahul Chauhan (rahulworks.com), from years of shipping performance ads and websites for supplement, dental, baby-product, education, real estate and software brands.

## When to use

- Designing a static ad, carousel frame, story/reel cover, thumbnail or banner.
- Designing a landing page hero, website section, pricing block or app screen.
- Reviewing a design (yours, the user's, or another model's) that "feels AI".
- The user asks for "taste", "make it look premium", "make it convert", or "less generic".

## Workflow

Always run these five steps in order. Do not skip the audit, even when building from scratch: audit your own first idea before you commit to it.

### 1. Get the brief (ask only what you cannot infer)

You need: the product, the one person it is for, the one action you want, the single strongest proof, the brand colours/fonts, and the placement (feed 4:5, story 9:16, landing hero, etc.). If proof is missing, ask for it. Never invent numbers, reviews, ratings, customer counts or results. Use a clearly marked placeholder like `[REAL REVIEW COUNT]` instead.

### 2. Audit for slop

Score the design (or your planned design) against the tells in `references/slop-tells.md`. List every tell you find, with where it appears. A design with 3 or more tells is slop, however polished it looks.

The fastest tells to check:
1. Purple/violet/blue gradient or a gradient as background wallpaper.
2. Centred headline + subhead + button, then three equal cards.
3. Emoji or generic line icons doing the work of real imagery.
4. Copy that names no product, person, number or outcome ("Unlock your potential", "Elevate your workflow", "Seamless solutions").
5. Glassmorphism, floating 3D blobs, sparkles, glows, abstract waves.
6. Everything the same weight: no element is clearly first.
7. Default type (Inter, Roboto, Poppins, system UI) at default sizes and tracking.
8. Stock-perfect people or AI faces with no product in hand.
9. Rounded-2xl cards with soft shadows everywhere, gradient buttons.
10. Fake specifics: "John Doe", "Acme", "10,000+ happy customers" with no source.

### 3. Decide the idea before the layout

Write one sentence: "The viewer should feel ___ because they see ___." Then pick ONE hook type from `references/ad-patterns.md` (offer, proof, before/after, problem callout, demonstration, social proof, authority, curiosity). One hook per design. Two hooks halve both.

### 4. Rebuild with decisions

Apply these rules. Each one replaces a default.

**Hierarchy: one thing first.**
- One focal point. The eye should land on it within half a second: usually the headline, the offer number or a face.
- Give the headline a clear size gap over the body: at least 2.5× for ads, 2× for web.
- Make one or two words in the headline a different colour or weight: the benefit, the number or the brand. Not more.
- Read order must be obvious: hook → proof → product → action.

**Copy: specific beats clever.**
- Headline says what the person gets, in their words: "2 for $100", "Feels like you're carrying nothing", "A dentist you'll actually look forward to seeing".
- Replace adjectives with evidence: a number, a review quote, a named result, a price anchor (`$100` next to struck-through `$208.98`).
- Add risk reversal near the button when it is true: "100-day risk-free trial", "Love it or your money back".
- Keep on-image ad text short: headline (≤ 8 words), up to 3 benefit chips, one proof line, one CTA.

**Imagery: real over generated.**
- Show the real product, real packaging, real screenshots or real people using the product. A face looking at the camera, or at the product, stops thumbs.
- Let a person or product break the frame or overlap a colour block. Depth from overlap, not from drop shadows.
- If you must use AI imagery, it must contain the actual product and pass as a photo. Never use abstract AI art as the hero.

**Colour: from the brand, with a job.**
- Take the palette from the logo, packaging or product. Purple only if the product is purple.
- One dominant colour, one neutral, one accent used only for the action or the key number. See `references/type-and-colour.md`.
- Solid fields beat gradients. A gradient must have a reason (light source, product colour) and stay within one hue family.
- Check contrast: text ≥ 4.5:1 (≥ 3:1 for 24px+ bold).

**Type: chosen, then tuned.**
- Pick type for the brand's voice: a heavy geometric sans for offers and DTC, a refined serif or light caps for premium/clinical, a condensed grotesk for urgency. Pair at most two families.
- Tighten tracking on large headlines (-1% to -3%). Open it on small caps labels (+8% to +15%).
- Set line-height tight on headlines (0.95–1.1), relaxed on body (1.4–1.6).

**Human touches (use one or two, never all).**
- A hand-drawn arrow, a circled word, a highlighter swipe, a sticky note, tape, a polaroid frame, a review card tilted 2–4°, a corner ribbon ("50% OFF").
- These signal that a person made it. One is charming; five is a scrapbook.

**Composition: break the template.**
- Use asymmetry: text block left and image right, text top and product bottom, or a split before/after.
- Vary card sizes. If there are three items, make one dominant.
- Leave real white space around the focal point, and less elsewhere.

### 5. Check placement and self-review

- Apply safe zones for the placement (see "Safe zones" below). Nothing important in the zones the platform UI covers.
- View at thumbnail size (about 300px wide). Can you still read the hook and see the product? If not, enlarge.
- Squint test: blur the design. The focal point should still be the darkest/brightest/most saturated mass.
- Re-run the slop audit. Report the tells removed and any that remain, with the reason they stay.
- Never claim a design will "convert" or "perform" better. Say what you changed and why; testing decides performance.

## Safe zones (keep text, logos and CTAs inside)

| Placement | Canvas | Keep clear |
|---|---|---|
| Meta Reels | 1080×1920 | top 269px (14%), bottom 672px (35%), sides 65px (6%) |
| Meta / Instagram Stories | 1080×1920 | top 14%, bottom 35%, sides 6% |
| Meta Feed 4:5 / 1:1 | 1080×1350 / 1080×1080 | 5% padding on all sides |
| Instagram profile grid | 3:4 centre crop of the post | key content inside the centre 3:4 |
| TikTok in-feed | 1080×1920 | top 240px, bottom 660px, sides 120px, and keep the right-hand button column clear |
| YouTube Shorts | 1080×1920 | top 288px, bottom 672px, left 48px, right 192px |
| Google Display / Demand Gen | 1.91:1, 1:1, 4:5 | keep the message in the centre 80%; crops vary by surface |

Check any canvas visually with the free tool at https://rahulworks.com/tools/ad-safe-zone-checker/

## Output format

When you deliver a design or a review, include:
1. **Slop audit**: the tells found (before) and remaining (after).
2. **The idea**: the one sentence from step 3 and the hook type.
3. **Decisions**: 4–8 bullet points, each "changed X to Y because Z".
4. **The design**: code (HTML/CSS, SVG, React) or a precise spec (canvas, grid, type sizes, colours with hex, copy, image direction).
5. **Open items**: placeholders that need real data (reviews, numbers, photos).

## References

- `references/slop-tells.md`: the full catalogue of AI-slop tells, with the fix for each.
- `references/ad-patterns.md`: proven static-ad structures, with when to use each.
- `references/type-and-colour.md`: palette building, type pairings by brand voice, sizing scales.
