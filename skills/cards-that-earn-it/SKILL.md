---
name: cards-that-earn-it
description: Escape white cards on soft shadows. Use when: feature grids, testimonials, pricing, dashboards.
category: Anti-Slop
---

# Cards That Earn It

> Escape white cards on soft shadows

## When to use
Feature grids, testimonials, pricing, dashboards. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Use cards only when items are truly discrete, comparable objects; otherwise use lists, tables, rules or open layout.
2. Differentiate with borders, background tint, or typography before reaching for shadow.
3. Vary card sizes by importance: one large, rest small — equal cards signal no hierarchy.
4. Put real data in cards: numbers, names, dates, images with crops that differ.

## Don't
- ❌ No white rounded-2xl card + soft shadow + icon on grey background repeated 6 times.
- ❌ No hover lift on everything.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "cards-that-earn-it" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
