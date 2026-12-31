---
name: font-pairing
description: Pairs that contrast with purpose. Use when: brand sites, portfolios, editorial.
category: Typography
---

# Font Pairing

> Pairs that contrast with purpose

## When to use
Brand sites, portfolios, editorial. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Pair by contrast: serif display + grotesque text, mono accents + humanist sans.
2. Share a trait (x-height, aperture, era) so the pair feels related.
3. Limit to two families; a third is for code/data only.

## Don't
- ❌ No two similar sans-serifs fighting.
- ❌ No script font for body or buttons.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "font-pairing" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
