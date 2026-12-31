---
name: notebook-and-ruled-lines
description: Ruled, grid and dotted paper as layout structure. Use when: notes, journals, planners, study apps.
category: Paper & Print
---

# Notebook & Ruled Lines

> Ruled, grid and dotted paper as layout structure

## When to use
Notes, journals, planners, study apps. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Align text baseline to the ruled lines: line-height equals rule spacing, so writing sits ON lines like real handwriting.
2. Red margin line down the left, holes or spiral binding on the binding edge, page number bottom corner.
3. Grid/dot paper for planning and sketching areas; ruled for writing; blank for drawing — match paper to task.

## Don't
- ❌ No ruled lines behind UI chrome (nav, buttons) — only writing surfaces.
- ❌ No lines that drift out of sync with text at different font sizes.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "notebook-and-ruled-lines" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
