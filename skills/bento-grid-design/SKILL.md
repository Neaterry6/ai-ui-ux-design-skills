---
name: bento-grid-design
description: Modular tiles of varied size telling one story. Use when: product features, dashboards, portfolios.
category: Style Systems
---

# Bento Grid Design

> Modular tiles of varied size telling one story

## When to use
Product features, dashboards, portfolios. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Tiles vary by importance: hero tile 2x2, supporting tiles 1x1/2x1; uniform bento is just a card grid.
2. Each tile is a complete micro-story: visual + one line, not icon+title+paragraph repeated.
3. Consistent radius/gap, varied internal layouts (chart tile, photo tile, quote tile, stat tile).

## Don't
- ❌ No 6 identical bento tiles.
- ❌ No bento for long text content.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "bento-grid-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
