---
name: swiss-international-style
description: Grid, grotesque type, red/black/white discipline. Use when: corporate, editorial, exhibitions, systems.
category: Style Systems
---

# Swiss International Style

> Grid, grotesque type, red/black/white discipline

## When to use
Corporate, editorial, exhibitions, systems. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Strict column grid, flush-left ragged-right, Helvetica/Inter-like grotesque, size/weight hierarchy only.
2. Red (or one accent) as signal colour for rules, numbers and key words.
3. Whitespace and alignment carry design; imagery is cropped to grid, captions aligned.

## Don't
- ❌ No centred text, no decorative shapes, no gradients — discipline is the style.
- ❌ No Swiss look with five colours.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "swiss-international-style" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
