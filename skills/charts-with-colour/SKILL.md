---
name: charts-with-colour
description: Data colour that informs instead of decorating. Use when: analytics, reports, dashboards.
category: Colour
---

# Charts With Colour

> Data colour that informs instead of decorating

## When to use
Analytics, reports, dashboards. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Sequential data = one hue ramp; categorical = distinct hues max 6; diverging = two hues + neutral middle.
2. Highlight the series that matters, grey the rest.
3. Label directly on the chart where possible; legends are a last resort.

## Don't
- ❌ No rainbow bar charts.
- ❌ No 3D pie charts, ever.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "charts-with-colour" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
