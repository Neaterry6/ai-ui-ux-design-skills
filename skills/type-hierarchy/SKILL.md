---
name: type-hierarchy
description: Hierarchy from size, weight and space — in that order. Use when: headings, body, captions, ui labels.
category: Typography
---

# Type Hierarchy

> Hierarchy from size, weight and space — in that order

## When to use
Headings, body, captions, UI labels. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Three levels per view is usually enough; a fourth must earn its place.
2. Use space before weight, weight before colour, colour before size jumps.
3. Align baselines across columns; ragged type edges look unfinished.

## Don't
- ❌ No bolding random words inside paragraphs for 'emphasis'.
- ❌ No grey text so light it fails contrast to look 'elegant'.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "type-hierarchy" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
