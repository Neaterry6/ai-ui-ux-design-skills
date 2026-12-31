---
name: asymmetry-and-balance
description: Off-centre layouts that still feel stable. Use when: heroes, portfolios, editorial pages.
category: Layout
---

# Asymmetry & Balance

> Off-centre layouts that still feel stable

## When to use
Heroes, portfolios, editorial pages. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Balance visual weight, not geometry: a small dark block can balance a large light one.
2. Anchor asymmetry with one strong alignment edge everything else respects.
3. Test at mobile width early; asymmetry must collapse gracefully.

## Don't
- ❌ No random rotation/overlap with no anchor.
- ❌ No centred layout chosen from fear.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "asymmetry-and-balance" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
