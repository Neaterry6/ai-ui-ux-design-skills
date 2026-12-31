---
name: torn-edges-and-cutouts
description: Torn paper dividers and cut-out shapes. Use when: section transitions, hero edges, image masks.
category: Paper & Print
---

# Torn Edges & Cutouts

> Torn paper dividers and cut-out shapes

## When to use
Section transitions, hero edges, image masks. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Torn edge divider between sections replaces the straight line: SVG torn path, paper colour above, different stock below.
2. Tear reveals: torn window showing photo/colour underneath, with fibre-white edge line.
3. Keep tears horizontal-ish and subtle; one dramatic tear per page.

## Don't
- ❌ No torn edge on every section — rhythm dies.
- ❌ No jagged clip-paths on text blocks.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "torn-edges-and-cutouts" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
