---
name: letterpress-and-emboss
description: Pressed type, deboss and foil for premium print feel. Use when: luxury, invitations, certificates, brand marks.
category: Paper & Print
---

# Letterpress & Emboss

> Pressed type, deboss and foil for premium print feel

## When to use
Luxury, invitations, certificates, brand marks. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Letterpress text: dark ink with 1px light offset below (pressed into paper), on textured stock.
2. Foil accents (gold/copper gradient with grain) for logos, rules and seals only — never body text.
3. Generous margins and centred composition; letterpress is ceremony, not density.

## Don't
- ❌ No emboss shadow on every heading (that is 2012 skeuomorphism).
- ❌ No foil gradient text paragraphs.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "letterpress-and-emboss" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
