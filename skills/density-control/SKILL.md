---
name: density-control
description: Dense where experts work, open where people browse. Use when: dashboards vs marketing vs settings.
category: Layout
---

# Density Control

> Dense where experts work, open where people browse

## When to use
Dashboards vs marketing vs settings. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Match density to task frequency: daily tools dense, first impressions open.
2. Offer density toggle in pro tools; default to the audience's norm.
3. Dense still needs grouping: rules, zebra, sticky headers.

## Don't
- ❌ No marketing whitespace inside a data table.
- ❌ No cramming a landing page like a spreadsheet.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "density-control" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
