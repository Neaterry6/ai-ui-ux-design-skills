---
name: numbers-and-data-type
description: Tabular figures, aligned decimals, honest units. Use when: dashboards, pricing, tables, stats.
category: Typography
---

# Numbers & Data Type

> Tabular figures, aligned decimals, honest units

## When to use
Dashboards, pricing, tables, stats. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Use tabular-nums wherever numbers stack or update.
2. Right-align numeric columns, align on decimal, keep units quieter than values.
3. Compact counts (1.5k) for social proof, exact figures for money and records.

## Don't
- ❌ No proportional figures jittering in live counters.
- ❌ No '$1,000.00' where '$1,000' reads cleaner — and vice versa in finance.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "numbers-and-data-type" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
