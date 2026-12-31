---
name: grid-with-tension
description: Use the grid, then break it once on purpose. Use when: page layout, galleries, landing sections.
category: Layout
---

# Grid With Tension

> Use the grid, then break it once on purpose

## When to use
Page layout, galleries, landing sections. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Establish columns and margins, align 90% to them, break once per page for the moment that matters.
2. Offset, overlap and crop are tools; random misalignment is a bug.
3. Whitespace is a layout element with sizes, not leftover space.

## Don't
- ❌ No everything-centred, everything-equal layout.
- ❌ No sections that are all the same height and padding.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "grid-with-tension" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
