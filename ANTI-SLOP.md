# Anti-AI-Slop Mega Skill

Copy this whole file into Claude, ChatGPT or Cursor before it builds your website.

# Anti-AI-Slop Mega Skill

> The combined skill: strip every AI signature before building

## When to use
Before any AI builds a website, landing page or UI. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Name the one visual idea this site owns (a material, a grid, a type voice, a colour behaviour) and repeat it deliberately — generated sites have no idea, only defaults.
2. Audit against the signature list: tiny uppercase subtitle with a long dash, pulsing dot, purple/blue gradient, white cards on soft shadows, square generic buttons, three equal feature cards, centred hero + two buttons, emoji icons, glassmorphism everywhere.
3. Replace each default with a decision tied to the brand, audience or content; if you cannot justify an element in one sentence, delete it.
4. Use real content shapes: real names, real numbers, uneven lengths, actual screenshots/photos — lorem-shaped content produces lorem-shaped design.
5. Vary rhythm: change section density, alignment and background at least every two sections so the page has a pulse.

## Don't
- ❌ No '— SUBTITLE' eyebrow labels, no pulsing status dots unless something is truly live.
- ❌ No gradient text, no glow shadows, no floating blob shapes.
- ❌ No identical card grids where every card has icon + title + two lines.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "anti-ai-slop-mega" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```

## Pick a real style
After stripping AI signatures, load one style skill and commit to it: Paper & Print (paper-ui-foundations, notebook-and-ruled-lines, zine-design, risograph-print, collage-and-scrapbook…) or Style Systems (neo-brutalism, bento-grid-design, swiss-international-style, minimal-luxury…). A named style with rules beats 'make it modern' every time.
