---
name: brutalist-web
description: Raw structure, exposed grid, honest materials. Use when: portfolios, art, indie tools, statements.
category: Style Systems
---

# Brutalist Web

> Raw structure, exposed grid, honest materials

## When to use
Portfolios, art, indie tools, statements. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Default-looking on purpose: system/mono type, visible borders, unstyled links with real underlines, black on white.
2. Layout exposes structure: table-like grids, rules everywhere, labels that say what things are.
3. One violent accent (pure blue link, red highlight) used consistently.

## Don't
- ❌ No brutalism as excuse for broken hierarchy or unreadable text.
- ❌ No fake 'raw' with polished shadows underneath.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "brutalist-web" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
