---
name: dashboard-design
description: Dashboards that answer questions at a glance. Use when: analytics, admin, creator, finance.
category: Page Types
---

# Dashboard Design

> Dashboards that answer questions at a glance

## When to use
Analytics, admin, creator, finance. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Top row answers 'how are we doing'; below answers 'why'; detail on demand.
2. Every metric has a comparison: vs last period, vs target, vs benchmark.
3. Charts labelled with takeaways, not just metric names.

## Don't
- ❌ No wall of equal stat cards with no hierarchy.
- ❌ No chart without axis, unit or timeframe.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "dashboard-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
