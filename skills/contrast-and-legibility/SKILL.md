---
name: contrast-and-legibility
description: WCAG contrast without killing the design. Use when: text, buttons, charts, overlays.
category: Colour
---

# Contrast & Legibility

> WCAG contrast without killing the design

## When to use
Text, buttons, charts, overlays. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Body text 4.5:1, large text 3:1, UI components 3:1 — check, don't guess.
2. Fix contrast with weight/size/background before abandoning brand colour.
3. Never encode meaning in colour alone; add icon, label or pattern.

## Don't
- ❌ No light grey placeholder-style body copy.
- ❌ No red/green only status indicators.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "contrast-and-legibility" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
