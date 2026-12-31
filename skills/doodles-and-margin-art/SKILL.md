---
name: doodles-and-margin-art
description: Small drawings that make pages feel inhabited. Use when: empty states, 404, loading, about, education.
category: Paper & Print
---

# Doodles & Margin Art

> Small drawings that make pages feel inhabited

## When to use
Empty states, 404, loading, about, education. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Doodles are line drawings in the ink colour: stars, arrows, faces, objects from the content — drawn, not emoji.
2. Place in margins, empty states and error pages where personality helps; keep product UI clean.
3. Animate doodles by drawing stroke (dash-offset) once, then stop.

## Don't
- ❌ No doodle confetti scattered over serious screens.
- ❌ No stock 'hand drawn' icon packs mixed with emoji.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "doodles-and-margin-art" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
