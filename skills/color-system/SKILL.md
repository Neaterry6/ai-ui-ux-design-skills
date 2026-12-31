---
name: color-system
description: A palette with roles, not a pile of hex codes. Use when: design tokens, themes, brand refresh.
category: Colour
---

# Colour System

> A palette with roles, not a pile of hex codes

## When to use
Design tokens, themes, brand refresh. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Define roles: surface, ink, accent, success, warning, danger — then assign hues.
2. One accent doing the talking; supporting colours stay quiet.
3. Build tints/shades from the hue, keep saturation consistent across the ramp.

## Don't
- ❌ No rainbow feature icons each a different hue.
- ❌ No pure black on pure white for long reading.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "color-system" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
