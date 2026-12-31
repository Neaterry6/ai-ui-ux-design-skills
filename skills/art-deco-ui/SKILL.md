---
name: art-deco-ui
description: Geometry, gold, symmetry, jazz-age glamour. Use when: hotels, events, cocktails, luxury heritage.
category: Style Systems
---

# Art Deco UI

> Geometry, gold, symmetry, jazz-age glamour

## When to use
Hotels, events, cocktails, luxury heritage. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Symmetrical compositions, sunburst/fan geometry, stepped borders, high-contrast serif/caps type.
2. Black/cream + gold foil lines; ornament frames content, never behind text.
3. Numbers and monograms as design elements.

## Don't
- ❌ No deco ornaments on every button.
- ❌ No gold on gold low contrast.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "art-deco-ui" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
